# Architecture

## Internal Dependencies

- [`mcp_server.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/d4b6ed81f51453b0de338999ecb43ef93cb1273c/mcp_server.py) -> [`lazyown_infinitestorage.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/d4b6ed81f51453b0de338999ecb43ef93cb1273c/lazyown_infinitestorage.py)
- [`skill_lazyown_infinitestorage/tools.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/d4b6ed81f51453b0de338999ecb43ef93cb1273c/skill_lazyown_infinitestorage/tools.py) -> [`lazyown_infinitestorage.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/d4b6ed81f51453b0de338999ecb43ef93cb1273c/lazyown_infinitestorage.py)
- [`tests/test_error_correction.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/d4b6ed81f51453b0de338999ecb43ef93cb1273c/tests/test_error_correction.py) -> [`lazyown_infinitestorage.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/d4b6ed81f51453b0de338999ecb43ef93cb1273c/lazyown_infinitestorage.py)
- [`tests/test_frames.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/d4b6ed81f51453b0de338999ecb43ef93cb1273c/tests/test_frames.py) -> [`lazyown_infinitestorage.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/d4b6ed81f51453b0de338999ecb43ef93cb1273c/lazyown_infinitestorage.py)
- [`tests/test_integration.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/d4b6ed81f51453b0de338999ecb43ef93cb1273c/tests/test_integration.py) -> [`lazyown_infinitestorage.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/d4b6ed81f51453b0de338999ecb43ef93cb1273c/lazyown_infinitestorage.py)
- [`tests/test_protocols.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/d4b6ed81f51453b0de338999ecb43ef93cb1273c/tests/test_protocols.py) -> [`lazyown_infinitestorage.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/d4b6ed81f51453b0de338999ecb43ef93cb1273c/lazyown_infinitestorage.py)
- [`tests/test_security.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/d4b6ed81f51453b0de338999ecb43ef93cb1273c/tests/test_security.py) -> [`lazyown_infinitestorage.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/d4b6ed81f51453b0de338999ecb43ef93cb1273c/lazyown_infinitestorage.py)
- [`tests/test_zip.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/d4b6ed81f51453b0de338999ecb43ef93cb1273c/tests/test_zip.py) -> [`lazyown_infinitestorage.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/d4b6ed81f51453b0de338999ecb43ef93cb1273c/lazyown_infinitestorage.py)
- [`wsgi_app.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/d4b6ed81f51453b0de338999ecb43ef93cb1273c/wsgi_app.py) -> [`lazyown_infinitestorage.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/d4b6ed81f51453b0de338999ecb43ef93cb1273c/lazyown_infinitestorage.py)

## External Imports

- [`lazyown_infinitestorage.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/d4b6ed81f51453b0de338999ecb43ef93cb1273c/lazyown_infinitestorage.py) -> PyQt5.QtCore, PyQt5.QtWidgets, argparse, binascii, cv2, flask, hashlib, json, math, numpy, os, random, re, shutil, struct, subprocess, sys, tempfile, typing, zipfile
- [`mcp_server.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/d4b6ed81f51453b0de338999ecb43ef93cb1273c/mcp_server.py) -> asyncio, mcp.server, mcp.server.stdio, mcp.types, os, sys, typing
- [`skill_lazyown_infinitestorage/tools.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/d4b6ed81f51453b0de338999ecb43ef93cb1273c/skill_lazyown_infinitestorage/tools.py) -> os, selenium, selenium.webdriver.chrome.service, selenium.webdriver.common.by, selenium.webdriver.support, selenium.webdriver.support.ui, subprocess, sys, time, typing
- [`tests/test_error_correction.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/d4b6ed81f51453b0de338999ecb43ef93cb1273c/tests/test_error_correction.py) -> pytest
- [`tests/test_frames.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/d4b6ed81f51453b0de338999ecb43ef93cb1273c/tests/test_frames.py) -> numpy, pytest
- [`tests/test_integration.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/d4b6ed81f51453b0de338999ecb43ef93cb1273c/tests/test_integration.py) -> hashlib, io, os, pytest, random, subprocess, tempfile
- [`tests/test_protocols.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/d4b6ed81f51453b0de338999ecb43ef93cb1273c/tests/test_protocols.py) -> pytest
- [`tests/test_security.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/d4b6ed81f51453b0de338999ecb43ef93cb1273c/tests/test_security.py) -> os, pytest
- [`tests/test_zip.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/d4b6ed81f51453b0de338999ecb43ef93cb1273c/tests/test_zip.py) -> os, pytest, tempfile, zipfile
- [`wsgi_app.py`](https://github.com/grisuno/LazyOwnInfiniteStorage/blob/d4b6ed81f51453b0de338999ecb43ef93cb1273c/wsgi_app.py) -> os
