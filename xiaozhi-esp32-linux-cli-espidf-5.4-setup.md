# xiaozhi-esp32 Setup on Linux
## CLI-Only Path with ESP-IDF 5.4.x

This document captures a terminal-first setup for building **xiaozhi-esp32** on Linux using the **ESP-IDF command-line toolchain only**, without depending on VS Code.

This path uses:

- **Linux**
- **Git**
- **ESP-IDF 5.4.x**
- **`idf.py`** from the command line

---

## Why this path

The xiaozhi-esp32 project requires **ESP-IDF 5.4.0 or newer**.

For a CLI-only workflow, the practical fit is the classic ESP-IDF shell setup:

- clone ESP-IDF
- run `install.sh`
- source `export.sh`
- build and flash with `idf.py`

This keeps everything terminal-first and avoids editor-specific setup.

---

## Version choice

Use **ESP-IDF 5.4.x**.

That is the conservative version choice because:

- xiaozhi-esp32 sets the minimum ESP-IDF version to **5.4.0**
- the project has had explicit work to fix build issues with **IDF v5.4**
- newer versions may work, but this document is targeting the safest CLI path

---

## Prerequisites

On Ubuntu or Debian-style Linux systems:

```bash
sudo apt update
sudo apt install -y git wget flex bison gperf python3 python3-venv   cmake ninja-build ccache libffi-dev libssl-dev dfu-util libusb-1.0-0
```

Package names may vary a little by distribution.

---

## Step 1: Create a workspace

A common layout is:

```bash
mkdir -p ~/esp
cd ~/esp
```

---

## Step 2: Clone ESP-IDF 5.4.x

Clone a 5.4 release of ESP-IDF with submodules:

```bash
git clone -b v5.4.1 --recursive https://github.com/espressif/esp-idf.git esp-idf-v5.4.1
cd esp-idf-v5.4.1
```

If you want a different 5.4 patch release, replace `v5.4.1` with the exact tag you want.

---

## Step 3: Install the ESP-IDF tools

Run the install script:

```bash
./install.sh
```

This installs the toolchain and Python environment needed by this ESP-IDF version.

If you use fish shell, there is also an `install.fish`, but this document assumes bash-compatible shells.

---

## Step 4: Export the environment

In every new shell session where you want to use ESP-IDF, activate the environment with:

```bash
source ~/esp/esp-idf-v5.4.1/export.sh
```

After that, commands like `idf.py` should be available in the current shell.

You can verify that with:

```bash
idf.py --version
```

---

## Step 5: Optional shell alias

If you use ESP-IDF often, add a helper alias to your shell profile.

For bash:

```bash
echo "alias get_idf='source ~/esp/esp-idf-v5.4.1/export.sh'" >> ~/.bashrc
source ~/.bashrc
```

Then in future shells you can activate the environment with:

```bash
get_idf
```

---

## Step 6: Clone xiaozhi-esp32

Go back to your workspace and clone the project:

```bash
cd ~/esp
git clone https://github.com/78/xiaozhi-esp32.git
cd xiaozhi-esp32
```

Make sure the ESP-IDF environment is active before building:

```bash
source ~/esp/esp-idf-v5.4.1/export.sh
```

---

## Step 7: Select the chip target

Set the build target for your board.

Example for ESP32-S3:

```bash
idf.py set-target esp32s3
```

Use the target that matches your hardware, such as:

- `esp32`
- `esp32c3`
- `esp32c5`
- `esp32c6`
- `esp32p4`
- `esp32s3`

---

## Step 8: Build the project

```bash
idf.py build
```

This will configure the project with CMake and build it with Ninja.

---

## Step 9: Flash and monitor

Typical Linux serial ports are `/dev/ttyUSB0` or `/dev/ttyACM0`.

To see what is available:

```bash
ls /dev/ttyUSB* /dev/ttyACM* 2>/dev/null
```

Then flash and monitor:

```bash
idf.py -p /dev/ttyUSB0 flash monitor
```

or:

```bash
idf.py -p /dev/ttyACM0 flash monitor
```

---

## Step 10: Fix serial permissions if needed

If you get permission errors when flashing, add your user to the serial device group:

```bash
sudo usermod -aG dialout $USER
```

Then log out and back in.

---

## Daily workflow

A normal CLI workflow looks like this:

```bash
cd ~/esp/xiaozhi-esp32
source ~/esp/esp-idf-v5.4.1/export.sh
idf.py set-target esp32s3
idf.py build
idf.py -p /dev/ttyUSB0 flash monitor
```

Once `set-target` is done for the project, you usually do not need to repeat it unless you change boards or clear configuration.

---

## Notes about ESP-IDF 6.x docs

Current "stable" Linux installation docs from Espressif focus on the newer Installation Manager flow for ESP-IDF 6.x and newer.

For a **5.4.x CLI-only path**, the standard script-based workflow is still the better match:

- clone the desired ESP-IDF version
- run `install.sh`
- source `export.sh`

That is why this document uses the classic shell-based setup.

---

## Notes about multiple ESP-IDF versions

If you keep more than one ESP-IDF version on the same machine, avoid mixing active environments.

Use the matching `export.sh` for the version you want in the current shell.

Example:

```bash
source ~/esp/esp-idf-v5.4.1/export.sh
```

Be careful with manually set environment variables such as:

- `IDF_PATH`
- `IDF_TOOLS_PATH`
- `IDF_PYTHON_ENV_PATH`

Those can conflict with the active version if you hard-code them globally.

---

## Recommended command summary

```bash
sudo apt update
sudo apt install -y git wget flex bison gperf python3 python3-venv   cmake ninja-build ccache libffi-dev libssl-dev dfu-util libusb-1.0-0

mkdir -p ~/esp
cd ~/esp

git clone -b v5.4.1 --recursive https://github.com/espressif/esp-idf.git esp-idf-v5.4.1
cd esp-idf-v5.4.1
./install.sh
source ./export.sh

cd ~/esp
git clone https://github.com/78/xiaozhi-esp32.git
cd xiaozhi-esp32

idf.py set-target esp32s3
idf.py build
idf.py -p /dev/ttyUSB0 flash monitor
```

---

## Bottom line

For a Linux **CLI-only** path with xiaozhi-esp32:

- install Linux prerequisites
- clone **ESP-IDF 5.4.x**
- run `./install.sh`
- activate with `source export.sh`
- clone xiaozhi-esp32
- build and flash with `idf.py`

This gives you a clean terminal-based workflow with no VS Code dependency.
