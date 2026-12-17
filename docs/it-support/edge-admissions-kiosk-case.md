# Microsoft Edge: per-user lockdown for a Windows admissions kiosk

## Incident title

`Microsoft Edge admissions kiosk: browser restriction applied to the wrong Windows profile`

## Date

2026-12-17

## Status

**Resolved** for the reported kiosk behavior. The operator confirmed direct opening of the admissions form, successful loading of the embedded form, continued blocking of unrelated sites for the kiosk user, and normal browsing for the administrator.

## Environment

- Platform: a personal Windows device used as a shared admissions station. The operator confirmed it was not joined to an Active Directory or Azure AD domain and was not enrolled in device management.
- Operating system: Windows 10 Pro was specified in the kiosk brief; the installed build was not recorded.
- Browser: Microsoft Edge. The Edge version was not recorded.
- Accounts: a local standard kiosk user and a separate administrator. The administrator needed to retain normal browser access.
- Dependencies: an admissions page and a form hosted by a separate embed provider.

## Problem

The station was intended for admissions only, with other apps and activity blocked. This case establishes the restriction on Edge browsing; it does not establish that the entire device was locked to one app. The first registry change affected the administrator instead: the operator reported that browsing was restricted on the administrator account but still available on the kiosk account. A direct policy write as the kiosk user returned `Access is denied`. After the page could open under the kiosk account, the embedded form still needed a separate allowlist exception.

## Evidence collected

### Evidence 1: restriction applied to the wrong Windows profile

The operator checked the accounts separately and reported opposite behavior from the intended setup: the administrator was restricted and the kiosk account was not. The kiosk session did not show the expected URL policies in `edge://policy`. This supported checking the account and registry hive before changing the policy syntax or widening its scope.

### Evidence 2: the standard account could not write the policy

The check used `whoami` to verify the Windows session and `reg query "HKCU\SOFTWARE\Policies\Microsoft\Edge" /s` to inspect the effective user's registry path. Attempting to add the Edge policy from the standard account returned `Access is denied`. Registry Editor opened with a separate administrator's credentials therefore was not a way to edit the kiosk user's `HKCU`.

### Evidence 3: the login policy and the embedded form were separate checks

The page's URL was reachable while unrelated sites were blocked. The remaining failure concerned the form inside that page, not the login account or the entire site. The form loaded from a separate host. The operator later confirmed that the form loaded while unrelated sites stayed blocked and that the kiosk account opened directly to the form.

## Technical hypotheses

1. **Wrong registry hive.** Account-specific browser behavior was consistent with policies written under the administrator's profile rather than the kiosk user's profile.
2. **Write permissions.** The standard user's denied write explained why repeating the same registry edit from the kiosk session did not fix the problem.
3. **Incomplete allowlist.** Allowing the top-level page did not account for the host used by the form inside it. Testing the page URL alone could not settle that hypothesis.

## Risk assessment

- Keep the change scoped to the kiosk profile. A machine-wide `HKLM` policy would have widened the change to accounts that did not need it.
- Confirm that the kiosk session is signed out before loading its hive. Use the profile's actual path and stop if the hive fails to load.
- Record or export the settings that are already present before editing them. Numbered registry values can already be in use, so do not overwrite them blindly.
- Restore only the values changed for the case if rollback is needed. Treat any broader kiosk restrictions separately from Edge's web policy.

## Troubleshooting actions

1. Checked the affected Windows session and the browser policy page instead of inferring policy scope from the Registry Editor window.
2. Separated the unwanted administrator restriction from the standard user's missing policy. The goal was to restore the administrator's normal browsing without removing unrelated controls.
3. From an elevated Command Prompt, targeted the signed-out user's `NTUSER.DAT` with `reg load` under a temporary `HKEY_USERS` key. This makes the target explicit rather than depending on the administrator's `HKCU`.
4. Under `SOFTWARE\Policies\Microsoft\Edge` in the loaded hive, set `URLBlocklist` to `*` and allowed the admissions site through `URLAllowlist`. Both are lists stored as numbered `REG_SZ` values under their respective registry subkeys.
5. Startup and new-tab settings were explored separately, but the Windows device was unmanaged, so the documented policies were not available for this setup. On supported managed Windows devices, `RestoreOnStartup` set to 4 (`REG_DWORD`) and a numbered `REG_SZ` value in `RestoreOnStartupURLs` can specify which URL opens at launch. `NewTabPageLocation` (`REG_SZ`) is a separate option. Unload the kiosk user hive with `reg unload` before signing in to test.
6. Added the embedded form's host to the allowlist once the landing page and restricted browsing worked. A new deployment can start with the specific HTTPS host or path needed and widen only if testing shows it is required.

