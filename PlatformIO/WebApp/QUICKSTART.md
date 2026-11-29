# Spark Analyzer quick start

1. With the output terminals disconnected, power the Spark Analyzer through its USB-C port. The power LED should light.
2. On your phone or computer, connect to the **Spark Analyzer** Wi-Fi network. If the setup page does not open, visit `http://192.168.4.1`.
3. Choose your 2.4 GHz Wi-Fi network and enter its password. Reconnect your phone or computer to the same network after setup.
4. Find the board's IP address in your router's connected-device list or from its USB serial output at 115200 baud. Open `http://<device-ip>/` in a browser. The board also advertises a Bluetooth name containing its IP address.
5. Start with no load connected. Select the desired voltage and click **Set Voltage**; the device restarts to apply a change. The displayed value is the requested setting, not a measured output voltage. Turn the output on briefly with no load, measure the terminal voltage, then turn it off before connecting a compatible load.

The supply must support the requested USB Power Delivery voltage. The current graph uses an internet-hosted chart library; the controls remain available if that library cannot be loaded. This firmware supports fixed PD voltage choices, not PPS. The web controls do not require a password: use the board on a trusted network. This firmware does not implement a programmable overcurrent cutoff.

If the setup network is absent, the board may already have Wi-Fi credentials saved. Disconnect power and check your router for the board when it reconnects. Contact the supplier for a credentials reset if needed.

## Developers

This board uses an ESP32-C3 and the `spark_analyzer` PlatformIO environment. Its USB serial flashing workflow and flash layout are separate from Tracer's factory/OTA workflow. Build with `pio run -e spark_analyzer`; do not use the Tracer provisioning scripts on it. This unit's USB JTAG eFuse was permanently disabled for external JTAG; USB serial flashing remains available. Its TC2050 footprint requires a remapping adapter for external JTAG.

For initial USB provisioning, write `bootloader.bin` at `0x0`, `partitions.bin` at `0x8000`, the Arduino framework's `tools/partitions/boot_app0.bin` at `0xe000`, and `firmware.bin` at `0x10000` using esptool for ESP32-C3, with DIO, 40 MHz and 4 MB flash settings. The first, second and fourth files are in `.pio/build/spark_analyzer/`. Preserve an existing device's NVS unless a credentials or settings reset is explicitly required.
