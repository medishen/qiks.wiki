# **QIKS API Reference**

## **Core Classes**

### **Qiks&lt;K, V&gt;**
The primary cache class, extending `CacheStore`. This class inherits all the core cache functionality and offers additional features for flexibility and advanced configuration.
**Type Parameters**  
- `K` - Key type (default: `string`)  
- `V` - Value type (default: `string`)  

**Constructor**  
```ts
new Qiks<K, V>(options?: CacheConfig<K, V>)
```

**Parameters**  
- `maxSize` (optional) - The maximum number of cache entries allowed (default: 1000).
- `evictionPolicy` (optional) - Defines the eviction strategy. Supported values are `'LRU'`, `'LFU'`, and `'MRU'`.
- `storage` (optional) - Defines the underlying storage type for cache entries. It can be `'map'`, `'weakmap'`, or a custom storage backend.
- `adapter` (optional) - Allows the use of a custom storage adapter to handle persistence and retrieval of cache data.

**Returns**  
- A new `Qiks` instance.

**Example**  
```ts
const cache = new Qiks<number, User>({
  maxSize: 1000,
  evictionPolicy: 'LRU'
});
```
---

### **CacheStore&lt;K, V&gt;**
The base class containing core caching functionality. All `Qiks` instances inherit from this class and gain access to its methods.

#### **Core Methods**

| Method | Description | Signature |
|--------|-------------|-----------|
| **set** | Add/update cache entry | `set(key: K, value: V, options?: EntryItem<K, V>): void` |
| **get** | Retrieve entry value | `get(key: K): V \| null`<br>`get(key: K, options: { withTuple: true }): Array<{ key: K; value: V }> \| null` |
| **delete** | Remove entry | `delete(key: K): void` |
| **has** | Check entry existence | `has(key: K): boolean` |
| **clear** | Clear all entries | `clear(): void` |
| **size** | Get total entries | `size(): number` |
| **sizeOf** | Count entries by prefix | `sizeOf(prefix: string): number` |

#### **Collection Methods**
```ts
keys(): IterableIterator<K>
entries(): IterableIterator<[K, CacheEntry<K, V>]>
values(): IterableIterator<V>
forEach(callback: (value: V, key: K, cache: CacheStore<K, V>) => void): void
```

These methods allow you to iterate over the keys, entries, and values of the cache, or apply a callback to each entry.

#### **Event Methods**
```ts
on<T extends EventType>(event: T, listener: EventCallback<T, K, V>): void
off<T extends EventType>(event: T, listener: EventCallback<T, K, V>): void
getListeners(event: EventType): Function[]
getAllEvents(): Map<EventType, Function[]>
```

These methods are used for adding, removing, and retrieving event listeners. You can hook into various cache events, such as when an item is set or deleted.

#### **Advanced Methods**
```ts
namespace<T extends string = string>(namespace: T): CacheStoreWithNamespace<K, V>
getCacheStats(): CacheMetrics
isCacheFull(): boolean
```

- `namespace(namespace: string)` - Creates or accesses a cache namespace. Useful for segregating different types of data within a cache.
- `getCacheStats()` - Retrieves metrics about the cache, such as hit/miss ratio and size.
- `isCacheFull()` - Checks if the cache has reached its maximum size.

---

## **Configuration Interfaces**

---

### **EntryItem&lt;K, V&gt;**
Configuration object for cache entries in the `set()` method.

```ts
interface EntryItem<K, V> {
  ttl?: number                // Milliseconds until expiration
  dependsOn?: K               // Key that this entry depends on for cascading invalidation
  onExpire?: (key: K, value: V) => void  // Callback for expiration events
  isLocked?: boolean          // Prevents automatic eviction
  tag?: string                // Allows categorization of cache entries
}
```
**Parameters**  
- `ttl` (optional) - The time-to-live for the cache entry in milliseconds.
- `dependsOn` (optional) - The key that this entry depends on. If the dependent key is removed or expires, this entry will also be invalidated.
- `onExpire` (optional) - A custom callback that is executed when the cache entry expires.
- `isLocked` (optional) - If `true`, this prevents the cache entry from being evicted, even if the cache is full.
- `tag` (optional) - A tag to categorize or group cache entries.

