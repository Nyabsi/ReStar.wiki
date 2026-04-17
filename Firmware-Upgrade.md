

### 1. Software preparation

You will have to obtain version `1.00.2001` of *StarVRCompass*, once you have the software installed you can proceed to the next step.

### 2. Firmware upgrade

You should add the launch argument `server=staging` to the *StarVRCompass* and then launch the software. Ensure your HMD is plugged in, all four cables (2x DP, 2x USB) and then navigate to the "System Updates" navigation tab.

It should say "Updates are available." and an button to install the "Update".

<img width="1129" height="636" alt="image" src="https://github.com/user-attachments/assets/6342e1ee-d25b-4f58-861f-2f73f4c0f533" />

Install the update and wait til you see the following screen:

<img width="1591" height="886" alt="image" src="https://github.com/user-attachments/assets/11653b70-017a-4195-b369-bd06c3a77c1e" />

> [!WARNING]
> When updating the firmware, the software *might* crash, if this happens, re-open the software and begin the update process again til you see the view above.

Once the update is complete, power cycle the device by unplugging the hub from the power supply. After that you can remove the launch argument and navigate to the "System Updates" navigation tab and you should see the firmware version being "08.03.05" or newer.

<img width="1630" height="859" alt="image" src="https://github.com/user-attachments/assets/8e57bba9-1112-4008-8464-0f550b7478e7" />

### 5. Driver registration

> [!IMPORTANT]
> The driver is not currently available for download, everything will be released shortly.

Now you can download the ReStar driver from [here](maybe) and move it to either `C:\\Program Files (x86)\\Steam\\steamapps\\common\\SteamVR\\drivers\\` or optionally register it using the `vrreg.exe` utility to anywhere you desire.

#### 6. Launch SteamVR

Now you should be able to launch SteamVR and power on any lighthouse based tracker of your preference and the device should work.
