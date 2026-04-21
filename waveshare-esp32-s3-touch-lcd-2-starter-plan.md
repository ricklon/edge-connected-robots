# Starter Project Plan for Waveshare ESP32-S3-Touch-LCD-2
## ESP-IDF + LVGL base for eventual xiaozhi-esp32 porting

This document outlines a practical starter project path for the **Waveshare ESP32-S3-Touch-LCD-2** using **ESP-IDF**.

The goal is to start from the vendor-supported demos for this exact board, get a clean display and touch bring-up, then evolve that into a maintainable project that can later help with porting features into `xiaozhi-esp32`.

---

## Recommendation

For this board, the safest starter path is:

1. start with the **Waveshare ESP-IDF demo package** for the exact board
2. use **`06_lvgl_example`** as the main starter app
3. use **`02_lvgl_qmi8658`** as the hardware sanity-check demo
4. once display, touch, brightness, and basic LVGL are stable, build your own app structure on top

This is safer than guessing from another Waveshare board definition because this exact board has its own LCD, touch, and peripheral combination.

---

## Why this board-specific starter is the right base

Waveshare documents the **ESP32-S3-Touch-LCD-2** as a 2-inch, **240 × 320** capacitive touch board built around **ESP32-S3R8**, with **8 MB PSRAM**, **16 MB Flash**, a **QMI8658 IMU**, a **TF card slot**, and a **camera interface**. It uses an **ST7789T3** display driver over SPI and a **CST816D** touch controller over I2C.

That means a correct starter needs to already match:

- display controller
- touch controller
- panel resolution
- backlight handling
- optional IMU support
- optional camera support

Using the vendor demo package for the exact board gives you those parts pre-wired.

---

## Best vendor demos to start from

Waveshare’s wiki lists these ESP-IDF demos for this board:

- `01_sd_card_test`
- `02_lvgl_qmi8658`
- `03_lvgl_brightness`
- `04_lvgl_battery`
- `05_lvgl_camera`
- `06_lvgl_example`

### Best general starter: `06_lvgl_example`

This is the best first bring-up project because it is specifically intended to run the LVGL demos on the board.

The board wiki shows the startup sequence for that demo as:

```c
lv_init();
display_init();
touch_init();
lv_port_disp_init();
lv_port_indev_init();
lvgl_tick_timer_init(EXAMPLE_LVGL_TICK_PERIOD_MS);
bsp_brightness_init();
bsp_brightness_set_level(80);
```

That makes it a very good baseline because it already proves the main UI plumbing:

- LVGL core startup
- display startup
- touch startup
- LVGL display/input port hookup
- LVGL tick timing
- brightness control

### Best hardware sanity check: `02_lvgl_qmi8658`

This is the next best demo because it confirms the board’s built-in QMI8658 IMU is wired and working.

That demo is described by Waveshare as acquiring **QMI8658** data and displaying it with LVGL, which is useful as an early proof that the board peripherals are alive beyond just the screen.

### Other demos worth keeping

- `03_lvgl_brightness` for backlight control
- `04_lvgl_battery` for battery voltage reading
- `05_lvgl_camera` if you want to use the optional OV5640 camera
- `01_sd_card_test` for TF card validation

---

## What about xiaozhi-esp32 support?

I did not find clear evidence in current `xiaozhi-esp32` release/build references that this exact **ESP32-S3-Touch-LCD-2** board already has first-class board support.

I did find explicit references to other supported Waveshare boards, including builds for:

- `waveshare-esp32-s3-touch-lcd-1.46`
- `waveshare-esp32-s3-touch-lcd-1.83`
- `waveshare-esp32-s3-touch-lcd-1.85`
- `waveshare-esp32-s3-touch-lcd-1.85c`
- `waveshare-esp32-s3-touch-lcd-3.49`
- `waveshare-esp32-s3-touch-lcd-3.5`
- `waveshare-esp32-s3-touch-lcd-3.5b`

So the pragmatic approach is:

- bring up the hardware using Waveshare’s own demo package
- verify the peripherals on the real board
- then adapt or port a `xiaozhi-esp32` board definition later if you still want that target

---

## Suggested starter project scope

Use the first project as a **board bring-up and reusable BSP-style skeleton**, not as the full product.

The first milestone should prove:

- board boots cleanly
- LCD renders reliably
- touch input works
- LVGL is stable
- screen brightness control works
- one additional peripheral works, ideally the IMU

Once those are stable, make a cleaner project layout and move your code out of the vendor demo shape.

---

## Suggested project structure

A clean structure could look like this:

```text
waveshare-touch-lcd-2-starter/
├── README.md
├── sdkconfig.defaults
├── CMakeLists.txt
├── main/
│   ├── CMakeLists.txt
│   ├── app_main.c
│   ├── app_ui.c
│   ├── app_ui.h
│   ├── app_events.c
│   └── app_events.h
├── components/
│   ├── board_bsp/
│   │   ├── CMakeLists.txt
│   │   ├── include/
│   │   │   ├── board_bsp.h
│   │   │   ├── board_display.h
│   │   │   ├── board_touch.h
│   │   │   ├── board_backlight.h
│   │   │   ├── board_imu.h
│   │   │   └── board_power.h
│   │   └── src/
│   │       ├── board_bsp.c
│   │       ├── board_display.c
│   │       ├── board_touch.c
│   │       ├── board_backlight.c
│   │       ├── board_imu.c
│   │       └── board_power.c
│   ├── ui/
│   │   ├── CMakeLists.txt
│   │   ├── include/
│   │   │   └── ui_screens.h
│   │   └── src/
│   │       ├── ui_home.c
│   │       ├── ui_status.c
│   │       └── ui_common.c
│   └── services/
│       ├── CMakeLists.txt
│       ├── include/
│       │   ├── sensor_service.h
│       │   ├── battery_service.h
│       │   └── input_service.h
│       └── src/
│           ├── sensor_service.c
│           ├── battery_service.c
│           └── input_service.c
└── assets/
    └── fonts/
```

