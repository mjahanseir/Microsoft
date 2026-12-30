# MD-102 | 60 Questions, Choices and Answers

All 60 questions and choices, with the answer key updated from the supplied graded submission. Question stems are condensed. Most choice ordering follows the earlier screenshots; Questions 21, 27 and 50 follow the graded submission. The graded quiz key is used even where its categorization may differ from product documentation.



<br><br>
<hr>

<br><br>

### Question 1 of 60

BitLocker recovery key after BIOS update: where should helpdesk look first?

1. Active Directory Users and Computers
2. The user's Microsoft 365 account profile
3. The Intune device record in Microsoft Intune admin center
4. The physical key taped to the bottom of the laptop


<br><br>

---

<br><br>




Answer is 3





Details:

 Intune device record in Microsoft Intune admin center.



<br><br>
<hr>

<br><br>

### Question 2 of 60

APP on unenrolled BYOD after 12 hours offline: what happens?

1. The application is blocked from launching.
2. The device is marked non-compliant in Intune.
3. The application data is wiped immediately.
4. The user is prompted to re-authenticate.


<br><br>

---

<br><br>




Answer is 1





Details:

 Application access is blocked (if configured as the offline conditional-launch threshold).



<br><br>
<hr>

<br><br>

### Question 3 of 60

Which is NOT a Zero Trust principle?

1. Use least privilege
2. Trust the internal network
3. Assume breach
4. Verify explicitly


<br><br>

---

<br><br>




Answer is 2





Details:

 Trust the internal network.



<br><br>
<hr>

<br><br>

### Question 4 of 60

First IME log for overall Win32 app installation activity?

1. IntuneManagementExtension.log
2. AppActionProcessor.log
3. AppWorkload.log
4. AgentExecutor.log


<br><br>

---

<br><br>




Answer is 1





Details:

 IntuneManagementExtension.log.



<br><br>
<hr>

<br><br>

### Question 5 of 60

Outlook iOS APP assigned to device group not enforced: why?

1. The Outlook app must be enrolled through the Managed App Store.
2. iOS is not supported by Intune App Protection Policies.
3. App Protection Policies must be assigned to USER groups, not device groups.
4. The APP requires Conditional Access to be configured first.


<br><br>

---

<br><br>




Answer is 3





Details:

 APP must target user groups.



<br><br>
<hr>

<br><br>

### Question 6 of 60

Required TPM version for Windows 11?

1. TPM 2.0
2. TPM is optional for Windows 11
3. TPM 1.2
4. TPM 1.0


<br><br>

---

<br><br>




Answer is 1





Details:

 TPM 2.0.



<br><br>
<hr>

<br><br>

### Question 7 of 60

Relationship between MDM and MAM?

1. MDM is for iOS only; MAM is for Windows only.
2. MDM requires device enrollment; MAM is not supported without enrollment.
3. MDM controls the device; MAM controls data within applications.
4. MDM manages applications; MAM manages the entire device.


<br><br>

---

<br><br>




Answer is 3





Details:

 MDM controls devices; MAM protects app data.



<br><br>
<hr>

<br><br>

### Question 8 of 60

Intune compliance dashboard, nightly reporting, 90-day history and audit alerts: which combination?

1. Windows Event Viewer logs + Task Scheduler for automated email.
2. Intune Data Warehouse (OData to Power BI) + Azure Monitor Diagnostic Settings (to Log Analytics for audit alerting) + Graph API/PowerShell for nightly email + Diagnostic Settings stream to Storage for 90-day historical data.
3. Manual CSV downloads daily + email manually by the admin + SharePoint for storage.
4. Endpoint Analytics dashboard only — it covers all compliance and audit scenarios.


<br><br>

---

<br><br>




Answer is 2





Details:

 Data Warehouse/OData + Azure Monitor diagnostics + Graph/PowerShell + Storage.



<br><br>
<hr>

<br><br>

### Question 9 of 60

Built-in Intune RBAC role for creating and assigning roles?

