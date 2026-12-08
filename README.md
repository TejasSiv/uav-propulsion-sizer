# UAV Propulsion Sizer

A browser-based propulsion sizing calculator for multirotor drones.

**Live tool:** https://tejassiv.github.io/uav-propulsion-sizer/

Enter the aircraft's dry mass, rotor count, thrust-to-weight ratio (or total thrust), propeller size, battery chemistry and cell count, and a target flight time. The tool works out:

- **Motor**: KV, max power and estimated mass
- **ESC**: continuous current rating with margin
- **Battery**: capacity and C rating

It also plots flight time against battery capacity, so you can see where adding battery stops paying off.

## Features

- Sizing from dry mass, closing the loop on battery, motor and ESC weight
- Coaxial (stacked pair) configurations
- Field altitude and temperature corrections to air density
- Prop figure of merit estimated from prop size, or set by hand
- Adjustable motor and ESC efficiencies, ESC thrust linearisation, usable battery fraction and safety margins
- Presets for common airframes
- Light and dark themes

## Running it

It's a single self-contained HTML file with no build step. Open `index.html` in a browser, or use the live link above.

## Note

These are first-pass estimates for picking components. Check the final choices against the manufacturer's thrust-stand data.
