# pookx [![PyPI](https://img.shields.io/pypi/v/pookx.svg?maxAge=2592000?style=flat-square)](https://pypi.org/project/pookx/) [![Documentation Status](https://readthedocs.org/projects/pook/badge/?version=latest)](https://pook.readthedocs.io/en/latest/?badge=latest) [![Stability](https://img.shields.io/pypi/status/pookx.svg)](https://pypi.org/project/pookx/) [![Python Versions](https://img.shields.io/pypi/pyversions/pookx.svg)](https://pypi.org/project/pookx/)

**pookx is archived and won't receive further updates. Development of pook is continuing at [h2non/pook](https://github.com/h2non/pook), and every pookx fix is in [pook 2.2.0](https://github.com/h2non/pook/releases/tag/v2.2.0).**

**To switch, uninstall pookx first, since both packages install the `pook` module: `pip uninstall pookx && pip install pook`. Your `import pook` code stays the same.**

**pookx is a maintained fork of** [pook](https://github.com/h2non/pook) **by** [h2non](https://github.com/h2non) **and contributors.**
~~Upstream development has been quiet, so this fork exists to keep shipping
fixes and new HTTP client support.~~ It is a drop-in replacement: install
`pookx` and keep `import pook`. The two packages share the same module
name, so install only one of them in a given environment. The fork is
happy to contribute its changes back upstream should development resume.


Versatile, expressive and hackable utility library for HTTP traffic mocking
and expectations made easy in [Python](http://python.org). Heavily inspired by [gock](https://github.com/h2non/gock).

To get started, read the [documentation](http://pook.readthedocs.io/en/latest/), [how it works](http://pook.readthedocs.io/en/latest/how_it_works.html), [FAQ](http://pook.readthedocs.io/en/latest/faq.html) or [examples](http://pook.readthedocs.io/en/latest/examples.html).

## Features

-  Simple, expressive and fluent API.
-  Provides both Pythonic and chainable DSL API styles.
-  Full-featured HTTP response definitions and expectations.
-  Matches any HTTP protocol primitive (URL, method, query params, headers, body...).
-  Full regular expressions capable mock expectations matching.
-  Supports most popular HTTP clients via interceptor adapters.
-  Configurable volatile, persistent or TTL limited mocks.
-  Works with unittest and pytest.
-  First-class JSON & XML support matching and responses.
-  Supports JSON Schema body matching.
-  Works in both runtime and testing environments.
-  Can be used as decorator and/or via context managers.
-  Supports real networking mode with optional traffic filtering.
-  Map/filter mocks easily for generic or custom mock expectations.
-  Custom user-defined mock matcher functions.
-  Simulated raised error exceptions.
-  Network delay simulation (only available for `aiohttp`).
-  Pluggable and hackable API.
-  Customizable HTTP traffic mock interceptor engine.
-  Supports third-party mocking engines, such as [mocket](https://github.com/mindflayer/python-mocket).
-  Fits good for painless test doubles.
-  Does not support WebSocket traffic mocking.
-  Works with cpython +3.10.
-  Supports only the current version of pypy.
-  Dependency-less: just 3 small dependencies for JSONSchema, XML tree comparison, and URL parsing.


## Supported HTTP clients

`pook` can work with multiple mock engines, however it provides a
built-in one by default, which currently supports traffic mocking in
the following HTTP clients:

-  ✔  [urllib3](https://github.com/shazow/urllib3) v1+
-  ✔  [requests](http://docs.python-requests.org/en/master/) v2+
-  ✔  [aiohttp](https://github.com/KeepSafe/aiohttp) v3+
-  ✔  [urllib](https://docs.python.org/3/library/urllib.html) / [http.client](https://docs.python.org/3/library/http.client.html)
-  ✔  [httpx](https://www.python-httpx.org/) / [httpx2](https://pydantic.dev/docs/httpx2/)

More HTTP clients can be supported progressively.

**Note**: only recent HTTP client package versions were tested.

## Installation

Using `pip` package manager (requires pip 1.8+):

```bash
pip install --upgrade pookx
```

Or install the latest sources from GitHub:

```bash
pip install git+https://github.com/jharibo/pookx.git
```


## Getting started

See ReadTheDocs documentation:

[![Documentation Status](https://readthedocs.org/projects/pook/badge/?version=latest)](https://pook.readthedocs.io/en/latest/?badge=latest)


## API

See [annotated API reference](http://pook.readthedocs.io/en/latest/api.html) documention.


## Examples

See [examples](http://pook.readthedocs.io/en/latest/examples.html) documentation for full featured code and use case examples.

Basic mocking:

```python
import pook
import requests

@pook.on
def test_my_api():
    mock = pook.get('http://twitter.com/api/1/foobar', reply=404, response_json={'error': 'not found'})

    resp = requests.get('http://twitter.com/api/1/foobar')
    assert resp.status_code == 404
    assert resp.json() == {"error": "not found"}
    assert mock.calls == 1
```

Using the chainable API DSL:

```python
import pook
import requests

@pook.on
def test_my_api():
    mock = (pook.get('http://twitter.com/api/1/foobar')
              .reply(404)
              .json({'error': 'not found'}))

    resp = requests.get('http://twitter.com/api/1/foobar')
    assert resp.json() == {"error": "not found"}
    assert mock.calls == 1
```

Using the decorator:

```python
import pook
import requests

@pook.get('http://httpbin.org/status/500', reply=204)
@pook.get('http://httpbin.org/status/400', reply=200)
def fetch(url):
    return requests.get(url)

res = fetch('http://httpbin.org/status/400')
print('#1 status:', res.status_code)

res = fetch('http://httpbin.org/status/500')
print('#2 status:', res.status_code)
```


Simple `unittest` integration:

```python
import pook
import unittest
import requests


class TestUnitTestEngine(unittest.TestCase):

    @pook.on
    def test_request(self):
        pook.get('server.com/foo').reply(204)
        res = requests.get('http://server.com/foo')
        self.assertEqual(res.status_code, 204)

    def test_request_with_context_manager(self):
        with pook.use():
            pook.get('server.com/bar', reply=204)
            res = requests.get('http://server.com/bar')
            self.assertEqual(res.status_code, 204)
```


Using the context manager for isolated HTTP traffic interception blocks:

```python
import pook
import requests

# Enable HTTP traffic interceptor
with pook.use():
    pook.get('http://httpbin.org/status/500', reply=204)

    res = requests.get('http://httpbin.org/status/500')
    print('#1 status:', res.status_code)

# Interception-free HTTP traffic
res = requests.get('http://httpbin.org/status/200')
print('#2 status:', res.status_code)
```

Example using [mocket](https://github.com/mindflayer/python-mocket) Python library as underlying mock engine:

```python
import pook
import requests
from mocket.plugins.pook_mock_engine import MocketEngine

# Use mocket library as underlying mock engine
pook.set_mock_engine(MocketEngine)

# Explicitly enable pook HTTP mocking (optional)
pook.on()

# Target server URL to mock out
url = 'http://twitter.com/api/1/foobar'

# Define your mock
mock = pook.get(url,
                reply=404, times=2,
                headers={'content-type': 'application/json'},
                response_json={'error': 'foo'})

# Run first HTTP request
requests.get(url)
assert mock.calls == 1

# Run second HTTP request
res = requests.get(url)
assert mock.calls == 2

# Assert response data
assert res.status_code == 404
assert res.json() == {'error': 'foo'}

# Explicitly disable pook (optional)
pook.off()
```


Example using Hy language (Lisp dialect for Python):

```hy
(import [pook])
(import [requests])

(defn request [url &optional [status 404]]
  (doto (.mock pook url) (.reply status))
  (let [res (.get requests url)]
    (. res status_code)))

(defn run []
  (with [(.use pook)]
    (print "Status:" (request "http://server.com/foo" :status 204))))

;; Run test program
(defmain [&args] (run))
```


## Contributing

See [contributing](./CONTRIBUTING.md) for how to contribute to Pook.

## License

MIT - Tomas Aparicio
