import re
import sys
import urllib.request

URL = "https://www.cadre.net/contact-us"
OUTPUT_FILE = "page.html"
EMAIL_PATTERN = r"[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}"
PLACEHOLDER_DOMAINS = {"example.com"}


def download_page(url: str, output_path: str, timeout: int = 30) -> None:
    """Download `url` and save the raw response to `output_path`."""
    request = urllib.request.Request(url, headers={"User-Agent": "Mozilla/5.0"})
    with urllib.request.urlopen(request, timeout=timeout) as response:
        html = response.read()
    with open(output_path, "wb") as f:
        f.write(html)


def extract_emails(html_path: str) -> list[str]:
    """Return the sorted, de-duplicated email addresses found in the file."""
    with open(html_path, "r", encoding="utf-8", errors="ignore") as f:
        text = f.read()
    found = re.findall(EMAIL_PATTERN, text)
    return sorted(set(found))


def main() -> None:
    try:
        download_page(URL, OUTPUT_FILE)
    except Exception as exc:
        print(f"Failed to download {URL}: {exc}")
        sys.exit(1)

    emails = extract_emails(OUTPUT_FILE)
    real_emails = [e for e in emails if e.split("@", 1)[1] not in PLACEHOLDER_DOMAINS]

    print(f"URL fetched: {URL}")
    if not real_emails:
        print("No email address was found on the page.")
    elif len(real_emails) == 1:
        print(f"Email address found: {real_emails[0]}")
    else:
        print("Email addresses found:")
        for e in real_emails:
            print(f"  - {e}")
        print(f"Likely main contact: {real_emails[0]}")


if __name__ == "__main__":
    main()
