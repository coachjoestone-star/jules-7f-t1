# lru-cache-toolkit

A small, dependency-free LRU cache for Node.js.

```js
const LRUCache = require('lru-cache-toolkit');
const cache = new LRUCache(100);
cache.set('key', 'value');
cache.get('key');
```
