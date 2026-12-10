# Windows11-Install

**Last Reviewed:** December 07, 2026

> **Maintainer's Note:**  
> Most Windows hardening guides rely on outdated UI tricks, third-party "debloater" scripts that introduce supply-chain risks, or ignore the fundamental design trade-offs of the OS. This framework provides a reliable, auditable, and minimal installation path for Windows 11, prioritizing telemetry reduction and strict security boundaries without compromising system stability or core functionality.

---

## Selection Methodology: Architectural Rationale

For a primary desktop, development, or gaming machine, **Windows 11 IoT Enterprise (non-LTSC)** is the optimal baseline.

- **Windows 11 Home/Pro:** Ships with consumer bloatware, aggressive telemetry, forced Microsoft Account (MSA) requirements, and promotional integrations (e.g., Edge, OneDrive, Copilot) that unnecessarily expand the attack surface.
- **Windows 11 IoT Enterprise LTSC:** Designed for fixed-function, specialized devices (e.g., medical equipment, ATMs). While it offers a 10-year support lifecycle, it strips the Microsoft Store, Xbox Gaming Services, and modern app infrastructure by default. Reconstructing these features introduces unnecessary friction and update quirks for a general-use machine.
- **Windows 11 IoT Enterprise (Non-LTSC, e.g., 24H2, 25H2, or the latest 26H2):** Receives regular feature updates but ships without consumer bloatware, promotional apps, or forced telemetry-heavy services. It retains full, native compatibility with the Microsoft Store, Xbox Gaming Services, and modern hardware drivers, providing the cleanliness of LTSC without breaking daily-driver workflows.

> **Procurement Note:**  
> To maintain a verifiable chain of trust, obtain the ISO exclusively from official Microsoft channels (e.g., Microsoft Evaluation Center). The 180-day evaluation image can be seamlessly converted to a full, activated retail license using a valid product key post-installation. Avoid third-party "pre-debloated" or "lite" ISOs, as they are closed-source and may contain hidden malware or broken update components.

---

## The Local Account Imperative & Threat Model

Enforcing a local account during installation is not merely a privacy preference; it is a critical security boundary. 

When a user signs in with a Microsoft Account (MSA) during setup on modern hardware, Windows often automatically enables "Device Encryption" and escrows the BitLocker recovery key to Microsoft's cloud servers. As documented in legal disclosures, Microsoft complies with valid warrants to hand over these encryption keys to law enforcement, effectively nullifying the local security boundary of the drive. 

By enforcing a **local account**, you ensure that:
1. The BitLocker recovery key (if encryption is enabled) is generated and stored *only* locally, or saved to a secure, offline medium by the user.
2. Telemetry and usage data are not inherently tied to a persistent cloud identity from day one.
3. The device cannot be remotely locked, wiped, or subjected to opaque background synchronization via Microsoft account recovery mechanisms.

---

## Pre-Installation & OOBE Bypass Procedures

Microsoft actively patches and restricts legacy Out-of-Box Experience (OOBE) bypass methods. To maintain a predictable and secure setup, rely on the following verified methods, ranked by reliability in current 24H2, 25H2, and 26H2 builds.

### Method A: The `autounattend.xml` Answer File (Most Reliable)
This is the official, enterprise-grade method for automating Windows setup and bypassing the MSA requirement. It provides a consistent result 100% of the time, regardless of Microsoft's server-side patches or OEM customizations.
1. Use a trusted generator like [Schneegans.de Windows Unattend Generator](https://schneegans.de/windows/unattend-generator/) or the latest version of [Rufus](https://rufus.ie/) (which has a built-in "Remove requirement for an online Microsoft account" checkbox).
2. **If using Rufus:** Select the official Windows 11 ISO, check the box to remove the online account requirement, and let it create the bootable USB.
3. **If using an answer file:** Place the generated `autounattend.xml` file in the **root directory** of your Windows installation USB drive. Windows Setup will automatically detect and apply it, creating a local administrator account seamlessly.

### Method B: The Offline Registry Override (Preferred Interactive Method)
If performing a manual installation, modifying the OOBE registry key remains the most reliable interactive workaround, provided the device is kept offline during this step.
1. Proceed through the initial OOBE screens (Region, Keyboard).
2. _Crucial:_ Do NOT connect to Wi-Fi. If an Ethernet cable is plugged in, unplug it.
3. When prompted to "Connect to a network", press `Shift + F10` to open the Command Prompt.
4. Execute the following command to hide the online account screens:
```cmd
reg add HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\OOBE /v HideOnlineAccountScreens /t REG_DWORD /d 1 /f
```
5. Close the Command Prompt (type `exit` and press Enter) and click the "Back" arrow in the OOBE UI. The local account creation screen will appear.

### Method C: The `ms-cxh:localonly` Invocation (Legacy / Hit-or-Miss)
> [!WARNING]
> Microsoft has actively patched this URI scheme in many recent 24H2, 25H2, and 26H2 builds. It is no longer considered reliable, though it may still function on older or specific OEM images.
1. At the network/sign-in screen, press `Shift + F10`.
2. Execute: `start ms-cxh:localonly`
3. If successful, the OOBE window will refresh to the local account creation screen. If it fails or returns an error, fall back to Method B (ensure you are offline).

> [!WARNING]
> Avoid the "fake email" method (e.g., `no@thankyou.com` or `a@a.com`). It relies on triggering a specific, temporary server-side error state. It is unpredictable, subject to rate-limiting, and has been permanently patched in newer builds.

### Post-Installation Verification
Even with a local account, OEM firmware or specific build configurations may attempt to silently enable "Device Encryption." 
1. Open `Command Prompt` or `PowerShell` as Administrator.
2. Execute the following command: `manage-bde -status`
3. Verify the output:
- If `Conversion Status` is `Fully Decrypted`, your drive is unencrypted (you may choose to enable standard BitLocker manually later).
- If `Conversion Status` is `Fully Encrypted`, check the `Key Protectors` section. Ensure the protector is a `Numerical Password` or `TPM` that you have personally backed up offline. 
- **Red Flag**: If a `Microsoft Account` key protector is present, the local account boundary was compromised during setup, and your recovery key is in the cloud.

### A Final Word on Reality
Threat landscapes, OS update cycles, and system limitations are constant. This guide reflects the state of Windows 11 deployment as of December 2026.

Before deploying, users and administrators should recognize the following:

- **The Security Reality:** A local account is a foundational boundary, not a magic shield. It must be paired with disciplined operational security (e.g., strong local passwords, offline key backups, and cautious software installation).
- **The Maintenance Reality:** "Set and forget" is a fallacy. Regularly verify your encryption status and review installed applications for telemetry creep.
- **The 3-2-1 Backup Rule:** Maintain regular, encrypted, offline backups of your critical data. Do not rely solely on the local drive's integrity.

**No operating system provides complete protection out of the box.** Security is a continuous operational practice, not a one-time installation script.
