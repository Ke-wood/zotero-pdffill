# doipdf

**DOI in, PDF out.** Resolve a DOI to an actual PDF file from open sources — no database, no
reference manager, no library, no Mendeley/Zotero coupling.

```python
from doipdf import fetch_pdf

result = fetch_pdf("10.1038/nature12373", outdir="pdfs")
if result.ok:
    print(result.path, result.source, result.size)
```

```bash
python doipdf.py 10.1038/nature12373
python doipdf.py -o pdfs --workers 12 --list dois.txt
```

---

## Two modes, because batches and one-offs are different problems

| | Single DOI | Batch (2+ DOIs) |
|---|---|---|
| Default mode | **full** — try every mirror | **quick** — best mirror only |
| Typical time | 1–5 min | ~6s per DOI, parallel |
| Use when | you need *this* paper | you need *most* of these papers |

The reasoning: a slow mirror can take 60–90 seconds to answer. That's acceptable when you're
waiting for one paper, and ruinous when it's multiplied across 400.

### Handling the leftovers

A quick batch tells you exactly what it couldn't find, then stops:

```
0/3 fetched in 18.9s (0.16/s, quick mode)

3 not found. Quick mode only checks the best mirror,
so some of these may exist elsewhere. To try every mirror:
  re-run with --retry-slow
```

Then decide: is it worth several minutes per paper to chase these?

```bash
# second pass on just the failures, every mirror, serial
python doipdf.py --retry-slow -o pdfs --list dois.txt

# or force a mode explicitly
python doipdf.py --full 10.1234/abc        # one DOI, be thorough
python doipdf.py --quick 10.1234/abc       # one DOI, just the fast check
```

Slow retry is **serial by default** — several 90-second mirrors at once makes a run look hung.

---

## Sources, tried in order

| Source | Coverage |
|---|---|
| **Unpaywall** | Official open-access copies. Cleanest, when present |
| **arXiv** | Direct when the DOI contains `arxiv` |
| **EuropePMC** | Biomedical, PMC mirrors |
| **Sci-Hub mirrors** | Last resort, widest coverage for paywalled papers |

Override mirrors with `DOIPDF_MIRRORS` (comma-separated), set a contact address with
`DOIPDF_MAIL` (Unpaywall requires one).

### Mirror status (Nov 2026)

| Mirror | Status |
|---|---|
| `sci-hub.box` | ✅ Good — article page + PDF, ~13s per paper |
| `sci-hub.ru` | ✅ Good — same catalogue, `/storage/twin/` paths |
| `sci-hub.st` | ✅ Good as of late Nov — `/storage/zero/` paths |
| `www.sci-hub.ren` | ⚠️ Unreachable at times; 60–90s when alive |
| `sci-hub.wf` | ⚠️ "Checking your browser" — needs a real browser |
| `sci-hub.se` | ❌ Unreachable |

**If a mirror returns 403, check your proxy first.** This is the most common false alarm:
going through a proxy (Clash, corporate VPN) makes mirrors return a ~900-byte stub instead of
the article. Direct connections work fine. `doipdf` bypasses proxies deliberately via
`trust_env=False`, and warns you when it spots one in the environment:

```
note: HTTPS_PROXY, https_proxy detected but ignored (doipdf talks to these hosts
directly; going through a proxy usually returns a 403 stub instead of the article)
```

Mirror health genuinely does change week to week. Verify by hand before assuming the code broke:

```bash
curl -s -o /dev/null -w "%{http_code} %{size_download}B\n" \
  -A "Mozilla/5.0 Chrome/131" "https://sci-hub.box/10.1186/s12302-016-0084-7"
# 200 + ~27 KB = article page, mirror is fine
# 403 + ~900 B = proxy in the path
# 200 + ~9 KB  = browser challenge, retire that mirror
```

---

## Verification, not just HTTP 200

A 200 response proves nothing: paywalls, challenge pages, and login walls all return 200.

```python
# what counts as success
content[:5] == b"%PDF-"          # real PDF magic
len(content) >= 20000            # not a stub
pdftotext -l 3 → ≥200 chars      # not a cover-only scan
```

Typical impostors we've hit:

| Size | What it is | Cause |
|---|---|---|
| ~3 KB | block page | proxy in use |
| ~50–100 KB | challenge page | Cloudflare |
| ~800 KB | error page | no subscription |
| ~200 KB HTML | login wall | book chapter |

`pdftotext` is optional — without it the tool still checks the magic bytes, just less strictly.

---

## Repository layout

```
doipdf/
├── scripts/doipdf.py        ← the tool. Standalone, no dependencies beyond httpx.
├── zotero/                  ← optional: plug results into a Zotero library
│   ├── pdffill.py           ← scan a library, batch fill, attach back
│   ├── pdffill_fast.py      ← concurrent variant
│   ├── pdffill.bat          ← Windows entry
│   ├── README.md            ← 中文文档
│   └── references/          ← troubleshooting + field data
└── README.md                ← you are here
```

`doipdf` has no awareness of Zotero. The `zotero/` directory is a separate tool that reuses the
same fetching logic but adds library scanning and direct-DB attachment. Ignore it unless you
keep a Zotero library.

```bash
# pure DOI → PDF, no database involved
python scripts/doipdf.py 10.1038/nature12373 -o pdfs/

# optional: fill and attach inside a Zotero library
cd zotero && ./pdffill.bat scan && ./pdffill.bat fast && ./pdffill.bat attach
```

---

## What it deliberately does not do

- No database. Nothing to configure, nothing to migrate.
- No reference manager integration. It writes files; you decide where they go.
- No browser automation. Everything is plain HTTP.
- No credential handling.

If a source needs a browser (Cloudflare-protected publishers like Elsevier, ACS, Wiley), this
tool will not get it — those require a human solving a challenge in a real browser. For that
workflow, see the sibling project `zotero-pdffill`.

---

## Install

```bash
pip install httpx
# optional but recommended, for stricter verification:
#   apt install poppler-utils      /  brew install poppler
```

Python 3.10+. Single file, no other dependencies.

## As a library

```python
from doipdf import fetch_pdf, fetch_many, slow_retry

# one
r = fetch_pdf("10.1038/nature12373", outdir="pdfs")

# many, quick mode
results = fetch_many(dois, outdir="pdfs", workers=12, quick=True)
missing = [r.doi for r in results if not r.ok]

# chase the missing ones, serially
if missing:
    for r in slow_retry(missing, outdir="pdfs"):
        print(r.doi, r.ok, r.source)
```

`Result` has: `doi`, `ok`, `source`, `path`, `size`, `error`.

## License

MIT — see [LICENSE](LICENSE).

## Disclaimer

Some sources here operate in a legal grey area that varies by jurisdiction. Use this only for
content you are entitled to access.
