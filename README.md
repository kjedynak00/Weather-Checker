# 🌦️ Weather Checker

Small Python script that shows the current weather for a few Polish cities.  
Data comes from the public API of IMGW (Polish Institute of Meteorology and Water Management) and is printed as a table in the terminal.

```
+----------+-----------------+-------------+-----------+
| Miasto   | Godzina pomiaru | Temperatura | Ciśnienie |
+----------+-----------------+-------------+-----------+
| Katowice | 14              | 3.1         | 1018.2    |
| ...      |                 |             |           |
+----------+-----------------+-------------+-----------+
```

## Run

```bash
pip install requests terminaltables
python weather.py
```

Change the cities in `CITIES_LIST` at the top of `weather.py`.

---
*An early learning project (2022), kept as an archive.*
