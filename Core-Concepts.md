# **Core Concepts**  

QIKS is built to be a fast, flexible, and feature-rich caching library for JavaScript and TypeScript. It’s designed to provide a powerful in-memory caching solution that works efficiently across various scenarios, whether you’re caching API responses, database queries, or any other temporary data.  

This page goes deep into how QIKS works, its core principles, and the ideas that make it different from other caching libraries.

## **How QIKS Works**  

QIKS operates primarily as a **key-value store** for in-memory caching. Data is stored against unique keys, and you can retrieve or manipulate that data using the same key later. However, QIKS goes beyond a simple cache by incorporating advanced features like **TTL (Time-to-Live), custom eviction policies, event-driven actions**, and **namespace management**. Let’s break down the core life cycle of QIKS and its components, focusing specifically on the **CacheStore**, which is the heart of the package's functionality.

### **Core Lifecycle of QIKS**

The **CacheStore** is the central repository that manages all the cache entries in QIKS. It’s responsible for storing the data, applying TTLs, eviction strategies, and supporting advanced features like namespaces, event triggers, and key dependencies. The lifecycle of a cache entry in QIKS revolves around how it’s added, updated, invalidated, and evicted.


#### **Cache Entry Lifecycle**

- **Adding Cache Entries**:  
   Cache entries are added using the `set()` method. When you add an entry, you specify a key and a value. Additionally, you can define a TTL (time-to-live) for automatic expiration or provide options like dependencies or custom events.

   ```ts
   cache.set('user1', { name: 'Alice', age: 30 }, { ttl: 60000 });
   ```

   This will store the value `{ name: 'Alice', age: 30 }` under the key `'user1'`, and the entry will automatically expire after 60 seconds (1 minute). 

- **Expiration**:  
   Each cache entry in QIKS has an optional TTL. When the TTL expires, the entry is automatically removed from the CacheStore. You can define a custom expiration callback to run specific logic when an item expires.

   ```ts
   cache.on(EventType.Expired, (entry) => {
     console.log(`Cache entry for ${entry.key} expired.`);
   });
   ```

- **Updating Cache Entries**:  
   Cache entries can be updated using the `set()` method, which will overwrite existing values. If the entry has an associated TTL, it will be reset with the new expiration time.

   ```ts
   cache.set('user1', { name: 'Alice', age: 31 }, { ttl: 60000 });
   ```

- **Retrieving Cache Entries**:  
   Cache entries are retrieved using the `get()` method. If the key is found and hasn’t expired, the value is returned. If not, `undefined` is returned.

   ```ts
   const user1 = cache.get('user1');
   ```

- **Deleting Cache Entries**:  
   Cache entries can be manually deleted using the `delete()` method. This can also trigger dependency invalidation if other entries are dependent on the deleted item.

   ```ts
   cache.delete('user1');
   ```

### **2. Expiration and TTL (Time-to-Live)**

One of the key features of QIKS is the TTL functionality, which ensures cache entries automatically expire after a set duration. This is useful for caching data that is only valid for a limited period, like API responses, database query results, or session data.

- **Default TTL**:  
   If no TTL is specified during the cache entry creation, QIKS will set a default TTL (if configured) or let the entry live indefinitely.

- **Expiration Callbacks**:  
   When a cache entry expires, QIKS provides the option to run a callback function. This can be useful for logging, triggering cleanup actions, or notifying other parts of the application.

   ```ts
   cache.set('session1', { userId: '123' }, { ttl: 60000, onExpired: () => console.log('Session expired.') });
   ```

### **3. Eviction Policies**

QIKS offers several built-in eviction policies to determine how cache entries are removed when the cache reaches its limit. These policies can be applied globally or on a per-cache basis.

- **LRU (Least Recently Used)**:  
   This eviction strategy removes the least recently accessed items first. This is suitable when you want to keep the most frequently used data in memory while evicting less frequently accessed items.

- **LFU (Least Frequently Used)**:  
   The LFU eviction policy removes entries that are used the least often, preserving the most accessed data in the cache.

