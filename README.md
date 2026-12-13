# Spitcast API Documentation

Welcome to the Spitcast API. This API provides surf forecasts and ocean condition data for California surf spots. It includes data sourced from NOAA and Spitcast's proprietary forecast engine.

All endpoints are public `GET` requests that return JSON. No API key is needed.

Machine-readable spec: [`openapi.yaml`](openapi.yaml) (OpenAPI 3.1).

---

## Conventions

These apply to every endpoint unless noted.

| Topic | Convention |
|---|---|
| Base URL | `https://api.spitcast.com/api/` |
| Dates in paths | `{year}/{month}/{day}` with no zero padding, e.g. `2025/3/14` |
| `timestamp` | Unix epoch **seconds**, UTC |
| `date_gmt` | `{yy, mm, dd, hh}` in UTC |
| `date_local` | `{yy, mm, dd[, hh]}` in `America/Los_Angeles` |
| `coordinates` | **`[longitude, latitude]`** (GeoJSON order) |
| Heights | **meters** unless the field name says otherwise (`size_ft`) |
| Directions | degrees true, 0 = N, 90 = E; for wind and swell, the direction it comes **from** |
| Hourly series | Dated endpoints return ~15 days of hourly records starting at local midnight of the requested date (361 records) |

### County IDs

Wind, tide, swell and water-temperature data are per county, and every spot belongs to one county (`county_id`). All spots in a county share that county's wind, tide and swell data.

| ID | County | ID | County |
|---|---|---|---|
| 40 | Del Norte | 8 | Monterey |
| 2 | Humboldt | 9 | San Luis Obispo |
| 3 | Mendocino | 10 | Santa Barbara |
| 4 | Sonoma | 11 | Ventura |
| 5 | Marin | 12 | Los Angeles |
| 6 | San Francisco | 13 | Orange |
| 7 | San Mateo | 14 | San Diego |
| 1 | Santa Cruz | | |

### Shape (surf quality)

`shape` is Spitcast's quality rating. Values are `0`, `0.5`, `1.0`, `1.5` or `2.0`.

| Value | Label |
|---|---|
| `< 0.5` | Poor |
| `0.5` to `< 1.0` | Poor-Fair |
| `1.0` | Fair |
| `> 1.0` | Good |

### Size (wave height)

`size` is the forecast wave face height in **meters**, as a single center estimate. To convert to feet, multiply by `3.28084`. Spitcast.com shows a range rather than one number:

```
min_ft = round((size - size / 4.5) * 3.28084)
max_ft = round((size + size / 4.5) * 3.28084)
```

When comparing to someone's preferred height, check whether that range overlaps theirs, not whether the center value falls inside it.

### `warnings` (forecast confidence, not hazards)

`warnings` is an internal field that measures **missing input data**, not surf hazards. High counts flag spots that need more field research. A forecast blends four inputs: `swell`, `wind`, `tide` and `sandflow`. When one of them lacks backing research or source data for an hour, that hour gets a warning.

- **Hourly forecast:** `warnings` is a list of the inputs that lacked data that hour, e.g. `["swell", "wind"]`. Empty means full confidence.
- **Daily forecast:** `warnings` is the **number of local hours (0–24)** that had at least one hourly warning.

Higher means lower confidence in the forecast. Not meant for end users.

---

## Endpoints

### 🌊 Surf Spots

Get a (growing) list of California surf spots for which Spitcast provides forecasts.

**Endpoint:**  
`https://api.spitcast.com/api/spot`

Returns an array of spots:

