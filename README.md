# Planning Georgia’s EV Charging Network

<details open>
<summary>Georgia charging infrastructure map</summary>

<p align="center">
  <img src="assets/infra.png" alt="Map of Georgia showing charging station locations, county boundaries, and major roads" width="650">
</p>

</details>

<p align="center">
  <a href="https://doi.org/10.1145/3678717.3700828"><strong>Read the full paper</strong></a>
</p>

**GISCUP 2024 Finalist** · Team Sphere · ACM SIGSPATIAL 2024

Where should Georgia add EV chargers, and how many outlets should each site have? This project combines OpenStreetMap points of interest with county-level population density and median income to propose charging locations near everyday destinations and improve coverage in underserved counties.

## How it works

1. **Find candidate sites.** Cluster destinations and vehicle-related points of interest with DBSCAN, then snap cluster centers to nearby parking or fuel locations.
2. **Improve county coverage.** Use ray casting to assign candidate sites to counties and identify gaps. County-level clustering and socioeconomic thresholds guide additional placements.
3. **Size and export stations.** Use local point density to estimate capacity on a logarithmic scale, with a cap of 14 outlets per station. Export station IDs, coordinates, and capacities to a GeoPackage.

## Explore the repository

- [main.ipynb](main.ipynb) outlines the workflow, from loading the statewide data to exporting proposed charging sites.
- [pointCluster.py](pointCluster.py) handles clustering and site matching, [placesGeometry.py](placesGeometry.py) handles county geometry and coverage, and [toGeoPackage.py](toGeoPackage.py) writes the spatial output.
- The input CSVs contain [Georgia destinations](georgia_pois.csv), [vehicle-related locations](vehicle_hotspot_pois.csv), [county geometries](places_coords.csv), [population density](county_pop_dens.csv), and [median income](county_inc.csv).

The notebook is the original research prototype. The current checkout needs updates to its file paths, dependencies, and notebook execution before it can run end to end.

## Publication and citation

Victoria Zhang. 2024. Optimal Deployment of Electric Vehicles Charging Network Using Point Clustering and Ray Casting. In *Proceedings of the 32nd ACM International Conference on Advances in Geographic Information Systems (SIGSPATIAL ’24)*, October 29–November 1, 2024, Atlanta, Georgia, USA. Association for Computing Machinery, New York, NY, USA, 737–740. [https://doi.org/10.1145/3678717.3700828](https://doi.org/10.1145/3678717.3700828)

```bibtex
@inproceedings{zhang2024evcharging,
  author    = {Zhang, Victoria},
  title     = {Optimal Deployment of Electric Vehicles Charging Network Using Point Clustering and Ray Casting},
  booktitle = {Proceedings of the 32nd ACM International Conference on Advances in Geographic Information Systems},
  series    = {SIGSPATIAL '24},
  year      = {2024},
  pages     = {737--740},
  publisher = {Association for Computing Machinery},
  location  = {Atlanta, GA, USA},
  doi       = {10.1145/3678717.3700828}
}
```