1. Policy and Profile Manager
2. Intune Role Administrator
3. Global Administrator
4. Endpoint Security Manager


<br><br>

---

<br><br>




Answer is 2





Details:

 Intune Role Administrator (Global Administrators also have broad rights).

> 

Note:

 The wording “only” is imprecise because Global Administrators also have these capabilities.



<br><br>
<hr>

<br><br>

### Question 10 of 60

Pin Windows feature update version and control timing/restarts?

1. Compliance policies and Windows Update rings only
2. Configuration profiles with OMA-URI and Update rings
3. Feature Update policies AND Update rings
4. Feature Update policies only — they include all timing controls


<br><br>

---

<br><br>




Answer is 3





Details:

 Feature Update policies and Update rings.



<br><br>
<hr>

<br><br>

### Question 11 of 60

Does MDE EDR policy replace AV, firewall, web protection and ASR policies?

1. True
2. False


<br><br>

---

<br><br>




Answer is 2





Details:

 False.



<br><br>
<hr>

<br><br>

### Question 12 of 60

Hourly detection and correction of a registry misconfiguration?

1. Configuration Profile with OMA-URI — applied daily
2. Intune Remediations (detection script + remediation script) configured to run hourly
3. Group Policy with a scheduled task targeting the registry key
4. Windows Update rings with a custom script


<br><br>

---

<br><br>




Answer is 2





Details:

 Intune Remediations, hourly detection and remediation scripts.



<br><br>
<hr>

<br><br>

### Question 13 of 60

Can a Win32 app have more than 10 supersedence nodes?

1. True
2. False


<br><br>

---

<br><br>




Answer is 2





Details:

 False.



<br><br>
<hr>

<br><br>

### Question 14 of 60

BitLocker XTS-AES 256, silent TPM, Entra escrow and recovery-key rotation?

1. Configure BitLocker via Configuration Profile with OMA-URI. Use TPM+PIN for added security.
2. Deploy BitLocker using a PowerShell script without configuring recovery key backup.
3. Enable BitLocker through Group Policy only — escrow to Active Directory.
4. Configure BitLocker via Endpoint Security > Disk Encryption with XTS-AES 256, TPM-only authentication (silent), recovery key escrowed to Entra ID. Train helpdesk to rotate key after retrieval using the Intune admin center.


<br><br>

---

<br><br>




Answer is 4





Details:

 Endpoint Security > Disk Encryption, TPM-only, Entra escrow, rotate key after disclosure.



<br><br>
<hr>

<br><br>

### Question 15 of 60

DomainJoined YES, AzureAdJoined NO: why is hybrid join incomplete?

1. The device must be manually registered using 'dsregcmd /join'.
2. Azure AD Connect has not synced the device object to Microsoft Entra ID, or the device has not completed the join process (e.g., needs a reboot or sync cycle).
3. The user's password has expired.
4. The device successfully completed Hybrid join — this output is correct.


<br><br>

---

<br><br>




Answer is 2





Details:

 Sync or device join process has not completed.



<br><br>
<hr>

<br><br>

### Question 16 of 60

Existing XTS-AES 128 drive receives 256-bit BitLocker policy: result?

1. The existing 128-bit encryption is retained — cipher is set at first encryption and cannot be changed without decryption.
2. BitLocker automatically re-encrypts the drive to 256-bit.
3. The policy reports a conflict and encryption is disabled.
4. The device is flagged as non-compliant until manually decrypted.


<br><br>

---

<br><br>




Answer is 1





Details:

 Existing 128-bit encryption remains until decrypted and re-encrypted.



<br><br>
<hr>

<br><br>

### Question 17 of 60

Conditional Access for unenrolled BYOD accessing Exchange Online?

1. Require multi-factor authentication only
2. Require device to be marked as compliant
3. Require Hybrid Microsoft Entra joined device
4. Require app protection policy


<br><br>

---

<br><br>




Answer is 4





