# Ulanzi D200 H3 — Official Recovery Guide (Adapted)

<img width="794" height="367" alt="image" src="https://github.com/user-attachments/assets/c9e39523-70bf-494b-9406-9f945d9a08fb" />

**Based on:** Official Ulanzi troubleshooting document  
**For:** D200/D200H models stuck on "Ulanzi Starting up"  
**Board:** V2.0_0121A (RK3308H3) — Serial starting with "01"

---

## Pre-Prepared Build Structure

MEGA 341MB
https://mega.nz/file/36pUjbLA#__N8zBuYexvl_bvJPyR3F0t7IMozYFoqANoqCBWaqCw

Your build folder should contain:

```
Build_Folder/
├── 1_DriverAssistant_v5.1.1/
├── 2_RKDevTool_v3.19_for_window/
├── 3_Update_2.0.3_260227/
├── 4_Ulanzi_Studio_v2.0.19/
├── update_1.7.40.img
├── update_2.0.3.img
└── Troubleshooting_Steps_for_RK_Solution.docx
```

---

## Step-by-Step Recovery Process

### **Step 1: Install Drivers**

1. Navigate to: `1_DriverAssistant_v5.1.1`
2. Run: `DriverInstall.exe`
3. Complete installation (allow 2-3 minutes)
4. **Do not proceed until drivers are installed**

<img width="736" height="491" alt="image" src="https://github.com/user-attachments/assets/d1b873e9-4f3d-4a06-af5d-77977647ed35" />

---

### **Step 2: Prepare RKDevTool**

1. Navigate to: `2_RKDevTool_v3.19_for_window`
2. Run: `RKDevTool.exe`
3. Go to: **"Upgrade Firmware"** tab
4. Click firmware field and select: `update_1.7.40.img`
5. Wait for file to load

<img width="1137" height="766" alt="image" src="https://github.com/user-attachments/assets/dc4fd7c6-65d4-402e-a7e9-42750de2067f" />

**Note:** Two IMG files are available:
- `update_1.7.40.img` — Stable version (recommended for H3)
- `update_2.0.3.img` — Latest version (may cause screen artifacts on H3)

If screen shows flickering/artifacts after upgrade, switch to the other IMG file.

---

### **Step 3: Hardware Preparation**

1. **Power off D200 completely**
2. **Remove back cover** (6 small screws)
3. **Locate test pads** on motherboard:
   - **Pad 1 (GND):** Round metal contact, RIGHT side, near "C26/C1102" markings
   - **Pad 3 (Flash CLK):** Small square pad in top/left area, near "R2/R66/R8602" markings
4. **Inspect circuit board** for debris/metal objects
5. **Clean if necessary** with soft cloth

<img width="703" height="938" alt="image" src="https://github.com/user-attachments/assets/3ee592f2-3225-4aec-be75-c0e00846396e" />

---

### **Step 4: Enter Maskrom Mode**

**Critical sequence (order matters):**

1. Take metal tweezers
2. Touch **Pad 1 (GND)** with one tip
3. Touch **Pad 3 (Flash)** with other tip
4. **Keep tweezers in contact**
5. **While holding** → plug USB cable into computer
6. Wait 2-3 seconds
7. Look at RKDevTool window
8. When it shows: **"A LOADER device found"** → **Release tweezers**

 <img width="706" height="481" alt="image" src="https://github.com/user-attachments/assets/91f7d2e5-2b4d-4c8c-accf-a4781cc96800" />

 <img width="688" height="323" alt="image" src="https://github.com/user-attachments/assets/d08e5785-dfb1-4506-b583-304e18acabbc" />

**If no device found:**
- Unplug USB
- Wait 5 seconds  
- Try again with different Pad 3 (try R2 → R66 → R8602 in sequence)
- Ensure tweezers are conductive metal

---

### **Step 5: Flash Firmware**

1. In RKDevTool, click: **"Upgrade"** button
2. Progress bar will appear
3. **DO NOT unplug USB during flashing**
4. Wait for completion message: **"Success"** or **"下载固件成功"**
5. Unplug USB
6. Device will reboot automatically (let it sit 10-20 seconds)

<img width="684" height="320" alt="image" src="https://github.com/user-attachments/assets/43c8c414-be6f-44b8-b370-a5d79302c882" />

<img width="678" height="322" alt="image" src="https://github.com/user-attachments/assets/22798b09-df52-4cd3-8c61-94a136bc1f57" />

**Note:** If screen shows artifacts after boot, this is expected. Proceed to Step 6.

---

### **Step 6: Apply Final Update (Option A - Recommended)**

