
<img src="./frontend/src/assets/lowtrip_color.png" alt="lowtrip" width="400"/>

# a web app to compute travel CO2eq for different means of transport worldwide

The work presented here is independent and not-for-profit. This work has been carried out on a
voluntary basis.

The aim of this web app is to present precise carbon inventories per passenger for each mode of
transport and each journey. These results enable users to make informed choices in the context of
reducing their greenhouse gas emissions to mitigate climate change. To put these results into context, total net yearly
per-capita emissions should not exceed 2 tons CO2eq in 2050 to limit global warming below +2°C.

You can have a look at https://lowtrip.fr/.

# How the emissions are calculated?

To calculate CO2 equivalent emissions per person, we multiply the distance of a journey (km) by the corresponding emission factor (mass of CO2 equivalent per person per km) of a mean of transport. For a mutlistep journey, these emissions are summed over the different steps:

$$CO_2eq = \sum_{step} Distance(km) \times Emission \\: Factor(kgCO_2eq / km) $$

### Estimation of distances

| Mean of Transport | Distance |
| --- | --- |
| `Train` | OpenStreetMap network |
| `Car & Bus & eCar` | OpenStreetMap network |
| `Bike route` | OpenStreetMap network |
| `Plane` | Geodesic distance and average detour |
| `Ferry & Sailboat` | Approximation of shortest path |

### What do emission factors depend on?

| Mean of Transport | Variable |
| --- | --- |
| `Train` | Visited countries |
| `Bus` | - |
| `Car` | Number of passengers |
| `Electric car` | Visited countries & Number of passengers |
| `Bike route` | - |
| `Plane` | Distance of journey |
| `Ferry` | User-specified parameters |
| `Sailboat` | - ; improvements on the way |

Emissions factors consider usage (linked to the manufacture and use of energy to move the vehicle) as well as infrastructure and vehicle construction where these are significant. The table below summarizes the types of emissions taken into account by lowtrip. Empty cells mean that the related emissions did not contribute significantly to the result and are therefore excluded to facilitate understanding and readability for the user.

| Mean of Transport | Usage | Vehicle construction | Infrastruture construction |
| --- |  :---: |  :---: |  :---: |
| `Train` | :white_check_mark: |  | :white_check_mark: |
| `Car & Bus & eCar` | :white_check_mark: | :white_check_mark: |  |
| `Bike route` | | :white_check_mark: | Not found |
| `Plane` |  :white_check_mark: |  |  |
| `Ferry` |  :white_check_mark: | | Not found |
| `Sailboat` | :white_check_mark: | | Not found |

All assumptions, data and sources used are available in the [methodology](https://github.com/XavB64/lowtrip/blob/main/frontend/src/assets/lowtrip_methodology.pdf) document.

### Comparing flight estimates

For a one-way trip from Paris to Tokyo, Lowtrip estimates **1,592.95 kg CO₂e per
passenger** using the city coordinates below. The [flight calculation](backend/transport_plane.py)
selects the long-haul factors using the geodesic distance (9,735.66 km), then
applies a 7.6% detour. The adjusted distance is 10,475.57 km. Calculations use
the unrounded distance.

| Component | Calculation per passenger | kg CO₂e |
| --- | --- | ---: |
| Fuel combustion | 10,475.57 km × 0.0687 kg/km | 719.67 |
| Fuel production and transport | 10,475.57 km × 0.0143 kg/km | 149.80 |
| Holding before landing | Once per leg | 3.81 |
| Non-CO₂ effects | Combustion estimate × 1 | 719.67 |

The first three rows make up the fuel subtotal of 873.28 kg CO₂e. The last row
is a proxy for additional warming. It does not measure contrails on this flight.
The code uses a fixed multiplier without specifying a GWP time horizon.

When comparing with the [ICAO calculator](https://icec.icao.int/Home/FAQ),
start with the combustion row and the holding allowance. ICAO reports aircraft
engine CO₂ only. Check the airports, cabin class and direction of travel too.
Lowtrip uses the coordinates supplied for each leg and a distance band shared
by all cabin classes.

To reproduce the two entries returned by the backend, run
`python -m doctest ../README.md` from `backend/` with its dependencies installed.
Coordinates are in longitude, latitude order.

```pycon
>>> from transport_plane import compute_plane_trip
>>> paris = (2.3522, 48.8566)
>>> tokyo = (139.6917, 35.6895)
>>> step = compute_plane_trip(paris, tokyo, "MAIN_TRIP").step_data
>>> [(part.name, part.distance, part.kg_co2_eq) for part in step.emissions]
[('kerosene', 10476, 873.28), ('contrails', 10476, 719.67)]
>>> round(sum(part.kg_co2_eq for part in step.emissions), 2)
1592.95

```

# How to contribute ?
→ see CONTRIBUTING.md

# How to cite this work ?

*Bonnemaizon, Xavier, Ni, Clara, Gres, Paola & Pellas, Chiara. lowtrip (2024). https://lowtrip.fr*
