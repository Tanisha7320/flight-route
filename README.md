# Flight Route Planner

This repository contains [frontier_airport_routes.csv](frontier_airport_routes.csv), a dataset of 9,418 directional airport routes. Use it to look up routes by origin and destination, see which routes are nonstop, and identify the airports where a connection is listed.

## Find a route

1. Open the CSV in a spreadsheet app or load it with a CSV reader.
2. Filter `origin_airport_code` to your departure airport and `destination_airport_code` to your arrival airport.
3. Use `stops` to select nonstop routes (`0`) or routes with one or two connections. For connecting routes, read the layover airport codes in order.

For example, the CSV lists a one-stop route from Aguascalientes (`AGU`) to Atlanta (`ATL`) via Los Angeles (`LAX`). For a return trip, swap the origin and destination filters.

## CSV columns

| Column | Description |
| --- | --- |
| `origin_airport_code` | Departure airport code |
| `origin_city` | Departure city |
| `origin_country_or_territory` | Departure country or territory |
| `destination_airport_code` | Arrival airport code |
| `destination_city` | Arrival city |
| `destination_country_or_territory` | Arrival country or territory |
| `route_type` | Route classification recorded in the dataset, either `domestic` or `international` |
| `stops` | Number of intermediate stops, from 0 to 2 |
| `layover_1_airport_code` | First connection airport, blank for nonstop routes |
| `layover_2_airport_code` | Second connection airport, blank for routes with fewer than two stops |

The CSV has no travel dates, schedules, fares, or seat availability. Check the airline for service on your travel dates.