## Root cause

**Confirmed as two distinct configuration issues.** The Edge URL policy was initially written to the administrator's profile, while the standard account could not write the policy directly. Once targeted to the kiosk user, the allowlist still needed to cover the separately hosted form. The top-level page and the embedded form did not share the same URL dependency.

## Resolution

- Scoped the mandatory Edge settings to the standard user's profile through its offline hive.
- Kept the default URL block and made exceptions for the admissions site and the form dependency rather than turning off filtering.
- The verified fix was the per-user URL blocklist and allowlist. Although Edge opened directly to the form, that was not attributed to the managed-device startup policies.

## Verification

The operator confirmed that:

- Edge opened directly to the admissions form under the kiosk account. The opening behavior was observed, but its cause was not established.
- The embedded form opened normally after the provider exception.
- Unrelated sites remained blocked for the kiosk user after the exception.
- In a separate check under the administrator account, the pages tested opened normally; the browsing restriction did not affect that account.

Operator photos (cropped to remove identifying details):

![Edge tab titled Student Admission Form](assets/edge-kiosk-form-open.jpg)

The first photo shows the admissions page tab. The operator confirmed the embedded form loaded; the photo does not show the form itself.

![Edge reports This page is blocked](assets/edge-kiosk-blocked-site.jpg)

The second photo shows Edge rejecting a page in the kiosk session.

For a repeat deployment, run those checks separately and inspect `edge://policy` from the kiosk session. A page opening successfully does not by itself verify the form inside it. The checks did not require submitting real applicant information.

## Remaining limitations

- On Windows, Microsoft documents these [startup](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies/restoreonstartup), [startup URL list](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies/restoreonstartupurls), and [new-tab](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies/newtabpagelocation) policies as available only on instances joined to Active Directory or Azure AD, or enrolled in device management. The operator confirmed that this device was unmanaged. The fact that the form opened directly does not establish that any of these policies took effect.
- The confirmation did not separately mention opening a brand-new tab or submitting a test application. Those are distinct from the confirmed startup and display behavior.
- The incident documents Edge policy, not a full Windows Assigned Access acceptance test. Edge policies do not, by themselves, prevent access to other applications.
- The operator photos are cropped. They do not show the embedded form or the administrator session. Internal account names and live admissions URLs are omitted from this public copy.

## IT skills demonstrated

Windows account and profile troubleshooting, registry hive scoping, Edge policy diagnosis, least-privilege remediation, allowlist design, dependency checks, and verification at the affected account.

## AI-assisted contribution

AI helped separate the registry permissions problem from the browser URL filtering problem, draft reproducible policy steps, and distinguish configuration steps from outcomes that the operator actually confirmed. Device changes and the final acceptance check were performed on the actual station, not simulated.

## Lessons learned

- Confirm which account a registry edit targets before treating a policy as applied.
- Test the parent page, the embedded service, and a blocked site as separate checks.
- Use the [Microsoft Edge URL filter format](https://learn.microsoft.com/en-us/deployedge/edge-learnmmore-url-list-filter-format) for `URLAllowlist`. Site-specific patterns are not interchangeable with list-based URL filters.
- Keep [startup URLs](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies/restoreonstartupurls) and the [new-tab URL](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies/newtabpagelocation) distinct when configuring and testing them.

## Portfolio readiness checklist

- [x] Real incident, not a simulation
- [x] Evidence supports the technical claims
- [x] Result is verified
- [x] Root cause confidence is stated accurately
- [x] Failed attempts are represented fairly
- [x] No customer-sensitive information
- [x] No credentials, keys, private URLs, or identifying serial numbers
- [x] AI contribution is described accurately
- [x] Technical limitations are disclosed
