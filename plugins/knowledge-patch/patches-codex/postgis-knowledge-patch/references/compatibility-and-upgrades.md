# Compatibility and Upgrades

## Runtime and library requirements

### Supported library versions (3.5.0)

PostGIS 3.5.0 supports PostgreSQL 12–17 and requires GEOS 3.8+ and PROJ 6.1+. Full feature coverage requires GEOS 3.12+, while `postgis_sfcgal` requires SFCGAL 1.4+ to build and 1.5+ for all its features.

### Runtime compatibility (3.6.0)

PostGIS 3.6.0 supports PostgreSQL 12 through 18 beta 3 at release. Full feature coverage requires GEOS 3.14 or later and, for `postgis_sfcgal`, SFCGAL 2.2 or later.

### PostGIS 3.6.1 runtime compatibility (news)

PostGIS 3.6.1 supports PostgreSQL 12 through 18, including the final PostgreSQL 18 release. It requires GEOS 3.8 or later and PROJ 6.1 or later, with SFCGAL 1.4 or later to enable `postgis_sfcgal`. [3.6.1 release](https://postgis.net/news#361)

### PostGIS 3.5.4 PostgreSQL compatibility (news)

PostGIS 3.5.4 lists compatibility through PostgreSQL 18 beta 1. [3.5.4 release](https://postgis.net/news#354)

### PostgreSQL 19 and GMP (2026-10-postgis-release-notes)

PostGIS 3.7.0 supports the final PostgreSQL 19 release and requires `libgmp`.

### GEOS requirements by feature (2026-10-postgis-release-notes)

GEOS 3.15 or later enables GEOS-backed splitting, `ST_CoverageEdges`, and `ST_MinimumSpanningTree`. `ST_IsSimpleDetail` requires GEOS 3.16 or later.

### Runtime requirements (3.7.0alpha1)

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

PostGIS 3.7.0alpha1 supports PostgreSQL 14 through 19 beta 1 and requires GEOS 3.10 or later. Full feature coverage requires GEOS 3.15 or later and, for `postgis_sfcgal`, SFCGAL 2.3.0 or later.

### PostgreSQL compatibility for PostGIS 3.7 prereleases (news)

PostGIS `3.7.0beta1` and `3.7.0beta2` support PostgreSQL through 19 beta 2, and `3.7.0rc1` extends support through PostgreSQL 19 RC 1. All three require PROJ 6.1 or later. [Beta 1](https://postgis.net/news#370beta1) · [Beta 2](https://postgis.net/news#370beta2) · [RC 1](https://postgis.net/news#370rc1)

## Extension upgrades and packaging

### SQL upgrade from older releases (3.5.0)

After installing the new binaries or running `pg_upgrade`, call `postgis_extensions_upgrade()` once for PostGIS 3.0–3.4. For PostGIS 2.5 and earlier, use this sequence in each affected database:

```sql
ALTER EXTENSION postgis UPDATE;
SELECT postgis_extensions_upgrade();
SELECT postgis_extensions_upgrade();
```

### Extension schema discovery (3.5.0)

PostGIS determines its extension schema independently of `search_path` for compatibility with PostgreSQL 17.

### Removed lock package (3.5.0)

The optional `WFS_locks` package was removed.

### Standalone address standardizer (3.7.0alpha1)

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

Install `address_standardizer` separately when moving to PostGIS 3.7. [Standalone extension source](https://github.com/postgis/address_standardizer)

## Metadata and public headers

### Geometry column metadata (3.6.0)

In 3.6.0, `geometry_columns` stopped deriving metadata from table constraints. Use a geometry typmod such as `geometry(Point, 4326)` to expose the type and SRID in that view on 3.6.0. PostGIS 3.6.1 restored constraint parsing.

### Geometry metadata for views (3.7.0alpha1)

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

`geometry_columns` can infer metadata from base-column constraints for geometry columns projected directly into views and materialized views. It also handles `NOT VALID` SRID checks without errors.

### Metadata visibility with column grants (2026-10-postgis-release-notes)

PostGIS metadata views now account for column-level `SELECT` grants when deciding which columns to show.

### Public geometry and geography typmod helpers (2026-10-postgis-release-notes)

C code that uses the geometry or geography typmod bit helpers can no longer get them from the public `liblwgeom` header.

## Building documentation and utilities

### Extension comments and documentation builds (3.5.0)

PostGIS extensions omit SQL comments. Building comments requires `xmllint`, and the optional HTML documentation build requires DocBook 5 XSL.

### Documentation build dependencies (2026-10-postgis-release-notes)

Building the documentation requires Python 3 and an SVG rasterizer. The preferred rasterizer is `rsvg-convert`, with GraphicsMagick and ImageMagick also supported.

### Generated visual examples (2026-10-postgis-release-notes)

Visual examples are disabled by default. Configure with `--with-visual-examples` and have a running PostgreSQL instance to generate them as part of the documentation build, or run `make -C regress visual-examples` explicitly after configuring.

### Utility installation directory (3.7.0alpha1)

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

Source builds install PostGIS utilities in the directory reported by `pg_config --bindir` by default.

## Maintenance status

### PostGIS 3.0 and 3.1 end of life (news)

PostGIS 3.0.12 and 3.1.13 are the final releases in their series. The April 2026 security and bug-fix releases cover PostGIS 3.2 through 3.6. [February releases](https://postgis.net/2026/02/PostGIS-Patch-Releases/) · [April releases](https://postgis.net/2026/04/PostGIS-Patch-Releases/)

### Patch versions for maintained branches (supported-branch-patches)

The announced bug-fix releases for the maintained PostGIS branches were `3.2.9`, `3.3.9`, `3.4.5`, `3.5.5`, and `3.6.2`.