Details:

 Require app protection policy.



<br><br>
<hr>

<br><br>

### Question 18 of 60

Device only APAC-tagged; admin assigned Default scope only: visibility?

1. The Default scope tag always provides read access to all objects.
2. The administrator sees the devices but cannot modify them.
3. The administrator sees the devices but receives an error when applying policies.
4. The administrator cannot see the devices at all.


<br><br>

---

<br><br>




Answer is 4





Details:

 Cannot see the devices.



<br><br>
<hr>

<br><br>

### Question 19 of 60

OMA-URI setting unavailable in standard templates: profile type?

1. Settings Catalog
2. Custom Profile
3. Administrative Templates (ADMX)
4. Endpoint Security Policy


<br><br>

---

<br><br>




Answer is 2





Details:

 Custom Profile.



<br><br>
<hr>

<br><br>

### Question 20 of 60

Supported Win32 app detection rules?

1. Registry key or value check
2. PowerShell script detection
3. DNS hostname check
4. File or folder existence check
5. MSI product code check


<br><br>

---

<br><br>




Answer is 1, 2, 4, 5





Details:

 Registry, PowerShell script, file/folder, MSI product code.



<br><br>
<hr>

<br><br>

### Question 21 of 60

Can Microsoft 365 Groups target Intune compliance/configuration policies?

1. True
2. False



<br><br>

---

<br><br>




Answer is 2





Details:

 False. The quiz marks Microsoft 365 Groups as unsupported for these Intune policy targets.




<br><br>
<hr>

<br><br>

### Question 22 of 60

MDE malware risk HIGH integrated with Intune and Conditional Access: sequence?

1. Helpdesk manually reviews the alert → Helpdesk calls the user → User runs antivirus scan → Compliance re-evaluates.
2. MDE detects malware and raises device risk to HIGH → MDE signals Intune → Intune marks device non-compliant → Conditional Access evaluates new compliance state → Access to Microsoft 365 is blocked automatically.
3. Conditional Access immediately isolates the device from the network → MDE scans the device → Intune receives the scan results.
4. Intune sends a remote wipe to the device → MDE clears the alert → Conditional Access grants access.


<br><br>

---

<br><br>




Answer is 2





Details:

 MDE risk signal > Intune noncompliant > Conditional Access blocks access.



<br><br>
<hr>

<br><br>

### Question 23 of 60

Tool to create .intunewin package?

1. IntuneWinAppUtil.exe
2. Windows Package Manager (WinGet)
3. Microsoft Endpoint Configuration Manager (ConfigMgr)
4. Microsoft Deployment Toolkit (MDT)


<br><br>

---

<br><br>




Answer is 1





Details:

 IntuneWinAppUtil.exe.



<br><br>
<hr>

<br><br>

### Question 24 of 60

Supported Windows 365 Cloud PC remote actions?

1. Restore (from restore point)
2. Reprovision (destructive)
3. Collect diagnostics
4. Factory Reset (wipe OS)
5. Restart
6. Resize (change vCPU/RAM/Storage)


<br><br>

---

<br><br>




Answer is 1, 2, 3, 5, 6





Details:

 Restore, Reprovision, Collect diagnostics, Restart, Resize.



<br><br>
<hr>

<br><br>

### Question 25 of 60

Windows 365 license not restored during grace period: outcome?

1. The Cloud PC is hibernated and can be restored later at no cost.
2. The Cloud PC is converted to a standard Intune-managed physical device.
3. The Cloud PC continues to operate normally for 30 days.
4. The Cloud PC is deprovisioned — the user's data and settings are permanently deleted.


<br><br>

---

<br><br>




Answer is 4





Details:

 Cloud PC deprovisioned and local data deleted after seven-day grace.



<br><br>
<hr>

<br><br>

### Question 26 of 60

Valid IME log files?

1. AppWorkload.log
2. PolicyManager.log
3. AppActionProcessor.log
4. AgentExecutor.log
5. IntuneManagementExtension.log


