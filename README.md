# Cell Counter

A manual hemocytometer counting app in .NET MAUI (.NET 10), for iPhone, iPad and Mac (Mac Catalyst).

## How it works

1. **Home screen**: choose **New count** or **Saved counts**.
2. **New count** asks for a name for the record (a dated name is suggested), then opens the counting screen.
3. **Counting screen**
   - Two large **LIVE** and **DEAD** buttons fill the bottom of the screen in portrait, and one side in landscape
     (left by default, changeable in Settings). Each tap adds 1.
   - The screen is kept awake while this screen is open.
   - **Undo** removes the last tap. **Hold to reset** (press and hold) offers *Reset this square* or *Reset all squares*.
   - **Dilution factor** (`2`, `10`, `2.5`, or `1:10`), **Total volume (mL)** (optional) and **Show as** cells/mL or cells/µL.
   - Results update with every tap: live and total concentration, viability %, live and total cells in the sample
     (when a volume is entered), and the average per square.
   - **+ Square** starts another count for the same sample; the average covers every square. Tap a square chip to
     go back and correct it, or ✕ to remove it.
   - **Rename**, **Export** (CSV through the share sheet: Mail, Files, AirDrop…) and **Delete** are on this screen.
4. **Settings** (Home or the counting screen): turn the **haptic buzz** (a medium-strength tap) and **click sound** on or off,
   pick which side the buttons sit on in **landscape**,
   and choose the **default hemocytometer** for new counts (default Neubauer large square, ×10⁴). All remembered
   between launches. Each count can use a different hemocytometer via **Change** on the counting screen; it is saved
   with the count and included in exports.
   **About** (Home, or the bottom of Settings) shows the version, designer and framework.
5. **Everything saves automatically** on the device, with the date and time the count was started and last changed.
6. **Saved counts** lists them newest first, with a search bar (name, notes or date, e.g. `hela`, `26 Nov`, `2026-11`). Tap to reopen and keep counting; swipe left to export or delete;
   **Export all** gives one summary row per count.

## The maths

```
average per square = total counted ÷ number of squares
cells/mL           = average per square × dilution factor × 10⁴
cells/µL           = cells/mL ÷ 1000
cells in sample    = cells/mL × total volume (mL)
viability %        = live ÷ (live + dead) × 100
```

`10⁴` is the default chamber factor (one Neubauer large square, 1 mm × 1 mm × 0.1 mm = 0.1 µL). Presets:

| Chamber | Square volume | Factor |
| --- | --- | --- |
| Neubauer, large square | 0.1 µL | 10⁴ |
| Neubauer, medium square | 4 nL | 2.5 × 10⁵ |
| Neubauer, small square | 0.25 nL | 4 × 10⁶ |
| Fuchs-Rosenthal, large square | 0.2 µL | 5 × 10³ |

Or enter a custom factor (1 ÷ volume of one square in mL). Presets live in `src/CellCounter.Core/Services/Chambers.cs`.

A brand-new square with no taps yet is left out of the averages, so pressing "New square" does not pull the
average down before you start counting it. A square you counted as genuinely empty and then moved on from counts as 0.
