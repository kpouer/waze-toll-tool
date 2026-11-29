# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Spring Boot web app (Java 25, Maven, Lombok) that fills the Entry/Exit price matrices of Waze toll JSON files from price grids published by French motorway operators (APRR, AREA, ALIAE, Cofiroute, ASF, Escota, Sanef…). It also contains offline extractors that convert operator PDFs into the TSV grids the app reads.

## Commands

```bash
mvn package                                  # build + tests (CI runs: mvn -B package)
mvn test -Dtest=NameNormalizerServiceTest    # single test class
mvn test -Dtest=AuditTest#methodName         # single test method
mvn spring-boot:run                          # run, then open http://127.0.0.1:8080/france.html
docker build -t waze-toll-tool . && docker compose up   # mounts ./prices into the container
```

The app must be started with the repo root as the working directory: `prices/` and `prices/alias.csv` are read via relative paths at startup (`PriceCatalogs`, `NameNormalizerService`). `GET /reload` reloads aliases and grids without restarting.

## Architecture

**Request flow** (`http/TollRestController`): `POST /updateMatrix/{country}` receives Waze `Tolls` JSON → for each `Toll` with the `entry_exit_price` rule, `Toll.buildMatrix` looks up every section pair (section_id = toll station name) in the country's `PriceCatalog`, once for `Category.Motorcycle` and once for `Category.Car` → returns the tolls plus an `Audit` text listing missing or obsolete (not current-year) prices. Other GET endpoints (`getPrices/…`, `getEntries/…`, `getExits/…`) dump catalog contents for debugging. Static UI is in `src/main/resources/static/`.

**Price catalog loading**: `PriceCatalogs` creates one prototype-scoped `PriceCatalog` per subdirectory of `prices/` (directory name = country key, e.g. `france`). Each catalog loads, by folder:
- `flat/*.tsv` → `FlatPriceParser`. The filename encodes metadata: `YYYY_Name-e,x,c,m.tsv`, where the leading year is the price year (no year prefix = 2019) and `e,x,c,m` are the 1-based column indexes of entry, exit, car price, and motorcycle price.
- `triangle/{car,motorcycle}/*.tsv` → `TrianglePriceParser`
- `onedirmatrix/{car,motorcycle}/*.tsv` → `OneDirectionMatrixPriceParser`

All grids are merged into one `Map<PriceItem, PriceItem>` keyed by (entry, exit). On collision, `CategoryPrice.merge` keeps the most recent year and, within the same year, the higher price. So old grids stay in place as fallbacks, and adding a new year's file overrides them.

**Name matching**: every station name goes through `NameNormalizerService.normalize` (strip accents, uppercase, turn `-`/`/`/apostrophes into spaces) and then through the `prices/alias.csv` lookup (`raw,canonical`). Most "missing price" audit lines are fixed by adding an alias rather than by changing code. A price is only found if both directions (A→B and B→A) exist in the catalog.

**PDF extractors** (`pricecatalog/cleaner/`, not part of the web app): `PriceExtractor.main` scans `download/<current year>/*.pdf`, chooses an operator-specific `Extractor` (`extractor/*Extractor`) from the filename prefix, and writes TSVs to `download/<year>/out/`. You then copy the generated files into `prices/france/...` by hand. Extraction uses PDFBox (`PDFExtractor`), regex cleanup, and `src/main/resources/cleaner.list` (tab-separated token fixes for words that the PDF text splits). `src/main/resources/samples/` holds header templates for the ASF/Escota grids (`TriangleBuilder`/`RectangleBuilder`). Extractors are tuned to each year's PDF layout and often need adjusting when an operator changes its format.

**Waze model** (`waze/`): Jackson-mapped (`tools.jackson`, snake_case) DTOs for the Waze toll JSON. `Toll.fixSections` / `Section.fix` normalize sections before the matrix is built.
