# guo-zhiah-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m guo_zhiah_kit.cli --help
```

```python
from guo_zhiah_kit.core import GuoZhiahTool

tool = GuoZhiahTool()
print(tool)
```

## Layout

```
guo_zhiah_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 guo-zhiah
