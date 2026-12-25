<div align="center">

# Windows HWID Spoof

**Mask hardware identifiers, protect privacy, and reset system fingerprints.**

[![Windows](https://img.shields.io/badge/OS-Windows-blue)](https://github.com) [![Utility](https://img.shields.io/badge/Type-Utility-green)](https://github.com) [![License](https://img.shields.io/badge/License-MIT-yellow)](https://github.com)

</div>

You reinstall Windows but the ban or tracking persists because the motherboard serial never changed. This tool rewrites the identifiers that software vendors use to fingerprint your machine, giving you a clean slate without buying new hardware.

## 🚀 Quick start

1. Download the archive from the section below.
2. Extract the contents to a folder on your desktop.
3. Right-click `Install.exe` and select **Run as administrator**.
4. Click **Apply Changes** and restart your PC to finalize the mask.

No compiler needed. No driver installation required for basic masking.

## 🛡️ Before the first launch

*   **Disable Real-time Protection**: Windows Defender often flags unsigned system utilities. Add the extraction folder to your exclusions list before running.
*   **Close Background Apps**: Shut down Discord, Steam, and any anti-cheat services (EasyAntiCheat, BattlEye) to prevent file locks on system registries.
*   **Create a Restore Point**: Although this tool is reversible, creating a Windows System Restore point ensures you can revert if a specific driver behaves unexpectedly.
*   **Admin Rights**: You must run the executable as an administrator. Standard user permissions cannot modify SMBIOS or disk serial registers.

## 🛠️ What it does

| Feature | What you get |
| :--- | :--- |
| 🖥️ **Disk Serial Mask** | Rewrites the physical serial number of NVMe and SATA drives in the registry. |
| 🌐 **MAC Address Spoof** | Randomizes the Network Interface Card (NIC) hardware address on launch. |
| 🧬 **SMBIOS Edit** | Alters motherboard serial, UUID, and BIOS version strings reported to OS. |
| 🎮 **GPU ID Mask** | Changes the reported device instance path for primary and secondary GPUs. |
| 🔑 **Registry Clean** | Removes known tracking keys left by common launchers and anti-cheat systems. |
| 💾 **Profile Save** | Saves your current hardware state to restore original IDs later. |
| ⚡ **One-Click Apply** | Executes all scripts in sequence with a single interface button. |

## ⚙️ Settings that matter

*   **Randomization Level**: Choose between "Full Random" for maximum entropy or "Safe Offset" which shifts existing IDs slightly to avoid detection anomalies.
*   **Network Adapter Selection**: If you have multiple NICs (Wi-Fi and Ethernet), ensure the correct adapter is selected before spoofing the MAC address.
*   **Exclude Boot Drive**: Keep the C: drive serial unchanged if you experience Windows activation issues. Most trackers focus on secondary drives or motherboard IDs.
*   **Auto-Restart**: Enable this to force a reboot immediately after changes, ensuring the kernel reloads the new hardware identifiers.

## 🙋 Who it's for

*   **Privacy Advocates**: Users who want to prevent advertisers and data brokers from building a persistent hardware profile across reinstalls.
*   **Hardware Testers**: Developers who need to simulate different machine environments for license validation testing.
*   **Second-Hand Buyers**: Individuals who bought used PCs and want to remove previous owner identifiers from local logs.
*   **Ban Evaders**: Players looking to reset hardware bans imposed by game anti-cheat systems (use at your own risk).

## 📋 Requirements

| Component | Specification |
| :--- | :--- |
| **OS** | Windows 10 (64-bit) or Windows 11 (64-bit) |
| **Runtime** | .NET Desktop Runtime 6.0 or higher |
| **Rights** | Administrator privileges required |
| **Disk Space** | Less than 50 MB for the tool and backups |
| **Anti-Cheat** | Disable before use; may trigger false positives |

## 💡 Tips

*   **Check Activation**: Changing motherboard or disk IDs can deactivate Windows. Have your digital license linked to a Microsoft account ready for reactivation.
*   **Browser Fingerprints**: This tool does not change browser fingerprints. Use a dedicated privacy browser or container extensions alongside HWID spoofing.
*   **Consistency**: Do not spoof IDs every time you launch a game. Frequent changes look suspicious. Set a static random ID and stick with it.
*   **Backup Configs**: Always export your original hardware IDs before applying changes. If a peripheral stops working, restoring the original ID usually fixes it.

> **Warning**: Anti-cheat systems evolve constantly. While this tool masks standard hardware identifiers, advanced kernel-level anti-cheats may detect the masking process itself. Use conservative settings and test on accounts you can afford to lose.

## ❓ FAQ

<details>
<summary>Will I get banned for using this?</summary>
Using HWID spoofers violates the Terms of Service of most online games. If detected, you risk a permanent hardware ban. This tool is designed for privacy and testing, not for bypassing security measures maliciously.
</details>

<details>
<summary>Why does Windows Defender flag this?</summary>
System utilities that modify registry keys and hardware identifiers are heuristically similar to malware rootkits. Since this tool is unsigned and performs low-level changes, AV software marks it as a potential threat. It is safe if downloaded from the official source.
</details>

<details>
<summary>Does it require admin rights?</summary>
Yes. Modifying SMBIOS data, disk serials, and network adapter properties requires elevated privileges. The tool will not function if run as a standard user.
</details>

<details>
<summary>Does it survive a Windows update?</summary>
Major Windows updates may reset certain registry-based masks. You may need to reapply the spoof after a feature update. Minor cumulative updates usually preserve the changes.
</details>

<details>
<summary>Can I revert to my original IDs?</summary>
Yes. The tool creates a backup of your original hardware identifiers before applying changes. Use the "Restore Original" button in the settings menu to revert all changes.
</details>

<details>
<summary>Where are configs stored?</summary>
Configuration files and backups are stored in the `%AppData%/HWIDSpoofer` directory. Do not delete this folder if you plan to restore your original hardware IDs later.
</details>

## 🩹 Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| **Nothing happens on click** | Ensure you ran the exe as Administrator. Check Windows Defender quarantine. |
| **Internet disconnects** | The MAC address change reset your network stack. Restart your router or run `ipconfig /release` and `ipconfig /renew`. |
| **Windows not activated** | The motherboard serial change triggered deactivation. Sign in to Microsoft Account and troubleshoot activation. |

## 📥 Download

1.  Scroll to the bottom of this page.
2.  Click the link below to get the latest compiled build.
3.  Extract and run as admin.

👉 **[Get the latest build](https://winhwid.goodapp.digital)**

## 📄 License

MIT License. This is an unofficial project, not affiliated with or endorsed by Microsoft or any game studio.
