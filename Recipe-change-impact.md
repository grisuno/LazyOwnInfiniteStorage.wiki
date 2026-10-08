# Recipe: Change a File Safely

Riskiest file: [`lazyown_infinitestorage.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/25bef4df9a2fc8b2992e11ea34360de7d6911981/lazyown_infinitestorage.py) (7 dependents)

1. Who depends on it: `grep -n -- '-> `<file>`' readmenator-agent/ARCHITECTURE*.md`
2. Its public surface: `grep -n '`<file>:' readmenator-agent/API*.md`
3. Known risks: `grep -n '<file>' readmenator-agent/GOTCHAS.md readmenator-agent/SECURITY.md`
4. Keep signatures stable or update every importer found in step 1
5. Regenerate: `readmenator .`
