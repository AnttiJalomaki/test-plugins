# Eloquent Models, Relationships, Casts, and Resources

## Active Eloquent encrypter

Source: `2025-07`.

Call `Model::currentEncrypter()` to retrieve the encrypter Eloquent currently uses for encrypted casts, including one set through `Model::encryptUsing()`.

## Attribute-declared Eloquent builders

Source: `2025-06`.

Put `#[\Illuminate\Database\Eloquent\Attributes\UseEloquentBuilder(OrderBuilder::class)]` on the `Order` model to use an `OrderBuilder` on queries for that model.

## Automatic relationship loading on one model

Source: `laravel-12.0.0-framework-changelog-12-part-002`.

Starting in 12.9, enable relationship autoloading on an individual model. For example, `$user = User::findOrFail($id)->withRelationshipAutoloading();` opts the returned model in.

## Binary Eloquent casts

Source: `2026-01`.

Use `Illuminate\Database\Eloquent\Casts\AsBinary` for model attributes stored in binary columns. For example, return `['payload' => AsBinary::class]` from the model's `casts()` method after importing the cast.

## Bulk inserts from factories

Source: `2025-11`.

Use `User::factory()->count(50)->insert()` to bulk-insert factory-generated attributes without saving each model individually or firing its save events. The insert uses database attributes, including hidden attributes and the stored values of array casts.

## Bulk inserts with model attributes

Source: `2025-04`.

`Post::query()->fillAndInsert([['title' => 'Draft']])` applies model defaults and casts, and adds timestamps for timestamped models, before inserting the rows in bulk.

## Cancellation in after-commit observers

Source: `2026-03-laravel-12`.

Pre-operation hooks such as `creating` and `deleting` can cancel the model operation by returning `false` even when the observer implements `ShouldHandleEventsAfterCommit`.

## Cast state after discarding model changes

Source: `2025-06`.

Calling `$model->discardChanges()` clears cached cast values. Rereading a cast attribute after discarding changes uses the restored attribute state.

## Casts on models created through relationships

Source: `2026-11-laravel-framework-release-notes`.

In 13.43, casts configured with `withCasts()` on a relationship query apply to the model created by that relationship's `create()` call.

## Chaperoning many-to-many pivot models

Source: `2026-09-laravel-framework-release-notes`.

In 13.31, `BelongsToMany` supports chaperoning its pivot models, so a pivot can use an already-loaded related model when navigating the relationship.

## Checking nested loaded relationships

Source: `2025-04`.

`$user->relationLoaded('posts.comments')` checks whether the nested relationship is already loaded without fetching it.

## Closures for Eloquent write values

Source: `2026-04`.

Pass a closure as the second argument to `updateOrCreate()` or `firstOrNew()` to compute the attribute array when needed. For example, `Report::updateOrCreate(['slug' => 'monthly'], fn () => ['generated_at' => now()])`.

## Column selection with constrained eager loading

Source: `2026-10-laravel-framework-release-notes`.

In 13.37, `withWhereHas()` accepts a column list in the relationship name together with a constraint callback. For example, `User::withWhereHas('posts:id,user_id,title', fn ($query) => $query->where('published', true))->get()` loads the selected columns for published posts and filters users by that same condition.

## Combined pruning filters

Source: `2025-07`.

`model:prune` can apply `--except` to the explicit list supplied through `--model`. For example, `php artisan model:prune --model='App\Models\Post' --model='App\Models\Comment' --except='App\Models\Comment'` prunes only posts.

## Conflict-safe inserts and returned rows

Source: `13.0.0`.

Use Eloquent's `saveOrIgnore()` for inserts that may encounter a uniqueness conflict. The query builder's `insertOrIgnoreReturning()` returns the rows that were inserted and can handle multiple unique keys.

Source: `laravel-13-framework-changelog-part-001`.

Starting in 13.30.1, Eloquent's `insertOrIgnoreReturning()` returns the inserted rows directly. Callers can consume the result from the model's builder.

## Counter updates on model instances

Source: `2026-04`.

Calling `incrementEach()` or `decrementEach()` on an Eloquent model instance scopes the update to that instance's row.