<br><br>

---

<br><br>




Answer is 1, 3, 4, 5





Details:

 AppWorkload.log, AppActionProcessor.log, AgentExecutor.log, IntuneManagementExtension.log.



<br><br>
<hr>

<br><br>

### Question 27 of 60

Windows Hello for Business trust models only for hybrid joined environments?

1. Cloud Kerberos Trust
2. Key Trust
3. Certificate Trust
4. Password Hash Trust
5. On-premises only Trust



<br><br>

---

<br><br>




Answer is 1, 2, 3





Details:

 Cloud Kerberos Trust, Key Trust, and Certificate Trust are all marked correct by the supplied quiz results.




<br><br>
<hr>

<br><br>

### Question 28 of 60

Group Policy Analytics says Not Supported: meaning?

1. The setting is deprecated in Windows 11 and should be ignored.
2. The setting requires a Custom OMA-URI profile to be configured.
3. The setting is automatically migrated to a Settings Catalog profile.
4. The setting has no equivalent in Intune and cannot be configured via MDM.


<br><br>

---

<br><br>




Answer is 4





Details:

 No supported direct MDM migration equivalent identified (may have alternative implementation).

> 

Note:

 “Not Supported” in Group Policy Analytics does not rule out every possible alternative configuration method.



<br><br>
<hr>

<br><br>

### Question 29 of 60

Helpdesk role to view devices and remotely lock without editing policies?

1. Endpoint Security Manager
2. Read Only Operator
3. Help Desk Operator
4. Policy and Profile Manager


<br><br>

---

<br><br>




Answer is 3





Details:

 Help Desk Operator.



<br><br>
<hr>

<br><br>

### Question 30 of 60

dsregcmd: AzureAdJoined YES, DomainJoined YES?

1. The device is Hybrid Microsoft Entra Joined.
2. The device is Microsoft Entra Joined (cloud-only).
3. The device is Microsoft Entra Registered only.
4. The device has duplicate join records and must be cleaned up.


<br><br>

---

<br><br>




Answer is 1





Details:

 Hybrid Microsoft Entra Joined.



<br><br>
<hr>

<br><br>

### Question 31 of 60

Win32 app error 0x87D1041C?

1. The application installer file is corrupted and must be re-uploaded.
2. The application was detected as installed but is no longer detected — the user likely removed it.
3. Sideloading is not enabled on the device.
4. The application package exceeds the maximum size limit.


<br><br>

---

<br><br>




Answer is 2





Details:

 App not detected after successful installer execution; check detection rules.

> 

Note:

 The code indicates failed post-install detection; it does not prove the user removed the app.



<br><br>
<hr>

<br><br>

### Question 32 of 60

Hybrid Windows Hello with DC certificates but no end-user certificates?

1. Password Hash Synchronisation Trust
2. Certificate Trust
3. Cloud Kerberos Trust
4. Key Trust


<br><br>

---

<br><br>




Answer is 4





Details:

 Key Trust (Cloud Kerberos Trust also avoids user certificates).

> 

Note:

 Key Trust fits the PKI clue, although Cloud Kerberos Trust is generally recommended for new deployments.



<br><br>
<hr>

<br><br>

### Question 33 of 60

Win32 installer return code 3010?

1. The application installed successfully, but a restart is required before it is fully available.
2. The application failed to install and requires troubleshooting.
3. The application is pending download from the CDN.
4. The application was already installed and no action was taken.


<br><br>

---

<br><br>




Answer is 1





Details:

 Installed successfully; restart required.



<br><br>
<hr>

<br><br>

### Question 34 of 60

Which listed roles are built-in Intune RBAC roles?

1. Read Only Operator
2. Policy and Profile Manager
3. Intune Role Administrator
4. Endpoint Security Manager
5. Compliance Administrator
6. Help Desk Operator


<br><br>

---

<br><br>




Answer is 1, 2, 3, 4, 6





