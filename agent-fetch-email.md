# Extracting Email Addresses from a Web Page

## Purpose

Fetch an HTML page with `curl` or `wget` and return the email addresses it contains.
Use this recipe whenever a task asks for "the emails on <url>", "contact emails from
this site", or any URL → address list job.

## Requirements

- `curl` **or** `wget` must be available. Check before starting:

  ```bash
  command -v curl || command -v wget
  ```

- Nothing else is required. Prefer **no dependencies** (no `python3`, no `pandas`,
  no `bs4`) unless the page needs JavaScript rendering or heavy entity decoding.

## Core Recipe

Always use these flags:

| Flag | Why |
|---|---|
| `-s` / `-q` | Silence the progress meter |
| `-S` / (wget `-v`) | Keep error messages visible |
| `-L` | Follow redirects (`--max-redirect=10` to be safe) |
| `--compressed` | Handles gzip/brotli responses |
| `-A "Mozilla/5.0"` | Some hosts 403 on the default curl UA |
| `--max-time 30` | Prevent hangs |

### curl

```bash
curl -sSL --compressed --max-time 30 -A "Mozilla/5.0" "https://example.com" \
  | grep -oiE '[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}' \
  | tr '[:upper:]' '[:lower:]' \
  | sort -u
```

### wget

```bash
wget -qO- --max-redirect=10 -U "Mozilla/5.0" --timeout=30 "https://example.com" \
  | grep -oiE '[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}' \
  | tr '[:upper:]' '[:lower:]' \
  | sort -u
```

**Always report which tool you used** and the raw command in your answer, so the result
is reproducible.

## Variations

### Multiple URLs

```bash
while read -r url; do
  curl -sSL --compressed --max-time 30 "$url" \
    | grep -oiE '[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}'
done < urls.txt | sort -u > emails.txt
```

Or with `xargs`:

```bash
xargs -a urls.txt -n1 -I{} sh -c \
  "wget -qO- '{}' | grep -oiE '[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}'" \
  | sort -u > emails.txt
```

### Only `mailto:` links (more precise, fewer false positives)

```bash
curl -sSL --compressed "https://example.com" \
  | grep -oiE 'mailto:[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}' \
  | sed 's/^mailto://i' | sort -u
```

### Obfuscated / entity-encoded addresses

Some pages encode the `@` as `&#64;` or split the address across spans. Decode first:

```bash
curl -sSL --compressed "https://example.com" \
  | sed -e 's/&#64;/@/g' -e 's/&amp;/\&/g' -e 's/&#46;/./g' \
  | sed -e 's/<[^>]*>//g' \
  | grep -oiE '[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}' \
  | sort -u
```

Strip tags **before** grepping when the page might contain addresses inside attributes
(`href`, `data-email`, `content`) — otherwise you can also miss text-split addresses.

### JavaScript-rendered pages

`curl`/`wget` do **not** execute JS. If the output is empty but the page clearly has
emails:

1. Grep the raw HTML for a JSON/`__NEXT_DATA__` blob containing `@`.
2. Check for an API endpoint or a static mirror (`/sitemap.xml`, `?_escaped_fragment_`).
3. Otherwise report that the page requires a headless browser — do not silently
   return an empty list.

### Whole site

Prefer the sitemap over crawling every link:

```bash
curl -sSL "https://example.com/sitemap.xml" \
  | grep -oE '<loc>[^<]+</loc>' | sed -e 's/<\/\?loc>//g' > urls.txt
```

## Output

Write results to `emails.txt`, one address per line, sorted, de-duplicated,
lowercased. When a structured format is requested:

```bash
# JSON array
... | sort -u | jq -R . | jq -s .

# CSV with source URL
#   url,email   (header row, comma separated)
```

## Gotchas

- **Regex, not a parser.** Expect false positives (images like `logo@2x.png`, minified
  CSS, JS source maps) and false negatives. Sanity-check anything surprising.
- Trailing punctuation: `hello@example.com.` matches fine, but `hello@example.com,`
  and `(hello@example.com)` need a look.
- The pattern intentionally excludes `_` — addresses with underscores are rare and
  often a filename.
- Subdomains and dots are supported (`a.b@mail.corp.example.co.uk`).
- `sort -u` after `tr` lowercasing, otherwise `Bob@X.com` and `bob@x.com` both survive.
- HTTP 4xx/5xx still pipes into grep and yields nothing — check the exit status of the
  fetch, not just the pipeline.

## Verification

Before reporting results:

1. Exit status of the fetch was `0` (use `curl ... -w '%{http_code}\n' -o /dev/null`).
2. Byte count of the response is non-trivial (`wc -c`) — not an empty or bot-block page.
3. At least one address matches a plausible domain, or you've confirmed the page
   genuinely has none.
4. Results are lowercased, unique, sorted.

## Reporting Format

When done, return:

- The exact command run
- HTTP status and response size
- The de-duplicated address list
- Count, plus any caveats (JS rendering, obfuscation, blocked hosts)
