# xiaozhi-esp32 Setup on Linux
## VS Code + ESP-IDF Extension + ESP-IDF 5.4.x

This document captures the recommended development path for building **xiaozhi-esp32** on Linux using **Visual Studio Code**, the official **Espressif ESP-IDF extension**, and **ESP-IDF 5.4.x**.

---

## Target setup

This setup documents this exact path:

- **Linux**
- **Visual Studio Code**
- **Espressif ESP-IDF extension**
- **ESP-IDF 5.4.x**

This is a conservative compatibility choice because the project requires **ESP-IDF 5.4 or newer**, and the VS Code extension supports installing ESP-IDF through the installation manager.

---

## Why this path

The xiaozhi-esp32 repo points to **VS Code/Cursor** plus the **ESP-IDF plugin** with **SDK 5.4+**.

This path keeps the setup straightforward:

- VS Code manages the ESP-IDF installation
- You still use normal `idf.py` commands
- Linux tends to be the least troublesome environment for this stack

---

## Prerequisites

For Ubuntu or Debian-style systems, start with:

```bash
sudo apt update
sudo apt install -y git curl wget flex bison gperf cmake ninja-build ccache \
  libffi-dev libssl-dev dfu-util libusb-1.0-0 python3 python3-pip python3-venv
```

Package names may vary a little by distro.

---

## Step 1: Install Visual Studio Code

Install **Visual Studio Code** using your normal Linux package source or installer.

Once installed, launch VS Code.

---

## Step 2: Install the ESP-IDF extension

In VS Code:

1. Open **Extensions**
2. Search for **ESP-IDF**
3. Install the official **Espressif ESP-IDF** extension

---

## Step 3: Run the ESP-IDF installer from VS Code

Open the command palette and run:

```text
ESP-IDF: Open ESP-IDF Installation Manager
```

This downloads and runs the ESP-IDF installer from inside VS Code.

---

## Step 4: Install ESP-IDF 5.4.x

Inside the installation manager, install **ESP-IDF 5.4.x**.

Why 5.4.x:

- xiaozhi-esp32 requires **5.4 or above**
- 5.4.x is the safest documented starting point
- newer versions may also work, but this path is intentionally conservative

---

## Step 5: Clone xiaozhi-esp32

```bash
git clone https://github.com/78/xiaozhi-esp32.git
cd xiaozhi-esp32
```

Then open it in VS Code:

```bash
code .
```

---

## Step 6: Select the installed ESP-IDF version in VS Code

If the extension does not automatically use the installed version, open the command palette and run:

```text
ESP-IDF: Select Current ESP-IDF Version
```

Then choose the installed **ESP-IDF 5.4.x** setup.

---

## Step 7: Verify the toolchain

A good follow-up command in VS Code is:

```text
ESP-IDF: Doctor Command
```

Use that to review the selected setup and verify the environment.

---

## Step 8: Build the project

From the integrated terminal in VS Code:

```bash
idf.py set-target esp32s3
idf.py build
```

Use a different target if your hardware is not ESP32-S3.

---

## Step 9: Flash the board

Typical Linux serial ports are `/dev/ttyUSB0` or `/dev/ttyACM0`.

Example:

```bash
idf.py -p /dev/ttyUSB0 flash monitor
```

Or:

```bash
idf.py -p /dev/ttyACM0 flash monitor
```

To see which one exists:

```bash
ls /dev/ttyUSB* /dev/ttyACM* 2>/dev/null
```

---

## Step 10: Fix serial permissions if needed

If flashing fails because of permissions, add your user to the serial device group:

```bash
sudo usermod -aG dialout $USER
```

Then log out and back in.

---

## Notes about CLI vs extension

For this documented path, you do **not** need to do a separate manual ESP-IDF CLI installation first.

The official VS Code ESP-IDF extension can install the framework and tools for you.

Under the hood, you will still use normal ESP-IDF terminal commands like:

- `idf.py build`
- `idf.py flash`
- `idf.py monitor`

---

## Notes about existing environment variables

If you already have environment variables like these set manually:

- `IDF_PATH`
- `IDF_TOOLS_PATH`
- `IDF_PYTHON_ENV_PATH`

they can interfere with the VS Code-managed setup.

If you want a clean extension-managed workflow, avoid mixing a manual ESP-IDF setup into this path.

---

## Recommended workflow summary

```bash
sudo apt update
sudo apt install -y git curl wget flex bison gperf cmake ninja-build ccache \
  libffi-dev libssl-dev dfu-util libusb-1.0-0 python3 python3-pip python3-venv

git clone https://github.com/78/xiaozhi-esp32.git
cd xiaozhi-esp32
code .
```

Then inside VS Code:

1. Install the **ESP-IDF** extension
2. Run **ESP-IDF: Open ESP-IDF Installation Manager**
3. Install **ESP-IDF 5.4.x**
4. Run **ESP-IDF: Select Current ESP-IDF Version**
5. Choose **ESP-IDF 5.4.x**
6. Run **ESP-IDF: Doctor Command**
7. Build with:

```bash
idf.py set-target esp32s3
idf.py build
idf.py -p /dev/ttyUSB0 flash monitor
```

---

## Bottom line

For xiaozhi-esp32 on Linux, this is the clean path:

- Install Linux prerequisites
- Install VS Code
- Install the ESP-IDF extension
- Install **ESP-IDF 5.4.x**
- Open the repo
- Build and flash with `idf.py`

This gives you a practical Linux workflow without needing a separate manual ESP-IDF CLI install first.