- **MRU (Most Recently Used)**:
   The MRU eviction policy removes the most recently accessed items first. This might seem counterintuitive, but it’s useful in specific scenarios where the most recently used data is expected to be short-lived, such as in situations where the cache is used for temporary or highly dynamic data. In such cases, evicting the most recent entries ensures that data that has just been accessed doesn’t stay in memory unnecessarily, leaving room for other, more persistent or frequently needed data.

### **4. Namespaces**

Namespaces in QIKS help you organize cache entries into logical groups, making it easier to manage and clear related data.

```ts
const userCache = cache.namespace('users');
userCache.set('user1', { name: 'Alice' });
userCache.set('user2', { name: 'Bob' });

console.log(userCache.get('user1')); // { name: 'Alice' }
console.log(userCache.get('user2')); // { name: 'Bob' }
```

Namespaces allow you to clear all data within a specific group without affecting the rest of the cache, enhancing modularity and isolation in large applications.


### **5. Event-Driven Caching**

QIKS introduces an event-driven approach to caching. You can listen for events such as:

- **Set**: Triggered when a cache entry is added or updated.
- **Delete**: Triggered when a cache entry is deleted.
- **Expire**: Triggered when a cache entry expires.
- **Eviction**: Triggered when an entry is evicted due to cache limitations.

```ts
cache.on(EventType.Set, ({ entry, key, type }) => {
  console.log(`Cache entry set: ${key} -> ${entry.value}`);
});
```

Events are crucial for monitoring cache activity, logging actions, or triggering other parts of your system based on cache changes.


### **6. Cache Dependencies**

Cache dependencies allow you to link cache entries together. When one entry expires, other related entries can be invalidated or deleted as well. This is essential for applications where the data is interdependent and needs to be synchronized across different parts of the system.

```ts
cache.set('user1', { name: 'Alice' });
cache.set('user2', { name: 'Bob' }, { dependsOn: 'user1' });

// Deleting 'user1' will automatically delete 'user2'
cache.delete('user1'); 
```

### **7. Monitoring and Metrics**

QIKS provides built-in metrics to track cache performance. You can monitor the following:

- **Cache Size**: The total memory usage of the cache.
- **Hit/Miss Ratio**: The ratio of cache hits versus misses.
- **Eviction Statistics**: Number of evictions performed under different strategies.
- **Read/Write Counts**: Number of times data is retrieved or updated.

This can be used for debugging, performance monitoring, and optimizing cache usage.

### **8. Pattern-Based Preloading**

QIKS supports pattern-based preloading, allowing you to bulk set or get entries based on key patterns.

```ts
cache.set('user:1', 'Alice');
cache.set('user:2', 'Bob');
console.log(cache.get('user:*')); // ['user:1', 'user:2']
```

This makes it easy to efficiently handle groups of keys, especially when working with a large set of related data.

### **9. Custom Storage Adapters**

QIKS is extendable. While it’s optimized for in-memory caching, you can write custom storage adapters to integrate with external storage solutions (e.g., file systems, databases, or distributed caches like Redis).

```ts
class MyStorageAdapter implements StorageAdapter {
  get(key: string): any { /* custom logic */ }
  set(key: string, value: any): void { /* custom logic */ }
  delete(key: string): void { /* custom logic */ }
}
```

### **When to Use QIKS**

QIKS is ideal for use cases requiring fast, in-memory caching with advanced features like TTL, event-driven updates, and eviction policies. It's perfect for API response caching, session storage, and scenarios where real-time cache monitoring and key dependencies are important.

However, for use cases requiring **distributed caching** or **persistent storage**, other solutions like Redis or databases should be used instead.

## **Final Thoughts**

QIKS is a robust, flexible, and fast caching library that offers more than just key-value storage. By providing advanced features such as TTL, eviction policies, event-driven updates, and namespace management, QIKS stands out in the world of caching libraries. It offers a highly configurable, extensible, and efficient way to manage in-memory data for various real-world applications. Whether you're building API caches, managing session data, or handling high-speed temporary storage, QIKS is a powerful solution tailored for modern JavaScript and TypeScript projects.

Want to dive deeper? Check out the **API Reference** next. 🚀