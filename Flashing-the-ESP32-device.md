# Flashing the ESP32, ESP32-S3 or Lilygo T-Relay-S3 with the SkyeTracker firmware from a Windows PC

<p align="center">
<img src=https://github.com/ClassicDIY/SkyeTracker/blob/master/Pictures/ESP32-S3.png width=500>
</p>

Connect your ESP32-S3 device to a USB port on your PC.

Download firmware.zip from https://github.com/ClassicDIY/SkyeTracker/releases and extract the content into a folder.

# 📘 Flashing Prerequisites for Windows Users

To flash your ESP32‑S3 device using the command below:

```
python -m esptool write_flash -z --flash_mode qio --verify ^
  0x1000 .\bootloader.bin ^
  0x8000 .\partitions.bin ^
  0x10000 .\firmware.bin
```

…your Windows PC must meet the following requirements.

---

## 🧩 1. Install Python (3.8 or Newer)

The flashing command uses:

```
python -m esptool
```

So Python must be installed and available in your system PATH.

### ✔ Check if Python is installed

Open **Command Prompt** and run:

```
python --version
```

If you see a version number, Python is installed.

### ✔ If Python is not installed

Download it from:

https://www.python.org/downloads/windows/

During installation, ensure you check:

**☑ Add Python to PATH**

---

## 🧩 2. Install esptool

esptool is the utility that communicates with the ESP32‑S3 bootloader.

Install it using pip:

```
pip install esptool
```

### ✔ Verify installation

```
python -m esptool version
```

If it prints a version number, esptool is installed correctly.

---

## 🧩 3. Install USB Drivers (If Needed)

### ✔ ESP32‑S3 (USB‑CDC)

Most ESP32‑S3 boards work on Windows 10/11 **without drivers**.

If the device does not appear as a COM port, install:

**Espressif USB JTAG/CDC Driver**  
https://www.espressif.com/en/support/download/other-tools

## 🧩 4. Confirm the Device Appears as a COM Port

Your ESP32‑S3 must show up in Windows as a COM port.

### ✔ Check in Device Manager

Open:

**Device Manager → Ports (COM & LPT)**

Look for something like:

- `USB Serial Device (COM30)`
- `USB JTAG/CDC (COM7)`
- `Silicon Labs CP210x (COM5)`

---

## 🧩 5. Open Command Prompt in the Correct Folder

You must run the command **from the folder containing the .bin files**.

### ✔ How to do this

- Right‑click inside the folder → **Open in Terminal**  
or  
- Shift + Right‑click → **Open PowerShell window here**

---

## 🧩 6. Use a USB Cable That Supports Data

Some USB‑C and micro‑USB cables are **charge‑only**.

If the device does not appear as a COM port:

- Try a different cable  
- Preferably one known to support data transfer

---

## 🧩 7. Put the Device in Bootloader Mode (If Required)

Most ESP32‑S3 boards enter bootloader mode automatically.

If yours does not:

1. Hold **BOOT**  
2. Press **RESET**  
3. Release **BOOT**

---

# 🎯 Summary Checklist

| Requirement | Why it matters |
|------------|----------------|
| Python installed | Needed to run esptool |
| esptool installed | Provides flashing commands |
| USB drivers installed | Allows Windows to detect the device |
| COM port visible | Required for communication |
| Three .bin files present | Bootloader, partitions, firmware |
| Terminal opened in correct folder | Ensures file paths work |
| Data‑capable USB cable | Ensures reliable flashing |
| Bootloader mode (if needed) | Allows esptool to connect |

---