## Creation attributes without query filters

Source: `2025-03`.

Pass `asConditions: false` to `withAttributes()` to supply values for new models without adding matching conditions to the query.

```php
Post::query()
    ->withAttributes(['tenant_id' => $tenantId], asConditions: false)
    ->create(['title' => 'Draft']);
```

## Current page URL in paginator output

Source: `2025-05`.

The paginator's serialized output includes `current_page_url` for the page represented by the result.

## Custom cast dirty comparisons

Source: `2025-06`.

Implement `Illuminate\Contracts\Database\Eloquent\ComparesCastableAttributes` on a custom caster to define when two values are equivalent. Eloquent treats the attribute as unchanged when the caster's `compare()` returns `true`.

```php
public function compare(\Illuminate\Database\Eloquent\Model $model, string $key, mixed $firstValue, mixed $secondValue): bool
{
    return strcasecmp((string) $firstValue, (string) $secondValue) === 0;
}
```

## Custom casts on enums

Source: `2025-09`.

An enum can implement `Illuminate\Contracts\Database\Eloquent\Castable` to choose its own Eloquent caster. For example, have `OrderStatus::castUsing(array $arguments)` return `OrderStatusCast::class` and map the model's `status` attribute to `OrderStatus::class` in `casts()`.

## Disabling implicit factory parent creation

Source: `2025-07`.

Call `\Illuminate\Database\Eloquent\Factories\Factory::dontExpandRelationshipsByDefault()` before constructing factories to disable automatic expansion of factory-valued parent relationships. Supply foreign keys explicitly for records that require a parent.

## Eloquent JSON updates and encoding failures

Source: `2026-11-laravel-framework-release-notes`.

In 13.40, Eloquent can write arrays and collections when updating individual JSON paths on MySQL or MariaDB. For example, `Report::whereKey($id)->update(['settings->tags' => ['weekly']])` stores a JSON array at that path.

Source: `2026-10-laravel-framework-release-notes`.

In 13.39, Eloquent throws when it cannot encode a JSON path update or a value written through an object cast. Treat encoding failures as errors when writing those attributes.

## Eloquent local scope attributes

Source: `2025-10`.

The local scope attribute was renamed from `#[NamedScope]` to `#[Scope]`. Update the attribute on the model method and import `Illuminate\Database\Eloquent\Attributes\Scope`.

Source: `2025-03`.

Laravel 12.4 introduced `#[NamedScope]` for declaring a named scope directly on a model method. The method below is available on queries as `Post::query()->published()`.

```php
#[\Illuminate\Database\Eloquent\Attributes\NamedScope]
protected function published(\Illuminate\Database\Eloquent\Builder $query): \Illuminate\Database\Eloquent\Builder
{
    return $query->whereNotNull('published_at');
}
```

## Eloquent models without a primary key

Source: `2026-10-laravel-framework-release-notes`.

In 13.39, declare `#[\Illuminate\Database\Eloquent\Attributes\Table(key: false)]` on an Eloquent model whose table has no primary key.

## Eloquent OR primary-key helpers

Source: `2026-08`.

Version 13.26.1 removes `orWhereKey()` and `orWhereKeyNot()` from Eloquent Builder. To keep the OR condition, call `whereKey()` or `whereKeyNot()` inside an `orWhere()` closure.

```php
$query->orWhere(fn ($nested) => $nested->whereKey($id));
```

Source: `laravel-13-framework-changelog-part-001`.

Laravel 13.27 restores `orWhereKey()` and `orWhereKeyNot()` while preserving compatibility with custom builder subclasses. For example, use `$query->orWhereKey($id)` to add an OR condition on the model's primary key.

## Eloquent partition result type

Source: `12.0.0`.

`Eloquent\Collection::partition()` returns an `Illuminate\Support\Collection` as the outer collection. Destructure it as `[$matching, $remaining] = $models->partition($predicate)` to work with each group.

## Eloquent subqueries in updates

Source: `2026-02`.

Pass an Eloquent builder or relationship query as a value in `update()` to assign a column from a scalar subquery.

## Eloquent UUID trait replacements

