# Uganda Custom Scenery for FlightGear (WS2.0 / 2024.1+)

Custom-built **World Scenery 2.0 (WS2.0)** terrain, airport layouts, startup parking stands, and AI ground networks covering the entire Uganda for **FlightGear 2024.1+**.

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
6. Go to **Location**, search **HUEN** (or any Ugandan ICAO code above), pick a gate or ramp from the **Parking** dropdown, and click **Fly!**

### For terminal lovers
1. **Clone** the repository and add it to your `--fg-scenery` option
```bash
git clone https:/github.com/TheCub1927/flightgear-scenery
```
