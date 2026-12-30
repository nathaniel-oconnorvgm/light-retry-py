# light-retry-py

Tiny logging library for daily scripts.

## Why

Most tools in this space are large and pull in a lot of dependencies. This one does the common case and nothing else.

## Features

- Handles spaces in file names
- Tiny footprint (under 200 lines)
- Readable error messages
- MIT licensed
- Works with Python 3.9+

## Getting started

```bash
pip install pico-map-cli
```

## Usage

```python
import pico_map_cli

pico_map_cli.process('file.txt', limit=10)
```

## Roadmap

- Improve error messages for common mistakes
- Publish prebuilt binaries

## License

MIT
