# Source snapshots

Dated copies of the public documents that Fiscal Aperture cites, kept as a backup. The original, in a city's archive or wherever it was published, stays the primary source.

## Layout

Folders go from country to state, county and city. Each place holds its own records, so any city can reuse the records of its county and state.

    sources/<country>/<agency>/<name>_<date copied>.<pdf or html>
    sources/<country>/<state>/<agency>/...
    sources/<country>/<state>/<county>/<agency>/...
    sources/<country>/<state>/<county>/<city>/<kind of record>/<file number>_<date copied>.<pdf or html>

For example, `us/ca/san-mateo-county/pacifica/budgets/9909_2026-12-29.pdf` is Pacifica's file 9909, copied on December 29, 2026. File numbers are the city archive's own. Vote pages use the meeting number and the item number.

- A city's records go in `budgets`, `audits`, `capital-plans`, `check-lists`, `staff-reports`, `votes`, `minutes` and `agendas`.
- `manifest.json` in this folder lists the places. Each place has its own `manifest.json` with every copy's title, original address, date copied, size, and SHA-256 of the original and the copy. File paths there start from this folder.
- A newer copy of the same document goes beside the old one, with its own date. Published paths don't change.

## What differs from the originals

- PDFs are compressed. Every page and all text are kept, but pictures can look softer.
- In Pacifica's monthly check lists, names of people and some small payees are covered with gray boxes, and the text under them is removed. One staff report (20478) and one vote page (1752-6279) have a person's name covered too. Do the same before adding check lists from another city.
- Web pages are plain copies of the text.
- News pages belong to their publishers and are not copied. Where the Internet Archive has a copy, the list links to it.
