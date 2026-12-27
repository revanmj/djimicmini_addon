# DJI Mic Mini addon for BatteryHub app

<p align="center">
  <img src="addon.png" alt="Taskbar icon and panel">
</p>

Read the battery level and charging state of a **DJI Mic Mini** receiver over USB on Windows and provide this data to [BatteryHub](https://github.com/ferloom/Wireless-Device-Battery-Monitor) in order to display it in a taskbar widget/tray icon/window. 

Actual code reading the data over USB comes from [hogancv's monitor widget](https://github.com/hogancv/dji-mic-mini-monitor/blob/main/src/micbattery.py) and thus also requires binding WinUSB to the receiver's vendor interface with [this script](https://github.com/hogancv/dji-mic-mini-monitor/blob/main/driver/install_winusb.bat) in order for this addon to work.

> Unofficial. Not affiliated with DJI. The protocol is community reverse engineering and may break with a firmware update.
