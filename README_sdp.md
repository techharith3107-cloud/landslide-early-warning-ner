# AI based Early Warning and Landslide Risk Monitoring System in NER

Prototype for the course **26CS101 – Software Development Practices**
Sri Krishna College of Engineering and Technology, Department of Artificial Intelligence and Data Science (2026-2027).

## Project overview
An AI-based early warning and monitoring platform for landslide-prone areas of the North Eastern Region (NER) of India. This prototype covers the **Dima Hasao** and **Cachar** districts of Assam. It shows:

- Landslide risk heatmap (Safe / Be careful / Danger / Very dangerous zones)
- Terrain view with a pixel inspector for site-level risk
- Road connectivity status (open, at risk, likely blocked)
- Forecast timeline and alert authorisation queues for district officers

> Note: the prototype runs on **simulated data**. Live IMD, satellite, sensor and SMS gateway integration are planned for future versions.

## How to run
No installation is needed. Download or clone this repository and open `index.html` in any web browser.

## Technologies
HTML, CSS, JavaScript (front end); Machine Learning risk model (Python) described in the project report.

## Team
| Name | Register No. | Role |
|---|---|---|
| Harith | 26AD479 | Product Owner; ML risk prediction model |
| Pranaom | 26AD481 | Scrum Master; GIS dashboard |
| Sujith | 26AD415 | Backend and alert system |
| Fathrul Haq | 26AD478 | Field reporting and testing |

## Future enhancements
Live IoT soil moisture sensors, IMD weather APIs and satellite feeds, deep learning (CNN) models on satellite imagery, and more regional languages for alerts.
