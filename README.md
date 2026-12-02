# LiquidWatt

**LiquidWatt** is a lightweight, open-source Windows 10/11 desktop utility for real-time battery telemetry, power consumption analysis, Windows Power Plan management, and hardware sensor monitoring.

Built with **Python**, **pywebview (EdgeChromium)**, and **Win32 native APIs**.

---

## Key Features

- **Real-Time Power & Battery Telemetry:** Tracks live charge/discharge wattage (`W`), voltage (`V`), current (`A`), remaining capacity (`Wh`), battery health, and cycle count.
- **AI Battery Forecasting & Habit Learning:** Learns per-task power profiles (`Idle`, `Study/Web`, `Media`, `Coding`, `Gaming`) and estimates remaining battery life with multi-scale smoothing.
- **Sleep / Hibernate Drain Tracking:** Interpolates battery drain across sleep/shutdown periods and logs daily app power usage.
- **Windows 11 Power Plan Studio & 5 Presets:**
  - **Default Mode:** Separate Battery (DC) & Plugged-in (AC) tuning (CPU min/max %, Turbo Boost, PCIe ASPM, Wi-Fi power saving, display/sleep timeouts, Windows 11 Power Mode Overlay, Energy Saver).
  - **4 Unified Session-Only Presets:** One-click presets (`Eco Cool`, `Balanced Smart`, `Work & Code`, `Gaming Max`) that apply consistently across AC/DC for the current session and automatically revert on exit or reboot.
  - **Smart Auto-Profile:** Automatically switches profiles for heavy games/renderers while ignoring browsers and Alt-Tabbing.
- **Multi-Vendor Smart Charge / AC Bypass:** Supports hardware charge-limit / conservation control across Lenovo (`EnergyDrv`), ASUS (`ATKACPI`), GIGABYTE (`GB_WMIACPI`), Dell, and HP, with guided support for other brands.
- **Native Hardware Sensors & Overheat Alerts:** In-process sensor monitoring (AMD ADL2, NVIDIA NVML, Win32 Storage IOCTL, Win32 PDH, and optional Ring-0 via `LibreHardwareMonitorLib.dll` when run elevated) with customizable CPU/GPU/SSD temperature alerts.
- **Built-in Tools Hub:**
  - Native **SSD/NVMe SMART Health** analyzer (no Admin required).
  - Multi-threaded **Network Speedtest** (Ookla Speedtest.net protocol).
  - Interactive **Gamepad Tester** (Xbox / PlayStation) with stick drift, circularity, polling rate, and rumble test.
  - **PC Hardware Info** summary.
- **Optional Gemini AI Assistant:** Local chat assistant with hardware context awareness (bring your own Gemini API key).

---

## Requirements

- **OS:** Windows 10 / Windows 11 (64-bit)
- **Python:** Python 3.10+
- **Dependencies:** `pywebview`, `psutil`, `pystray`, `pillow` (and `pythonnet` if using optional Ring-0 sensors)

---

## Running from Source

```powershell
# 1. Install dependencies
pip install pywebview psutil pystray pillow

# 2. Run the app
pythonw main.pyw
```

To run automated unit tests:

```powershell
python -m unittest discover -s tests -v
```

---

## License

MIT License
