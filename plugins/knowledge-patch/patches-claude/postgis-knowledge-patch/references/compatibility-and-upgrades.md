# Compatibility and Upgrades

## Runtime compatibility

### PostgreSQL, GEOS, PROJ and SFCGAL requirements
Version boundary: Changed in 3.5.0

PostGIS requires PostgreSQL 12–17, GEOS 3.8 or later, and PROJ 6.1 or later, with GEOS 3.12 or later needed for the full feature set. Enabling `postgis_sfcgal` requires SFCGAL 1.4 or later, and using all of its features requires SFCGAL 1.5 or later.

Source: postgis-3.5.0-blog.md

### PostGIS 3.5.4 PostgreSQL compatibility
Version boundary: Changed in 3.5.4

PostGIS 3.5.4 supports PostgreSQL 12 through 18 beta 1.

Source: <https://postgis.net/news>

### PostgreSQL, GEOS and SFCGAL compatibility
Version boundary: Changed in 3.6.0

The supported PostgreSQL range is 12 through 18 beta 3. The full PostGIS feature set needs GEOS 3.14 or later, and the full SFCGAL feature set needs SFCGAL 2.2.0 or later.

Source: <https://postgis.net/2025/09/PostGIS-3.6.0/>

### PostGIS 3.6.1 runtime compatibility
Version boundary: Changed in 3.6.1

The release announcement gives the supported PostgreSQL range as 12 through 18 and requires PROJ 6.1 or later and GEOS 3.8 or later, with GEOS 3.12 or later needed for all features. Enabling `postgis_sfcgal` requires SFCGAL 1.4 or later.

Source: <https://postgis.net/news>

### PostgreSQL minimum for stable PostGIS 3.7
Version boundary: Changed in 3.7.0

The stable 3.7.0 release requires PostgreSQL 14 as its minimum supported version.

Source: <https://postgis.net/news>

### PostgreSQL 19 support and GMP requirement
Version boundary: Changed in 3.7.0

The supported PostgreSQL range extends through 19. PostGIS now requires `libgmp`.

Source: <https://postgis.net/docs/release_notes.html#release_notes_3_7_0>

### GEOS requirements by feature
Version boundary: Changed in 3.7.0

GEOS 3.15 or later enables split, coverage edges, and minimum spanning trees in this release. `ST_IsSimpleDetail` requires GEOS 3.16 or later.

Source: <https://postgis.net/docs/release_notes.html#release_notes_3_7_0>

## Runtime compatibility in 3.7.0alpha1

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

### PostgreSQL, GEOS and SFCGAL compatibility
Version boundary: Changed in 3.7.0alpha1

This release supports PostgreSQL 14 through 19 beta 1 and requires GEOS 3.10 or later. The full PostGIS feature set requires GEOS 3.15 or later, and the full SFCGAL feature set requires SFCGAL 2.3.0 or later.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

## Runtime compatibility in beta and release candidates

### PostgreSQL compatibility for PostGIS 3.7 prereleases
Version boundary: Changed in 3.7.0beta1 and 3.7.0rc1

PostGIS 3.7.0beta1 and 3.7.0beta2 support PostgreSQL 14 through 19 beta 2. PostGIS 3.7.0rc1 extends that range through PostgreSQL 19 RC 1.

Source: <https://postgis.net/news>

### PostgreSQL compatibility for 3.7.0rc2 and 3.7.0rc3
Version boundary: Changed in 3.7.0rc2 and 3.7.0rc3

Both release announcements list PostgreSQL 14 through 19 beta 3 in their requirements. The 3.7.0rc3 announcement also recommends PostgreSQL 19 RC 1.

Source: <https://postgis.net/news>

## Branch maintenance and upgrades

### End of life for PostGIS 3.0 and 3.1
Version boundary: Changed in 3.0.12 and 3.1.13

PostGIS 3.0.12 and 3.1.13 are the final releases in their branches, and users on either branch should upgrade soon. The subsequent April 2026 bug-fix and security releases cover branches 3.2 through 3.6.

Source: <https://postgis.net/news>

### Patch versions for maintained branches
Version boundary: Changed in 3.2.9, 3.3.9, 3.4.5, 3.5.5, and 3.6.2

The patch releases announced for the 3.2 through 3.6 branches were 3.2.9, 3.3.9, 3.4.5, 3.5.5, and 3.6.2, respectively.

Source: <https://postgis.net/2026/02/PostGIS-Patch-Releases/>

- [Upgrading from PostGIS 2.5 and earlier](../SKILL.md#upgrading-from-postgis-25-and-earlier)

## Packaging and documentation

### Extension comments and documentation builds
Version boundary: Changed in 3.5.0

PostGIS extensions no longer include comments, and building comments requires `xmllint`. Source builds can omit the documentation, and building the HTML manual requires DocBook 5 XSL.

Source: <https://git.osgeo.org/gitea/postgis/postgis/raw/tag/3.5.0/NEWS>

### WFS locks extra package
Version boundary: Removed in 3.5.0

PostGIS removed the `WFS_locks` extra package.

Source: <https://git.osgeo.org/gitea/postgis/postgis/raw/tag/3.5.0/NEWS>

### Documentation build dependencies
Version boundary: Changed in 3.7.0

Building the documentation requires Python 3 and an SVG rasterizer. The preferred rasterizer is `rsvg-convert`, and GraphicsMagick and ImageMagick are also supported.

Source: <https://postgis.net/docs/release_notes.html#release_notes_3_7_0>

### Visual examples in the documentation
Version boundary: Changed in 3.7.0

Visual examples are off by default. To generate them automatically during the documentation build, configure with `--with-visual-examples` and have a running PostgreSQL instance. The images can also be generated explicitly.

```sh
./configure --with-visual-examples
make -C regress visual-examples
```

Source: <https://postgis.net/docs/release_notes.html#release_notes_3_7_0>

- [Standalone address standardizer](../SKILL.md#standalone-address-standardizer)

## Geometry metadata and public headers

### Metadata visibility with column grants
Version boundary: Changed in 3.7.0

PostGIS metadata views use column-level `SELECT` privileges to determine which columns a user can see.

Source: <https://postgis.net/docs/release_notes.html#release_notes_3_7_0>

### Unvalidated SRID constraints in geometry metadata
Version boundary: Changed in 3.7.0

`geometry_columns` can handle SRID check constraints declared `NOT VALID` without raising an error.

Source: <https://postgis.net/docs/release_notes.html#release_notes_3_7_0>

### Public geometry and geography typmod helpers
Version boundary: Removed in 3.7.0

Geometry and geography type modifier bit helpers have moved out of the public `liblwgeom` header.

Source: <https://postgis.net/docs/release_notes.html#release_notes_3_7_0>

- [Constraint-based geometry metadata](../SKILL.md#constraint-based-geometry-metadata)

## Geometry metadata in 3.7.0alpha1

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

### Constraint metadata for geometry in views
Version boundary: Changed in 3.7.0alpha1

`geometry_columns` infers constraint metadata for direct geometry columns in views and materialized views.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>
