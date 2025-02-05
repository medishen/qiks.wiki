# **QIKS API Reference**

## **Core Classes**

### **Qiks&lt;K, V&gt;**
Main cache class extending `CacheStore`. Inherits all cache functionality.

**Type Parameters**  
- `K` - Key type (default: `string`)  
- `V` - Value type (default: `string`)  

**Constructor**  
```ts
new Qiks<K, V>(options?: CacheConfig<K, V>)
```

**Example**  
```ts
const cache = new Qiks<number, User>({
  maxSize: 1000,
  evictionPolicy: 'LRU'
});
```

---

### **CacheStore&lt;K, V&gt;**
Base class containing core caching functionality. All Qiks instances inherit these methods.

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

#### **Event Methods**
```ts
on<T extends EventType>(event: T, listener: EventCallback<T, K, V>): void
off<T extends EventType>(event: T, listener: EventCallback<T, K, V>): void
getListeners(event: EventType): Function[]
getAllEvents(): Map<EventType, Function[]>
```

#### **Advanced Methods**
```ts
namespace<T extends string = string>(namespace: T): CacheStoreWithNamespace<K, V>
getCacheStats(): CacheMetrics
isCacheFull(): boolean
```

---

## **Configuration Interfaces**

### **CacheConfig&lt;K, V&gt;**
Main configuration object for cache initialization.

```ts
interface CacheConfig<K, V> {
  maxSize?: number          // Maximum entries (default: 1000)
  evictionPolicy?: 'LRU' | 'LFU' | 'MRU'  // Eviction strategy
  storage?: 'map' | 'weakmap' | 'custom'  // Storage backend
  adapter?: StorageAdapter<K, CacheEntry<K, V>>  // Custom storage
}
```

---

### **EntryItem&lt;K, V&gt;**
Cache entry configuration for `set()` operations.

```ts
interface EntryItem<K, V> {
  ttl?: number              // Milliseconds until expiration
  dependsOn?: K             // Dependent keys for cascade invalidation
  onExpire?: (key: K, value: V) => void  // Expiration callback
  isLocked?: boolean        // Prevent automatic eviction
  tag?: string              // Categorization tag
}
```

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

---

## **Event System**

### **EventType**
All available cache events:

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