---

## Architecture idea

A simple architecture for this board should separate three concerns:

### 1. Board support layer
This layer hides all hardware-specific details:

- SPI display init
- I2C touch init
- backlight PWM or GPIO control
- IMU access
- battery read path
- optional camera init

### 2. UI layer
This layer is pure LVGL/UI logic:

- screen creation
- widgets
- styles
- touch-driven interactions
- status display

### 3. Service layer
This layer handles data flow:

- IMU polling
- battery updates
- touch event routing
- timers
- future Wi-Fi, audio, or chatbot integration

That separation makes later reuse much easier.

---

## Minimal first milestone

The first custom milestone after confirming the vendor demo should be a very small app with:

- splash screen
- home screen
- touchable button
- IMU status text
- battery level text
- adjustable brightness slider

That gives you a meaningful “board shell” without taking on too much.

A minimal screen could show:

- board name
- free heap
- Wi-Fi status placeholder
- IMU connected yes/no
- battery voltage
- touch coordinates for debugging

---

## Suggested milestone sequence

### Milestone 0 — Vendor bring-up
Use the Waveshare demo package exactly as provided.

Do this first:

- build and flash `06_lvgl_example`
- confirm display works
- confirm touch works
- confirm the board is stable
- build and flash `02_lvgl_qmi8658`
- confirm IMU data appears

### Milestone 1 — Clean custom starter app
Create a fresh ESP-IDF project and copy only the board-specific pieces you actually need.

Goal:

- display init
- touch init
- brightness init
- single LVGL screen

### Milestone 2 — Reusable BSP component
Move board-specific code into `components/board_bsp`.

Goal:

- one function like `board_bsp_init()`
- one function like `board_display_create()`
- one function like `board_touch_read()`

### Milestone 3 — App shell
Add:

- home page
- settings page
- brightness slider
- IMU data panel
- battery panel

### Milestone 4 — Optional extras
Add one at a time:

- TF card support
- camera preview
- Wi-Fi
- OTA update path
- audio/chatbot experiments
- xiaozhi-oriented porting work

---

## Starter features I would include

For a reusable starter, I would include these features first:

### Must-have
- board init wrapper
- LVGL init wrapper
- touch input wrapper
- brightness control
- a heartbeat/status label
- one periodic timer

### Nice next step
- battery readout
- IMU readout
- FPS or render timing debug label
- free heap display

### Later
- camera view
- SD card browser
- Wi-Fi provisioning screen
- OTA update support

---

## Good first app_main flow

A reasonable `app_main()` shape would be:

```c
void app_main(void)
{
    board_bsp_init();
    ui_init();
    services_init();
    app_create_home_screen();
    app_start_periodic_tasks();
}
```

Under that, `board_bsp_init()` should internally take care of:

- display init
- touch init
- brightness init
- optional sensor init

This keeps your real app code much cleaner.

---

## Config guidance

Try to keep a checked-in `sdkconfig.defaults` with only the important expected defaults.

Likely items to standardize:

- PSRAM enabled
- flash size assumptions matching the board
- LVGL tick settings
- display buffer sizes
- log level
- SPI/I2C settings if needed by your chosen implementation

Do not overcommit generated config too early. Start with a small defaults file and let the full `sdkconfig` be local during early experimentation.

---

## What I would not do yet

At the very beginning, I would avoid:

- camera integration
- SD card file browsing
- large custom graphics assets
- networking
- xiaozhi feature porting
- trying to support multiple boards at once

The main risk early on is mixing too many moving parts before display and touch are solid.

---

## Practical development order

Use this order:

1. vendor `06_lvgl_example`
2. vendor `02_lvgl_qmi8658`
3. fresh custom app with only display + touch + one label
4. add brightness slider
5. add IMU panel
6. add battery panel
7. extract BSP component
8. consider xiaozhi porting

---

## Deliverables for a clean starter repo

A good first repo should include:

- a concise README
- board summary
- known-good ESP-IDF version
- flash/build commands
- project tree
- one screenshot
- one list of tested features
- one list of not-yet-implemented features

---

## Suggested README starter text

You could start your repo README with something like this:

> This project is a clean ESP-IDF starter for the Waveshare ESP32-S3-Touch-LCD-2.
> It provides a reusable board-support structure for the ST7789T3 display, CST816D touch controller, QMI8658 IMU, brightness control, and LVGL-based UI development.
> The project begins from Waveshare’s known-good demo approach and restructures it into a maintainable component-based codebase.

---

## Bottom line

For this board, the best default starter is not a generic ESP32-S3 template.

The best default starter is:

- Waveshare’s **ESP-IDF board demo package**
- especially **`06_lvgl_example`** for UI bring-up
- plus **`02_lvgl_qmi8658`** for sensor validation

Then build your own clean project structure around those known-good board-specific pieces.
