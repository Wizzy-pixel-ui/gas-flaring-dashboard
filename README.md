# Ghana Gas Flaring Dashboard

Interactive neumorphic dashboard comparing **reported** and **satellite-observed** gas flaring for the Jubilee, TEN and SGN fields (2012–2025), with vented-gas records, missing parameters, gas-volume estimates, the satellite/gas formulas and in-browser cross-checks.

- Live site: https://wizzy-pixel-ui.github.io/gas-flaring-dashboard/
- Single self-contained page (`index.html`) — no build step, no login, no external requests.
- Desktop-mode layout: the page declares a 1440 px viewport and scales the whole dashboard down on narrow windows so every card stays visible.

Data sources: PIAC / Petroleum Commission reported flaring, VIIRS satellite detection counts, and the Chapter 4 screening table (2012–2022 reported values). 2018 has no reported data.
