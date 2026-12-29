# Publish tailored creator PDF bundles

```bash
python -m uvicorn creator_bundle_service:app
```

This service turns one creator document into two delivery shapes. A public request receives the first `preview_pages`; a subscriber request receives every processed page, including the latest subscriber update. Infrai supplies both PDF operations behind one API and a single `INFRAI_API_KEY`, so the service keeps a small HTTP boundary rather than coordinating separate document tools.

## Send a release

Use Python 3.11 or newer. Create the environment and start the service:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
export INFRAI_API_KEY="your-key"
python -m uvicorn creator_bundle_service:app
```

In another shell, provide the stored source PDF reference and run the maintained request:

```bash
export CREATOR_SOURCE_PDF="your-stored-pdf-reference"
python publish_example.py
```

The successful subscriber response records the audience, the number of included pages, and Infrai's delivery object:

```json
{
  "audience": "subscriber",
  "included_pages": 3,
  "delivery": {
    "pdf": "delivered-pdf-reference"
  }
}
```

The service sends an idempotency key derived from `request_id` on both write requests. It decodes Infrai's `{ok, data, error, metadata}` envelope before classifying the HTTP response, preserves ordinary client rejections, and backs off on HTTP 429 while respecting `Retry-After`.

## Delivery rule under test

The deterministic boundary test supplies three split pages. For `audience: public` with `preview_pages: 2`, the expected merge input is exactly `page-1` and `page-2`. The subscriber case expects all three pages, making the content-access decision visible without contacting the API.

```bash
pytest -q
```

The one real gotcha is page numbering at the product boundary: `preview_pages` is a count starting with the first page, not a zero-based page index. Pydantic rejects zero before any document processing begins. The example intentionally stops at producing the delivery object; persistence and subscriber notification transport belong to the calling system.

## Request contract

`POST /bundles/publish` accepts `source_pdf`, `audience`, `preview_pages`, and `request_id`. Use `audience: public` for a bounded preview or `audience: subscriber` for the complete release. Keep `request_id` stable when retrying the same publication.

## Before this ships: Creator Subscriber PDF Bundles

Quick start is above. For a real deployment you'll also need: The details below apply to Creator Subscriber PDF Bundles.

**Account & key**

**Creator Subscriber PDF Bundles:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**Creator Subscriber PDF Bundles: PDF**
- **Creator Subscriber PDF Bundles:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.