Source: `12.0-upgrade`.

`HasUuids` now generates UUIDv7 IDs and replaces the removed `HasVersion7Uuids` trait. To retain ordered UUIDv4 IDs in an existing model, update its trait import.

```php
use Illuminate\Database\Eloquent\Concerns\HasVersion4Uuids as HasUuids;
```

## Enforced morph maps on reads

Source: `2026-09-laravel-framework-release-notes`.

In 13.34, morph-map enforcement also checks stored types when reading polymorphic relations. Update legacy type values to their mapped aliases when preparing existing data for enforcement.

## Enum connection names on Eloquent models

Source: `2025-09`.

Use a string-backed enum for a model's `$connection` property or when switching its connection. For example, `Order::on(DatabaseConnection::Analytics)->get()` queries the connection named by the case's value.

## Exceptions in Eloquent violation callbacks

Source: `2026-09-laravel-framework-release-notes`.

In 13.32, Eloquent passes the exception to model violation callbacks, so the callback can report the underlying exception with its diagnostics.

## Factories without Faker

Source: `2025-09`.

Eloquent factories can run without `fakerphp/faker` installed when their definitions and states avoid Faker calls. For example, a factory with a fixed definition can run after `composer install --no-dev`.

## Factory model name resolution

Source: `12.0.0`.

`Factory::$modelNameResolver` is deprecated. Set the factory’s `$model` property explicitly when it needs a model that differs from the naming convention.

## Factory sequence context

Source: `2025-09`.

Factory sequence callbacks receive the attributes assembled so far and the parent model as the second and third arguments. For example, `Product::factory()->count(2)->sequence(fn ($sequence, $attributes) => ['label' => $attributes['sku'].'-'.$sequence->index])->create()` derives each label from the factory's `sku`.

## Fluent model casts

Source: `2025-06`.

Add `['settings' => \Illuminate\Database\Eloquent\Casts\AsFluent::class]` to a model's `casts()` array to read the stored structured data as an `Illuminate\Support\Fluent` object. For example, access a setting with `$user->settings->timezone`.

## Force-creating many-to-many related models

Source: `2026-10-laravel-framework-release-notes`.

In 13.39, `BelongsToMany` supports `forceCreate()` and `forceCreateQuietly()` to create related records while bypassing mass-assignment restrictions. For example, `$user->roles()->forceCreateQuietly(['name' => 'editor'])` also suppresses model events.

## Force-creating related models in bulk

Source: `2025-04`.

On a has-one or has-many relationship, `$post->comments()->forceCreateMany([['body' => 'First comment']])` bypasses mass-assignment restrictions. Use `forceCreateManyQuietly()` to also suppress model events.

## Forcing a resource wrapper

Source: `2025-08`.

Set `public static $forceWrap = true;` on a `JsonResource` subclass to apply the configured response wrapper even if the resource data already contains a key with that name. With the default wrapper, the resource's own `data` key appears under `data.data`.

## Global scope removal in nested Eloquent queries

Source: `laravel-13-framework-changelog-part-002`.

Removing a global scope inside a nested `where()` callback now also removes it from the enclosing Eloquent query.

## Grouped pivot conditions

Source: `laravel-13-framework-changelog-part-001`.

In 13.26, `wherePivot()` and `orWherePivot()` accept closures for grouped conditions on many-to-many relations. For example, use `$user->roles()->wherePivot(fn ($query) => $query->where('role_user.approved', true)->orWhere('role_user.is_default', true))` on a relation using the `role_user` pivot table.

## HTML string casts

Source: `2025-03`.

Map a model attribute to `Illuminate\Database\Eloquent\Casts\AsHtmlString::class` in `casts()` to read stored HTML as an `HtmlString`. Use this cast for content that is safe to render as HTML.

## Inferred morph pivot table names

Source: `13.0-upgrade`.

Laravel pluralizes inferred table names for custom polymorphic pivot models. If the existing table uses the old singular name, set it explicitly on the pivot model with `protected $table = 'taggable';`.

## Inherited model and form request attributes

Source: `2026-09-laravel-framework-release-notes`.

