# Indian-Tectonic-Boundary
Extraction and visualization of Indian tectonic plate boundary regions from the global Bird (2003) tectonic plate boundary dataset using Python.

## Overview

This project focuses on extracting tectonic plate boundary points corresponding to the Indian region from the global tectonic plate boundary dataset proposed by Bird (2003). The extracted regional tectonic framework can be used for:

* Seismotectonic investigations
* Earthquake spatial analysis
* Plate interaction studies
* GIS-based tectonic visualization
* Regional seismicity assessment

The workflow includes data preprocessing, spatial filtering using geographical coordinates, visualization of global and regional tectonic plate boundaries, and export of the extracted Indian tectonic boundary dataset.

---

# Global Tectonic Plate Framework

<img width="2101" height="1024" alt="World tectonic plates" src="https://github.com/user-attachments/assets/5b48046e-e844-4d2f-afce-f892b842e3d8" />


*Figure: Global tectonic plate boundaries based on Bird (2003).*

---

# Research Background

The Indian tectonic plate interacts with several major tectonic systems including:

* Eurasian Plate
* Arabian Plate
* Burma Plate
* Sunda Plate
* Australian Plate

These interactions significantly influence regional seismicity and tectonic deformation patterns across South Asia and surrounding regions.

This project extracts the tectonic plate boundary region covering the Indian subcontinent and adjacent tectonic domains using geographical filtering techniques.

---

# Study Region

The geographical region considered in this project is bounded by:

| Parameter         | Value |
| ----------------- | ----- |
| Minimum Longitude | 52°   |
| Maximum Longitude | 100°  |
| Minimum Latitude  | -10°  |
| Maximum Latitude  | 38°   |

<img width="1181" height="862" alt="Indian tectonic Boundary" src="https://github.com/user-attachments/assets/404aaae8-e105-4a47-938f-2109df08d801" />

---

# Workflow

## Step 1 — Import Global Tectonic Plate Dataset

The global tectonic plate boundary dataset developed by Bird (2003) is imported into Python using Pandas.

## Step 2 — Visualize Global Plate Boundaries

Spatial visualization of worldwide tectonic boundaries is performed using Matplotlib.

## Step 3 — Define Indian Region Boundary

A rectangular geographical boundary is defined using latitude and longitude constraints.

## Step 4 — Extract Regional Tectonic Boundaries

The global dataset is filtered to retain only the tectonic boundary points falling within the Indian region.

## Step 5 — Export Filtered Dataset

The extracted Indian tectonic boundary dataset is exported as a CSV file for future analysis.

---

# Technologies Used

* Python
* Pandas
* Matplotlib
* Jupyter Notebook

---

# Required Libraries

Create a `requirements.txt` file with the following contents:

```txt
pandas
matplotlib
jupyter
```

---

# Applications

This extracted tectonic boundary dataset can be used for:

* Earthquake correlation studies
* Seismic hazard analysis
* Plate boundary interaction studies
* GIS mapping applications
* Regional tectonic characterization
* Seismotectonic modeling

---

# References

1. Bird, P. (2003). *An updated digital model of plate boundaries*. Geochemistry Geophysics Geosystems, 4(3), 1–52.

2. Yarramsetty, B. B., & Kavitha, B. (2025). *Statistical Study on Seismicity of the Indian Tectonic Plate Interactions*. Disaster Advances, 10(18), 12.

DOI: [https://doi.org/10.25303/1810da012021](https://doi.org/10.25303/1810da012021)

---

# Citation

If you use this project in your research, please cite:

```bibtex
@article{yarramsetty2025seismicity,
  title={Statistical Study on Seismicity of the Indian Tectonic Plate Interactions},
  author={Yarramsetty, Bala Balaji B and Kavitha, B},
  journal={Disaster Advances},
  volume={10},
  number={18},
  pages={12},
  year={2025},
  doi={10.25303/1810da012021}
}
```

---

# Author

**Bala Balaji Yarramsetty**

Department of Civil Engineering
National Institute of Technology Warangal
India
