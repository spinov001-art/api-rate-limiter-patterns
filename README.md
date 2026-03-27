# API Rate Limiter Patterns 🚦

> Production patterns for handling API rate limits — retry strategies, queue systems, token buckets

## The Problem

Every API has rate limits. Hit them, and your app breaks. This repo contains **battle-tested patterns** for handling rate limits gracefully.

## Pattern 1: Token Bucket (Most Common)

```python
import time
from threading import Lock

class TokenBucket:
    def __init__(self, rate: float, capacity: int):
        self.rate = rate          # tokens per second
        self.capacity = capacity
        self.tokens = capacity
        self.last_time = time.monotonic()
        self.lock = Lock()
    
    def acquire(self) -> bool:
        with self.lock:
            now = time.monotonic()
            elapsed = now - self.last_time
            self.tokens = min(self.capacity, self.tokens + elapsed * self.rate)
            self.last_time = now
            if self.tokens >= 1:
                self.tokens -= 1
                return True
            return False
    
    def wait(self):
        while not self.acquire():
            time.sleep(1 / self.rate)

# Usage: 10 requests per second
limiter = TokenBucket(rate=10, capacity=10)
limiter.wait()  # Blocks until token available
response = requests.get("https://api.example.com/data")
```

## Pattern 2: Exponential Backoff with Jitter

```python
import random
import time
import requests

def fetch_with_backoff(url, max_retries=5):
    for attempt in range(max_retries):
        response = requests.get(url)
        if response.status_code == 429:
            retry_after = int(response.headers.get("Retry-After", 0))
            wait = max(retry_after, (2 ** attempt) + random.uniform(0, 1))
            print(f"Rate limited. Waiting {wait:.1f}s (attempt {attempt+1})")
            time.sleep(wait)
            continue
        return response
    raise Exception(f"Failed after {max_retries} retries")
```

## Pattern 3: Sliding Window Counter

```python
import time
from collections import deque

class SlidingWindow:
    def __init__(self, max_requests: int, window_seconds: int):
        self.max_requests = max_requests
        self.window = window_seconds
        self.timestamps = deque()
    
    def allow(self) -> bool:
        now = time.monotonic()
        while self.timestamps and now - self.timestamps[0] > self.window:
            self.timestamps.popleft()
        if len(self.timestamps) < self.max_requests:
            self.timestamps.append(now)
            return True
        return False

# 100 requests per minute
window = SlidingWindow(100, 60)
```

## Common API Rate Limits

| API | Free Tier | Authenticated |
|-----|-----------|--------------|
| GitHub API | 60/hr | 5,000/hr |
| Twitter/X API | 15/15min | 300/15min |
| OpenAI API | 3/min (free) | 3,500/min |
| Google Maps | 0 | 50/sec |
| Stripe API | 100/sec | 100/sec |
| Dev.to API | 30/30sec | 30/30sec |
| HN Firebase | unlimited | unlimited |

## Related Resources

- [Awesome Free APIs](https://github.com/spinov001-art/awesome-free-apis) — 200+ free APIs with rate limit info
- [Awesome Web Scraping](https://github.com/spinov001-art/awesome-web-scraping) — Scraping tools with built-in rate limiting
- [API Monetization Guide](https://github.com/spinov001-art/api-monetization-guide)



---

## Author

Built by Alex Spinov — production-grade web scrapers and data tools.

- [88+ scrapers on Apify](https://apify.com/knotless_cadence) | Email: **spinov001@gmail.com**

## License

MIT
