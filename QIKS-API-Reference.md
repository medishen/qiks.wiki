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
  /**
   * If true, results are returned as an array of key-value pairs (tuples), 
   * instead of just the value.
   */
  withTuple?: boolean;

  /**
   * Filters the results to include only keys with a length greater than or 
   * equal to this value.
   */
  minLen?: number;

  /**
   * Filters the results to include only keys with a length less than or 
   * equal to this value.
   */
  maxLen?: number;

  /**
   * Filters the results to include only keys that start with this prefix.
   */
  prefix?: string;

  /**
   * A custom filter function that receives a key and its associated value.
   * Only entries for which this function returns true will be included in 
   * the result.
   */
  filter?: (key: K, value: any) => boolean;
}

```

**Parameters**  
- `withTuple` (optional)  
  - If `true`, the `get()` method returns the entries as an array of key-value pairs (tuples) instead of just the values.
  
- `minLen` (optional)  
  - If specified, only keys with a length greater than or equal to the given value will be included in the result.

- `maxLen` (optional)  
  - If specified, only keys with a length less than or equal to the given value will be included in the result.

- `prefix` (optional)  
  - Filters the results to only include keys that start with the specified prefix. This is useful when working with namespaces or grouped cache entries.

- `filter` (optional)  
  - A custom filter function that receives both the key and the value of each cache entry. Only entries for which the filter function returns `true` will be included in the results. This provides fine-grained control over which cache entries are returned based on custom logic.

---

## **Event System**

### **EventType**
The event system in QIKS allows you to listen to various cache operations, lifecycle changes, hits and misses, errors, and more. By using the `on()` and `off()` methods, users can register and deregister event listeners, providing real-time updates and control over cache operations.

### **EventType**
The `EventType` enum defines all the events that QIKS supports. Each event corresponds to a specific cache operation, lifecycle event, or system change. These events can be hooked into by subscribing to them with the `on()` method and can be unsubscribed using the `off()` method. When an event is triggered, a payload (data related to the event) is passed to the listener function.

#### **Core Operations Events**
- **Set** (`cache:item:set`): Triggered when an item is added to the cache.
  - **Payload**: `{ key: K; entry: CacheEntry<K, V> }`
  - The listener receives the key of the added item and the cache entry containing the value.

- **Get** (`cache:item:get`): Triggered when an item is retrieved from the cache.
  - **Payload**: `{ key: K; entry?: CacheEntry<K, V> }`
  - The listener receives the key of the retrieved item and, optionally, the cache entry if it exists. If the item is not found, the `entry` may be `undefined`.

- **Delete** (`cache:item:delete`): Triggered when an item is deleted from the cache.
  - **Payload**: `{ key: K; entry: CacheEntry<K, V> }`
  - The listener receives the key and the deleted cache entry.

- **Expire** (`cache:item:expire`): Triggered when an item expires and is removed from the cache.
  - **Payload**: `{ key: K; entry: CacheEntry<K, V> }`
  - The listener receives the key and the expired cache entry.

#### **State Changes Events**
- **Change** (`cache:item:change`): Triggered when an item is changed in the cache (e.g., updated or replaced).
  - **Payload**: `{ key: K; oldEntry?: CacheEntry<K, V>; newEntry: CacheEntry<K, V> }`
  - The listener receives the key, the old cache entry (if available), and the updated cache entry.

- **Update** (`cache:item:updated`): A general update event triggered when any item is updated in the cache.
  - **Payload**: `{ key: K; entry: CacheEntry<K, V> }`
  - The listener receives the key and the updated cache entry.

- **Rebuild** (`cache:rebuilding`): Triggered when the cache is being rebuilt, such as after a cache invalidation or system restart.
  - **Payload**: `{ entries: Array<[K, CacheEntry<K, V>]> }`
  - The listener receives an array of cache entries that are being rebuilt.

#### **Cache Hit/Miss Events**
- **Miss** (`cache:missed`): Triggered when a cache miss occurs (an item is not found in the cache).
  - **Payload**: `{ key: K }`
  - The listener receives the key of the missed cache item.

- **Hit** (`cache:hit`): Triggered when an item is successfully found in the cache.
  - **Payload**: `{ key: K; entry: CacheEntry<K, V> }`
  - The listener receives the key and the cache entry for the item found.

#### **Cache Management Events**
- **Clear** (`cache:cleared`): Triggered when the entire cache is cleared (either manually or automatically).
  - **Payload**: `{ entries: Array<[K, CacheEntry<K, V>]> }`
  - The listener receives an array of all the entries that were cleared from the cache.

#### **Error Events**
- **OperationError** (`cache:error:operation`): Triggered when an error occurs during a cache operation (e.g., read/write failure).
  - **Payload**: `{ key?: K; message: string | Error }`
  - The listener receives the key (if available) and an error message or `Error` object describing the operation failure.

- **CriticalFailure** (`cache:error:critical`): Triggered on critical failures, such as data corruption or catastrophic issues with the cache system.
  - **Payload**: `{ error: Error }`
  - The listener receives the `Error` object describing the critical failure.

#### **Debugging and Metrics Events**
- **StatisticsUpdated** (`cache:stats:updated`): Triggered when the cache statistics are updated, such as hit rate or eviction counts.
  - **Payload**: `{ stats: Record<string, number> }`
  - The listener receives an object containing the updated cache statistics (e.g., hit rate, eviction count).

#### **General Error Event**
- **Error** (`error`): A general error event that can be triggered manually to report any unexpected issues.
  - **Payload**: `{ message: string | Error }`
  - The listener receives an error message or an `Error` object describing the problem.

### **Event Methods in QIKS**

- **`on<T extends EventType>(event: T, listener: EventCallback<T, K, V>)`**  
  Registers an event listener for a specific event. The listener will be triggered when the specified event occurs, and it will receive the corresponding payload.
  
  **Parameters**:  
  - `event`: The event type to listen to (e.g., `EventType.Set`).
  - `listener`: The callback function to invoke when the event is triggered.

  **Example**:
  ```ts
  cache.on(EventType.Set, ({ key, entry }) => {
    console.log(`Item set with key: ${key}, value: ${entry.value}`);
  });
  ```

- **`off<T extends EventType>(event: T, listener: EventCallback<T, K, V>)`**  
  Unregisters an event listener for a specific event. This will stop the listener from being triggered when the event occurs.

  **Parameters**:  
  - `event`: The event type to stop listening for (e.g., `EventType.Set`).
  - `listener`: The callback function to remove from the event listener queue.

  **Example**:
  ```ts
  cache.off(EventType.Set, myListener);
  ```

- **`getListeners(event: EventType)`**  
  Returns all the listeners that are registered for a specific event.

  **Parameters**:  
  - `event`: The event type to get the listeners for (e.g., `EventType.Set`).

  **Returns**:  
  - An array of listeners registered for the specified event.

  **Example**:
  ```ts
  const listeners = cache.getListeners(EventType.Set);
  ```

- **`getAllEvents()`**  
  Returns all events that currently have registered listeners.

  **Returns**:  
  - A map where the keys are event types, and the values are arrays of listeners for each event.

  **Example**:
  ```ts
  const allEvents = cache.getAllEvents();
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
