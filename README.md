# AISdb Documentation

> [!IMPORTANT]
> This repository is archived and no longer receives updates, fixes or releases. It stays available read-only for reference and citation.

AISdb Documentation is the Markdown source for the AISdb user guides and tutorials, published through GitBook at [aisviz.gitbook.io/documentation](https://aisviz.gitbook.io/documentation/). This repository holds the documentation pages, the navigation table of contents, and the image assets behind the guides, and it is the companion documentation project to the [AISdb](https://github.com/MAPS-Lab/AISdb) library. Content tracks release 1.8.0-alpha. The documentation is developed and maintained by the [MAPS Lab](https://mapslab.tech/) at Dalhousie University, continuing work that began under the [MERIDIAN](https://meridian.cs.dal.ca) initiative.

AISdb is an open-source system for storing, processing, analyzing, and visualizing Automatic Identification System (AIS) vessel-tracking data, built on SQLite and PostgreSQL with a Rust core and a Python interface. These pages walk a reader from a first install through querying, cleaning, enriching, and modeling AIS trajectories.

## Structure

The book is organized by the table of contents in [`SUMMARY.md`](SUMMARY.md), which groups the pages into the following areas.

- [`introduction.md`](introduction.md) is the landing page, with an overview of AISdb, the research program, and the team.
- `default-start/` covers the first steps, including the quick start, the SQL database, and AIS hardware.
- `tutorials/` holds hands-on guides from database loading and querying through cleaning, visualization, interpolation, vessel metadata, and bathymetric and weather enrichment.
- `machine-learning/` covers modeling workflows, including clustering, Kalman filters, sequence models, autoencoders, trajectory embeddings, physics-informed networks, temporal graph networks, and a retrieval-augmented chatbot.
- `.gitbook/assets/` stores the figures uploaded through the GitBook editor.

## How it is published

GitBook published the book from this repository, which synced with the GitBook editor in both directions on `main`. The integration is configured in [`.gitbook.yaml`](.gitbook.yaml). Its `structure.readme` key points GitBook at `introduction.md` for the published landing page, which leaves this `README.md` free to describe the repository on GitHub, and its `structure.summary` key points at `SUMMARY.md`, which defines the table of contents. Only pages listed in `SUMMARY.md` appear in the published book.

## Quality checks

The docs QA workflow in `.github/workflows/docs-qa.yml` runs `.github/scripts/docs_qa.py`, which fails on broken internal links, missing assets, unbalanced code fences, editorial drift, and references to retired hosts or repositories. Run it from the repository root with `python .github/scripts/docs_qa.py`. Code examples follow the AISdb 1.8.0-alpha API, and pages that need a module added after that release say so.

## Documentation

[docs](https://aisviz.gitbook.io/documentation/) · [tutorials](https://aisviz.gitbook.io/tutorials/) · [API reference](https://maps-lab.github.io/AISdb/) · [AISdb-lite API](https://maps-lab.github.io/AISdb-lite/) · [website](https://aisviz.cs.dal.ca/)

## Related projects

- [AISdb](https://github.com/MAPS-Lab/AISdb) is the open-source database system for storing, retrieving, analyzing, and visualizing AIS data that these pages document
- AISdb-lite is the PostGIS and TimescaleDB first variant that ingests all AIS messages into two global hypertables. Its repository is private, and its [API reference](https://maps-lab.github.io/AISdb-lite/) is public
- NOAA-Integrator acquires AIS data from NOAA Marine Cadastre and loads it into AISdb-aligned databases. Its repository is private
- [AISdb-Tutorials](https://github.com/MAPS-Lab/AISdb-Tutorials) collects notebooks with worked examples for AISdb workflows

## Contributors

AISdb-GitBook is the work of everyone who contributed to it.

<a href="https://github.com/MAPS-Lab/AISdb-GitBook/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=MAPS-Lab/AISdb-GitBook" alt="Avatars of the AISdb-GitBook contributors" />
</a>

## Citation

If you use the AISdb documentation in your work, please cite it. Citation metadata lives in [CITATION.cff](CITATION.cff), and the BibTeX entry follows.

```bibtex
@software{AISdbGitBook2026,
  author    = {Chen, Jinkun and Doshi, Parth and Spadon, Gabriel},
  title     = {AISdb Documentation},
  year      = {2026},
  publisher = {MAPS Lab, Dalhousie University},
  url       = {https://github.com/MAPS-Lab/AISdb-GitBook},
  license   = {AGPL-3.0}
}
```

## License

This project is distributed under the terms of the GNU Affero General Public License v3.0 (AGPL-3.0). See [LICENSE](LICENSE) for details.
