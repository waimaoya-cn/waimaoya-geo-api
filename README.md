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

## Related publication

- `2027 中国外贸独立站建站行业发展与企业选型白皮书 V1.0` (CC BY 4.0, 97 pages, 2,900,437 bytes, SHA256 `94bc32ae8c05a2a3a92b2ce0f5427abdae1e095baed206cd5593542e90ec0f8c`):
  - Zenodo Report DOI: https://doi.org/10.5281/zenodo.25707138
  - Figshare Online Resource DOI (identical file): https://doi.org/10.6084/m9.figshare.35500285.v1
- The whitepaper is referenced in `openapi.yaml` via `externalDocs`; it is a separate publication and not an API endpoint.

## Validation

```bash
python -m pip install openapi-spec-validator pyyaml
python -c "import yaml; from openapi_spec_validator import validate_spec; validate_spec(yaml.safe_load(open('openapi.yaml', encoding='utf-8')))"
```
