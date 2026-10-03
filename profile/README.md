<p align="center">
  <img src="banner-en.png" alt="unmaskdoc — trust yourself" width="100%">
</p>

**unmaskdoc** scans documents for **hidden instructions aimed at AI** (prompt injection) — before the file reaches your LLM, ATS, RAG pipeline or agent.

A CV with white-on-white text. A PDF with a 0.5 pt line outside the page. An email that tells your agent to *“ignore previous instructions”*. People don’t see it. Models read every word.

### What it checks

| Layer | Examples |
|---|---|
| **File structure** | white / micro text, text outside the page, invisible render modes, metadata, comments, embedded JavaScript, attachments, e-invoice XML |
| **Content** | instruction phrases in 10 languages, base64 / hex / URL encodings, homoglyphs, invisible Unicode characters |

**Formats:** PDF · DOCX · HTML · TXT · MD

### How it decides

Every scan returns one verdict with machine-readable reasons:

`ALLOW` · `REVIEW` · `BLOCK` · `UNKNOWN`

- **Deterministic** — no LLM inside the scanner, same file → same result.
- **Fail-closed** — if a file can’t be parsed safely, it is never silently allowed.
- **Private by design** — the file is deleted right after the scan; no cookies, no IP logging.

### Try it

- **Web check (free):** https://unmaskdoc.eu — 10 scans / day
- **API:** `POST /v1/scan` with an `X-API-Key` header — request a key at kontakt@unmaskdoc.eu

```bash
curl -s https://unmaskdoc.eu/v1/scan \
  -H "X-API-Key: $UNMASKDOC_KEY" \
  -F "file=@cv.pdf" \
  -F "profile=recruiting"
```

```json
{ "verdict": "REVIEW", "profile": "recruiting", "reasons": ["policy:hidden_text"], "findings": ["…"] }
```

- **Self-host:** a Docker container that runs fully offline on your own server.

### Integrations (in progress)

n8n node · MCP server · GitHub Action — clients for the API will be published here as open source.

---

🇵🇱 **unmaskdoc** wykrywa ukryte polecenia dla AI w dokumentach, zanim trafią do modelu. Darmowy test: https://unmaskdoc.eu

<p align="center"><b>Zaufaj sobie.</b> · Trust yourself.</p>
