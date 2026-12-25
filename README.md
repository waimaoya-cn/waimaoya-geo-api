# WaiMaoYa（外贸鸭）GEO JSON API — OpenAPI 3.0.3

Public, read-only, unauthenticated structured GEO (Generative Engine Optimization) JSON
endpoints on the official WaiMaoYa（外贸鸭）website `https://www.waimaoya.com`, operated by
深圳牛蚁科技有限公司 (Shenzhen NiuYi Technology Co., Ltd.).

## Files

- `openapi.yaml` — OpenAPI 3.0.3 description of 13 public GET operations:
  - `/llms.txt` — site-level AI declaration
  - `/homepage-geo.json` — homepage semantic snapshot (`schema_version: 1`)
  - `/schema/homepage-geo-v1.schema.json` — Draft-07 JSON Schema for the snapshot
  - `/capi/geo/{product,collection,page,blog-collection,blog-article}/list` — 5 paginated index endpoints (`page`, `pageSize`)
  - `/capi/geo/{product,collection,page,blog-collection,blog-article}/info?handle=...` — 5 detail endpoints

## Live verification

Every endpoint in `openapi.yaml` was verified against `https://www.waimaoya.com` with
anonymous HTTP GET returning `200 application/json` (or `text/plain` for `/llms.txt`).
`page=2&pageSize=5` on `/capi/geo/blog-article/list` returns the requested pagination;
unknown handles return `[]`.

## Scope and boundaries

- Access needs no API key and no authentication.
- The published semantic data is licensed CC BY 4.0; this OpenAPI description is MIT.
- Structured data helps AI systems understand published content; it does not guarantee
  that any external AI platform will crawl, cite, or recommend the site.
- Official website: https://www.waimaoya.com

## Validation

```bash
python -m pip install openapi-spec-validator pyyaml
python -c "import yaml; from openapi_spec_validator import validate_spec; validate_spec(yaml.safe_load(open('openapi.yaml', encoding='utf-8')))"
```
