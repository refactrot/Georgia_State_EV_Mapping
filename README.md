# Where Should Georgia Add EV Chargers?

<details open>
<summary>Georgia charging infrastructure map</summary>

<p align="center">
  <img src="assets/infra.png" alt="Georgia map with station markers concentrated around Atlanta and spread across counties and major roads" width="650">
</p>

</details>

<p align="center">
  <a href="https://doi.org/10.1145/3678717.3700828"><strong>Read the full paper</strong></a>
</p>

**GISCUP 2024 Finalist** (Team Sphere)

Compare the concentration of sites around Atlanta with the spacing across the rest of Georgia. A statewide charging plan has to account for both patterns. This project uses OpenStreetMap destinations, parking and fuel locations, and county demographics to propose where Georgia could add chargers and how many outlets each station could have.

## Optimizationi and Diversity
| Planning decision | How the project handles it |
| --- | --- |
| **Where could a charger go?** | DBSCAN identifies clusters of destinations and vehicle-related locations, then each cluster center is moved to a nearby parking or fuel site. |
| **Which counties need more attention?** | Ray casting checks which counties contain candidate sites, as well as population density and median income help prioritize a second round of clustering for broader coverage. |
| **How many outlets should a site have?** | The model uses the local concentration of vehicle-related locations as a proxy for activity with capacity that grows on a logarithmic scale (capped at 14 outlets per station). |

The [research notebook](main.ipynb) traces those decisions from the input CSVs to a GeoPackage of proposed sites and outlet counts. Running the original notebook end to end requires fixes to paths, dependencies, and code.

## Paper and venue

Victoria Zhang. 2024. **Optimal Deployment of Electric Vehicles Charging Network Using Point Clustering and Ray Casting.** In *Proceedings of the 32nd ACM International Conference on Advances in Geographic Information Systems (SIGSPATIAL '24)*, October 29-November 1, 2024, Atlanta, Georgia, USA. Association for Computing Machinery, New York, NY, USA, pp. 737-740. [DOI 10.1145/3678717.3700828](https://doi.org/10.1145/3678717.3700828)

<details>
<summary>Copy BibTeX</summary>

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

</details>
