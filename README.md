REDLINE — Dubai Traffic Intelligence
DataVerse Competition Project | London South Bank University, Ajman

REDLINE is a traffic intelligence web application designed to analyse and visualise historical traffic incident data in Dubai. It transforms raw CSV records into interactive maps, analytical charts, risk rankings and statistics, making traffic data easier to explore and understand.
REDLINE is a historical data analysis prototype, not a live traffic-monitoring or accident-prediction system.

The problem
Large traffic datasets are difficult to interpret manually. Identifying areas with frequent reported incidents, comparing incident severity and understanding geographical and time-based patterns can be time-consuming.

REDLINE brings these records together in a single interactive dashboard to support more informed road-safety investigations.
Key features
- Interactive map: Explore incident locations, geographical zones and severity-weighted risk scores.
- Traffic analytics: Examine incident categories, severity distribution, hourly patterns and monthly trends.
- Risk scoring: Calculate custom scores for roads or geographical zones based on incident severity.
- Hotspot detection: Identify eligible locations with comparatively high scores.
- CSV management: Import, view, add, delete and export incident records.
- Interactive dashboard: Filter and explore the dataset through maps, charts and ranked tables.
How it works
```mermaid
flowchart TD
    A[Collect official data] --> B[Import CSV]
    B --> C[Process and normalise records]
    C --> D[Calculate risk scores]
    D --> E[Identify hotspots]
    E --> F[Visualise results]
```
Risk-scoring methodology
REDLINE uses a custom severity-weighted scoring formula:

R = 3C + 2M + L
Incident severity	Weight
Critical (C)	3
Medium (M)	2
Low (L)	1
Unclassified	0
Records with unknown severity remain unclassified rather than receiving an invented severity.

Incidents are grouped by road or available geographical location. Locations meeting the minimum record threshold are ranked by their scores, and the top 25% of eligible locations are flagged as potential hotspots. The dashboard version uses a minimum of three classified incidents per zone.

These scores reflect incident counts and severity within the selected dataset. They do not measure the probability of an accident or establish which road is objectively more dangerous.
Technologies
Original Java web application
Technology	Purpose
Java 17	Backend and data-processing logic
Spring Boot 3.4.1	Web framework and REST APIs
Maven	Build and dependency management
HTML, CSS, JavaScript	Frontend and interactions
Leaflet 1.9.4	Interactive maps
OpenStreetMap / Esri World Imagery	Road and satellite map layers
Chart.js 4.4.7	Charts and analytics
CSV	Incident data import and export
GitHub	Version control
Docker	Application packaging
Render	Cloud deployment
Standalone demonstration
A separate browser-based HTML, CSS and JavaScript demonstration was prepared for the competition. It embeds a historical data sample and performs its calculations in the browser, without requiring the Java backend.
Dataset
Source: Dubai Police traffic incident records, published through the Data.Dubai portal.

The importer is designed to process incident IDs, dates and times, incident categories, severity labels (when supplied), location information and geographical coordinates.

The standalone demonstration includes a subset of 4,368 unique historical incident records from the supplied dataset, covering August 2018 to December 2026. This is not the entire official dataset, and the displayed statistics apply only to the selected sample.

The original Java project may require a downloaded CSV to be imported before displaying incident statistics. Records with missing coordinates can be included in analytics but may not appear on the map.
Getting started
Run the original Java application
Requirements: Java 17 and Maven.

From the root directory of the original Spring Boot project (where its pom.xml is located), run:
mvn spring-boot:run
Open http://localhost:8080 unless the application is configured to use another port, then import a supported traffic incident CSV file.
Run the standalone demo
If you are using the standalone hosting version, open index.html in a modern web browser or upload it to a static web host. The embedded historical sample and core analytics work without the Java server. Online street-map tiles require an internet connection.
Limitations and future improvements
The current scoring model does not account for traffic volume, road length, distance travelled or reporting bias. Its results are intended to highlight areas for further investigation.

Potential improvements include:
- Integrating verified traffic datasets from other UAE emirates.
- Introducing a persistent database and secure authentication.
- Incorporating traffic-volume and road-segment information.
- Integrating verified live traffic feeds when suitable data is available.
- Evaluating statistical and machine-learning approaches.
Collaborators
Developed as a team project for the DataVerse Competition, representing London South Bank University, Ajman.
- Mohammed Yusha
- Waleed
- Farhan
- Dakshin
