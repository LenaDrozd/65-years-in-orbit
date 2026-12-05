# 65 Years in Orbit

**English** · [Русский](README.ru.md)

An interactive, Russian/English scroll-driven story about people in orbital flight: first flights and spacecraft, gender, occupations, countries, accumulated flight time, destinations and daily human presence. The date picker and the final crew list show a fixed historical snapshot, not live data.

## Preview

Screenshots show the English interface. Open the [interactive story](https://lenadrozd.github.io/65-years-in-orbit/) to explore in English or Russian.

<a href="https://lenadrozd.github.io/65-years-in-orbit/"><img src="docs/years.webp" width="67%" alt="Stars grouped by year and spacecraft of first orbital flight"></a>

First orbital flights by year and spacecraft.

<a href="https://lenadrozd.github.io/65-years-in-orbit/"><img src="docs/countries.webp" width="67%" alt="Stars grouped by country at the time of first orbital flight"></a>

People in orbit, grouped by country.

<a href="https://lenadrozd.github.io/65-years-in-orbit/"><img src="docs/calendar.webp" width="67%" alt="Calendar of the number of people in orbit each day"></a>

Daily human presence in orbit, from 1961 onward.

## Viewing

Open the [GitHub Pages site](https://lenadrozd.github.io/65-years-in-orbit/) or open [index.html](index.html) locally in a modern browser with JavaScript enabled. The accelerated page embeds its styles, scripts, fonts, images and visualization data. No installation is needed for viewing.

The publication contains:

```text
index.html       # accelerated page
README.md
README.ru.md
DATA_USED.ru.md
docs/            # preview screenshots
```

GitHub Pages deployments may take time to update after a change.

## Data And Methods

The main flight snapshot runs through **29 November 2026 inclusive**: 653 people, with orbital and lunar missions included and suborbital flights excluded from the main counts. The 2020s are incomplete. A person is counted in the daily calendar from launch day up to, but not including, landing day; a same-day flight counts for that day. A day's count is not necessarily a simultaneous headcount, nor a count of people already aboard a station.

The destination chart counts each person's flight separately, including repeats. Occupation and country groupings are project classifications. The page also compares nominal NASA Soyuz seat prices, approximately $21 million and $90 million, from different years; this is text, not an inflation-adjusted cost series. Personal total days are separately stored whole-day figures and can be approximate or inconsistent with the calendar, particularly for recent missions. See [active data and detailed caveats](DATA_USED.ru.md) in Russian.

The HTML reads embedded data, not CSV files. Related working source and derived CSVs are not included in this publication, and changing them does not update the page. A reproducible HTML build from CSV is not established.

## Sources And Rights

- [Wikipedia's human spaceflight lists](https://en.wikipedia.org/wiki/List_of_human_spaceflights) and individual mission pages; [TidyTuesday 2020-07-14](https://github.com/rfordatascience/tidytuesday/tree/master/data/2020/2020-07-14), Stavnichuk and Corlett, for historical personal and occupation data; later additions and classifications include manual research.
- Jonathan McDowell's [missions](https://planet4589.org/space/astro/tsv/missions.tsv) and [rides](https://planet4589.org/space/astro/tsv/rides.tsv) catalogues, plus NASA mission materials, for flight and crew information. External catalogues may change after the snapshot.
- [NASA OIG IG-16-028](https://oig.nasa.gov/wp-content/uploads/2024/02/ig-16-028.pdf), table 3, and [Space.com on the 2020 Soyuz seat agreement](https://www.space.com/nasa-pays-russia-90-million-for-soyuz-seat.html) for the price comparison.

No project-wide licence is specified. Source attribution does not itself grant redistribution rights. The terms for third-party data, embedded portraits and fonts still need verification. The HTML embeds IBM Plex Sans, Bicubik and a font named `Orbit Mono`; the latter's underlying identity and licence need verification, as do the exact embedded font files and required notices. Bicubik's local copyright notice reserves all rights. Do not assume a licence for the HTML's embedded assets from unrelated font files in the working folder.
