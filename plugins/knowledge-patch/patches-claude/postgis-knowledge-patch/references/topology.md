# Topology

## Extension signatures, domains, and column repair

### Topology identifier signatures (3.6.0)

Many `postgis_topology` functions now declare identifier parameters as `bigint` and accept both `integer` and `bigint` inputs. Update references that use the old exact signatures.

### Topology domain upgrades (3.6.0)

The `postgis_topology` extension upgrade now supports upgrading domains.

### Repairing TopoGeometry columns after upgrade (3.6.0)

The 3.6.0 topology upgrade can corrupt existing `TopoGeometry` columns. After upgrading `postgis_topology` to 3.6.1, run the repair for registered layers.

```sql
SELECT topology.FixCorruptTopoGeometryColumn(schema_name, table_name, feature_column)
FROM topology.layer;
```

## Loading geometry and replacing topologies

### Topology geometry loading (3.5.0)

`postgis_topology` adds `TopoGeo_LoadGeometry` to load geometry into an existing topology.

### Topology line insertion (3.7.0alpha1)

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

Topology-building functions now default to `-1` to use the topology's precision. An explicit tolerance of `0` now means zero tolerance. `TopoGeo_AddLinestring` also accepts `max_edges` to limit the number of edges.

`city_topo` must be an existing topology with SRID 0.

```sql
SELECT topology.TopoGeo_AddLinestring(
  'city_topo', 'LINESTRING(0 0,1 1)'::geometry, -1, max_edges => 100
);
```

### Replacing a topology on import (3.6.0)

Pass `--drop-topology` to `pgtopo_import` to drop an existing target topology before importing its replacement.

## Precision and nearby vertex–segment pairs

### Topology precision (3.6.0)

Use `ValidateTopologyPrecision` to check a topology's coordinate precision and `MakeTopologyPrecise` to adjust it.

### Topology precision and short edges (3.7.0alpha1)

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

`MakeTopologyPrecise` preserves edges whose extent is smaller than the chosen grid size.

### Topology vertex-to-segment distances (3.7.0alpha1)

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

`topology.FindVertexSegmentPairsBelowDistance` finds vertex–segment pairs closer than a distance threshold.

## Sequences, storage size, and build diagnostics

### Shared topology sequences (3.5.0)

Different topologies can now share their ID sequences.

### Topology storage size (3.6.0)

Use `TotalTopologySize` to get the total storage size of a topology.

### Topology build errors (2026-10-postgis-release-notes)

Topology build errors now include representative locations to help locate the problem in the input geometry.