| Field | Type | Meaning |
|---|---|---|
| `_id` | int | Spot ID, used as `{spot_id}` in other endpoints |
| `spot_name` | string | Display name |
| `spot_id_char` | string | URL slug, e.g. `pleasure-point-santa-cruz-ca`; page is `https://www.spitcast.com/surf-report/s/{spot_id_char}` |
| `county_id` | int | See [County IDs](#county-ids) |
| `coordinates` | `[lon, lat]` | Spot location |
| `street_address` | string | Nearest street address (city is the second-to-last comma part) |
| `coast_order` | string | e.g. `"01-01"`. Sorting on this string orders spots along the coast **north → south** |
| `field_data_count` | int | Internal. Like [`warnings`](#warnings-forecast-confidence-not-hazards), it signals that the spot needs more field research. Not meant for end users |

To find spots near a point, compute the haversine distance from `coordinates` (remember: longitude first).

---

### 📅 Daily Surf Forecast (all spots)

One record per spot for a single day, bucketed into six 4-hour windows. Use this endpoint to compare or rank spots statewide in one request (~130 KB).

**Endpoint Format:**  
`https://api.spitcast.com/api/spot_forecast_daily_by_day/{year}/{month}/{day}`

**Example:**  
`https://api.spitcast.com/api/spot_forecast_daily_by_day/2025/3/14`

Not every spot in `/spot` has a daily record. Spots without a forecast for that day are left out.

| Field | Type | Meaning |
|---|---|---|
| `spot_id`, `spot_name`, `spot_id_char`, `coordinates`, `coast_order` | | Same as `/spot` |
| `date_local` | `{yy, mm, dd}` | The forecast day |
| `timestamp` | int | Local midnight of that day, epoch seconds |
| `warnings` | int | Hours with missing input data (0–24). See [`warnings`](#warnings-forecast-confidence-not-hazards) |
| `is_not_dom` | int | Hours where the spot's forecast is not driven by the dominant swell (count of hourly `is_dom: false`) |
| `has_hot` | bool | `true` if any window is `hot` |
| `00_04` … `20_24` | object | One window per 4 local hours, below |

Each window object:

| Field | Type | Meaning |
|---|---|---|
| `shape` | number | Window's [shape](#shape-surf-quality) |
| `size` | number | Window's representative [size](#size-wave-height) in meters |
| `hot` | bool | `true` when conditions are in the top 10% for **this spot**, which makes it a relative measure. Omitted when not hot |

| Key | Label | Local hours |
|---|---|---|
| `00_04` | Night | 12–4 AM |
| `04_08` | Early AM | 4–8 AM |
| `08_12` | Mid AM | 8 AM–12 PM |
| `12_16` | Afternoon | 12–4 PM |
| `16_20` | Evening | 4–8 PM |
| `20_24` | Night | 8 PM–12 AM |

To pick a spot's **best window** for a surfable day, take the daytime windows (`04_08` through `16_20`) and choose the one with the highest `shape`. Break ties with the size closest to what you want.

---

### 📈 Hourly Surf Forecast (one spot)

Get Spitcast's hourly surf forecast for a specific spot, starting at the requested date. Forecasts include wave height and shape quality.

**Endpoint Format:**  
`https://api.spitcast.com/api/spot_forecast/{spot_id}/{year}/{month}/{day}`

**Example:**  
`https://api.spitcast.com/api/spot_forecast/1/2025/3/14`

Returns ~15 days of hourly records (~200 KB). Filter on `date_local` for a single day.

| Field | Type | Meaning |
|---|---|---|
| `spot_id` | int | Spot ID |
| `timestamp`, `date_gmt`, `date_local` | | The hour (see [Conventions](#conventions)) |
| `shape` | number | Overall [shape](#shape-surf-quality) for the hour |
| `shape_list` | array | Each input's contribution: `{source, value, influence}`, where `source` is `swell`, `wind`, `tide` or `sandflow`, `value` is that input's shape, and `influence` is its weight |
| `size` | number | Wave height in meters |
| `size_ft` | number | Same, in feet |
| `size_list` | array | Height from each swell component: `{size_meters, shape}` |
| `is_dom` | bool | `true` when the forecast is driven by the dominant swell |
| `warnings` | string[] | Inputs that lacked data this hour. See [`warnings`](#warnings-forecast-confidence-not-hazards) |

---

### 🌊 Swell Forecast

NOAA WAVEWATCH III data, regionally parsed by county. Shows offshore swell forecasts.

**Endpoint Format:**  
`https://api.spitcast.com/api/buoy_ww3/{county_id}/{year}/{month}/{day}`

**Example:**  
`https://api.spitcast.com/api/buoy_ww3/1/2025/3/14`

Returns ~15 days of hourly records.

| Field | Type | Meaning |
|---|---|---|
| `county_id`, `timestamp`, `date_gmt` | | County and hour |
| `hst` | number | Combined significant wave height of all swells, meters |
| `dom` | object | Dominant swell: `{hs, tp, dir}` |
| `"0"` … `"5"` | object | Individual swell components: `{hs, tp, dir}`; all `null` when absent |

`hs` is significant height in meters, `tp` is peak period in seconds, and `dir` is the direction the swell comes from.

[About WAVEWATCH III](https://polar.ncep.noaa.gov/waves/wavewatch/)

---

### 💨 Wind Forecast

Wind forecast data sourced from NOAA's National Digital Forecast Database.

**Endpoint Format:**  
`https://api.spitcast.com/api/buoy_ndfd/{county_id}/{year}/{month}/{day}`

**Example:**  
`https://api.spitcast.com/api/buoy_ndfd/1/2025/3/14`

Returns ~15 days of hourly records.

| Field | Type | Meaning |
|---|---|---|
| `county_id`, `timestamp`, `date_gmt` | | County and hour |
| `wspd` | number | Sustained wind speed, mph |
| `wgust` | number | Gust speed, mph |
| `wdir` | number | Direction the wind blows **from**, degrees true |
| `qpf` | number | Quantitative Precipitation Forecast, passed through unchanged from NOAA's NDFD |
| `stubbed_wind` | bool | `true` when the hour's wind is filler rather than a real forecast (common on later days); treat as low confidence |
| `stubbed_rain` | bool | Same, for `qpf` |

When summarizing a day's wind direction, use a speed-weighted circular mean. A plain average of degrees is wrong near north (350° and 10° average to 180°).

#### Wind Normals

The county's all-time wind statistics. Use them to say whether a day is windier than usual.

**Endpoint Format:**  
`https://api.spitcast.com/api/buoy_ndfd_stats_2/{county_id}`

Returns one object: `count`, `wspd_avg`, `wspd_min`, `wspd_max` (mph), and `wdir_avg`, `wdir_min`, `wdir_max` (degrees).

[NDFD Info](https://graphical.weather.gov/)

---

### 🌊 Tide Forecast

Tide prediction data from NOAA's Tides & Currents.

**Endpoint Format:**  
`https://api.spitcast.com/api/buoy_tide/{county_id}/{year}/{month}/{day}`

**Example:**  
`https://api.spitcast.com/api/buoy_tide/1/2025/3/14`

Returns ~15 days of hourly predictions.

| Field | Type | Meaning |
|---|---|---|
| `county_id`, `timestamp`, `date_gmt` | | County and hour |
| `pr` | number | Predicted tide height in meters above **MLLW** (the datum NOAA uses). Negative means a minus tide |

The series is hourly, so highs and lows you derive from it (local maxima and minima) are accurate only to about an hour. They won't match NOAA's published times to the minute.

[NOAA Tides & Currents](https://tidesandcurrents.noaa.gov/)

---

### 🌡️ Current Water Temperature

Water temperature data from NOAA's National Data Buoy Center.

**Endpoint Format:**  
`https://api.spitcast.com/api/buoy_ndbc/{county_id}/{year}/{month}/{day}`

**Example:**  
`https://api.spitcast.com/api/buoy_ndbc/1/2025/3/14`

Returns one object, the latest reading: `wtmp` (water temperature, °C), `recorded_ndbc_id` (the NDBC buoy number), and `date_gmt` (time of the reading).

#### Monthly Water Temperature

Typical water temperature for each calendar month, from the county's NDBC buoy over recent complete years. Use it to say whether today's water is warmer or colder than usual.

**Endpoint Format:**  
`https://api.spitcast.com/api/buoy_ndbc_monthly_stats/{county_id}`

**Example:**  
`https://api.spitcast.com/api/buoy_ndbc_monthly_stats/1`

Returns up to 12 records, one per month. Months with no readings are left out.

| Field | Type | Meaning |
|---|---|---|
| `county_id`, `county_name` | | County |
| `month` | int | Calendar month, 1–12 |
| `wtmp_mean` | number | Mean water temperature, °C |
| `wtmp_p25`, `wtmp_p75` | number | 25th and 75th percentiles, °C. Half of readings fall between them |
| `count` | int | Readings behind the statistics |
| `ndbc_id` | int | The NDBC buoy number |
| `year_from`, `year_to` | int | The years the statistics cover |
| `years_covered` | int[] | Years that actually had readings for this month |
| `generated_at` | int | When the record was computed, epoch seconds |

[NDBC Info](https://www.ndbc.noaa.gov/)

---

### 🏖️ Monthly Sandflow

Each spot's typical sandflow [shape](#shape-surf-quality) for each calendar month, over recent complete years. Sandflow is one of the four forecast inputs; it reflects how rain and swell have moved sand at the spot, so it shows which months a spot's sandbars tend to be good.

**Endpoint Format:**  
`https://api.spitcast.com/api/buoy_sandflow_monthly_stats/{county_id}`

**Example:**  
`https://api.spitcast.com/api/buoy_sandflow_monthly_stats/1`

Returns up to 12 records, one per month. Months with no readings are left out.

| Field | Type | Meaning |
|---|---|---|
| `county_id`, `county_name` | | County |
| `month` | int | Calendar month, 1–12 |
| `spots` | object | Spot ID (as a string) → that month's typical sandflow [shape](#shape-surf-quality). Spots without sandflow data are left out |
| `one_year_qpf_mean`, `one_year_hst_mean` | number | Internal model inputs |
| `count`, `year_from`, `year_to`, `years_covered`, `generated_at` | | Same as [Monthly Water Temperature](#monthly-water-temperature) |

---

## Examples

Best daytime window for every spot on a day:

```bash
curl -s https://api.spitcast.com/api/spot_forecast_daily_by_day/2025/3/14 \
| jq 'map({spot_name, best: ([to_entries[]
      | select(.key | IN("04_08","08_12","12_16","16_20"))]
      | max_by(.value.shape))})'
```

---

## Terms of Use

1. **Use at your own risk**  
   Uptime isn't guaranteed, and the API structure may change from time to time.

2. **Forecasts aren’t perfect**  
   Surf forecasting is inherently uncertain. The model is under ongoing development to improve accuracy.

3. **Please give credit**  
   If you're using Spitcast data publicly, a simple attribution is appreciated.

4. **Don't use the Spitcast name**  
   If you're building something public-facing (like an app), please don’t name it Spitcast. Use your own branding and mention it’s powered by Spitcast.

5. **Share what you build**  
   I’d love to see how you use this data. Feel free to reach out or share your projects!

The documentation and OpenAPI spec in this repo are [MIT-licensed](LICENSE). Data served by the API is covered by the terms above.
