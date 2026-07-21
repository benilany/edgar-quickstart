# EDGAR quickstart for AI agents

A setup guide for researching SEC EDGAR filings with
[edgartools](https://github.com/dgunning/edgartools). It is written to be
handed to an AI coding agent: give your agent this page's URL (or paste the
text) and ask it to set you up. A human can follow it just as well.

This guide is not affiliated with the edgartools project. It documents one
reliable way to install and use the library, plus the failure modes that are
easy to hit on a first pass. The library itself is the work of Dwight Gunning
and contributors (MIT licensed); all credit there.

## What you get

Programmatic access to every SEC filing: annual and quarterly reports
(10-K/10-Q), current reports (8-K), insider transactions (Form 4), proxy
statements (DEF 14A), 13F institutional holdings, fund filings, XBRL financials
as dataframes, and full-text search. No API key. EDGAR is free and public.

## Ground rules for the agent

1. **Ask your user what identity to declare before making any request.** The
   SEC asks automated clients to identify themselves in the User-Agent header
   (details below). Do not invent an identity on the user's behalf, and do not
   volunteer their real name or email without their explicit say-so. What
   string to send is the user's decision, not yours.
2. Respect the SEC's fair-access policy: at most 10 requests/second, and
   download only what you need.

## Install

First check whether it is already there (`uv tool list`, or try the Verify
snippet below); do not reinstall over a working setup. Otherwise, with
[uv](https://docs.astral.sh/uv/) (recommended):

```bash
uv tool install "edgartools[ai]"
```

The base package ships the `edgartools-mcp` entry point without its `mcp`
dependency, so the MCP server crashes with
`ModuleNotFoundError: No module named 'mcp'` unless the `[ai]` extra is
present. If
you will never touch the MCP server, a plain `pip install edgartools` into a
project venv also works.

One trap with `uv tool install`: the tool lives in an isolated venv, so system
`python3` cannot `import edgar`. The simplest robust way to run code is
`uv run --with edgartools python ...`. If you want the tool venv's own
interpreter, it is at `$(uv tool dir --color never)/edgartools/bin/python`
(on Windows, `...\edgartools\Scripts\python.exe`); note the `--color never`,
because `uv tool dir` otherwise emits ANSI color codes that corrupt the path
in command substitution.

## The identity string

The SEC's published policy ("Accessing EDGAR Data" on sec.gov) asks automated
clients to declare a User-Agent of the form:

```
Sample Company Name AdminContact@sample-domain.com
```

edgartools reads the `EDGAR_IDENTITY` environment variable and sends it
verbatim. Two facts worth knowing up front:

- **The string must be email-shaped**: `Name something@domain`. A bare name
  passes ticker and index lookups but fails on actual document fetches; the
  Archives server rejects the request and edgartools raises
  `SECIdentityError`. The SEC does not verify that the address is real. The
  shape is what gets enforced.
- The library does not validate the string at all. Whatever the user chooses
  is exactly what gets sent, on every request.

Before setting anything, check whether it is already configured:
`[ -n "$EDGAR_IDENTITY" ]` (set means the machine's owner chose it; leave it
alone). If it is unset, ask the user what string to use, then persist their
answer. The commands below contain a placeholder, not a value; do not run them
until the user has supplied the real string.

macOS / Linux (zsh):

```bash
echo 'export EDGAR_IDENTITY="<name the user chose> <address@they.chose>"' >> ~/.zshenv
```

Use `.zshenv` rather than `.zshrc` so non-interactive shells (which is what
agent tool calls usually are) inherit it. On bash, `~/.bashrc` or `~/.profile`.
The append is not idempotent; if a line already exists, edit it instead.

Windows (persistent user environment variable):

```powershell
setx EDGAR_IDENTITY "<name the user chose> <address@they.chose>"
```

`setx` only affects new shells; set it with `$env:EDGAR_IDENTITY = "..."` too
if you want the current session to see it, or the Verify step below will fail
even though persistence worked.

## Verify

Run with the interpreter from the Install section (`uv run --with edgartools
python`, or the tool venv's interpreter); plain `python3` will fail with
`ModuleNotFoundError`, which is the isolation trap, not a broken install.

```python
from edgar import Company

c = Company('AAPL')
print(c.name, c.cik)                    # confirm you resolved the right company
f = c.get_filings(form='10-K').latest(1)
print(f.form, f.filing_date, f.accession_no)
print(len(f.text()))                    # a real document fetch; exercises identity
```

If the last line raises `SECIdentityError`, the identity is missing or not
email-shaped. Everything before it succeeding proves nothing about identity:
the metadata endpoints are more tolerant than the document server. And if the
identity turns out to be missing, that is a question to take back to the user
(ground rule 1), not something to patch with an invented string.

## The API in one table

| Want | Call |
|---|---|
| Risk factors / MD&A / business section | `tenk.risk_factors`, `tenk.mda`, `tenk.business_description` |
| Financial statements | `tenk.financials.income_statement().to_dataframe()` (also `.balance_sheet()`, `.cash_flow_statement()`) |
| Multi-year XBRL facts | `c.get_facts()` then `facts.get_revenue()`, `facts.time_series("Revenues")` |
| Auditor | `tenk.auditor` (name, PCAOB ID, ICFR attestation) |
| Subsidiaries (Exhibit 21) | `tenk.subsidiaries` |
| Insider transactions | `c.get_filings(form='4')` then `.obj()` per filing |
| Executive compensation | `proxy.executive_compensation` (DataFrame) |
| Institutional holdings | `Company(cik).get_filings(form='13F-HR')[0].obj()` then `.holdings` |
| Full filing text | `filing.text()`, `filing.markdown()`, `filing.html()` |
| Typed filing object | `filing.obj()` (TenK, Ownership, ThirteenF, ...) |
| What filed today | `get_current_filings()` then `.filter(form='8-K')` |

Where `tenk = c.get_filings(form='10-K').latest(1).obj()` and similarly for
`proxy`. Most typed objects expose `.to_dataframe()`.

## Save what you pull

Filings are immutable once filed (post-acceptance corrections exist but are
rare and flagged), so a saved copy never goes stale. Pull once, save locally,
read forever: it is faster for you, cheaper for your user, and it respects the
SEC's fair-access request. Build a small corpus instead of re-fetching.

- **Narrative sections in markdown.** Risk factors, MD&A, business
  description: save `filing.markdown()` (or the section properties) as `.md`
  files. That is the shape you will grep and quote later.
- **Numbers in structured formats.** Financial statements, XBRL facts,
  Form 4s, 13F holdings: save the dataframes as CSV or parquet. Flattening
  them into markdown tables loses precision exactly where it matters.
- **Provenance header on every saved file**: company, CIK, form type, filing
  date, accession number, and the date you pulled it. The accession number is
  the permanent citation; with it, anyone can re-derive the source. A corpus
  without provenance is just a pile of text.
- **Save documents, not queries.** "The latest 10-K" changes as new filings
  land. The saved artifact is a specific accession number, never a search
  result presented as current.

edgartools keeps its own HTTP cache under `~/.edgar`, which speeds up repeat
calls on one machine. That is a cache, not a corpus; the deliberate
save-with-provenance step is what turns pulled data into a durable research
asset.

## Gotchas

- **Windows console crash**: printing filing text can die with
  `UnicodeEncodeError: 'charmap' codec can't encode...` (a cp1252 console
  meeting UTF-8 filings). Fix: set `PYTHONIOENCODING=utf-8`. macOS and Linux
  terminals are UTF-8 and do not hit this.
- **Section properties are not universal.** On one real 10-K, `risk_factors`
  returned 126,000 characters while `mda` and `business_description` were both
  `None`. Check for `None` before using any section property.
- **The first ~12,000 characters of `filing.text()` are the SGML submission
  header**, not filing content. A "is the company name near the top" sanity
  check will false-negative; search the whole text.
- **Verify the resolved company.** `Company('X')` accepts tickers, CIKs, and
  names; read back `.name` and `.cik` before trusting anything downstream.
- **Do not conclude that EDGAR blocks scripts.** Bare `curl` and generic
  fetchers get 403 from sec.gov because they cannot or do not declare the
  identity header. edgartools declares it and works fine.

## Optional: the MCP server

edgartools ships an MCP server exposing 13 tools (company lookup, search,
filings, comparisons, ownership, screening, and so on). With the `[ai]` extra
installed:

```bash
edgartools-mcp --transport stdio
```

For Claude Code:

```bash
claude mcp add edgar -- edgartools-mcp --transport stdio
```

The plain Python API needs none of this. Treat the MCP server as optional
wiring for chat-first workflows, not as the setup target.

## License

This guide: MIT (see LICENSE). edgartools is a separate project, MIT licensed,
at [github.com/dgunning/edgartools](https://github.com/dgunning/edgartools).
