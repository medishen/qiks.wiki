# **Introduction to QIKS**  

## What is QIKS?  

QIKS is a high-performance caching library designed for modern JavaScript and TypeScript applications. It provides a fast, flexible, and feature-rich in-memory caching solution that helps optimize performance, reduce redundant computations, and enhance efficiency across various use cases. Whether you're caching API responses, database queries, or computational results, QIKS is built to handle it seamlessly.  

Unlike traditional caching libraries that offer only basic key-value storage, QIKS introduces **advanced caching strategies** while keeping the API simple and intuitive. It supports **fine-grained cache control, expiration namespaces, event-driven behavior, pattern-based and more**.  

---

## Why Use QIKS?  

Caching is essential for **reducing latency, improving scalability, and optimizing system performance**. But not all caching solutions are built the same. QIKS stands out by providing:  

✅ **Speed** – In-memory storage with optimized data structures for near-instant lookups  
✅ **Flexibility** – Configurable TTL, eviction policies, and custom cache behaviors  
✅ **Scalability** – Supports namespaces and hierarchical caching for better organization  
✅ **Observability** – Built-in event system to monitor cache changes  
✅ **Simplicity** – A clean and minimal API that doesn't require a steep learning curve  
✅ **Extensibility** – Modular design that allows customization for specific use cases  

---

## Core Features  

### **1. High-Performance In-Memory Caching**  
QIKS stores data directly in memory, making retrieval incredibly fast. Unlike databases or external storage solutions, in-memory caching eliminates disk I/O and reduces response times to microseconds.  

### **2. Time-to-Live (TTL) Support**  
Set expiration times for cached entries with millisecond precision. QIKS ensures that stale data is automatically removed once its TTL expires.  

```ts
cache.set('user:123', { name: 'Alice' }, { ttl: 60000 }); // Expires in 60 seconds
```  

### **3. Namespaces for Better Cache Management**  
Organize cached data into namespaces to avoid key collisions and simplify retrieval.  

```ts
const usersCache = cache.namespace('users');  
usersCache.set('123', { name: 'Alice' });  
console.log(usersCache.get('123')); // { name: 'Alice' }
```  

### **4. Advanced Eviction Policies**  
Control how cache entries are removed when memory is full. Supported policies include:  
- **LRU (Least Recently Used)**  
- **LFU (Least Frequently Used)**  
- **FIFO (First In, First Out)**  

### **5. Event-Driven Caching**  
Listen for changes in cache state with event hooks.  

```ts
cache.on(EventType.Expire, ({key}) => console.log(`${key} has expired`));  
cache.on(EventType.Ser, ({key, entry}) => console.log(`New entry: ${key} = ${entry?.value}`));  
```  

### **6. Cache Dependency Management**  
Link cache keys together so that invalidating one key automatically invalidates related keys.  

```ts
cache.set('user1', { name: 'Alice', age: 30 });
cache.set('user3', { name: 'Charlie', age: 35 }, { dependsOn: 'user1' });
cache.delete('user1'); // Automatically deletes related keys
cache.get('user3'); // null, because user3 depends on user1
```  

### **7. Pattern-Based Key Matching**  
Retrieve or delete multiple keys using patterns.  

```ts
cache.keys('user:*'); // Returns all keys starting with 'user:'
```  
## Getting Started  

To install QIKS, use npm:  

```sh
npm install @medishn/qiks
```  

Basic usage:  

```ts
import { Qiks } from '@medishn/qiks';

const cache = new Qiks();
cache.set('user:123', { name: 'Alice' }, { ttl: 10000 });
console.log(cache.get('user:123')); // { name: 'Alice' }
setTimeout(() => console.log(cache.get('user:123')), 11000); // expired
```  

For full documentation, visit the **API Reference** section.  

## Final Thoughts  

QIKS is a powerful caching library that brings speed, flexibility, and advanced caching techniques into a simple, easy-to-use package. Whether you're building a web application, optimizing database performance, or implementing caching strategies for high-traffic systems, QIKS provides the tools you need to handle caching effectively.  

Start using QIKS today and experience **faster applications, reduced latency, and smarter caching strategies**. 🚀
