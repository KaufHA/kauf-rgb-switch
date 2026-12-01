Newer models of the RGB Switch now come with 4 MB of memory instead of 1MB.  The two different models require different update files if manually updating or different yaml packages in the ESPHome dashboard.

If you have a ***1MB*** model, ensure you only flash our update files with `-1m` in the filename.  In the ESPHome dashboard, you should only use `packages/kauf-srf10-1m.yaml`.

If you have a ***4MB*** model, ensure you only flash our update files with `-4m` in the filename.  In the ESPHome dashboard, you should only use `packages/kauf-srf10-4m.yaml`.

In general, you should not have to worry much about which version of a switch you have.  The proper yaml file will be included by default when adopting a switch in the ESPHome dashboard.  The manual update files will refuse to cross-update between the 1m and 4m versions once you are updated to a version that supports both 1m and 4m.

### When In Doubt, Use 1m

If you are not sure which version of the switch you have, use the 1m firmware: the `-1m` update file, or `packages/kauf-srf10-1m.yaml` in the ESPHome dashboard.

- **1m firmware on a 4MB switch has no real downside.**  The switch runs normally and can still be updated, including to the 4m firmware later.  The firmware just doesn't use the extra memory.  The only side effect is that switching between 1m and 4m firmware in either direction resets the switch's saved settings, because the two versions store settings in different places.
- **4m firmware on a 1MB switch can brick the switch or make it impossible to update.**  The 4m firmware expects memory that a 1MB switch doesn't have.  It may not run at all, and even if it does, the switch will refuse every later OTA update because its firmware claims more memory than the chip has.  Either way, recovering the switch requires flashing it over a serial connection.

The update filename check described below protects against this when uploading our `-4m` files, but it can't help if a file has been renamed or if you compile and install the 4m yaml from the ESPHome dashboard.


There are a few different ways to figure out if a given switch has 1MB or 4MB of flash memory.

### Binary Sensor

The switch firmware includes a binary sensor called `Kauf RGB Sw 4MiB` that indicates whether the switch has 1MB or 4MB of flash memory.  By default, this entity is not enabled in Home Assistant but can be viewed in the switch's web interface.  In the below screenshot, the binary sensor indicates a 4MB device.  If the binary sensor were OFF, a 1MB device would be indicated.

![image](https://github.com/KaufHA/kauf-rgb-switch/assets/89616381/fac0457a-455d-42c7-bd5a-640e5f949d18)

- Current firmware reads the flash size directly from the hardware, so the binary sensor is correct even if the wrong firmware was previously flashed.
- Older firmware set this entity based on which firmware was running (1m or 4m), so it could show the wrong value on a device that was running the wrong firmware.  Update to current firmware for an accurate reading.
- If this entity does not exist, the running firmware is older from before 4MB devices existed.  A 1MB device can be assumed.

### Update Filename Check

When uploading a binary update file through the web interface, the 4MB devices will refuse to apply an update if `-1m` is found in the filename, and the 1MB devices will refuse to apply an update if `-4m` is found in the filename.

Current firmware bases this check on the flash size read from the hardware, so it will steer you back to the correct update files even if the wrong firmware was previously flashed.  Older firmware based this check on which firmware was running, so it would not catch a device that was already running the wrong firmware.


### Hardware Differences

If your switch is running older firmware and you are unsure whether the wrong firmware was previously flashed, you can confirm whether your device is the 1MB or 4MB hardware version by looking at the physical hardware differences.

The 4MB hardware version indicates (4m) next to the model number on the back of the switch.  This can be unhelpful once the switch has been installed.

You can also pop off the white switch frame that holds the physical button and observe the PCB layout.  The 1MB version has a rectangular button at the bottom while the 4MB version has a circular button.  The below image demonstrates the differences.

![1mb-4mb switch comparison](https://github.com/KaufHA/kauf-rgb-switch/assets/89616381/054b52dd-c1f8-4e55-b94e-0e694b7b6b9f)
