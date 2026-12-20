# Topology

## Upgrade and query changes

### Repairing TopoGeometry columns after upgrade
Version boundary: Added in 3.6.1

Upgrading to 3.6.0 can corrupt `TopoGeometry` columns. When upgrading `postgis_topology` to 3.6.1 with existing `TopoGeometry` columns, run the repair after the upgrade.

```sql
SELECT topology.FixCorruptTopoGeometryColumn(schema_name, table_name, feature_column)
FROM topology.layer;
```

Source: <https://postgis.net/2025/11/PostGIS-3.6.1/>

### TopoGeometry inequality
Version boundary: Changed in 3.5.0

`TopoGeometry <> TopoGeometry` is now ambiguous. To preserve the previous comparison, compare the ID, topology ID, layer ID, and type separately.

```sql
id(tg1) <> id(tg2)
OR topology_id(tg1) <> topology_id(tg2)
OR layer_id(tg1) <> layer_id(tg2)
OR type(tg1) <> type(tg2)
```

Source: <https://git.osgeo.org/gitea/postgis/postgis/raw/tag/3.5.0/NEWS>

### Bigint topology signatures
Version boundary: Changed in 3.6.0

Many topology functions that had `integer` signatures now have `bigint` signatures that accept both `integer` and `bigint` arguments.

Source: <https://postgis.net/2025/09/PostGIS-3.6.0/>

### Topology domain upgrades
Version boundary: Added in 3.6.0

Upgrades of `postgis_topology` now support upgrading domains.

Source: <https://postgis.net/2025/09/PostGIS-3.6.0/>

## Building and editing topologies

### Topology snapping tolerance

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

Version boundary: Changed in 3.7.0alpha1

Topology-building functions now interpret an explicit tolerance of `0` as zero. The new default, `-1`, uses the topology's precision. Change explicit `0` arguments to `-1` where the caller relied on the previous interpretation.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### Finding nearby topology vertices and segments

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

Version boundary: Added in 3.7.0alpha1

Use `topology.FindVertexSegmentPairsBelowDistance` to find vertex–segment pairs below a distance threshold.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### Edge limit when adding a topology line

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

Version boundary: Added in 3.7.0alpha1

`topology.TopoGeo_AddLinestring` now accepts a `max_edges` parameter.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### Preserving edges when rounding topology

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

Version boundary: Changed in 3.7.0alpha1

`MakeTopologyPrecise` preserves edges when the grid size exceeds their extent.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### Locations in topology build errors
Version boundary: Changed in 3.7.0

Topology build errors now include representative locations that help locate the problem.

Source: <https://postgis.net/docs/release_notes.html#release_notes_3_7_0>

## Topology import and sequences

### Replacing a topology on import
Version boundary: Added in 3.6.0

`pgtopo_import --drop-topology` drops an existing topology before importing its replacement.

Source: <https://postgis.net/2025/09/PostGIS-3.6.0/>

### Shared topology sequences
Version boundary: Added in 3.5.0

Different topologies can share sequences in `postgis_topology`.

Source: <https://git.osgeo.org/gitea/postgis/postgis/raw/tag/3.5.0/NEWS>
