# Recipe: Reduce File Complexity

Target hotspot: [`lazyown_infinitestorage.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py)
(complexity 1.0, centrality 1.0)

1. Read dependents: `grep -n 'lazyown_infinitestorage.py' readmenator-agent/ARCHITECTURE*.md`
2. Extract functions/classes into new files in the same subsystem
3. Update imports
4. Regenerate: `readmenator .`
