<p align="center">
  <a href="https://scrapfly.io/scrapers/fashionphile"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Fashionphile Scraper for Python. Product listings and search." width="100%">
  </picture></a>
</p>

# Fashionphile Scraper for Python

Pass a filtered category or search URL to `scrape_search`. Use `scrape_products` for the item pages you want to check.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-fashionphile) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/fashionphile-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [fashionphile.py](fashionphile.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_products` | `urls` | None |
| `scrape_search` | `url` | `max_pages` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_search '{"url": "URL", "max_pages": 1}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_search`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "brand_name": {"type": "string"},
      "product_name": {"type": "string"},
      "condition": {"type": "string"},
      "price": {"type": "integer"},
      "discounted_price": {"type": "integer"},
      "id": {"type": "integer"}
    }
  }
}
```

<details>
<summary><code>scrape_products</code> · id, title, vendor, product_type</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "id": {"type": "integer"},
      "title": {"type": "string"},
      "vendor": {"type": "string"},
      "product_type": {"type": "string"},
      "handle": {"type": "string"},
      "tags": {"type": "string"},
      "variants": {"type": "array", "items": {"type": "object"}},
      "options": {"type": "array", "items": {"type": "object"}},
      "images": {"type": "array", "items": {"type": "object"}},
      "created_at": {"type": "string"},
      "updated_at": {"type": "string"}
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/fashionphile-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
