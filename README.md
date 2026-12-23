<p align="center">
  <img src="site/logo.png" alt="AniList-DB-Dump logo" width="128" height="128">
</p>

# AniList-DB-Dump (unofficial, for AniList)

Weekly dumps of the AniList database as PostgreSQL, SQLite and DuckDB files, published as GitHub Releases.

<!-- STATS:START -->
| | |
|---|---|
| Data as of | 2026-12-23 (latest release) |
| Total anime | 18,504 |
| Database size | 231.1 MB |
| Highest anime ID | 221,444 |
| Latest release | [manual-2026-12-23-1144](https://github.com/eiryui/AniList-DB-Dump/releases/tag/manual-2026-12-23-1144) |
| Next dump | 2026-12-26 00:00 UTC |
| Landing page | https://eiryui.github.io/AniList-DB-Dump/ |
<!-- STATS:END -->

Using the dumps: [SETUP.md](SETUP.md) covers picking a file, loading it into PostgreSQL, SQLite or DuckDB, and serving it as a JSON API with [AniServe](https://github.com/eiryui/AniServe).

Maintainers: [.github/ADMIN.md](.github/ADMIN.md) (workflow and AniList-Indexer setup, owners only).

## License

**Data** All data comes from one source, [AniList](https://anilist.co). This project
does not own it or license it; it stays subject to AniList's
[API Terms of Use](https://docs.anilist.co/guide/terms-of-use) and
[Terms of Service](https://anilist.co/terms). If you use the dumps you must follow
those terms and credit AniList. See [LICENSE-DATA](LICENSE-DATA).

**Code** (workflows and scripts in this repo): [WTFPL](LICENSE).

This project is unofficial and is not affiliated with or endorsed by AniList.
