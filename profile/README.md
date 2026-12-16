<p align="center">
  <img src="banner-en.png" alt="UnmaskDoc — trust yourself" width="100%">
</p>

# UnmaskDoc

UnmaskDoc checks documents for hidden instructions aimed at AI before the files reach an assistant, recruiting system, or document pipeline. The public scanner runs on **engine v0.7**.

## Start here

| Option | Access |
| --- | --- |
| [Free web scanner](https://unmaskdoc.eu/?lang=en) | Available now, 10 scans per day. Choose **Documents** for general files or **Recruiting** for CVs and cover letters. |
| Hosted API | Access by arrangement. Existing keys use the endpoints below. Paid subscriptions are not currently available for self-service purchase. |
| Self-hosted Docker | Available by arrangement for teams that want to run the scanner on their own infrastructure. |

[See plans](https://unmaskdoc.eu/?lang=en#pricing) · [Ask about API or self-hosting](mailto:kontakt@unmaskdoc.eu) · [Polski](https://unmaskdoc.eu/?lang=pl) · [Deutsch](https://unmaskdoc.eu/?lang=de)

## What it checks

- **Formats:** PDF, DOCX, HTML/HTM, TXT and Markdown. The web form displays a 20 MB limit.
- **Document structure and text:** hidden text, selected metadata and embedded content, and suspicious instructions or encodings in extracted text. Engine v0.7 adds checks for PDF `ActualText`, alt text in DOCX drawings, and more ways HTML can hide text.
- **Scan coverage:** the scanner reads existing text layers, including text added by OCR. It does not run OCR on image pixels. An image-only PDF that cannot be inspected is reported as `UNKNOWN`.

| Verdict | Meaning |
| --- | --- |
| `ALLOW` | No rule triggered within the inspected content. |
| `REVIEW` | A signal needs human review. |
| `BLOCK` | The scanner found a signal that meets its blocking rules. |
| `UNKNOWN` | The scanner could not complete part of the inspection with sufficient coverage. |

The scanner runs without an LLM. Uploaded file contents are removed after the scan. The hosted service retains scan metadata as described in the [privacy policy](https://unmaskdoc.eu/prywatnosc?lang=en).

## API quickstart

Base URL: `https://unmaskdoc.eu`. To request access, write to [kontakt@unmaskdoc.eu](mailto:kontakt@unmaskdoc.eu).

| Method and path | Access | Purpose |
| --- | --- | --- |
| `GET /v1/health` | Public | Service availability. |
| `POST /v1/scan` | `X-API-Key` | Scan one document. Send `file` and optionally `profile` as multipart form fields. |
| `GET /v1/version` | `X-API-Key` | API, engine and scanner version details. |

Set `UNMASKDOC_KEY` to an issued key, then send a file. Use `secure_ingress` (the default) for general documents or `recruiting` for CVs and cover letters.

```bash
curl --fail-with-body --silent --show-error https://unmaskdoc.eu/v1/scan \
  -H "X-API-Key: ${UNMASKDOC_KEY}" \
  -F "file=@document.pdf" \
  -F "profile=secure_ingress"
```

Example successful response for a clean synthetic document. `<build-id>` stands for the engine build suffix returned to authenticated clients.

```json
{
  "verdict": "ALLOW",
  "profile": "secure_ingress",
  "engine_version": "engine-v0.7+<build-id>",
  "sha256": "7a07f50d182ca250aa2b886fda8dd9a3b4d3009a027672fd766554721a040dbb",
  "reasons": [],
  "findings": [],
  "scan_ms": 923
}
```

`reasons` is an array of strings. `findings` is an array of objects with `code`, `severity`, `channel`, `location`, `reason` and `fragment` fields. Fragments are redacted when present.

Without a valid key, protected endpoints return HTTP `401`. Handle `429` for rate limits and `503` when the service is busy or unavailable. Where provided, use the `Retry-After` header before retrying.

## Integrations

n8n, MCP and a GitHub Action are planned. This profile repository does not currently distribute those clients.

## Kontakt / Contact

**PL:** [Darmowy skaner dokumentów](https://unmaskdoc.eu/?lang=pl) działa na silniku **v0.7**. W sprawie API lub uruchomienia kontenera na własnym serwerze napisz na [kontakt@unmaskdoc.eu](mailto:kontakt@unmaskdoc.eu).

[Terms](https://unmaskdoc.eu/regulamin?lang=en) · [Privacy](https://unmaskdoc.eu/prywatnosc?lang=en) · [Security contact](https://unmaskdoc.eu/bezpieczenstwo?lang=en)
