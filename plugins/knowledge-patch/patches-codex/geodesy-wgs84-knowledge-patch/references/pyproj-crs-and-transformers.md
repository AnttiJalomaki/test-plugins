# pyproj CRS and Transformers

## CRS identity, components, and deprecation

### Authority-match confidence

Since pyproj 3.2, `CRS.list_authority()` returns matches with `auth_name`, `code` (a string), and `confidence` on a 0–100 scale. The minimum confidence defaults to 70, and `auth_name` filters the search. For a bound CRS, search `source_crs` to identify the underlying CRS while retaining the bound CRS for transformations that need its operation. [Authority matching](https://pyproj4.github.io/pyproj/stable/api/crs/crs.html#pyproj.crs.CRS.list_authority)

```python
from pyproj import CRS

bound = CRS("+proj=geocent +datum=WGS84 +towgs84=0,0,0")
matches = bound.source_crs.list_authority(auth_name="EPSG")
```

### Bound and compound CRS inspection

For a bound CRS, `axis_info` comes from `source_crs`, and `target_crs` is the hub of its bound operation. For a compound CRS, `axis_info` combines the axes from `sub_crs_list`, and `is_geographic`, `is_projected`, and `is_vertical` inspect the components, so a compound CRS can be both projected and vertical. [Axis information](https://pyproj4.github.io/pyproj/stable/api/crs/crs.html#pyproj.crs.CRS.axis_info) · [Projected predicate](https://pyproj4.github.io/pyproj/stable/api/crs/crs.html#pyproj.crs.CRS.is_projected) · [Vertical predicate](https://pyproj4.github.io/pyproj/stable/api/crs/crs.html#pyproj.crs.CRS.is_vertical) · [Target CRS](https://pyproj4.github.io/pyproj/stable/api/crs/crs.html#pyproj.crs.CRS.target_crs)

### Deprecated CRS alternatives

Since pyproj 3.7, check `crs.is_deprecated` and use `crs.get_non_deprecated()` to retrieve a list of related non-deprecated CRS objects. Inspect the returned candidates before choosing a replacement. [Deprecation API](https://pyproj4.github.io/pyproj/stable/api/crs/crs.html#pyproj.crs.CRS.get_non_deprecated)

## CRS axes, dimensions, serialization, and constructors

### CF grid mappings and axis metadata

`CRS.to_cf()` exports the CF 1.8 grid mapping, and `errcheck=True` warns about ignored parameters. Since pyproj 3.0, `cs_to_cf()` exports the coordinate-system metadata as a list of dictionaries, and `CRS.from_cf()` accepts `ellipsoidal_cs`, `cartesian_cs`, and `vertical_cs` when constructing a CRS with explicit axes. [Grid mapping export](https://pyproj4.github.io/pyproj/stable/api/crs/crs.html#pyproj.crs.CRS.to_cf) · [Axis export](https://pyproj4.github.io/pyproj/stable/api/crs/crs.html#pyproj.crs.CRS.cs_to_cf) · [Grid mapping import](https://pyproj4.github.io/pyproj/stable/api/crs/crs.html#pyproj.crs.CRS.from_cf)

```python
from pyproj import CRS

crs = CRS(4326)
grid_mapping = crs.to_cf(errcheck=True)
axes = crs.cs_to_cf()
```

### Promoting and demoting CRS dimensions

With PROJ 6 or later, use pyproj 3.1’s `to_3d()` on 2D endpoints when a transformation needs to account for ellipsoidal height. The added axis points up and uses metres. With pyproj 3.6 or later, use `to_2d()` to recover the horizontal CRS before constructing a compound CRS with a separate vertical datum. [Promotion](https://pyproj4.github.io/pyproj/stable/advanced_examples.html#promote-crs-to-3d) · [Demotion](https://pyproj4.github.io/pyproj/stable/advanced_examples.html#demote-crs-to-2d)

```python
from pyproj import CRS
from pyproj.crs import CompoundCRS

ellipsoidal = CRS(4326).to_3d()
orthometric = CompoundCRS(
    "WGS 84 + EGM96 height", components=[ellipsoidal.to_2d(), CRS(5773)]
)
```

### CRS string and WKT export

`to_string()` prefers an authority identifier and falls back to the string form of the input. `to_wkt()` defaults to WKT2:2019, and since pyproj 3.6 its `output_axis_rule` can force axis output (`True`), suppress it (`False`), or let the CRS and WKT dialect determine it (`None`, the default). [String export](https://pyproj4.github.io/pyproj/stable/api/crs/crs.html#pyproj.crs.CRS.to_string) · [WKT export](https://pyproj4.github.io/pyproj/stable/api/crs/crs.html#pyproj.crs.CRS.to_wkt)

### WGS 84 defaults in custom CRS constructors

`GeographicCRS()` defaults to the WGS 84 ensemble via `urn:ogc:def:ensemble:EPSG::6326`. `GeocentricCRS()` uses the default identifier `urn:ogc:def:datum:EPSG::6326`. Supply `datum=` explicitly when building a CRS for a particular realization. [Geographic constructor](https://pyproj4.github.io/pyproj/stable/api/crs/crs.html#pyproj.crs.GeographicCRS) · [Geocentric constructor](https://pyproj4.github.io/pyproj/stable/api/crs/crs.html#pyproj.crs.GeocentricCRS)

### Named geoid models in vertical CRS definitions

`VerticalCRS` takes a vertical `datum` and accepts a geoid model name such as `geoid_model="GEOID12B"`. The `geoid_model` argument requires PROJ 6.3 or later. [Vertical constructor](https://pyproj4.github.io/pyproj/stable/api/crs/crs.html#pyproj.crs.VerticalCRS)

## CRS sharing and diagnostics

### Sharing CRS objects across threads

Pyproj 3.1 made `CRS` objects safe to share across threads. With earlier versions, create each CRS in the thread that uses it. [Thread safety](https://pyproj4.github.io/pyproj/stable/advanced_examples.html#multithreading)

### PROJ diagnostics in Python logging

Since pyproj 3.0, set `PROJ_DEBUG` to the desired verbosity and enable `DEBUG` on Python’s `pyproj` logger to see the internal PROJ diagnostics. [Debugging internal PROJ](https://pyproj4.github.io/pyproj/stable/advanced_examples.html#debugging-internal-proj)

```python
import logging

logger = logging.getLogger("pyproj")
logger.addHandler(logging.StreamHandler())
logger.setLevel(logging.DEBUG)
```

## Operation selection, inspection, and grid availability

### Operation authority preferences

With `Transformer.from_crs()` and `TransformerGroup()`, the default search follows the PROJ database's authority preferences for the source and target CRS authorities. Pass `authority="any"` to search across authorities without those preferences, or `authority="EPSG"` to restrict the search to EPSG operations. [Transformer options](https://pyproj4.github.io/pyproj/stable/api/transformer.html#pyproj.transformer.Transformer.from_crs) · [Group options](https://pyproj4.github.io/pyproj/stable/api/transformer.html#pyproj.transformer.TransformerGroup.__init__)

### Overriding the strict selection default

Since pyproj 3.5 with PROJ 9.2 or later, pass `only_best=True` to `Transformer.from_crs()` to request strict operation selection. An explicit Boolean overrides the default set by `PROJ_ONLY_BEST_DEFAULT` or `only_best_default` in `proj.ini`. [Transformer options](https://pyproj4.github.io/pyproj/stable/api/transformer.html#pyproj.transformer.Transformer.from_crs)

### Database operations and concatenated URNs

`Transformer.from_pipeline()` accepts WKT, PROJJSON, operation names, and OGC URNs that reference a sequence of operations. It uses heuristics for ambiguous names, so use identifiers for exact selection. The short `AUTH:CODE` form, such as `EPSG:1671`, requires pyproj 3.1 or later. [Pipeline inputs](https://pyproj4.github.io/pyproj/stable/api/transformer.html#pyproj.transformer.Transformer.from_pipeline)

```python
from pyproj import Transformer

chain = Transformer.from_pipeline(
    "urn:ogc:def:coordinateOperation,coordinateOperation:EPSG::3895,"
    "coordinateOperation:EPSG::1618"
)
```

### Inspecting the operation used for a point

After a transform call, `get_last_used_operation()` returns the operation used as a `Transformer`, whose `definition` or `description` you can inspect. This is available from pyproj 3.4 with PROJ 9.1 or later. [Operation lookup](https://pyproj4.github.io/pyproj/stable/api/transformer.html#pyproj.transformer.Transformer.get_last_used_operation)

```python
from pyproj import Transformer

transformer = Transformer.from_crs(4269, 4326, always_xy=True)
transformer.transform(-71.4, 41.8)
operation = transformer.get_last_used_operation()
```

### TransformerGroup candidate ordering

Operations with reported accuracy are sorted by decreasing overlap with the area of interest, or with the CRS area of use if no area of interest is supplied. For equal overlap, smaller reported accuracy values come first. Operations with unknown accuracy come last regardless of overlap. [Group ordering](https://pyproj4.github.io/pyproj/stable/api/transformer.html#pyproj.transformer.TransformerGroup)

### Superseded operation candidates

Since pyproj 3.6, `allow_superseded=True` can include non-deprecated superseded operations among the candidates. The default is `False`. [Group options](https://pyproj4.github.io/pyproj/stable/api/transformer.html#pyproj.transformer.TransformerGroup.__init__)

```python
from pyproj.transformer import TransformerGroup

group = TransformerGroup(4269, 4326, allow_superseded=True)
```

### Thread safety of group results

Create the `TransformerGroup` in each thread that uses its results. The `Transformer` and `CoordinateOperation` objects returned by a group are unsafe to share across threads. [Group thread safety](https://pyproj4.github.io/pyproj/stable/api/transformer.html#pyproj.transformer.TransformerGroup)

### Missing-grid download defaults

By default, `TransformerGroup.download_grids()` downloads missing grids with a download URL and an open license to `pyproj.datadir.get_user_data_dir()`. Pass `open_license=False` to remove the license filter. [Grid downloads](https://pyproj4.github.io/pyproj/stable/api/transformer.html#pyproj.transformer.TransformerGroup.download_grids)

## Streaming, angular units, arrays, and bounds

### Streaming a time coordinate without height

`itransform()` treats a three-value point as `(x, y, z)` by default. Pass `time_3rd=True` to send `(x, y, t)`. [Streaming transforms](https://pyproj4.github.io/pyproj/stable/api/transformer.html#pyproj.transformer.Transformer.itransform)

```python
from pyproj import Transformer

transformer = Transformer.from_crs(4326, 3857, always_xy=True)
(x, y, t), = transformer.itransform([(-71.4, 41.8, 2025.0)], time_3rd=True)
```

### Radians in pipeline transformations

Pyproj 2 ignores the `radians` argument for pipelines in `transform()` and `itransform()`. Pyproj 3 honors it, so migrating code that sets `radians=True` can change the angular units for the same call. [Transform API](https://pyproj4.github.io/pyproj/stable/api/transformer.html#pyproj.transformer.Transformer.transform) · [Streaming API](https://pyproj4.github.io/pyproj/stable/api/transformer.html#pyproj.transformer.Transformer.itransform)

### In-place array requirements

`transform(..., inplace=True)` can overwrite its input arrays from pyproj 3.2 onward. For NumPy inputs, use writable, C-contiguous `float64` arrays. [Transform API](https://pyproj4.github.io/pyproj/stable/api/transformer.html#pyproj.transformer.Transformer.transform)

### Densified bounds and antimeridian output

`transform_bounds(left, bottom, right, top, densify_pts=21)` samples the edges before computing outermost bounds. For a geographic output in longitude–latitude order and degrees, `right < left` signals an antimeridian crossing. Split the result into `(left, bottom, 180, top)` and `(-180, bottom, right, top)`. [Bounds API](https://pyproj4.github.io/pyproj/stable/api/transformer.html#pyproj.transformer.Transformer.transform_bounds)
