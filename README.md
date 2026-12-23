# PuroAqua color monitor

OpenCV webcam prototype that matches sample colors to reference levels and logs events in MySQL.

[Silver.py](Silver.py) samples the center quarter of each frame along each axis, averages the pixels and converts OpenCV's BGR ordering to RGB. It chooses the nearest of five reference colors by Euclidean distance. Distances above 15 produce an unknown result.

For example, RGB `(0, 71, 119)` matches Regal Blue at level 4. The levels describe reference colors. Lighting and camera settings affect the match, and the prototype has no calibration for chemical concentration.

## Run locally

Use Python 3.11 with a webcam, a desktop display and a local MySQL instance. Create the event table in MySQL first.

~~~sql
CREATE DATABASE IF NOT EXISTS water_quality;
USE water_quality;
CREATE TABLE IF NOT EXISTS silver_ion_events (
    event_time DATETIME NOT NULL,
    alert_level INT NOT NULL
);
~~~

Set `DB_USERNAME` and `DB_PASSWORD` in your terminal environment for the local MySQL account. In an activated virtual environment run the following.

~~~sh
python -m pip install opencv-python numpy mysql-connector-python
python Silver.py
~~~

Place a reference swatch inside the green rectangle. Each recognized frame logs a timestamp and level. Press **Q** to exit. Inspect the latest matches with `SELECT * FROM silver_ion_events ORDER BY event_time DESC LIMIT 5;`.
