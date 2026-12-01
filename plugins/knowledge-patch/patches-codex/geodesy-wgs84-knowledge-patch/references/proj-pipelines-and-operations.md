# PROJ Pipelines and Operation Selection

## Pipeline composition, direction, time units, and grid order

### Pipeline construction and nesting

A pipeline needs a usable forward path, so applying `+inv` to a forward-only operation such as `urm5` fails at construction. Since PROJ 5.1 adjacent steps must agree on units, and nested pipelines are referenced by named init-file entries such as `predefined_pipelines:projectandswap` below. [Pipeline rules](https://proj.org/en/stable/operations/pipeline.html#rules-for-pipelines)

```text
+proj=pipeline
+step +init=predefined_pipelines:projectandswap
+step +proj=unitconvert +xy_in=m +xy_out=us-ft
```

### Direction-specific steps and saved coordinates

PROJ 6.3 adds `+omit_fwd` and `+omit_inv` to skip a step in the forward or reverse traversal of the pipeline, respectively. When a vertical grid uses a different interpolation CRS from the input and output, save longitude and latitude with `push`, run the horizontal shift before the vertical grid in either direction, and restore the saved coordinates with `pop` while keeping the adjusted height. [Pipeline options](https://proj.org/en/stable/operations/pipeline.html#cmdoption-arg-omit_fwd)

```text
+proj=pipeline
+step +proj=unitconvert +xy_in=deg +xy_out=rad
+step +proj=push +v_1 +v_2
+step +proj=hgridshift +grids=nvhpgn.gsb +omit_inv
+step +proj=vgridshift +grids=g1999u05.gtx +multiplier=1
+step +inv +proj=hgridshift +grids=nvhpgn.gsb +omit_fwd
+step +proj=pop +v_1 +v_2
+step +proj=unitconvert +xy_in=rad +xy_out=deg
```

### GPS weeks in a 4D pipeline

Use `+proj=unitconvert +t_in=gps_week +t_out=decimalyear` before a time-dependent Helmert step when the fourth ordinate is in GPS weeks. Add `+t_in=decimalyear +t_out=gps_week` on a subsequent `unitconvert` step when the output needs GPS weeks. [Transformation pipelines](https://proj.org/en/stable/usage/transformation.html#transformation-pipelines)

```sh
printf '0 0 0 2400\n' | cct +proj=unitconvert +t_in=gps_week +t_out=decimalyear
```

### Geoid interpolation CRS and shift order

PROJ 9.1 adds `+geoid_crs=horizontal_crs` and `+geoid_crs=WGS84` for CRS definitions with `+geoidgrids`. When transforming such a CRS to WGS 84 with a horizontal shift from `+towgs84` or `+nadgrids`, `horizontal_crs` places the vertical shift first and `WGS84` places the horizontal shift first, with the default changing from the horizontal CRS to WGS 84 in PROJ 6. [Geodetic transformation guide](https://proj.org/en/stable/usage/transformation.html#proj-4-x-5-x-paradigm)

```sh
for geoid_crs in horizontal_crs WGS84; do
  projinfo -s "+proj=longlat +ellps=GRS80 +nadgrids=@foo +geoidgrids=@bar +geoid_crs=$geoid_crs +type=crs" \
    -t EPSG:4979 -o PROJ -q
done
```

### Ordered grid fallback

In a `+nadgrids` list, PROJ uses the first grid covering the point, including in overlapping regions, and skips a missing file only if its name starts with `@`. Put `null` last to apply a zero shift for points outside all available grid coverage, which would otherwise cause an error. [Grid adjustments](https://proj.org/en/stable/usage/transformation.html#grid-based-datum-adjustments)

```text
+nadgrids=@ntv2_0.gsb,ntv1_can.dat,null
```

## Operation selection and reference-frame methods

### Strict best-operation selection

In PROJ 9.2, use `ONLY_BEST=YES` when creating a CRS transformation, or `cs2cs --only-best`, to fail if the best operation needs an unavailable grid. PROJ 9.2.1 restores the older fallback behavior with strict selection disabled and reports `PROJ_ERR_COORD_TRANSFM_NO_OPERATION` on strict-selection failure. [9.2.0](https://proj.org/en/stable/news.html#id290) · [9.2.1](https://proj.org/en/stable/news.html#id270)

### Required per-coordinate time

From PROJ 9.5, check an operation with `proj_coordoperation_requires_per_coordinate_input_time()` and handle `PROJ_ERR_COORD_TRANSFM_MISSING_TIME` when the required time is absent. PROJ 9.6 also makes `projinfo` report whether an operation is time-dependent. [9.5.0](https://proj.org/en/stable/news.html#id157) · [9.6.0](https://proj.org/en/stable/news.html#id96)

### Reference-frame operations and version floors

PROJ 9.5 bundles the `ITRF2020` resource for transforms to other ITRF realizations and plate motion, and 9.6 adds EUREF-FIN support to its Finnish NKG transformations. For legacy ITRF resources, 9.3.1 fixes the `dry` sign for `EURA` and `EURA_T` in the `ITRF2008` file, and 9.6.0 corrects an ITRF97 parameter in the `ITRF2014` file. [9.3.1](https://proj.org/en/stable/news.html#id222) · [9.5.0](https://proj.org/en/stable/news.html#id157) · [9.6.0](https://proj.org/en/stable/news.html#id96)

### EPSG full-matrix frame rotations

PROJ 9.6 can instantiate the EPSG methods for Coordinate Frame rotation full matrix in both the geocentric and geographic 2D domains. Check the version when a database operation specifies either of these methods. [9.6.0 release notes](https://proj.org/en/stable/news.html#id96)

## Compound CRS, vertical transformations, and ensembles

### Compound CRS shorthand

PROJ 7.1 accepts compound CRS names such as `WGS 84 + EGM96 height`, and 8.1 accepts mixed-authority identifier pairs joined by `+`. Quote names containing spaces when passing them to a CLI. [7.1.0](https://proj.org/en/stable/news.html#id671) · [8.1.0](https://proj.org/en/stable/news.html#id530)

```sh
projinfo 'WGS 84 + EGM96 height'
projinfo ESRI:103668+EPSG:5703
```

### Compound CRS height handling

Since PROJ 9.1 a compound source and 2D target skip the vertical transformation, so use `--3d` to promote an otherwise 2D target when converting height. PROJ 9.6 also uses the 2D Helmert variant during operation construction when either CRS is compound. [9.1.0](https://proj.org/en/stable/news.html#id371) · [9.6.0](https://proj.org/en/stable/news.html#id96)

```sh
projinfo --3d -s 'WGS 84 + EGM96 height' -t EPSG:4326
```

### Vertical height-to-depth chains

PROJ 9.8.1 can complete a vertical transformation through an intermediate CRS that shares a datum with the target. For EPSG:5705 (Baltic 1977 height) to EPSG:5706 (Caspian depth), it can first transform to Caspian height and then convert height to depth. [9.8.1 release notes](https://proj.org/en/stable/news.html#id2)

### Canadian vertical references by epoch

PROJ 9.8.0 adds support for MTM with CGVD2013 and UTM with CGVD28 at epochs 1997, 2002, and 2010. Select the epoch-specific vertical reference that matches the dataset. [9.8.0 release notes](https://proj.org/en/stable/news.html#id9)

### EGM2008 operations for WGS 84 realizations

PROJ 9.6 adds EGM2008 grid operation records for individual WGS 84 realizations, so operation discovery can use the realization specified by the source CRS. [9.6.0 release notes](https://proj.org/en/stable/news.html#id96)

### Generated ensemble operations

From PROJ 9.1, operation discovery can generate null transformations between a geodetic or vertical datum ensemble and any of its members. Use the realization-specific CRS when the input coordinates are known to belong to that realization. [9.1.0 release notes](https://proj.org/en/stable/news.html#id371)

## Grid methods and time-dependent motion

### Projected coordinate grids

PROJ 9.4 extends `+proj=gridshift` to grids referenced to projected CRSs and supports `+easting_offset` and `+northing_offset` corrections. Use PROJ 9.5 or later for projected grids fetched with `PROJ_NETWORK=ON`. [9.4.0](https://proj.org/en/stable/news.html#id201) · [9.5.0](https://proj.org/en/stable/news.html#id157)

### Additional grid operation methods

PROJ 9.2 adds NADCON5 grid and method support, and 9.5 adds EPSG:9656 (Cartesian Grid Offsets). PROJ 9.6 maps Vertical Offset by Grid Interpolation (ASC) to `+proj=vgridshift` and supports the EPSG JSON triangulation methods for both Cartesian grid offsets and vertical offsets. [9.2.0](https://proj.org/en/stable/news.html#id290) · [9.5.0](https://proj.org/en/stable/news.html#id157) · [9.6.0](https://proj.org/en/stable/news.html#id96)

### Triangulation grid extrapolation

PROJ 7.2 adds the triangulated irregular network transformation, and in 8.2 `tinshift` gains a fallback that uses the closest triangle for a point outside the network. Check mesh coverage explicitly if extrapolated coordinates are unsuitable. [7.2.0](https://proj.org/en/stable/news.html#id632) · [8.2.0](https://proj.org/en/stable/news.html#id474)

### Geocentric translation grids

PROJ 7.0 adds `+proj=xyzgridshift` for geocentric translations by grid interpolation, including the EPSG operations associated with `gr3df97a.txt`. A geographic pipeline must convert to geocentric coordinates before applying this step. [7.0.0 release notes](https://proj.org/en/stable/news.html#id779)

### Coordinate metadata and point motion

PROJ 9.2 adds ISO 19111 CoordinateMetadata support in WKT2:2019 and PROJJSON. PROJ 9.4 adds point-motion operations that can transform coordinates between observation epochs for Canadian NAD83(CSRS). [9.2.0](https://proj.org/en/stable/news.html#id290) · [9.4.0](https://proj.org/en/stable/news.html#id201)

### Deformation time options

PROJ 5.2 makes `deformation` use `+t_epoch` when coordinate time is absent, and 6.0 removes `+t_obs` from Helmert and deformation steps and adds `+dt` for an explicit interval in a deformation step. PROJ 7.1 adds `+proj=defmodel` for multi-component, time-dependent deformation models. [5.2.0](https://proj.org/en/stable/news.html#proj-5-2-0) · [6.0.0](https://proj.org/en/stable/news.html#id928) · [7.1.0](https://proj.org/en/stable/news.html#id671)
