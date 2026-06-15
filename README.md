# RobotRules — robots.txt parser & crawl-rate limiter

**Used in 0+ public GitHub repositories.** ![GitHub](https://img.shields.io/badge/in%20use-0%2B%20repos-blue)

Parses robots.txt exclusion rules and tracks per-host fetch counts, freshness and politeness intervals — a small standalone alternative to the stdlib robotparser, with crawl-rate limiting built in.

By **Vivake Gupta** (2001). This repository keeps the full lineage in version
control: the original release and a faithful Python 3 modernization
(`git log RobotRules.py` walks the evolution).

## Used by (a sample)
- A standalone robots.txt exclusion parser with per-host politeness/rate tracking.

## Usage
```python
from RobotRules import RobotFileParser
rp = RobotFileParser('http://example.com/robots.txt')
rp.read()
print(rp.can_fetch('mybot', 'http://example.com/page'))
```

## License
GPL-2.0-or-later, per the original header.
