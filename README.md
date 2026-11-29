![HTO Live Weather](HTO_Live_Weather_promo.png)

# HTO Live Weather

**Real-world weather for the Greek skies in Falcon BMS.**

HTO Live Weather brings the real weather of Greece into the **HTO theater** in **Falcon BMS 4.38**. It downloads the latest forecast, corrects it with real airport reports and turns it into BMS weather files (`.fmap`). Fly in the weather outside your window, or in any period you choose.

Created by **Mystic_J** · 393 Squadron, 16th Ark Angels

## Download

Get the latest version from the [Releases page](https://github.com/Mystic16th/HTO-Live-Weather/releases/latest):

- `HTO_Live_Weather_v<version>.exe`: the program
- `HTO_Live_Weather_Overview.pdf`: a short guide (optional)

There is no installer. Download the .exe, put it in any folder and run it.

> Windows SmartScreen may warn you because the program is not signed. Click **More info → Run anyway**.

## What you get

**Live or planned weather**
- One click for the real weather now and for the next 3, 6, 12, 24 or 48 hours.
- Or pick any period you like, in Zulu, for a planned event or mission.

**High quality, in the right place**
- **High quality** mode uses the European **ICON-EU** model of the German Weather Service (about 7 km detail) together with the global **GFS** model. Islands, mountains, sea fog and local showers come out much more realistic.
- **Fast** mode uses GFS only: a small, quick download with less detail.
- The weather follows the real shape of the HTO map, so a storm over Crete is over Crete.

**Checked against reality**
- The forecast is corrected with real airport weather reports (METAR).
- Greek airports missing from international sources are filled in from the Hellenic National Meteorological Service (**EMY**).

**See it before you fly**
- A map of the HTO with clouds, rain and thunderstorms, temperature, visibility, isobars and winds at several altitudes.
- A time slider to watch the weather change hour by hour.
- **Wx opacity**: make the weather see-through to see the land and sea under it.
- Hover an airport to see the BMS METAR next to the real METAR and TAF. Airports are colored by flight category: VFR green, MVFR orange, IFR red, LIFR purple.

**Create your own Wx**
- 20 ready-made presets, from sunny to stormy.
- Paint wind, clouds, visibility, rain and storms with a brush. Undo at any time.

**Always up to date, always tidy**
- When a new version is out, the program tells you what is new, with a link to download it. Nothing is installed without you.
- Temporary forecast files are deleted when you close the program, so they never fill up your disk.

## How to use it

1. Run `HTO_Live_Weather_v<version>.exe`. A map of the HTO opens in your web browser. Leave the black window open while you use the map.
2. Click **Download Wx**. Choose **High quality** or **Fast**, then **Live** (the weather from now on) or a period of your choice.
3. Move the time slider and check the weather on the map.
4. Click **Save sequence…**, choose a folder and set the day and time the first file starts in BMS. You can also save preview images.
5. Copy the `.fmap` files into BMS, as you would with F4Wx.

> HTO Live Weather never writes into BMS on its own. It always asks you where to save.

## Requirements

- Windows 10 or 11 (64-bit)
- Falcon BMS 4.38 with the HTO theater
- A web browser for the map
- An Internet connection to download the weather (the program also checks GitHub for a new version)

## Data sources and credits

- **NOAA GFS:** global weather forecast.
- **DWD ICON-EU** (Deutscher Wetterdienst, opendata.dwd.de): European weather forecast.
- **aviationweather.gov** and **EMY** (emy.gr): real METAR and TAF reports.
- **Esri** and **© OpenStreetMap contributors:** base maps.
- **F4Wx** © syn111 (Apache License 2.0): the rules for turning a GFS forecast into BMS weather. Many thanks to F4Wx, which brought real weather to BMS for years.

## Part of the HTO ecosystem

- HTO Live Weather: real weather and .fmap files for the HTO (this program)
- [HTO Live Traffic](https://github.com/Mystic16th/HTO-Live-Traffic): live air and sea traffic for the HTO