In 13.31, child models inherit `#[UsePolicy]` and `#[UseEloquentBuilder]` declarations from their model parents. In 13.33, form requests also resolve attributes declared on parent classes.

## JSON flags in custom cast encoders

Source: `2025-04`.

Custom Eloquent JSON encoders receive the encoding flags as the second callback argument. Forward them when registering an encoder.

```php
\Illuminate\Database\Eloquent\Casts\Json::encodeUsing(
    fn ($value, $flags = 0) => json_encode($value, $flags),
);
```

## JSON:API resources and sparse fieldsets

Source: `2026-01`.

Extend `JsonApiResource` to represent Eloquent model attributes and relationships in JSON:API responses.

Source: `2026-03`.

JSON:API resources support sparse fieldsets and links and set JSON:API response headers.

Source: `2026-04`.

Send `?fields[articles]=` to request an empty fieldset for articles. An explicit empty fieldset suppresses the type's default fields.

## Keeping keys on an individual resource collection

Source: `laravel-12.0.0-framework-changelog-12-part-001`.

In 12.49, call `preserveKeys(true)` on the anonymous collection returned by `UserResource::collection($users)` to retain that collection's keys in the serialized response.

```php
$collection = UserResource::collection($users);
$collection->preserveKeys(true);

return $collection;
```

## Keeping selected Eloquent global scopes

Source: `laravel-12.0.0-framework-changelog-12-part-001`.

In 12.29, `Order::withoutGlobalScopesExcept([TenantScope::class])->get()` keeps the tenant scope and removes the model's other global scopes from that query.

## Lazy Eloquent creation values

Source: `2026-02`.

Pass a closure as the second argument to `firstOrCreate()` or `createOrFirst()` to compute values for the insert. For example, `User::firstOrCreate(['email' => $email], fn () => ['name' => $name])` evaluates the closure when it attempts creation.

## Mapping items in collection casts

Source: `2025-04`.

Set a model cast to `AsCollection::of(Option::class)` to turn each stored item into an `Option` when Laravel reads the collection attribute.

## Mass assignment of value-object casts

Source: `2025-09`.

A custom cast can make a virtual attribute eligible for mass assignment even when it has no column of its own. For example, with `shipping_address` cast to an address object and permitted by the model's mass-assignment settings, `Order::create(['shipping_address' => $address])` can persist the columns returned by the cast.

## Model instantiation during boot

Source: `13.0-upgrade`.

Instantiating a model while that class is still booting throws a `LogicException`. Move calls such as `new static()` out of the model's `boot()` and trait boot methods.

## Morph map aliases in relationship loading

Source: `2026-10-laravel-framework-release-notes`.

In 13.36, `constrain()`, `morphWith()`, and `loadMorph()` can use registered morph map aliases as type keys. For example, with `post` mapped to `Post::class`, pass `['post' => ['author']]` to `morphWith()`.

## Nested arrays in `loadMissing()`

Source: `2025-08`.

Pass a nested relationship array to `loadMissing()`. For example, `$users->loadMissing(['posts' => ['comments']]);` loads missing posts and comments while preserving relationships already loaded.

## One-of-many through relationships

Source: `2025-03`.

`HasOneThrough` supports one-of-many selectors, so a through relationship can select a single related row from multiple matches. For example, return `$this->hasOneThrough(Order::class, Customer::class)->latestOfMany()` from the relationship method.

## Page numbers in paginator links

Source: `2025-08`.

The serialized `links` array from a `LengthAwarePaginator` includes a numeric `page` field for links with a destination page. Clients can use that field directly when rendering pagination controls.

## Per-model pivot attributes in factories

Source: `2026-04`.

`hasAttached()` accepts an array of pivot attribute arrays, so attachments created together can have different pivot values.

## Pivot ranges on many-to-many writes

Source: `2026-09-laravel-framework-release-notes`.

In 13.34, `sync()`, `detach()`, and `updateExistingPivot()` honor `wherePivotBetween()` conditions on the relationship. A pivot range can now restrict which existing pivot rows these calls affect.

## Polymorphic exclusions on SQLite

Source: `2025-11`.

