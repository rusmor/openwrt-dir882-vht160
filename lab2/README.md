# DIR-882 A1 · Lab 2 Calibration

Experimental OpenWrt 25.12.6 sysupgrade build based on Lab 1 (7a477a1). No deployment step. Untested on hardware. Preserve a verified fallback image and wired access. Do not mix kernel modules with other builds.

The default mode is stock. The new patch does not change EEPROM contents, bootloader, partition layout, country, power limits or UCI. Root can stage a volatile request for the next MT7615 channel setup on the main PHY at 5 GHz, 80 or 160 MHz. It applies to the whole radio. The original flash calibration availability checks remain in force. The driver uses its existing runtime_calibration request path instead of copying the selected table into the MCU command. Closed firmware behavior is not independently verified.

Use iw dev to identify the interface. Example for phy1-ap0:

    wifi-cal phy1-ap0 show

Replace show with stock (0), rx (1, RX DCOC), tx (2, TX DPD), or both (3). Writing a request does not restart the radio. A subsequent channel setup may interrupt Wi-Fi and require DFS. Recheck status after any channel change. Rebooting clears the request. Staging stock alone does not undo a calibration already applied.

Check that runs advanced, requested equals last, center is correct, and ret is 0. For each requested direction expect mask 1 at 80 MHz and 3 at 160 MHz. Bit 0 is the first segment and bit 1 the second. Masks count runtime commands returned without a driver error in experimental mode. They do not prove physical calibration success. Reject incomplete runs. If radio state is uncertain, reboot into stock mode before further testing.

Start with a stock control at 80 MHz. Compare three identical small-file workloads per setting. Continue to 160 MHz only if retries fall below 1 per 100 TX and failed is at most 3 across three trials at comparable traffic volumes. Confirm large-file throughput and real small-file responsiveness before considering adoption.