---

### **QueryOptions&lt;K&gt;**
Options for `get()` operations.

```ts
interface QueryOptions<K> {
  withTuple?: boolean       // Return {key, value} pairs
  prefix?: string           // Filter by key prefix
  filter?: (key: K, value: V) => boolean // Custom filter
}
```

**Parameters**  
- `withTuple` (optional) - If `true`, returns an array of key-value pairs (tuples) instead of just the value.
- `prefix` (optional) - Filters results to only include keys with the specified prefix.
- `filter` (optional) - A custom filter function to further narrow down the entries returned by `get()`.

---

## **Event System**

### **EventType**
The available events in the QIKS event system. These events can be hooked into using `on()` and `off()` methods.

```ts
enum EventType {
  // Core Operations
  Set = 'cache:item:set',
  Get = 'cache:item:get',
  Delete = 'cache:item:delete',
  
  // State Changes
  Expire = 'cache:item:expire',
  Change = 'cache:item:change',
  Update = 'cache:item:updated',
  
  // Cache Management
  Miss = 'cache:missed',
  Hit = 'cache:hit',
  Clear = 'cache:cleared',
  
  // System Events
  Rebuild = 'cache:rebuilding',
  OperationError = 'cache:error:operation',
  CriticalFailure = 'cache:error:critical',
  StatisticsUpdated = 'cache:stats:updated'
}
```

---

## **Storage Adapters**

### **StorageAdapter&lt;K, V&gt;**
Interface for custom storage implementations:

```ts
interface StorageAdapter<K, V> {
  set(key: K, value: V): void
  get(key: K): V | undefined
  has(key: K): boolean
  delete(key: K): void
  clear(): void
  size(): number
  keys(): IterableIterator<K>
  entries(): IterableIterator<[K, V]>
  values(): IterableIterator<V>
  forEach(callback: (value: V, key: K) => void): void
}
```

---

## **CacheTools**
Utility class providing advanced operations:

```ts
class CacheTools<K, V> {
  batchOps: BatchOps<K, V>        // Bulk operations
  functional: Functional<K, V>    // FP-style methods
  serialization: Serialization<K, V>  // Serialization utils
  fileOps: FileOps<K, V>          // File system integration
  cloner: Cloner<K, V>            // Deep cloning utilities
}
```

**Methods**  
- `batchOps` - Bulk operations like setting or deleting multiple entries at once.
- `functional` - Functional programming utilities for working with cache entries.
- `serialization` - Methods for serializing and deserializing cache entries.
- `fileOps` - Allows cache integration with the file system.
- `cloner` - Deep cloning utilities for copying cache entries.

---

## **Example Usage**

### Basic Operations
```ts
const cache = new Qiks<string, number>();

// Set with TTL and dependency
cache.set('total', 42, {
  ttl: 60_000,
  dependsOn: 'rawData'
});

// Get with tuple return
const result = cache.get('total', { withTuple: true });
// => [{ key: 'total', value: 42 }]

// Namespace usage
const userCache = cache.namespace('users');
userCache.set('u123', { name: 'Alice' });
```

### Event Handling
```ts
cache.on(EventType.Set, ({ key, entry }) => {
  console.log(`Set ${key} with Value ${entry?.value}`);
});

cache.on(EventType.Expire, ({ key }) => {
  console.error(`${key} expired!`);
});
```

### Advanced Configuration
```ts
const customCache = new Qiks({
  maxSize: 5000,
  evictionPolicy: 'LFU',
  storage: 'custom',
  adapter: customStorageImpl
});
```
