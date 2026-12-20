# Test order tracking check

A one-click check for marketing teams: after a test order in a web shop, it shows whether GA4 and the Meta Pixel recorded the purchase correctly. No developer, no code and no browser console needed.

**Live page:** https://sabina-sirco.github.io/test-order-check/

## Why I built it

Paid campaigns learn from purchase data. If a purchase is not recorded, is recorded twice, or arrives with a value sent as text, Google Ads and Meta optimise on wrong numbers. At work I found and fixed Meta Pixel tracking that was not recording purchases, and the only way to check it was through developer tools. I wanted a check that anyone in a marketing team can run after a website change or a new campaign launch.

## How to use it

1. Open the live page and drag the **Check tracking** button to the browser's bookmarks bar. This is done once.
2. Place a test order in the shop.
3. On the thank-you page, click **Check tracking** in the bookmarks bar.
4. A box opens with each check marked OK, Check or Problem. **Copy report** copies the result to share with the team or the developer.
5. Cancel the test order in the shop.

The live page also has a demo on a made-up thank-you page, and a fallback for shops that block bookmark buttons.

## What it checks

- The purchase event is on the page and was actually sent to GA4 and to the Meta Pixel
- The purchase was sent only once
- Order number (GA4 `transaction_id`) and Meta event ID for deduplication with the Conversions API
- Value is a number and currency is a code such as EUR or BAM
- Products are included, and the GA4 value matches the products
- GA4 and Meta received the same value

It cannot see server-side tracking such as the Meta Conversions API. For that, use Test events in Meta Events Manager.

## Built with

Plain HTML and JavaScript, no frameworks. I wrote it with help from Claude (AI). The check runs only in the browser, and nothing is sent or stored. The demo uses a made-up shop.

---

Sabina Sirćo · [LinkedIn](https://www.linkedin.com/in/sabina-sirco/) · [Ad results vs real sales](https://sabina-sirco.github.io/ad-results-vs-sales/)
