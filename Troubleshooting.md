### Why is my HMD rendering fine for 5 seconds, then having massive lag spike and the display goes black

This issue happened to me on RTX 4090 few times, and the solution I found was to power cycle the HMD cable box, and afterwards it worked completely fine.

### Why is my SteamVR completely just pink lines

This issues also happened to me on RTX 4090, I am not quite sure of the specific root cause but what helped was unplugging all DSC devices from my GPU and ensuring there is no monitors plugged on the iGPU, this made the HMD behave properly as expected.

### My view has black bars

If you skipped the step 2 despite it being instructed, the reason you see black bars is because the firmware version V06.06 renders the image incorrectly on the firmware level and is incompatible.

### Does your driver already do autoipd though

Yes, launch the Tobii Runtime and ensure the device is detected by it before launching SteamVR, then you should see three lines in the headset which you need to align for it to calibrate the IPD.

### Tobii eye tracking doesn't detect the HMD / the IR leds don't turn on

Just plug out both USB cables from your computer and re-plug them one by one, and then the device should be detected by the software.

### The driver is crashing when VRCFaceTracking is open

Yes, that seems to be the case, close VRCFaceTracking *before* you launch the driver... *geez*.