Details:

 Read Only Operator, Policy and Profile Manager, Intune Role Administrator, Endpoint Security Manager, Help Desk Operator.



<br><br>
<hr>

<br><br>

### Question 35 of 60

Unenrolled BYOD: app PIN, data transfer restrictions, jailbreak and offline protection?

1. MDM enrollment with Device Restriction policies + Conditional Access requiring device compliance.
2. Configuration Profiles with restrictions targeting device groups.
3. App Protection Policies (data relocation, access requirements, conditional launch) targeting user groups + Conditional Access requiring app protection policy grant.
4. Compliance Policies requiring device passcode + Conditional Access requiring device compliance.


<br><br>

---

<br><br>




Answer is 3





Details:

 User-targeted APP plus Conditional Access requiring APP.



<br><br>
<hr>

<br><br>

### Question 36 of 60

Automatically uninstall Win32 v3 and install v4?

1. Deploy version 4.0 alongside version 3.0 as a new assignment.
2. Configure a supersedence relationship in the version 4.0 app with 'Uninstall the previous version' enabled.
3. Upload version 4.0 using the same app record — Intune will auto-update all devices.
4. Use the Retire action on all devices running version 3.0 first.


<br><br>

---

<br><br>




Answer is 2





Details:

 Supersedence with Uninstall previous version enabled.



<br><br>
<hr>

<br><br>

### Question 37 of 60

Endpoint Analytics sub-score category?

1. Network Latency Score
2. Device Compliance Score
3. Startup Performance Score
4. Application Deployment Score


<br><br>

---

<br><br>




Answer is 3





Details:

 Startup Performance Score.



<br><br>
<hr>

<br><br>

### Question 38 of 60

Remove Default scope tag from policy: invisible to Default-only admin?

1. True
2. False


<br><br>

---

<br><br>




Answer is 1





Details:

 True.



<br><br>
<hr>

<br><br>

### Question 39 of 60

Recommended MDE onboarding for Intune-managed Windows?

1. Manually install the MDE sensor on each device via SCCM
2. Configure an EDR policy in Intune Endpoint Security and set the package type to 'Auto from connector'
3. Deploy a local onboarding script via Group Policy
4. Use Windows Update to push the MDE onboarding package


<br><br>

---

<br><br>




Answer is 2





Details:

 EDR policy with Auto from connector.



<br><br>
<hr>

<br><br>

### Question 40 of 60

Must APP target user groups rather than device groups?

1. True
2. False


<br><br>

---

<br><br>




Answer is 1





Details:

 True.



<br><br>
<hr>

<br><br>

### Question 41 of 60

Shared thin-client call centre with personalized Cloud PCs and no local desktop?

1. Windows 365 Boot — the physical device boots directly into the personalised Windows 365 Cloud PC, with no local Windows desktop
2. Windows 365 with Reprovision enabled automatically at shift end
3. Standard Windows 365 remote access through a browser on any device
4. Windows 365 Switch — so agents can toggle between local desktop and Cloud PC


<br><br>

---

<br><br>




Answer is 1





Details:

 Windows 365 Boot.



<br><br>
<hr>

<br><br>

### Question 42 of 60

30-day compliance grace period for outdated OS: outcome?

1. The device is immediately wiped.
2. The device retains access but the user receives notifications to remediate.
3. The device is automatically unenrolled from Intune.
4. Conditional Access immediately blocks all corporate resources.


<br><br>

---

<br><br>




Answer is 2





Details:

 Retains access during grace period; notifications if configured.

> 

Note:

 Notifications must be separately configured.



<br><br>
<hr>

<br><br>

### Question 43 of 60

Legitimate Excel macro blocked by Office child-process ASR rule: mitigation?

1. Move the finance team to Audit mode — this will allow the macro to run.
2. Disable the ASR rule globally for all devices.
3. Add a per-rule exclusion for the specific Excel macro or script path in the ASR policy.
4. Re-deploy the application as a Win32 app to bypass the ASR rule.


