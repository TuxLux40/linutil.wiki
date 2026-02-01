### Secure Boot on the ASUS TUF Gaming B550M-PLUS WiFi II: An Explanation

Secure boot prevents malware or tampered files from running at startup by verifying digital signatures with cryptographic keys. On your ASUS TUF Gaming B550M-PLUS WiFi II (an AM4 board for Ryzen processors), this is handled through the BIOS/UEFI.

#### 1. How Secure Boot works on your motherboard
Your motherboard supports Secure Boot by default in UEFI mode. It is based on the UEFI standard and uses a chain of keys to validate the boot process:

- **Basic principle**: During startup the firmware (BIOS/UEFI) checks the signature of every module to be loaded (e.g., bootloader). If the signature matches a key stored in the firmware, it is loaded. Otherwise it is blocked.
- **Key chain**:
    - **PK (Platform Key)**: The top-level key that controls the entire chain.
    - **KEK (Key Exchange Key)**: Allows adding/removing keys.
    - **db (Signature Database)**: Contains allowed signatures (e.g., for Microsoft or Linux shim).
    - **dbx (Revoked Signatures)**: Blocked signatures.
- **Activation on your board**:
    1. Start the PC and press **Del** during POST to enter the BIOS.
    2. Switch to **Advanced Mode** (press F7 if needed).
    3. Go to **Boot** > **Secure Boot**.
    4. Make sure **CSM (Compatibility Support Module)** is disabled (Boot > CSM > Disabled), because Secure Boot only runs in pure UEFI mode.
    5. Set **Secure Boot Mode** to **Windows UEFI Mode** (or Default) and set **Secure Boot** to **Enabled**.
    6. Save and reboot (F10 > Yes).
    
    Tip: If you cannot enable Secure Boot, disable CSM completely, save, reboot, and try again. For Windows 11 you also need TPM 2.0 enabled (Advanced > AMD fTPM > Enabled).

If you encounter problems, update the BIOS via the ASUS support page—this often resolves compatibility issues.

#### 2. How key enrollment works
Key enrollment is the process of registering new keys (e.g., for custom bootloaders) in the firmware so Secure Boot will accept them. This happens in **Setup Mode** of Secure Boot (not in User Mode, where keys are locked).

- **Basics**: In Setup Mode you can manually add keys (e.g., through BIOS menus or tools like MokManager). The firmware stores them in NVRAM (non-volatile). Once enrolled, Secure Boot validates signatures against these keys. This is safe as long as you control the keys—you can delete them at any time.
- **Steps on your ASUS board**:
    1. In BIOS under **Boot > Secure Boot** set **OS Type** to **Other OS** and **Secure Boot Mode** to **Setup Mode** (this clears all keys and allows new enrollment).
    2. Save and reboot—the PC boots into Setup Mode.
    3. For enrollment:
         - In BIOS: Go to **Secure Boot > Key Management** > **Enroll Key** and upload a `.cer` file (public key).
         - Or for Linux: Use MOK (Machine Owner Key)—more details below.
    4. After enrollment switch back to **User Mode** to lock it.

This protects against rootkits yet gives flexibility for multi-boot systems. To delete all keys: BIOS > Secure Boot > **Clear Secure Boot Keys**.

#### 3. Registering Windows 11, CachyOS, and Medicat USB stick
Each system needs a matching signature in the db. Windows 11 is straightforward; the others require enrolling custom keys. Keep Secure Boot disabled until everything is configured to avoid boot issues. Steps:

- **Registering Windows 11 (W11)**:
    Windows 11 is signed by Microsoft, and the keys are preinstalled in your board’s db. No manual enrollment needed.
    1. Install W11 in UEFI mode (USB with GPT partitioning).
    2. Activate Secure Boot as described above—it will boot automatically.
    3. Verify in W11: Press Win + R > `msinfo32` > look for “Secure Boot State” (should read “On”).
    
    If it does not boot: Ensure the boot mode is UEFI and no legacy options are enabled.

- **Registering CachyOS (Linux distribution)**:
    CachyOS (Arch-based) supports Secure Boot via **shim** (a signed bootloader) and **MOK** (your own key). You need to enroll the MOK so the kernel can be signed.
    1. In BIOS: Set Secure Boot to **Setup Mode** (as above).
    2. Create a bootable USB with CachyOS (UEFI mode).
    3. Boot from the USB and install CachyOS (choose the Secure Boot option if available).
    4. After installation: Boot into CachyOS and run:
         ```
         sudo mokutil --generate-keys
         sudo mokutil --import /var/lib/shim-signed/mok/MOK.priv
         ```
         (This generates your private/public key.)
    5. Reboot—you will land in **MokManager** (blue screen). Choose **Enroll MOK** > **Continue** > **Yes** > enter password > **Reboot**.
    6. In BIOS: Switch to **User Mode** and enable Secure Boot.
    
    After that CachyOS boots securely. If you have a BIOS password, temporarily disable Secure Boot for the installation.

- **Registering the Medicat USB stick**:
    Medicat is a bootable USB for diagnostic tools (based on Ventoy/WinPE). It does not support Secure Boot natively, but you can enroll the Ventoy key.
    1. Create the Medicat USB with Ventoy (follow the official guide).
    2. Download the Ventoy key: go to ventoy.net > Downloads > SecureBoot > `ventoy.cer` (public key).
    3. In BIOS: Set Secure Boot to **Setup Mode**.
    4. Go to **Key Management > Enroll Key** > upload `ventoy.cer` (copy it onto a FAT32 USB).
    5. Save, reboot, and enable Secure Boot (**User Mode**).
    6. Boot from the Medicat USB—it should now run in UEFI mode without “Security Violation”.
    
    Tip: If it still fails, disable Secure Boot just for this stick (prioritize it via the boot menu).

**Summary and warning**: Secure Boot makes your system safer, but with multi-boot setups (e.g., W11 + CachyOS) always test in Setup Mode first. Back up your keys. If you get stuck, check the ASUS manual (available on the support page) or share logs. Good luck setting it up. Ask if you need more details.