# What is different from esp32flight

This flight tracker runs a changed version of [esp32flight](https://github.com/theqkash/esp32flight) 0.4.7 by Łukasz Nowak (MIT license), on a Waveshare ESP32-S3-Touch-LCD-7B (7 inch, 1024 x 600).
This page lists what was added or changed, up to **version 86** (January 2, 2027). Everything not named here comes from esp32flight.

These changes are not made or supported by esp32flight's author.

How to use it: **[user manual](https://arqane.github.io/flight-tracker-updates/manual/)**

## Home screen
- A home screen with two apps, Flight tracker and Weather station
- One Wi-Fi page for both apps. It remembers up to six networks and joins whichever is in range
- All device settings in one place: General, Screen, Location, Flights, Integrations, System
- A power button in every title bar that turns the screen off; the first touch turns it on again

## Radar
- The tracker opens on the radar. A menu replaces the button that stepped through the views
- Nothing is selected until you tap an aircraft, and the screen no longer steps from flight to flight by itself
- Labels like an air traffic controller's: flight, height, climbing or descending, speed and type. They do not overlap, their lines do not cross, and they stay in place on a busy radar
- Up to 200 aircraft at once, the nearest ones, and ranges up to 250 nautical miles
- An aircraft that sends no height shows "---" instead of 0 feet
- The path of the selected flight, from takeoff when it is known
- Pinch to zoom, and a sharper map
- Smooth movement: aircraft glide between updates, on the radar and the screensaver (off at first)
- The line at the top always shows the number of aircraft and the radius in full, also with a long place name
- Small symbol buttons for map, filter and labels, and a target button that goes back to your own location

## Maps
- A new simple map with major roads, towns and public airports, which works without the internet (United States and nearby). Private airstrips and heliports can be switched on
- Four FAA charts for the United States: pilot chart, city chart, instrument low and instrument high
- A bar that shows the progress while a map loads
- Rain drawn fainter, with a slider for its strength
- Temporary flight restrictions from the FAA (off at first; the list is not complete)

## Finding and following flights
- One filter menu on the radar, which works at once: groups such as commercial, private, military and helicopters, 15 kinds of aircraft, model, airline, height and airport
- A filter uses all 200 places, so it shows more of what you chose, from farther away
- A note on the radar names every filter that is on; one tap shows everything again
- The route map zooms to the whole route, uses the map chosen for the radar and shows its progress
- More routes found, and a reason when there is none: a private or charter flight, a flight that is not in the free lists, or a list that is not answering at the moment
- One missed answer no longer hides the routes of all flights
- A listed route is shown only if the aircraft can be on it. A low flight must be near one of the route's airports
- Following a single flight works when it is far away, also by the number on the ticket

## Location
- Choose any airport by code, name or city
- Visit another place, and come back with the target button
- A new location or search radius works without a restart
- The tracker starts on its last known place at once

## Weather station (new)
- Works with Ambient Weather stations, by public link or with your own keys
- Main screen with temperature, wind, humidity, pressure, rain, sun, lightning and indoor readings, in colors that follow the temperature
- Records its own history, with graphs for a day, week, month or year
- With your own keys, fetches the past year from Ambient Weather by itself, newest days first, and fills in times when the tracker was off
- A forecast for the coming days, and a large one by the hour with sun, moon and UV level
- The weather line on the radar can show the station or the tracker's location

## Screensaver
- The sky map uses the map chosen for the radar, at full resolution
- On the sky map, a popup shows one aircraft after another, another one every 10 seconds. Tap an aircraft to keep it; the plus sign opens its flight details
- A weather screensaver with the date, the temperature now, today from midnight to midnight with a mark at the time now, and five days, with the chance of rain. It uses your weather station, or the forecast alone. It replaces the retro radar screensaver; the retro radar view is still in the view menu
- A third screensaver with the map and the weather side by side. The weather can be on the left or right, with today's graph or the next three days
- Two small symbol buttons: one for the next screensaver, one to turn the screen off

## Updates
- "Check for update" in Device settings. Nothing is looked up or installed by itself
- Every update is signed and checked before it is used
- A new version that does not work is taken back by itself
- "Allow OTA updates", for installing a file by hand, turns itself off after 12 hours
- Remote help: built in, but switched off and hidden unless it is set up on the tracker's own Wi-Fi. Then it works only while the switch on the tracker is on, for two hours at most

## Under the hood
- Aircraft positions about every 8 seconds; route and airline lookups no longer hold them up
- The second source of aircraft positions is asked only when the first one does not answer
- A data service that does not answer is rested instead of asked again and again
- Careful use of memory, so that the maps, the weather and the radar fit side by side

## Published versions
| Version | Date | New |
|---|---|---|
| 86 | January 2, 2027 | A third screensaver with map and weather side by side, a popup that goes from aircraft to aircraft, today's weather from midnight to midnight, up to 200 aircraft |
| 78 | December 29, 2026 | Labels no longer blink when many aircraft are shown |
| 77 | December 29, 2026 | Airline flights no longer wrongly say "No published route", long ranges with up to 150 aircraft, fewer wrong routes near airports |
| 73 | December 28, 2026 | Weather screensaver with the date, the next 24 hours and five days |
| 70 | December 27, 2026 | Past weather: the graphs fill with the past year (needs both Ambient Weather keys) |
| 69 | December 27, 2026 | Location and radius without a restart, following a single flight, target button |
| 64 | December 27, 2026 | City and instrument charts, model and airline filters, flight restrictions, smooth movement, steadier labels |
| 50 | December 24, 2026 | The first version that can be updated over the internet |

## Where the data comes from
adsb.fi, adsb.lol, OpenSky Network, VRS standing data, adsbdb, planespotters.net, OpenStreetMap contributors, US Census, Natural Earth, OurAirports, Federal Aviation Administration, RainViewer, Open-Meteo and Ambient Weather.

**Not for navigation.** Aircraft can be missing, late or in the wrong place on the map.
