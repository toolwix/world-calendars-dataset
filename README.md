---
license: cc-by-4.0
pretty_name: World Calendars 2026-2030 (Hijri, Hebrew, Persian, Indian, Nepali vs Gregorian)
language:
  - en
tags:
  - calendar
  - hijri
  - islamic-calendar
  - hebrew-calendar
  - persian-calendar
  - nepali-calendar
  - date-conversion
size_categories:
  - 1K<n<10K
configs:
  - config_name: daily
    data_files: calendars-daily.csv
  - config_name: months
    data_files: calendar-months.csv
  - config_name: key_dates
    data_files: calendar-key-dates.csv
---

# World Calendars 2026-2030

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24710417.svg)](https://doi.org/10.5281/zenodo.24710417)

Every day from 1 January 2026 to 31 December 2030 in seven calendars side by side, plus the start and length of every month and the Gregorian dates of key days such as the first day of Ramadan, Eid al-Fitr, Rosh Hashanah, Passover, Nowruz and Nepali New Year.

| Calendar id | Calendar | Era |
|---|---|---|
| `islamic-umalqura` | Hijri, Umm al-Qura (Saudi Arabia's official civil calendar) | AH |
| `islamic-civil` | Hijri, civil (tabular, fixed 30-year cycle) | AH |
| `islamic` | Hijri, astronomical (ICU's calculation) | AH |
| `hebrew` | Hebrew (Jewish) | AM |
| `persian` | Persian (Solar Hijri) | SH |
| `indian` | Indian national (Saka) | Saka |
| `nepali` | Nepali (Bikram Sambat) | BS |

The figures come from the same code as the free [Date Converter on ToolWix](https://toolwix.com/date-converter/), which converts any date between these calendars.

## Key dates

| Day | 2026 | 2027 | 2028 | 2029 | 2030 |
|---|---|---|---|---|---|
| First day of Ramadan (Umm al-Qura) | 18 Feb | 8 Feb | 28 Jan | 16 Jan | 5 Jan and 26 Dec |
| Eid al-Fitr (Umm al-Qura) | 20 Mar | 9 Mar | 26 Feb | 14 Feb | 4 Feb |
| Nowruz | 21 Mar | 21 Mar | 20 Mar | 20 Mar | 21 Mar |
| Nepali New Year | 14 Apr | 14 Apr | 14 Apr | 14 Apr | 14 Apr |
| Passover (first day) | 2 Apr | 22 Apr | 11 Apr | 31 Mar | 18 Apr |
| Rosh Hashanah | 12 Sep | 2 Oct | 21 Sep | 10 Sep | 28 Sep |

All 86 key dates (17 days a year, 18 in 2030 because Ramadan starts twice that year) are in `calendar-key-dates.csv`. Jewish holidays begin at sunset on the evening before the date shown.

## Accuracy: read before use

- **Hijri (Islamic) dates:** the Umm al-Qura calendar is computed in advance. The start of Ramadan, Eid al-Fitr and Eid al-Adha is set in most countries, including Saudi Arabia, by sighting the new moon. The real day can therefore be one day earlier or later than the date here, and can differ between countries. The three Hijri variants in the file can also differ from each other by a day.
- **Hebrew:** the calendar follows fixed arithmetic rules, so its dates are exact. A Hebrew day starts at sunset; this file counts days from midnight, so a holiday listed on 12 September begins on the evening of 11 September.
- **Persian:** ICU computes it with a fixed rule. Iran's official calendar starts each year at the March equinox, so in a rare year the two can differ by a day.
- **Indian national (Saka):** fixed rule; 1 Chaitra is 22 March, or 21 March in a Gregorian leap year.
- **Nepali:** month lengths come from the table in the [nepali-date-converter](https://github.com/subeshb1/Nepali-Date) library (MIT) and have not been checked against an official Nepali calendar. See the separate Nepali calendar dataset for details.
- Not included: festivals set by lunar days (tithi) such as Dashain, Tihar or Diwali, and the Chinese calendar. The ToolWix Date Converter does not compute them, so this dataset does not either.
- None of the dates was checked against an official calendar, so the files have no `verified` column. Intl calendars come from ICU 78.2 / CLDR 48.0, built into Node.js 24.14.1 (stored in the JSON).

## Files

| File | Rows | Contents |
|---|---|---|
| `calendars-daily.csv` | 1,826 | One row per Gregorian day 2026-2030 with the date in all seven calendars |
| `calendar-months.csv` | 428 | One row per calendar month that starts in 2026-2030: first and last Gregorian date, length |
| `calendar-key-dates.csv` | 86 | Key days with their calendar date, Gregorian date and a note |
| `world-calendars.json` | | Months and key dates in one nested file, with the ICU and CLDR versions |

### Columns

- `gregorian_date`: `YYYY-MM-DD`. `weekday`: English weekday.
- `<calendar>_year`, `<calendar>_month`, `<calendar>_month_name`, `<calendar>_day` in the daily file, with `-` in the calendar id written as `_` (for example `islamic_umalqura_day`).
- Month numbers follow the Date Converter. Hebrew months are counted from Tishri (month 1), so in a leap year, with Adar I and Adar II, Nisan is month 8 instead of 7. Nepali months run from Baisakh (1) to Chaitra (12).
- `month_name_native` (months file): the month name in Arabic, Hebrew, Persian, Hindi or Nepali.
- `calendar_date` (key dates): for example `1 Ramadan 1447 AH`. `note`: sunset start, moon sighting and similar remarks.

## Method

The script converts every day from November 2025 to February 2031 with the Date Converter's `toCalendarAny` function. Intl calendars are formatted at 12:00 UTC so no time zone can shift the day. It then keeps the days and months that start in 2026-2030, and finds each key date by its month name and day.

## License and attribution

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may use, share and adapt the data, including commercially, if you give credit. Please credit it as:

> Source: ToolWix, [Date Converter](https://toolwix.com/date-converter/)

## Citation

Archived on Zenodo with a permanent DOI that always points to the latest version: [10.5281/zenodo.24710417](https://doi.org/10.5281/zenodo.24710417). Each release also has its own version DOI, listed on the Zenodo page.

> ToolWix (2026). *World Calendars 2026-2030 (Hijri, Hebrew, Persian, Indian, Nepali vs Gregorian)* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24710417

## Updates

The files are generated by a script that runs the tool's own code (the ToolWix code base is not public), so they always match the tool on toolwix.com.

Corrections are welcome through the [ToolWix contact page](https://toolwix.com/contact/).
