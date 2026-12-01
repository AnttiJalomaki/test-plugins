# Ecto Queries, Schemas, and Repositories

## Query and adapter migrations

### Removed `:array_join` join type (ecto-3.12)

Ecto no longer accepts `:array_join` as a query join type.

### Empty replacement lists in upserts (ecto-3.12)

`on_conflict: {:replace, []}` now raises. Use `on_conflict: :nothing` to leave conflicting rows untouched.

### Prefix validation (ecto-3.12)

Ecto warns when a supplied query or repository `:prefix` has a non-binary value. Use a string such as `prefix: "tenant_a"`.

### Adapter structs for query clauses (ecto-3.12)

Adapters now receive `Ecto.Query.ByExpr` for `distinct`, `group_by`, `order_by`, and window expressions. Update clause handlers that matched on `Ecto.Query.QueryExpr` for these expressions.

### Initializing parameterized types (ecto-3.12)

Call `Ecto.ParameterizedType.init/2` to construct a parameterized type, as in `Ecto.ParameterizedType.init(Ecto.Enum, values: [:draft, :live])`. The internal representation changed to `{:parameterized, {mod, state}}`.

## Bindings, filters, and query expressions

### Named bindings in guards (ecto-3.12)

Import `Ecto.Query.is_named_binding/2` to test for a named query binding in a guard, as in `when is_named_binding(query, :author)`.

### Enumerable membership filters (ecto-3.12)

The right side of query `in` accepts any `Enumerable`. Pass a `MapSet` directly with `from p in Post, where: p.id in ^ids`.

### Subqueries in grouping, ordering, and windows (ecto-3.12)

Scalar subqueries can appear in `distinct`, `group_by`, `order_by`, and window expressions. For example, `from p in Post, order_by: [desc: subquery(score_query)]` orders by the scalar result of `score_query`.

### Root macros in `order_by` (ecto-3.12)

A macro can provide the entire `order_by` expression. With `defmacrop newest_first, do: quote(do: [desc: :inserted_at])`, use `from p in Post, order_by: newest_first()`.

### Literal maps in dynamic expressions (ecto-3.12)

`dynamic/2` accepts literal maps whose values reference query fields, such as `dynamic([p], %{id: p.id, title: p.title})`.

### Dynamic values in selected map updates (ecto-3.12)

Map updates in `select` can use dynamic values for the fields they replace, using the `%{row | field: value}` form.

### Merging selected fields in insert queries and subqueries (ecto-3.12)

`select_merge` can combine distinct fields into a projection used by `Repo.insert_all/3` or by a subquery. This lets you build the projection in stages.

### Query prefixes and CTE references (ecto-3.12)

References to a common table expression by name ignore the enclosing query prefix. This lets a prefixed query refer to the CTE by its unqualified name.

## Preloading associations

### Preloading from subqueries (ecto-3.12)

A preload can use a binding backed by a subquery in `from` or `join`. For example, a subquery can filter comments before the query loads them into the association.

```elixir
visible = from c in Comment, where: c.visible

from p in Post,
  left_join: c in subquery(visible),
  on: c.post_id == p.id,
  preload: [comments: c]
```

### Association metadata in preload functions (ecto-3.12)

A function passed to `Repo.preload/3` can take two arguments. `Repo.preload(posts, comments: &load_comments/2)` calls the loader with the IDs and the association metadata, in that order.

### Nested preloads on joined through associations (ecto-3.12)

When a joined through association has a nested preload with its own query, Ecto applies the nested preload directly to the loaded through records. Preload intermediate associations explicitly if you need them loaded.

## Repository writes

### Bulk inserts from a source-only query (ecto-3.12)

A schema-backed query passed as the rows argument to `insert_all` can use its implicit selection. For schemas with matching fields, `Repo.insert_all(ArchivedPost, from(p in Post))` copies rows using the source schema projection.

### Bulk inserts from a map-update projection (ecto-3.12)

A query passed to `insert_all` can override selected fields using map-update syntax. For example, `Repo.insert_all(ArchivedPost, from(p in Post, select: %{p | published: false}))` copies rows with `published` set to `false`.

### Allowing stale writes (ecto-3.12)

Pass `allow_stale: true` to a struct or changeset write to suppress `Ecto.StaleEntryError`. For example, `Repo.delete(post, allow_stale: true)` can succeed when another transaction already deleted the row.

## Schemas and changesets

### Default structs for singular embeds (ecto-3.12)

Declare `embeds_one :settings, Settings, defaults_to_struct: true` to make the embedded struct the default value of the field.

### Duration fields (ecto-3.12)

Use `field :elapsed, :duration` for a schema field backed by Elixir 1.17's `Duration` struct.

### Metadata in validation messages (ecto-3.12)

Several `Ecto.Changeset` validators accept `message: {text, metadata}`. The keyword metadata supplies values for placeholders in the error message.

```elixir
validate_format(changeset, :email, ~r/@/, message: {"must contain %{character}", character: "@"})
```

### Custom cast errors in arrays and maps (ecto-3.12)

For `{:array, CustomType}` and `{:map, CustomType}`, Ecto now propagates the inner type's custom cast error metadata. Changeset errors can retain the details from the failed element cast.
