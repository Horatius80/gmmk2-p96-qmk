# ⌨️ GMMK 2 96% ANSI QMK Firmware

Custom QMK firmware configuration for the **Glorious GMMK 2 96% ANSI** mechanical keyboard.

---

## 📂 Project Structure
*   **`/ansi`**: Source files for the keyboard layout and hardware configuration.
*   **`/binaries`**: Pre-compiled `.bin` firmware files ready to be flashed.
    *   `gmmk_gmmk2_p96_ansi_via.bin` — Static LED indicators (Caps Lock ON, Num Lock OFF).
    *   `gmmk_gmmk2_p96_ansi_via_blink.bin` — Blinking Caps Lock (ON), Num Lock OFF.

## 💡 Custom LED Indicators
The firmware includes custom `rgb_matrix_indicators_user` logic:
*   **Caps Lock**: Red LED at index 54 (static in `via`, blinking in `via_blink`).
*   **Num Lock**: Red LED at index 32, which lights up when Num Lock is **OFF** (inverse logic).

---

## 🚀 How to Flash

### A) From Stock Firmware (Glorious Core)
1.  Download the preferred `.bin` file from the `/binaries` folder.
2.  Open **QMK Toolbox**.
3.  Put your keyboard in DFU/Bootloader mode: **Unplug the cable, hold `Space + B`, and plug it back in.**
4.  Once the toolbox detects the device (yellow text), select your `.bin` file and click **Flash**.
5.  After the "Flash complete" message, **unplug the cable**, wait a moment, and **plug it back in** to fully initialize.

### B) From existing QMK Firmware
1.  Put your keyboard in DFU/Bootloader mode: **Unplug the cable, hold `Esc`, and plug it back in.**
2.  Once the toolbox detects the device, select your `.bin` file and click **Flash**.
3.  After the "Flash complete" message, **unplug the cable**, wait a moment, and **plug it back in**.

---

## 🛠 Development
To compile your own version:
1.  Place the `ansi` folder into your QMK environment: `keyboards/gmmk/gmmk2/p96/ansi/`.
2.  Run the following command in your terminal:
    `qmk compile -kb gmmk/gmmk2/p96/ansi -km via`

---
*Built with ❤️ for the GMMK 2 community.*
