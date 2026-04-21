# xiaozhi-esp32 Setup on Windows
## VS Code + ESP-IDF Extension + ESP-IDF 5.4.x

This document captures a Windows development path for building **xiaozhi-esp32** using **Visual Studio Code**, the official **Espressif ESP-IDF extension**, and **ESP-IDF 5.4.x**.

The xiaozhi-esp32 repository says to use **Cursor or VS Code**, install the **ESP-IDF plugin**, and select **SDK version 5.4 or above**. It also notes that Linux is generally better than Windows for faster compilation and fewer driver issues, but Windows is still a supported path for development.

---

## Target setup

This document describes this exact setup:

- **Windows**
- **Visual Studio Code**
- **Espressif ESP-IDF extension**
- **ESP-IDF 5.4.x**

This is the most straightforward Windows path because Espressif’s VS Code extension can install and manage the ESP-IDF framework and tools through the **ESP-IDF Installation Manager**.

---

## Important Windows path rules

For **ESP-IDF 5.4.x on Windows**, keep these rules in mind:

- keep install paths **short**
- do **not** use paths with **spaces**
- do **not** use paths with **parentheses**
- avoid special or non-ASCII characters in install paths unless Windows is configured for UTF-8 support

A safe example is something like:

```text
C:\Espressif
```

or:

```text
C:\esp
```

---

## Recommended folders

A practical layout is:

```text
C:\esp
C:\esp\projects
```

Examples:

- ESP-IDF tools/install area: `C:\esp`
- project checkout: `C:\esp\projects\xiaozhi-esp32`

Avoid installing into long paths like `C:\Users\Your Name\Documents\Some Folder With Spaces\...`

---

## Step 1: Install Visual Studio Code

Install **Visual Studio Code** on Windows.

Then launch VS Code.

---

## Step 2: Install the ESP-IDF extension

In VS Code:

1. Open **Extensions**
2. Search for **ESP-IDF**
3. Install the official **Espressif ESP-IDF** extension

Espressif documents this as the standard VS Code setup flow.

---

## Step 3: Run the ESP-IDF installer from VS Code

Open the command palette and run:

```text
ESP-IDF: Open ESP-IDF Installation Manager
```

The extension documentation says this downloads and runs the **ESP-IDF Installation Manager**, which installs the framework and tools from inside VS Code.

---

## Step 4: Install ESP-IDF 5.4.x

Inside the installation manager:

1. Choose an install location such as `C:\esp`
2. Select **ESP-IDF 5.4.x**
3. Let the installer download and install the required tools

This is the conservative compatibility choice because xiaozhi-esp32 requires **ESP-IDF 5.4.0 or newer**.

---

## Step 5: Clone xiaozhi-esp32

Open a terminal such as **PowerShell** or the **VS Code integrated terminal** and clone the repo into a short path:

```powershell
mkdir C:\esp\projects -Force
cd C:\esp\projects
git clone https://github.com/78/xiaozhi-esp32.git
cd xiaozhi-esp32
code .
```

If `mkdir -Force` is not accepted in your shell, create the folders manually or run:

```powershell
New-Item -ItemType Directory -Force C:\esp\projects
Set-Location C:\esp\projects
git clone https://github.com/78/xiaozhi-esp32.git
Set-Location .\xiaozhi-esp32
code .
```

---

## Step 6: Select the installed ESP-IDF version in VS Code

If the extension does not automatically use the installed version, open the command palette and run:

```text
ESP-IDF: Select Current ESP-IDF Version
```

Then choose the installed **ESP-IDF 5.4.x** setup.

The ESP-IDF extension documentation says versions installed with the installer are automatically detected and can be selected for the current workspace.

---

## Step 7: Verify the environment

In VS Code, run:

```text
ESP-IDF: Doctor Command
```

This is the quickest way to check that the extension sees the installed toolchain and Python environment correctly.

---

## Step 8: Build the project

From the VS Code integrated terminal:

```powershell
idf.py set-target esp32s3
idf.py build
```

Use a different target if your hardware is not ESP32-S3.

The xiaozhi-esp32 project supports multiple ESP32 families, so make sure the target matches your board.

Examples include:

- `esp32`
- `esp32c3`
- `esp32c5`
- `esp32c6`
- `esp32p4`
- `esp32s3`

---

## Step 9: Find the serial port

On Windows, boards usually appear as a COM port such as:

```text
COM3
COM4
COM5
```

You can check this in **Device Manager** under **Ports (COM & LPT)**.

---

## Step 10: Flash and monitor

Example:

```powershell
idf.py -p COM4 flash monitor
```

Replace `COM4` with the port your board actually uses.

---

## Step 11: If Windows driver issues appear

The xiaozhi-esp32 repo notes that Linux avoids many driver issues, which is one reason it recommends Linux as the smoother environment.

On Windows, if flashing fails even though the build works, typical causes are:

- missing USB serial drivers for the board
- the wrong COM port
- another program already using the port
- a bad USB cable or power-only cable

If that happens:

1. check the COM port in Device Manager
2. disconnect and reconnect the board
3. close any serial monitor that might already be using the port
4. try another USB cable
5. rerun **ESP-IDF: Doctor Command**

---

## Notes about CLI vs extension

For this documented path, you do **not** need to do a separate manual command-line ESP-IDF installation first.

The official VS Code ESP-IDF extension can install the framework and tools for you using the installation manager.

You will still use normal terminal commands like:

- `idf.py build`
- `idf.py flash`
- `idf.py monitor`

The extension is mainly handling installation, configuration, and integration with VS Code.

---

## Notes about existing manual ESP-IDF setups

If you already have a manually installed ESP-IDF on this machine, be aware that older extension behavior has changed.

Espressif’s extension release notes say newer versions moved away from the old manual extension configuration flow and now expect the **Espressif Install Manager** for new setups.

If you want the cleanest Windows path for this project, avoid mixing an old custom ESP-IDF configuration into the same VS Code setup.

---

## Recommended workflow summary

Create a short base path such as `C:\esp`, then:

1. Install **VS Code**
2. Install the official **ESP-IDF** extension
3. Run **ESP-IDF: Open ESP-IDF Installation Manager**
4. Install **ESP-IDF 5.4.x** into a short path
5. Clone `xiaozhi-esp32` into `C:\esp\projects`
6. Run **ESP-IDF: Select Current ESP-IDF Version**
7. Run **ESP-IDF: Doctor Command**
8. Build and flash

Example terminal flow:

```powershell
mkdir C:\esp\projects -Force
cd C:\esp\projects
git clone https://github.com/78/xiaozhi-esp32.git
cd xiaozhi-esp32
idf.py set-target esp32s3
idf.py build
idf.py -p COM4 flash monitor
```

---

## Bottom line

For a Windows setup with xiaozhi-esp32, the cleanest documented path is:

- keep paths short
- use **VS Code**
- use the official **ESP-IDF extension**
- install **ESP-IDF 5.4.x**
- build and flash with `idf.py`

That matches the repo’s stated requirement of **SDK 5.4+** and follows Espressif’s current VS Code installation flow.
