[![size_badge](https://img.shields.io/github/repo-size/gjohansson-ST/pysmhi?style=for-the-badge&cacheSeconds=3600)](https://github.com/gjohansson-ST/pysmhi) [![version_badge](https://img.shields.io/github/v/release/gjohansson-ST/pysmhi?label=Latest%20release&style=for-the-badge&cacheSeconds=3600)](https://github.com/gjohansson-ST/pysmhi/releases/latest) [![download_badge](https://img.shields.io/pypi/dm/pysmhi?style=for-the-badge&cacheSeconds=3600)](https://github.com/gjohansson-ST/pysmhi/releases/latest) ![GitHub Repo stars](https://img.shields.io/github/stars/gjohansson-ST/pysmhi?style=for-the-badge&cacheSeconds=3600) ![GitHub Issues or Pull Requests](https://img.shields.io/github/issues/gjohansson-ST/pysmhi?style=for-the-badge&cacheSeconds=3600) ![GitHub License](https://img.shields.io/github/license/gjohansson-ST/pysmhi?style=for-the-badge&cacheSeconds=3600) [![Made for Home Assistant](https://img.shields.io/badge/Made_for-Home%20Assistant-blue?style=for-the-badge&logo=homeassistant)](https://github.com/home-assistant) [![Discord](https://img.shields.io/discord/872446427664625664?style=for-the-badge&label=Discord&cacheSeconds=3600)](https://discord.gg/EG7cWFQMGW)

[![GitHub Sponsors](https://img.shields.io/badge/GitHub_Sponsors-Sponsor_me-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/gjohansson-ST) [![Ko-fi](https://img.shields.io/badge/Ko--fi-Support_me-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white)](https://ko-fi.com/gjohansson) [![Buy Me a Coffee](https://img.shields.io/badge/Buy_Me_a_Coffee-Support_me-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/gjohansson)

# pysmhi

python module for communicating with [SMHI](https://opendata.smhi.se/)

## Supported applications

- Daily weather forecast
- Hourly weather forecast
- Bi-daily weather forecast
- Daily fire risk
- Hourly fire risk
- Satellite fire detections near a location
- Weather warnings for a location
- Radar image and precipitation at a location
- Latest observations from the nearest weather station

## Code examples

### Get daily forecast

Retrieves the daily forecast for the specified location

```python
from pysmhi import SMHIForecast, SMHIPointForecast

async with aiohttp.ClientSession(loop=loop) as session:
    client = SMHIPointForecast("16.15035", "58.570784", session)
    daily_forecast = await client.async_get_daily_forecast()
    print(daily_forecast)
```

### Get fire detections

Retrieves the [satellite fire detections](https://opendata.smhi.se/satellite/firedetections/introduction)
near the specified location, newest first.

Only detections within `radius` km from the location during the last `days` days are
included. The defaults are 50 km and 7 days.

```python
import asyncio

import aiohttp

from pysmhi import SMHIFireDetections


async def main() -> None:
    async with aiohttp.ClientSession() as session:
        client = SMHIFireDetections("17.1413", "60.6749", session)
        detections = await client.async_get_fire_detections(radius=150, days=30)
        print(detections)


asyncio.run(main())
```

Result, showing the first detection:

```python
[
    {
        "id": "20261007-1",
        "observation_time": datetime(2026, 10, 7, 10, 31, 42, tzinfo=UTC),
        "longitude": 17.202057,
        "latitude": 60.60487,
        "distance": 8.46,
        "power": 2.1,
        "brightness_temperature": 329.2,
        "brightness_temperature_celsius": 56,
        "confidence": SMHIFireDetectionConfidence.NOMINAL,
        "anomaly": SMHIFireDetectionAnomaly.NONE,
        "platform_name": "NOAA-20",
    },
    ...,
]
```

The observation time is converted from Swedish time to UTC. The `anomaly` tells if the
detection is at a known persistent heat source, e.g. a gas flare or a solar panel.

### Get warnings

Retrieves the [impact based weather warnings](https://opendata.smhi.se/warnings/introduction)
for the specified location.

A warning is included if any of its warning areas covers the location, and only the
warning areas covering the location are returned. Warning areas drawn as lines, e.g.
along a coast or a watercourse, are not included.

```python
import asyncio

import aiohttp

from pysmhi import SMHIPublicWarnings


async def main() -> None:
    async with aiohttp.ClientSession() as session:
        client = SMHIPublicWarnings("13.0038", "55.605", session)
        warnings = await client.async_get_warnings()
        print(warnings)


asyncio.run(main())
```

Texts are in Swedish by default. Use `language="en"` for English, which falls back to
Swedish for texts SMHI only provides in Swedish, e.g. some area names.

```python
client = SMHIPublicWarnings("13.0038", "55.605", session, language="en")
```

Result, with the descriptions shortened:

```python
[
    {
        "id": 3122,
        "event_code": SMHIWarningEvents.WATER_SHORTAGE,
        "event": "Risk för vattenbrist",
        "classification": "HYD",
        "probability_normal": True,
        "area_name": None,
        "warning_areas": [
            {
                "id": 9873,
                "area_name": "Skåne län",
                "approximate_start": datetime(2026, 4, 20, 22, 0, tzinfo=UTC),
                "approximate_end": None,
                "published": datetime(2026, 8, 11, 12, 16, 48, 421000, tzinfo=UTC),
                "probability_normal": True,
                "warning_level": SMHIWarningClassifications.MESSAGE,
                "event_description": (
                    SMHIWarningEventDescription.WATERCOURSES_GROUNDWATER_MINOR_MAJOR
                ),
                "affected_areas": ["Skåne län"],
                "descriptions": {
                    SMHIWarningDescription.INCIDENT: "Låga grundvattennivåer. ...",
                    SMHIWarningDescription.AFFECT: "...",
                },
            }
        ],
        "descriptions": {},
    }
]
```

### Get radar

Retrieves the latest [radar](https://opendata.smhi.se/radar/introduction) image of
Sweden, updated every 5 minutes, and the precipitation at the specified location.

The reflectivity (`dbz`) at the location is read from the radar image and converted to
precipitation in mm/h. Reflectivities below 5 dBZ are not counted as precipitation.

```python
import asyncio

import aiohttp

from pysmhi import SMHIRadarImage


async def main() -> None:
    async with aiohttp.ClientSession() as session:
        client = SMHIRadarImage("17.92", "63.81", session)
        radar = await client.async_get_radar()
        print(radar)
        image = await client.async_get_image()  # PNG image on a map as bytes


asyncio.run(main())
```

Result:

```python
{
    "valid_time": datetime(2026, 10, 21, 18, 55, tzinfo=UTC),
    "image_url": "https://opendata-download-radar.smhi.se/api/version/latest/area/sweden/product/comp/latest.png",
    "dbz": 48.8,
    "precipitation": 52.4,
}
```

The `dbz` is -30, the bottom of the scale, if there is no echo, and the precipitation is
then 0. Both are `None` if there is no radar data at the location, e.g. outside Sweden.

The radar image from SMHI only contains the radar echoes, so `async_get_image()` returns
it on a background map of Sweden with the location marked by a red dot. The map is
drawn from [Natural Earth](https://www.naturalearthdata.com/) (public domain) by
`script/generate_radar_basemap.py`. The `image_url` is the radar image without a map.

### Get observations

Retrieves the [observations](https://opendata.smhi.se/metobs/introduction) during the
latest hour of the given parameters from a weather station. By default the station
nearest the specified location, which had a temperature observation during the latest
hour, is used.

The API serves one parameter per request, so the parameters are requested in parallel.
Parameters without an observation, e.g. as the station doesn't observe them, are `None`.

```python
import asyncio

import aiohttp

from pysmhi import SMHIObservationParameter, SMHIPointObservations


async def main() -> None:
    async with aiohttp.ClientSession() as session:
        client = SMHIPointObservations("13.0038", "55.605", session)
        observations = await client.async_get_observations(
            [
                SMHIObservationParameter.TEMPERATURE,
                SMHIObservationParameter.WIND_SPEED,
                SMHIObservationParameter.PRESENT_WEATHER,
            ]
        )
        print(observations)


asyncio.run(main())
```

Result:

```python
{
    "station_id": "52350",
    "station_name": "Malmö A",
    "longitude": 13.0708,
    "latitude": 55.5715,
    "height": 19.757,
    "distance": 5.62,
    "observations": {
        SMHIObservationParameter.TEMPERATURE: {
            "value": 12.574771,
            "time": datetime(2026, 10, 21, 20, 37, tzinfo=UTC),
            "quality": SMHIObservationQuality.GREEN,
        },
        SMHIObservationParameter.WIND_SPEED: {
            "value": 2.713146,
            "time": datetime(2026, 10, 21, 20, 37, tzinfo=UTC),
            "quality": SMHIObservationQuality.GREEN,
        },
        SMHIObservationParameter.PRESENT_WEATHER: {
            "value": 100.0,
            "time": datetime(2026, 10, 21, 20, 0, tzinfo=UTC),
            "quality": SMHIObservationQuality.GREEN,
            "weather": SMHIPresentWeather.NO_SIGNIFICANT_WEATHER,
        },
    },
}
```

To use another station, e.g. one observing more parameters, list the stations nearest
the location and give the id or name of a station. With an id, only the parameters are
requested.

```python
stations = await client.async_get_stations()
# [{"station_id": "52350", "station_name": "Malmö A", ..., "distance": 5.62}, ...]
parameters = [SMHIObservationParameter.TEMPERATURE]
observations = await client.async_get_observations(parameters, "52350")
observations = await client.async_get_observations(parameters, "Malmö A")
```

The parameters are humidity and present weather, observed every hour, and temperature,
precipitation, wind speed, wind direction, visibility and snow depth, observed every
minute. The latest observation is given for each parameter.

The quality is green if the observation is checked and approved, and yellow if it's
suspect, aggregated or not checked.

The present weather is a code, which is also given as `weather`, e.g.
`SMHIPresentWeather.RAIN` for code 123 and `SMHIPresentWeather.LIGHT_RAIN` for code 161.

Credits to [@helto4real](https://github.com/helto4real) for making the original smhi api package used for Home Assistant to connect to SMHI weather services which this is based upon.
