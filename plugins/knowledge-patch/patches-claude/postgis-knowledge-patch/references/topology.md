# Topology

## Topology upgrades and signatures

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

- [Repairing TopoGeometry columns after upgrade](../SKILL.md#repairing-topogeometry-columns-after-upgrade)

## Building and importing topologies

### Shared topology sequences
Version boundary: Added in 3.5.0

Different topologies can share sequences in `postgis_topology`.

Source: <https://git.osgeo.org/gitea/postgis/postgis/raw/tag/3.5.0/NEWS>

### Replacing a topology on import
Version boundary: Added in 3.6.0

`pgtopo_import --drop-topology` drops an existing topology before importing its replacement.

Source: <https://postgis.net/2025/09/PostGIS-3.6.0/>

### Locations in topology build errors
Version boundary: Changed in 3.7.0

Topology build errors now include representative locations that help locate the problem.

Source: <https://postgis.net/docs/release_notes.html#release_notes_3_7_0>

## Topology in 3.7.0alpha1

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

### Finding nearby topology vertices and segments
Version boundary: Added in 3.7.0alpha1

Use `topology.FindVertexSegmentPairsBelowDistance` to find vertex–segment pairs below a distance threshold.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### Edge limit when adding a topology line
Version boundary: Added in 3.7.0alpha1

`topology.TopoGeo_AddLinestring` now accepts a `max_edges` parameter.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### Preserving edges when rounding topology
Version boundary: Changed in 3.7.0alpha1

`MakeTopologyPrecise` preserves edges when the grid size exceeds their extent.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

- [Topology snapping tolerance](../SKILL.md#topology-snapping-tolerance)
