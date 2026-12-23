# SailChimp | HTML newsletter

A practice newsletter that introduces three services before asking readers to subscribe. The layout uses nested tables for structure and inline-block columns for wrapping. Compare the three service panels on a desktop with their reading order on a phone.

The artwork lives in `img/`. The social links and subscription prompt are examples. There is no mailing-list integration.

## Run locally

From the repository root with Python 3 installed, run

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://localhost:8000/) or open `index.html` directly. No package installation or build is required.

## Browser checks

Chromium at 320, 375, 768 and 1280 CSS pixels loaded all local images without horizontal overflow. Gmail, Outlook and Apple Mail rendering remain untested. Check a real test send with images disabled and in dark mode before reuse.

![Desktop browser preview of the newsletter](preview.png)