**Via Update.bat script:**

1. Navigate to: `3_Update_2.0.3_260227`
2. **Plug D200 back into USB** (normal connection, no tweezers)
3. Wait 5 seconds for device to be recognized
4. Open PowerShell in this folder:
   - Click address bar
   - Type: `powershell`
   - Press Enter
5. Verify device is connected:
   ```powershell
   .\adb devices
   ```
   You should see:
   ```
   List of devices attached
   XXXXXXXXXXXXX        device
   ```
6. Run update script:
   ```powershell
   .\Update.bat
   ```
7. Wait for message: **"All operations completed successfully"**
8. Device will reboot automatically

---

### **Step 7: Apply Final Update (Option B - Alternative)**

**Via Ulanzi Studio 2.0.19:**

1. Navigate to: `4_Ulanzi_Studio_v2.0.19`
2. Run: `Ulanzi_Studio_V2.0.19...exe`
3. **Important:** Do NOT upgrade Ulanzi Studio when prompted
4. Skip the upgrade notification
5. Plugin D200 via USB
6. Studio should detect device and offer firmware update to 2.0.3
7. Accept and wait for completion

---

### **Step 8: Verify Success**

1. **Unplug USB**
2. **Wait 30 seconds**
3. **Device should boot normally** (no "Starting up" screen)
4. **Screen should display correctly** (no garbled characters/artifacts)
5. Open Settings → Device → check firmware version shows **2.0.3**

---

## Troubleshooting

**"LOADER device not found in Maskrom mode"**
- Tweezers may not be conductive — try different metal tweezers
- Pads may have poor contact — clean and try again
- Try different Pad 3 locations (R2, then R66, then R8602)
- Use different USB port on computer (motherboard back if desktop)
- Try different USB cable (data cable, not charge-only)

**"Screen still shows garbled characters after flashing 2.0.3"**
- This is expected on H3 with 2.0.3 directly
- Use 1.7.40 firmware instead and proceed with Step 6
- Update to 2.0.3 via Update.bat script (Step 6, Option A)

**"ADB device not found when running Update.bat"**
- Ensure drivers were installed in Step 1
- Use data cable, not charge-only cable
- Try different USB port
- Unplug and replug USB
- Close and reopen PowerShell window

**"Update.bat script does nothing"**
- Make sure ADB can see device: run `.\adb devices` first
- If device shows "device" — script will work
- Wait for completion message before closing PowerShell

---

## Important Notes

- **Two different firmware versions** are intentionally provided because H3 revision has specific requirements
- **Update.bat clears old config** files automatically before updating to 2.0.3
- **Do NOT upgrade Ulanzi Studio** while using v2.0.19 — this ensures clean firmware push
- **Serial number "01***"** indicates H3 revision which needs 1.7.40 → 2.0.3 path

---

## What Each Component Does

| Folder | Purpose |
|--------|---------|
| 1_DriverAssistant | USB driver for RKDevTool communication |
| 2_RKDevTool | Firmware flashing utility (Rockchip official) |
| 3_Update_2.0.3_260227 | ADB script for final firmware update |
| 4_Ulanzi_Studio_v2.0.19 | Alternative method for firmware update (optional) |

---

## Support

If still stuck:
1. Verify all troubleshooting steps above
2. Confirm you're using `update_1.7.40.img` (not 2.0.3)
3. Contact Ulanzi support with:
   - Serial number (starts with "01")
   - Board version: V2.0_0121A
   - Chip: RK3308H3
   - Steps completed
   - Any error messages

---

**Success Indicators:**
✓ Device boots past "Starting up"  
✓ Screen displays correctly  
✓ Firmware version shows 2.0.3  
✓ All 13 buttons respond  
✓ Connects to Ulanzi Studio  

**You're done!** 🎉

---
 
## Acknowledgments
 
**This guide is based on official Ulanzi technical support troubleshooting procedures.**
 
This recovery method was confirmed and provided by Ulanzi's official support team in response to known issues with D200 H3 revision (serial 01...) after firmware 2.0.3 update.
 
### Contact Ulanzi Support
 
For additional assistance or if issues persist after following this guide:
 
**Email:** ustudioservice@ulanzi.com
 
**Include in your message:**
- Serial number (from back of device)
- Board version (V2.0_0121A)
- Chip type (RK3308H3)
- Steps you've completed
- Any error messages received
Ulanzi support team typically responds within 24-48 hours.
 
---
 
**Note:** This is a community guide based on official Ulanzi documentation. For the most up-to-date information, always refer to official Ulanzi support channels.
