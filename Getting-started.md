# Getting started

**You need:** Windows 10/11 or Windows Server (Windows PowerShell 5.1 is built in) and any
modern browser.

1. Download the [latest release](https://github.com/nscarritt/SRRVRR/releases/latest) and put
   these files in one folder on the machine you want to watch:
   `SRRVRR.ps1`, `Start SRRVRR.bat` and `SRRVRR.config.example.psd1`.
2. *(Optional)* Copy `SRRVRR.config.example.psd1` to `SRRVRR.config.psd1` and edit it.
   Without it, sensible defaults are used. See [Settings](https://github.com/nscarritt/SRRVRR/blob/main/README.md#settings).
3. Right-click `Start SRRVRR.bat` and choose **Run as administrator**.
   Administrator rights let it add the firewall rule and measure network use per process.
4. Open the address the window shows, for example `http://<that-machine>:8099`, from any
   browser on your network.

Leave the window open while you want monitoring; close it or press Ctrl+C to stop.

Not working? See [[FAQ]] or [Troubleshooting](https://github.com/nscarritt/SRRVRR/blob/main/README.md#troubleshooting).