<br><br>

---

<br><br>




Answer is 3





Details:

 Narrow per-rule exclusion for trusted executable/script path, after validation.

> 

Note:

 Exclusions should be validated and narrowly scoped.



<br><br>
<hr>

<br><br>

### Question 44 of 60

Valid Entra device identity types?

1. Active Directory Domain Joined (on-premises only)
2. Microsoft Entra B2B Joined
3. Microsoft Entra Registered
4. Microsoft Entra Joined
5. Hybrid Microsoft Entra Joined


<br><br>

---

<br><br>




Answer is 3, 4, 5





Details:

 Registered, Joined, Hybrid Joined.



<br><br>
<hr>

<br><br>

### Question 45 of 60

Elevate approved installer without permanent admin?

1. Remote Help with Full Control mode
2. Azure AD Privileged Identity Management (PIM) with a temporary admin role
3. Endpoint Privilege Management (EPM) with a rule for that specific application
4. App deployment as 'System context' in a Win32 assignment


<br><br>

---

<br><br>




Answer is 3





Details:

 Endpoint Privilege Management rule.



<br><br>
<hr>

<br><br>

### Question 46 of 60

What does Remote Help store after session?

1. Screen images captured at 60-second intervals.
2. A full video recording of the session for compliance review.
3. Session metadata only — including session duration and participants, but no screen content or keystrokes.
4. A transcript of all keystrokes entered during the session.


<br><br>

---

<br><br>




Answer is 3





Details:

 Session metadata, not video/screens/keystrokes.



<br><br>
<hr>

<br><br>

### Question 47 of 60

Initial ASR deployment mode to identify business impact?

1. Warn mode
2. Block mode
3. Audit mode
4. Disabled mode


<br><br>

---

<br><br>




Answer is 3





Details:

 Audit mode.



<br><br>
<hr>

<br><br>

### Question 48 of 60

Jailbroken iPhone with APP Block access conditional launch?

1. The device is enrolled in Intune and a compliance policy is applied.
2. Outlook is uninstalled from the device automatically.
3. The user is blocked from accessing corporate data in Outlook on that device.
4. The user receives a warning but can still access Outlook.


<br><br>

---

<br><br>




Answer is 3





Details:

 Corporate Outlook data access blocked.



<br><br>
<hr>

<br><br>

### Question 49 of 60

Intune app assignment intents?

1. Available for enrolled devices (via Company Portal)
2. Required
3. Available without enrollment
4. Recommended
5. Uninstall


<br><br>

---

<br><br>




Answer is 1, 2, 3, 5





Details:

 Available for enrolled, Required, Available without enrollment, Uninstall.



<br><br>
<hr>

<br><br>

### Question 50 of 60

Endpoint Analytics sub-score categories?

1. Startup Performance
2. Application Reliability
3. Work from Anywhere
4. Device Compliance Score
5. Advanced Analytics



<br><br>

---

<br><br>




Answer is 1, 2, 3, 5





Details:

 The supplied quiz key includes Startup Performance, Application Reliability, Work from Anywhere, and Advanced Analytics.




<br><br>
<hr>

<br><br>

### Question 51 of 60

Teams blocked: noncompliant OS below minimum, grace expired?

1. Remove the device from the compliance policy scope temporarily.
2. Disable the Conditional Access policy until the device is updated.
3. Increase the grace period to 60 days to give the user more time.
4. Upgrade the device OS to meet the minimum version requirement, which will resolve compliance and restore access.


<br><br>

---

<br><br>




Answer is 4





Details:

 Upgrade OS to minimum version and reevaluate compliance.



<br><br>
<hr>

<br><br>

### Question 52 of 60

Low Startup Performance, boot >180 sec: where to investigate?

1. Increase the IME script timeout from 30 minutes to 60 minutes
2. Re-image all affected devices
3. Review Windows Update rings for pending deferrals
4. Examine startup process data in the Endpoint Analytics Startup Performance report to identify processes with high boot impact


