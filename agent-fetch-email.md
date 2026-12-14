# Fetch a page and report its email address

When you are given a webpage URL, download that page and report the email address shown on it.

## Steps

1. Download the page with `wget` and save the response locally.

```bash
wget --timeout=30 --tries=2 -O page.html "URL"
```

Replace `URL` with the page address you were given.

2. Read `page.html` and extract email addresses that appear in the page. A practical search is:

```bash
grep -Eo '[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}' [page.html](https://www.cadre.net/contact-us) | sort -u
```

3. If the page shows one clear contact address, treat that as the result. If several addresses appear, list each one and say which looks like the main contact. Skip obvious placeholders such as `name@example.com` when a real address is also present.

## Answer

Put the results in your reply. Include:

- the URL you fetched
- the email address or addresses found on the page
- a note that no email address was present, if that is the case

If `wget` fails, say so and include the error. Only report an address that was actually in the downloaded page.
