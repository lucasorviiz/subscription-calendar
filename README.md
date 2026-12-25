# Subscription calendar

A phone-friendly wall calendar that shows each subscription's logo on the day it renews, with the month's total and a list of what's coming up.

**Created by Claude** (Anthropic), directed by [@lucasorviiz](https://github.com/lucasorviiz).
Based on the subscription calendar concept by [Maksym Kunytsia (marten_maxxx)](https://x.com/marten_maxxx), found through [this post](https://x.com/hauntedbrowser/status/2135762633420837019).

## What it does

- Turn the month by dragging the paper page up or down. It curls with your finger or mouse.
- Tap a day to see its renewals, or an empty day to add one.
- Press and hold a day (right-click on a computer) to edit, change the day or remove.
- Weekly, monthly, three-monthly and yearly renewals, with average monthly and yearly cost.
- Light and dark mode, and support for Reduce Motion.

## How it's built

Everything is in `index.html`: plain HTML, CSS and JavaScript with no build step. The page turn is drawn with WebGL. Inter and Font Awesome load from public CDNs.

## Running it

The app is made to run as a Claude artifact and saves subscriptions in the artifact's own database (`claude.use("db")`), under the `subs` collection. To run your own copy, publish `index.html` as an artifact with the `db` capability and restrict `subs` to the owner:

```json
{"db": {"rules": [{"path": "subs", "read": "owner", "write": "owner"}]}, "ui": {"claims": "all"}}
```

Opened directly in a browser or hosted elsewhere, such as GitHub Pages, the calendar appears but **cannot load or save subscriptions**. That would need a different storage layer.

No subscription data is stored in this repository.

## License

[MIT](LICENSE)