<br><br>

---

<br><br>




Answer is 4





Details:

 Startup Performance report startup process data.



<br><br>
<hr>

<br><br>

### Question 53 of 60

Nightly unattended Graph compliance export authentication?

1. Delegated permissions with a service account and stored password
2. Application permissions (app-only) with managed identity or certificate
3. Interactive browser login with MFA
4. Delegated permissions with admin user credentials


<br><br>

---

<br><br>




Answer is 2





Details:

 App-only permissions with managed identity or certificate.



<br><br>
<hr>

<br><br>

### Question 54 of 60

Win32 install exit 0 but Intune reports Failed?

1. The detection rule is not correctly configured — the app installed successfully but Intune cannot detect it.
2. The devices do not have the Intune Management Extension installed.
3. The app requires a reboot and the devices have pending restart blocked.
4. The .intunewin package is corrupted and must be repackaged.


<br><br>

---

<br><br>




Answer is 1





Details:

 Incorrect detection rule.



<br><br>
<hr>

<br><br>

### Question 55 of 60

Logic App stores client secret: recommended replacement?

1. Store the client secret in a config file on a secure server.
2. Rotate the client secret every 30 days and update the Logic App configuration.
3. Replace the client secret with a managed identity assigned to the Logic App.
4. Use delegated permissions with a service account instead of app-only.


<br><br>

---

<br><br>




Answer is 3





Details:

 Managed identity.



<br><br>
<hr>

<br><br>

### Question 56 of 60

Two APPs require four- and six-digit PIN: which wins?

1. The administrator must manually resolve the conflict in Intune.
2. The policy with the lowest PIN length requirement.
3. The most restrictive setting — 6-digit PIN.
4. The policy assigned most recently.


<br><br>
<hr>

<br><br>

### 


Answer is 3





Details:

 Six-digit PIN, most restrictive.



<br><br>
<hr>

<br><br>

### Question 57 of 60

ConfigMgr co-management: compliance in Intune, updates/apps in ConfigMgr?

1. Use Group Policy Objects to enforce compliance settings alongside ConfigMgr.
2. Enable co-management and slide the Compliance Policies workload to Intune, leaving Software Updates and Client Apps with Configuration Manager.
3. Unenroll devices from ConfigMgr and enroll them into Intune only.
4. Deploy the Intune Management Extension alongside ConfigMgr on all devices.


<br><br>

---

<br><br>




Answer is 2

AnswerDetails: Move Compliance Policies workload to Intune only.



<br><br>
<hr>

<br><br>

### Question 58 of 60

Components of Microsoft Intune Suite?

1. Advanced Analytics
2. Microsoft Tunnel for MAM
3. Microsoft Defender for Endpoint
4. Endpoint Privilege Management (EPM)
5. Remote Help
6. Cloud PKI


<br><br>

---

<br><br>




Answer is 1, 2, 4, 5, 6





Details:

 Advanced Analytics, Tunnel for MAM, EPM, Remote Help, Cloud PKI.



<br><br>
<hr>

<br><br>

### Question 59 of 60

Methods to export Intune reporting to Power BI/SIEM?

1. Intune Data Warehouse (OData feed)
2. Diagnostic Settings (stream to Log Analytics / Storage / Event Hubs)
3. Manual CSV download from Intune admin center
4. Microsoft Graph API / PowerShell
5. Direct SQL database export from Intune backend


<br><br>

---

<br><br>




Answer is 1, 2, 3, 4





Details:

 OData Data Warehouse, Diagnostics, CSV, Graph/PowerShell.



<br><br>
<hr>

<br><br>

### Question 60 of 60

Personal BYOD registers with Entra without full corporate join?

1. Domain Joined (on-premises only)
2. Microsoft Entra Registered
3. Microsoft Entra Joined
4. Hybrid Microsoft Entra Joined


<br><br>

---

<br><br>




Answer is 2





Details:

 Microsoft Entra Registered.
