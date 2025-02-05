# **Core Concepts**  

QIKS is designed as a **fast, flexible, and feature-rich caching library** for JavaScript and TypeScript. It provides a high-performance **in-memory caching solution** optimized for various use cases, such as caching API responses, database queries, session data, and temporary computations. Unlike traditional caching libraries, QIKS introduces advanced features like **TTL (Time-to-Live), eviction policies, event-driven actions, namespace management, and dependency tracking** to offer a more powerful and flexible caching experience.

This document provides a **detailed, comprehensive, and in-depth explanation** of QIKS, focusing specifically on the **CacheStore**, which forms the backbone of the library.

---

## **How QIKS Works**  

At its core, QIKS operates as a **key-value store** for caching data in memory. Every cache entry is associated with a unique key, allowing efficient storage and retrieval. However, QIKS extends beyond a simple key-value store by introducing additional lifecycle management mechanisms, event-driven updates, and intelligent eviction strategies to enhance its usability and performance.

### **Core Lifecycle of QIKS**

The **CacheStore** is the central repository managing all cache entries in QIKS. It handles data storage, TTL enforcement, eviction strategies, event triggers, namespaces, and dependencies. The lifecycle of a cache entry follows four main stages:

1. **Adding and Storing Data**
2. **Expiration and Automatic Cleanup**
3. **Eviction and Memory Management**
4. **Retrieval and Updates**

Let's explore these stages in detail:

---

### **1. Adding and Storing Data**

Cache entries are added using the `set()` method, which allows defining a key, a value, and additional options such as TTL, dependencies, and event hooks.

```ts
cache.set('user1', { name: 'Alice', age: 30 }, { ttl: 60000 });
```

- The above command stores an object `{ name: 'Alice', age: 30 }` under the key `'user1'`.
- The TTL (time-to-live) is set to 60,000 milliseconds (1 minute), meaning the entry will be automatically deleted after 60 seconds.
- If no TTL is defined, the entry remains in cache indefinitely until explicitly removed.

---

### **2. Expiration and Automatic Cleanup**

Each cache entry in QIKS can have a **TTL (Time-to-Live)**, which determines how long it remains in memory. When the TTL expires, the entry is automatically removed from the CacheStore.

#### **Expiration Handling**

- Entries with a TTL are **scheduled for automatic removal**.
- When an entry expires, QIKS triggers the **`EventType.Expired`** event.
- Expired entries can trigger **custom callbacks**, allowing additional actions like logging or refreshing the data.

```ts
cache.on(EventType.Expired, (entry) => {
  console.log(`Cache entry for ${entry.key} expired.`);
});
```

#### **Explicit Expiration Callbacks**

A custom expiration callback can be defined at the time of insertion:

```ts
cache.set('session1', { userId: '123' }, {
  ttl: 60000,
  onExpired: () => console.log('Session expired.')
});
```

---

### **3. Eviction and Memory Management**

To prevent excessive memory consumption, QIKS supports **eviction policies** that determine how entries are removed when the cache reaches its limit.

#### **Built-in Eviction Strategies**

1. **LRU (Least Recently Used)**: Removes the least recently accessed entries first.
2. **LFU (Least Frequently Used)**: Removes entries that are used the least.
3. **MRU (Most Recently Used)**: Removes the most recently accessed entries first.

#### **Example of LRU Policy Usage**

```ts
cache.configure({ evictionPolicy: 'LRU', maxSize: 1000 });
```

- The cache will hold up to 1,000 entries.
- When full, the **least recently used** entries are evicted first.

---

### **4. Retrieval and Updates**

#### **Fetching Cached Entries**

To retrieve an entry, use `get()`. If the key is not found or has expired, `null` is returned.

```ts
const user1 = cache.get('user1');
```

#### **Updating Entries**

Using `set()` on an existing key **overwrites the value** and **resets the TTL**.

```ts
cache.set('user1', { name: 'Alice', age: 31 }, { ttl: 60000 });
```

#### **Deleting Entries**

The `delete()` method removes entries from cache and can also trigger dependency invalidation.

```ts
cache.delete('user1');
```

---

## **Advanced Features**

### **Namespaces**

QIKS allows logical grouping of cache entries using **namespaces**.

```ts
const userCache = cache.namespace('users');
userCache.set('user1', { name: 'Alice' });
userCache.set('user2', { name: 'Bob' });
```

This enables **bulk operations** and better organization.

---

### **Event-Driven Caching**

QIKS supports event listeners for cache operations.

```ts
cache.on(EventType.Set, ({ key }) => {
  console.log(`Cache entry added: ${key}`);
});
```

Supported events:
- `Set`: When an entry is added/updated.
- `Delete`: When an entry is removed.
- `Expire`: When an entry reaches its TTL.
- `Eviction`: When an entry is evicted.

---

### **Cache Dependencies**

Dependencies ensure that related cache entries are invalidated together.

```ts
cache.set('user1', { name: 'Alice' });
cache.set('user2', { name: 'Bob' }, { dependsOn: 'user1' });

cache.delete('user1'); // 'user2' is also deleted
```

---

### **Monitoring & Metrics**

QIKS provides built-in performance tracking, including:
- **Cache Size**
- **Hit/Miss Ratio**
- **Eviction Statistics**
- **Read/Write Counts**

---

### **Pattern-Based Preloading**

Bulk retrieval using patterns:

```ts
cache.set('user:1', 'Alice');
cache.set('user:2', 'Bob');
console.log(cache.get('user:*')); // ['user:1', 'user:2']
```

---

### **Custom Storage Adapters**

Extend QIKS with custom storage backends:

```ts
class MyStorageAdapter implements StorageAdapter {
  get(key: string): any { /* custom logic */ }
  set(key: string, value: any): void { /* custom logic */ }
  delete(key: string): void { /* custom logic */ }
}
```

---

## **Conclusion**

QIKS is a **powerful and flexible caching solution** for JavaScript and TypeScript applications. It offers robust **in-memory storage**, **advanced eviction strategies**, **event-driven caching**, **TTL expiration**, and **dependency management**. Whether you’re caching API responses, session data, or database queries, QIKS provides a comprehensive and high-performance solution.

Ready to explore more? Check out the **API Reference** next! 🚀

