+++
title = 'Work Experience'
# date = 2024-03-11T17:27:04+05:30
description = "  "
summary = "  "
draft = false
weight = 102
+++

## Scientist I - AI Labs
{{< rawhtml >}}
<p style="text-align:left;"> 
    <em><strong>CropIn Technology Solutions Pvt. Ltd.</strong></em>
<span style="float:right;">
    Apr 2026 - Ongoing
    </span>
</p>
<p style="text-align:left;"> 
    <em>Associate Scientist - AI Labs</em>
<span style="float:right;">
    Apr 2024 - Mar 2026
    </span>
</p>
{{< /rawhtml >}}

> * **LUT Automation (built from scratch)**: Cut client onboarding from 1–4 weeks to under 6 hours.
>   * Built a Python and Google Earth Engine (GEE) pipeline, served as a Streamlit app on a VM, that turns a client's field GeoJSON into production-ready crop health and growth-stage lookup tables (LUTs) and deploys them directly to production.
>   * Automated quality checks, including geometry validation, NDVI curve validation (FWHM) and sowing detection behind a Streamlit interface, so product and customer success teams can onboard new clients, crops and geographies themselves.
>   * Onboarded 3 clients across 10 crop–variety combinations to date; refined the design with agronomy, product and field visits.
> * **Yestech Yield model**: Spearheaded end-to-end model development cycle — from data sourcing and structuring to deploying a robust yield prediction model, tailored and delivered for client needs and scaled for a ~100,000 km<sup>2</sup> region.
> * **MLOps Platform**: Set up a self-hosted MLflow tracking server on GCP (SQLite backend, GCS artifact store) for experiment metrics, parameters and model artifacts, serving as the shared MLOps platform for the 8-person AI team.
> * **OptiSAR**: Implemented and evaluated a published Sentinel-1/2 fusion model for reconstructing cloud-covered imagery, reducing plot-level NDVI error by up to 53% and keeping 4-week NDVI forecast error to 0.028 (vs. 0.112 baseline) across Uttar Pradesh and Gujarat.
> * **TESSERA Embeddings**: Evaluated satellite foundation-model embeddings for crop-type classification; trained a downstream classifier reaching 85% accuracy across 4 classes.
> * **Crop Intelligence Models**: Led end-to-end development, R&D, deployment, debugging, and optimization of three production crop models, scaling them to new crop–variety–region combinations and ensuring scalable and reliable client delivery, with: \
>   * **Phenology (GDD Stages) Model**: Added 150 crop–variety–region growth-stage LUTs (+140% coverage) by optimizing crop-growth simulations and integrating IBM weather data.
>   * **Crop Health Model**: Added 120 crop–variety–region health LUTs (+46%) built from Sentinel-2 and Planet imagery, delivering reliable season-long monitoring.
>   * **Disease Early Warning System (DEWS)**: Independently debugged, optimized, deployed, and streamlined the codebase — enhancing operational efficiency and adding 40 new weather-driven disease models across crop–variety combinations (+40%).
> * **2× Impact Award Recipient (Q1 & Q4 FY25-26)** – Individually recognized (first in July 2025) for exceptional contributions that enhanced team collaboration, operational efficiency, and overall workplace impact.
> * **Winner, Ag-celerate 2024 Hackathon**: Secured 1st place among ~10 teams by developing and implementing a leaf disease detection ML model for hybrid datasets with my team, achieving 93% classification accuracy.

***

## Project Associate
{{< rawhtml >}}
<p style="text-align:left;"> 
    <em><strong>Indian Institute of Science (IISc)</strong></em>
<span style="float:right;">
    Mar 2023 - Sep 2023
    </span>
</p>
{{< /rawhtml >}}

> * **Energy-efficient Execution of Large Language Models** \
>    *Under the supervision of Dr. Sumit K. Mandal (IISc)*
> * **First author, HALO ([IEEE JETCAS 2024](https://doi.org/10.1109/JETCAS.2024.3427421))**: Proposed a heterogeneous (IMC and CMOS) 2.5D chiplet-based architecture to accelerate LLM inference at the edge, along with a communication-aware mapping technique for chiplet placement that minimizes communication energy and latency
> * Achieved, in simulation, up to 972× latency reduction and 1600× energy efficiency improvement over GPU-based edge devices

***

## Software Engineer Intern
{{< rawhtml >}}
<p style="text-align:left;"> 
    <em><strong>International Telecommunication Union (ITU, Switzerland)</strong></em>
<span style="float:right;">
    Oct 2022 - Mar 2023
    </span>
</p>
{{< /rawhtml >}}

> * **Development of an NLP BERT based solution for correspondences classification** \
>    *Under the supervision of Olivier Chuzel (ITU)*
>   * Fine-tuned a BERT classifier to categorize incoming member-state correspondence into 15+ categories (80K records), reaching 92% accuracy after building the cleaning and preprocessing pipeline; handed off as a prototype
> * **Modernizing the existing legacy code from Fortran 77 to C++** \
>   *Under the supervision of Veronica Roman (ITU)*
>   * Developing a software tool for the calculation of the optimal ellipse which encompasses a set of test points, applied to the generation of gain contours covering a required service area defined by a set of earth station locations from a satellite antenna in geostationary orbit
