# ICDL Authors Atlas

**Open the atlas: https://atlas-science.github.io/ICDL_atlas/**

A map of the people of **ICDL, the IEEE International Conference on Development and Learning**: how a mind grows. Babies learn to see,
to grasp and to speak step by step, and the people of ICDL study how they do it and how a robot could learn in the same way.
For example: a baby touches its own face many times before it knows where its hand is; a robot with a sensitive skin can learn its own body
by the same game.

- Every circle is a person who took part in ICDL.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's ICDL papers and co-authors.
Type a name or a word of a title in the search box.

## What is inside

The conferences from 2002 to 2026 (there was none in 2001 and 2003). The first meeting, in 2000, was called WDL (Workshop on Development
and Learning). From 2011 to 2020 the conference was held jointly with Epigenetic Robotics under the name **ICDL-EpiRob**.

- **Papers**: the papers of the proceedings, with the session where a programme names it, for example "Language Learning".
  Papers and abstracts of a poster session are shown as **posters**, papers of the journal track as **journal** papers.
- **Keynotes, invited talks, symposium talks, tutorials**, and the **chairs** of the sessions where a programme names them.
- **Workshops**: 35 workshops that were held only together with ICDL are atlases of their own, because they have their own
  organizers. The list is in [WORKSHOPS.md](WORKSHOPS.md). Two workshops also held with other conferences,
  *Human-aligned Reinforcement Learning* and *AI:CogDev*, are in
  [ML-Workshops_atlas](https://github.com/ATLAS-science/ML-Workshops_atlas).

The exact numbers of the current build are in [`data/stats.json`](data/stats.json).

## Where the data come from

- [dblp](https://dblp.org/db/conf/icdl/), the computer science bibliography (dump of 2026-12-30, licence CC0).
  dblp gives every author an id of their own, so two people with the same name stay two circles.
- [Crossref](https://www.crossref.org/), the records of the publisher (IEEE): the papers of 2002 and 2005-2009, which dblp lacks
  (`data/sources/extra.tsv`). The years 2010-2026 of dblp were compared with these records on 2026-12-30: no paper is missing.
- The web sites and printed programmes of the conferences: the papers and posters of 2004, the poster abstracts of 2010, 2017, 2018, 2024 and 2025,
  the sessions, talks, tutorials and chairs. A person of these years is joined to a dblp page when the name, the field and the co-authors fit.
- The workshops: their own web pages and the workshop pages of the conferences.

## What is missing

- The talks of 2000 and 2006: no open list of them was found.
- The sessions of 2005, 2007-2009, 2011, 2012, 2016, 2019 and 2021, the oral sessions of 2013 and most sessions of 2020.
- The session chairs of 2002, 2010, 2017, 2020, 2022 and 2023.
- The keynotes of 2005, 2009, 2012 and 2023, and the titles of the keynotes of 2007, 2008, 2011, 2016, 2019 and 2021.
- The papers of many workshops: their pages name only the organizers and speakers.

Do you know something that is missing or wrong? Press "Suggestions & corrections" on the page, or open an
[issue](https://github.com/ATLAS-science/ICDL_atlas/issues).

## Files

| File | What it is |
|---|---|
| `docs/` | the web page and its data |
| `data/programs/icdl<year>.txt` | the papers of one conference, one line each, with the sections of the proceedings |
| `data/workshops.yaml` | the list of conferences: number, dates, place |
| `data/sources/parts.tsv` | which works belong to ICDL, their kind and section |
| `data/sources/extra.tsv` | the works dblp lacks |
| `data/sources/talks.tsv`, `chairs.tsv` | keynotes, invited talks, tutorials, panels; session chairs |
| `data/sources/workshop-*.tsv`, `hosts.tsv` | the workshops and what was given there |
| `<workshop>/data/`, `docs/<workshop>/` | the data and the page of one workshop |
| `tools/import_workshops.py`, `tools/build_workshops.sh` | write and build the workshops |
| `tools/import_dblp.py` | writes the programme files |
| `tools/build_atlas.py`, `tools/check_atlas.py` | build and check the atlas (the same in all [conference atlases](CONFERENCE-ATLAS.md)) |

To rebuild: `pip install -r requirements.txt`, then `python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
