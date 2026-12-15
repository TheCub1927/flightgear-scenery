# Uganda Custom Scenery for FlightGear (WS2.0 / 2024.1+)

My goal is to create terrain, airport layouts, startup parking stands, and AI ground networks covering the entire Uganda for **FlightGear 2024.1+**.

## Included Airports with Ground Networks

| ICAO | Airport Name | Parking Stands | AI Taxi Network |
| :--- | :--- | :---: | :---: |
| **HUEN** | Entebbe International Airport | 33 | Yes (175 nodes) |
| **HUGU** | Gulu Airport | 7 | — |
| **HUKJ** | Kajjansi Airfield | 6 | Yes (10 nodes) |
| **HUJI** | Jinja Airport | 5 | Yes (11 nodes) |
| **HUMI** | Masindi Airfield | 3 | — |
| **HUSO** | Soroti Airport | 3 | — |
| **HUKF** | Kidepo (Apoka) | 2 | — |
| **HUKS** | Kasese Airport | 2 | — |
| **HUMA** | Mbarara Airport | 1 | Yes (5 nodes) |
| **HUAJ** | Adjumani Airstrip | 1 | — |
| **HUAR** | Arua Airport | 1 | — |
| **HUKI** | Kisoro Airport | 1 | — |
| **HUKK** | Kakira Airstrip | 1 | — |
| **HUKO** | Kotido Airstrip | 1 | — |
| **HULI** | Lira Airport | 1 | — |
| **HUMO** | Moroto Airstrip | 1 | — |
| **HUMW** | Mweya Airstrip | 1 | — |
| **HUPA** | Pakuba / Bugungu Airstrip | 1 | — |
| **HUTO** | Tororo Airstrip | 1 | — |

## Installation (FlightGear 2024.1+)

1. **Download or clone** this repository to your computer in a folder of your choice(e.g., `C:\Users\<YourName>\Documents\flightgear-scenery` or `~/flightgear-scenery`).
2. Open the **FlightGear Launcher**.
3. Go to **Add-ons** → **Additional Scenery Folders**.
4. Click **+** and select the root `flightgear-scenery` folder (the directory containing `Terrain/`, `NavData/`, and `Airports/`).
5. *(Optional)* Enable **Download scenery automatically (TerraSync)** in **Settings** if you want FlightGear to stream standard OSM buildings and roads over top of this custom terrain.

### For terminal lovers
1. **Clone** the repository and add it to your `--fg-scenery` option
```bash
git clone https:/github.com/TheCub1927/flightgear-scenery
```

## Credits
Some airports(e.g. Entebbe Intl, Soroti, Gulu airports etc.) were edited in WED whereas others were imported from X-Plane Scenery gateway. (I'll try to properly downgrade them from version 1200 which is currently not supported by the genapts tool)
Scenery and terrain for the whole of Uganda was built with terragear.
The groundnets were generated using (d-laser-fgtools)[https://github.com/mherweg/d-laser-fgtools]
I tried to add OSM scenery with (osm2city)[https://gitlab.com/osm2city/osm2city/] but it takes way too much time so I had to cut it short. Some tiles have been lucky to be run and you'll see some OSM scenery there but many are still bare.

## Todo

I'm not skilled at designing 3d models so most, if not all, airports are simply pavement and taxi lines with no buildings. If you have some time to spare, please consider contributing by populating some of the airports you can.