SQLite supports queries such as `Comment::whereNotMorphedTo('commentable', $post)->get()`. The same polymorphic exclusion can run against SQLite in tests.

## Previous Eloquent attribute values

Source: `2025-05`.

After saving an Eloquent model, use `$model->getPrevious()` to retrieve attribute values from before the last save. Use `$model->getChanges()` for the values written by that save.

## Pruning continues after a model fails

Source: `2025-04`.

When `model:prune` prunes records individually, a failure on one record allows the remaining records to be processed.

## Refreshing a model under a row lock

Source: `laravel-13-framework-changelog-part-001`.

In 13.27, call `$order->refreshForUpdate()` inside a `DB::transaction()` callback to reload an existing model with a row lock before basing writes on its current values.

## Refreshing selected model attributes after writes

Source: `2026-09-laravel-framework-release-notes`.

In 13.33, an Eloquent model can refresh configured attributes after writes, which lets the in-memory model pick up values computed by the database. In 13.34, values refreshed after increments or decrements also update the model's original state, and `replicate()` excludes the configured attributes.

## Relations on restored model collections

Source: `13.0-upgrade`.

Deserializing an Eloquent model collection now restores eager-loaded relations on its models. This can change the relations already loaded when a queued job handles the restored collection.

## Relationship attributes in factory-created models

Source: `2025-04`.

Related models created by a factory inherit the relationship’s pending attributes. If `comments()` uses `->withAttributes(['visible' => true])`, then `Post::factory()->has(Comment::factory(), 'comments')->create()` applies that value to the generated comment.

## Resource collections from cursor pagination

Source: `2025-06`.

A cursor paginator can produce a resource collection directly. Return `User::cursorPaginate()->toResourceCollection(UserCollection::class)` to transform the users and retain the cursor pagination information.

## Resource selection via model attributes

Source: `laravel-12.0.0-framework-changelog-12-part-001`.

Starting in 12.29, declare the default resource and resource collection classes on the model. Calls to `toResource()` and `toResourceCollection()` can then infer those classes.

```php
use App\Http\Resources\MemberCollection;
use App\Http\Resources\MemberResource;
use Illuminate\Database\Eloquent\Attributes\UseResource;
use Illuminate\Database\Eloquent\Attributes\UseResourceCollection;
use Illuminate\Foundation\Auth\User as Authenticatable;

#[UseResource(MemberResource::class)]
#[UseResourceCollection(MemberCollection::class)]
class User extends Authenticatable {}
```

## Restoring or creating through relationships

Source: `2026-10-laravel-framework-release-notes`.

In 13.39, through relationships support `restoreOrCreate()` and `createOrRestore()` for soft-deleted related models.

## Soft-delete observers

Source: `2025-03`.

Eloquent now discovers the `trashed` observer method. Define `trashed(Post $post): void` on a post observer to run code after a soft delete.

## SQL NULL in collection and array-object casts

Source: `2026-09-laravel-framework-release-notes`.

In 13.33, `AsCollection` and `AsArrayObject` can opt in to storing SQL `NULL` for a null attribute on a nullable column.

## Transactional many-to-many updates

Source: `2026-03-laravel-12`.

The `BelongsToMany` `*OrFail` methods run pivot changes in a transaction and roll back if an exception is thrown. For example, use `$user->roles()->syncOrFail($roleIds)` when the sync must succeed as a unit.

## Unicode in JSON casts

Source: `2025-03`.

Use `['payload' => 'json:unicode']` in a model’s casts to save JSON with Unicode characters left unescaped.

## URI model casts

Source: `2025-06`.

In a model's `casts()` array, map a URL attribute with `['website' => \Illuminate\Database\Eloquent\Casts\AsUri::class]`. Reading the attribute returns an `Illuminate\Support\Uri`, so code can call `$user->website->host()`.

## Void-returning Eloquent scopes

Source: `2025-04`.

A local scope can modify its builder and return `void`. For example, `User::query()->active()->get()` can use this model method.

```php
public function scopeActive(\Illuminate\Database\Eloquent\Builder $query): void
{
    $query->where('active', true);
}
```
