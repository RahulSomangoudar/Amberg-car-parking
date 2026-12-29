# Amberg parking data | Team S

**Start here.** Extract the whole ZIP. Open `Team_S_Data_Check.ipynb` in Jupyter or VS Code and run the first two code cells. You only need Python and pandas. The tables use UTF-8 with a BOM and a semicolon delimiter.

## Where the numbers came from

[Stadtverwaltung Amberg, response of 10 November 2025, request 352430](https://fragdenstaat.de/anfrage/anfrage-daten-aus-dem-parkleitsystem/) provides 15-minute counts of occupied spaces for two parking lots (ACC and Kino) and one parking deck (Kräuterwiese). The city says it operates only these three sites. Team S should confirm that the instructor accepts this smaller dataset and AI-assisted conversion before using it for submission. This is a public alternative to the assigned OTH export.

| File | What to use it for |
| --- | --- |
| data/Amberg_Occupancy.csv | 298,080 time slots from 1 January 2023 to 31 October 2025. Each site has 99,360 rows. |
| data/Amberg_Locations.csv | Approximate map points in decimal degrees, with per-site sources. Match with Garage. |
| sources/City_files.csv | Links to all nine city documents, page counts, dates and basic extraction checks. |
| sources/Capacity_snapshot_2024-01-30.csv | A single [city dashboard image on slide 18](https://www.bihk.de/fileadmin/eigene_dateien/bihk/PDF/IHK_Webinar_20240131.pdf#page=18) shows nine sites at 08:56. Use it for context only. |

## How to read the main file

- **Garage** comes from the title of each document. The city labels every record `Belegung` (occupancy).
- **Zeitstempel** is the local date and time in year-month-day order. Use it for the shopping hour and local calendar date.
- **Aktuell** is the city's `Wert` column renamed for this exercise. It counts occupied spaces. A blank is an unknown value. A zero is a reported zero.
- **UTC_inferred** is a calculated time assuming Europe/Berlin. It preserves the order of the repeated autumn hour. Sort within each site by this field before measuring changes.
- **SourceFile** and **SourcePage** point to the original document and page, starting at page 1. For example, the first ACC reading is 10 on page 1 of the 2023 ACC file.

## How to verify the conversion

The conversion read each PDF as positioned text with Poppler's pdftotext -layout. An independent PyMuPDF extraction matched the word sequence on all 6,627 pages. The converter separated rows by page, checked the headings and record type, parsed month/day/year and time, and kept blank counts. It checked the local times against a 15-minute Europe/Berlin calendar for each site and year before adding the inferred UTC field. No missing value was imputed and no extreme count was reduced.

There are 297,960 numerical readings and 120 blank counts (40 per site). Local clock changes cause 36 repeated site and time pairs beyond their first appearances. The site and inferred UTC pairs are unique. Each local day usually has 96 readings, with 92 or 100 on clock-change days.

## What the data can answer

1. **Traffic.** A change from 10 to 13 occupied spaces means three more occupied spaces. It could reflect three arrivals or eight arrivals and five departures. Use the term *net change* and avoid comparing across missing counts. These totals cannot identify an individual vehicle or establish a week-long or month-long stay.
2. **Shopping.** Compare typical occupancy by weekday and hour within each site over comparable shopping hours. Treat partial years consistently. An opening-hours source would help define shopping times.
3. **Location and capacity.** Coordinates are approximate reference points. They do not define sensor boundaries, entrance locations or walking routes. Kino and Kräuterwiese use Mapcarta with [© OpenStreetMap contributors, ODbL](https://www.openstreetmap.org/copyright). The ACC point covers part of the parking area.

The January dashboard shows a total of 99 spaces at Kino, while some 2024 readings exceed 99. The column AboveJan2024Reference in the source list counts readings exceeding each site's one-time total. The difference may reflect changes in coverage or measurement. Verify comparable historical capacities before estimating free spaces, occupancy rates or oversupply.

## AI use and instructor approval

ChatGPT located the public records, converted and checked the tables, collected approximate locations, transcribed the dashboard snapshot and drafted these notes and the practice notebook on 26 December 2026. The prompt was “lets try to find our own data sets”. The city supplied the occupancy observations. Document any help you retain in the relevant section or code lines, keep your own verification notes and follow the course declaration. This package is for practice and source checking.

Suggested question for the instructor

> May Team S use the [City of Amberg records](https://fragdenstaat.de/anfrage/anfrage-daten-aus-dem-parkleitsystem/) for ACC, Kino and Kräuterwiese because we could not access the OTH export? ChatGPT helped us locate and convert the public tables. Would daily net occupancy changes and a discussion of why individual parking stays cannot be identified meet the first task?
