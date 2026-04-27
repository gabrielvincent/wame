# wame

A single-file static PWA for opening a new WhatsApp chat from a phone number.

The app is intentionally minimal:

- one `index.html` file
- a tiny inline script to normalize phone numbers and open WhatsApp
- one centered phone input named `phone-number`
- one WhatsApp button labeled `Open in WhatsApp`
- inline PWA manifest metadata

## Run Locally

```sh
just serve
```

Then open:

```text
http://localhost:3000
```

The `serve` recipe uses Python's built-in static file server:

```sh
python3 -m http.server 3000
```
