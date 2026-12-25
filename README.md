# DNS speed check

A one-page website that shows which DNS you're using, times it against eight free DNS services, and explains how to switch on Windows, Android or Mac.

Live site: https://dns-speed-check.vercel.app

## What it does

- Detects the DNS your browser is using now and times its lookups.
- Compares Cloudflare, Google, Quad9, OpenDNS, AdGuard, CleanBrowsing, Control D and DNS.SB from your connection.
- Gives setup steps for your device, with addresses to copy.
- Runs a download speed test and compares results between settings.

## Run it locally

Everything is in `index.html`, in plain HTML, CSS and JavaScript. There is nothing to install or build.

```
python -m http.server 4173 --bind 127.0.0.1
```

Then open http://localhost:4173.

## Outside services

The page depends on these free services, which see each visitor's IP address:

- **bash.ws** reports which DNS server the visitor used.
- **speed.cloudflare.com** provides the download test.
- **The eight DNS services** are timed over DNS over HTTPS.
- **About 20 public sites and CDNs** are used to time the visitor's current DNS.
- **Google Fonts** supplies the fonts.

Results are saved only in the visitor's browser.
