# Oxylabs Proxy Integrations

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=proxy-integrations&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=proxy-integrations&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/proxies?utm_source=github&utm_medium=referral&utm_content=proxy-integrations&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=proxy-integrations&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

Oxylabs proxy integration tutorials for Selenium, Playwright, Puppeteer, aiohttp and more. Each
repository below is a complete, runnable guide to routing one tool's traffic through Oxylabs
proxies — authentication, session control, geo-targeting and the check that confirms it works.

- [What are proxy integrations?](#what-are-proxy-integrations)
- [Integration guides](#integration-guides)
- [Which proxy type to use](#which-proxy-type-to-use)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What are proxy integrations?

A proxy integration is the configuration that makes an HTTP client, a browser automation
framework or a scraping library send its requests through a proxy server instead of straight to
the target. In practice that means three things: the proxy address, the credentials, and
whatever each tool needs in order to accept both.

The third part is where the differences live. Chromium will not take a password on the command
line; Selenium's Java bindings cannot answer the browser's credentials dialog; Scrapy needs a
middleware; cURL reads environment variables. Each guide below covers one tool end to end, so
there is no need to adapt an example written for something else.

## Integration guides

| Tool | Language | Guide |
| --- | --- | --- |
| Selenium | Python | [selenium-proxy-integration-python](https://github.com/oxylabs/selenium-proxy-integration-python) |
| Selenium | Java | [selenium-proxy-integration-java](https://github.com/oxylabs/selenium-proxy-integration-java) |
| Puppeteer | JavaScript | [puppeteer-proxy-integration-js](https://github.com/oxylabs/puppeteer-proxy-integration-js) |
| Playwright | JavaScript | [playwright-proxy-integration-js](https://github.com/oxylabs/playwright-proxy-integration-js) |
| aiohttp | Python | [aiohttp-proxy-integration](https://github.com/oxylabs/aiohttp-proxy-integration) |
| Requests | Python | [integration-python-requests](https://github.com/oxylabs/integration-python-requests) |
| MechanicalSoup | Python | [mechanicalsoup-proxy-integration](https://github.com/oxylabs/mechanicalsoup-proxy-integration) |
| Scrapy | Python | [scrapy-web-scraping](https://github.com/oxylabs/scrapy-web-scraping) |
| node-fetch | JavaScript | [proxies-with-node-fetch](https://github.com/oxylabs/proxies-with-node-fetch) |
| cURL | Command line | [curl-with-proxy](https://github.com/oxylabs/curl-with-proxy) |
| wget | Command line | [wget-proxy](https://github.com/oxylabs/wget-proxy) |
| Guzzle | PHP | [guzzle-proxy](https://github.com/oxylabs/guzzle-proxy) |

Setting up a browser extension or a system-wide proxy instead? See
[proxy-chrome-extension](https://github.com/oxylabs/proxy-chrome-extension) and
[Oxylabs Proxy Manager](https://github.com/oxylabs/proxy-manager-app).

## Which proxy type to use

| Proxy type | What it is | Billed | Best for |
| --- | --- | --- | --- |
| [Residential](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=proxy-integrations&groupid=877) | 175M+ IPs in 195 countries, from real devices | Per GB | Targets that scrutinise the IP |
| [Datacenter](https://oxylabs.io/products/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=proxy-integrations&groupid=877) | 2M+ IPs in 188 countries, server-hosted | Per IP or per GB | Speed and volume at lower cost |
| [ISP](https://oxylabs.io/products/isp-proxies?utm_source=github&utm_medium=referral&utm_content=proxy-integrations&groupid=877) | ISP-assigned addresses on datacenter infrastructure | Per IP | Long sessions on a fixed IP |
| [Mobile](https://oxylabs.io/products/mobile-proxies?utm_source=github&utm_medium=referral&utm_content=proxy-integrations&groupid=877) | 30M+ mobile IPs in 140+ countries | Per GB | Mobile-only pages and apps |


## Practical use cases

| Use case | What it shows |
| --- | --- |
| Choosing an integration | Which tool each guide covers, so you can go straight to the one you use |
| Authentication | How each client passes the proxy username and password, which is where most setups fail |
| Session control | Keeping a run on one exit IP, or rotating on every request |
| Geo-targeting | Setting country, city or state on the request, per client |
| Verifying the setup | The check each guide uses to confirm traffic really leaves through the proxy |
| Runnable examples | Complete code per tool, rather than a fragment to assemble yourself |

## Why choose Oxylabs?

- **One of the largest proxy pools on the market:** 175M+ residential IPs across 195 countries, with country, city, state, ZIP, ASN and coordinate-level targeting.
- **Protocols you already use:** HTTP, HTTPS and SOCKS5, authenticated with a username and password or by whitelisting your IP.
- **Stability you can plan around:** an average 99.9% uptime, with 24/7 system maintenance by in-house engineers.
- **Ethically sourced:** the residential pool is built from informed, consenting participants, and Oxylabs is a founding member of the Ethical Web Data Collection Initiative.
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Which integration should I start with?

The one matching the tool you already use. If you are starting fresh and the target renders its
content server-side, an HTTP client such as Requests or aiohttp is cheaper and faster than a
browser. Reach for Selenium, Puppeteer or Playwright when the page needs JavaScript to run.

### Do all of these work with every Oxylabs proxy product?

The integration itself is the same for Residential, Datacenter, ISP and Mobile Proxies — what
changes is the entry node and the credentials. Each guide names the product it was written
against, and the proxy types are compared in the table above.

### How do I keep the same IP across several requests?

Use a sticky session entry node rather than the rotating one. Session control is documented per
product; see the [Residential Proxies session control
page](https://developers.oxylabs.io/products/proxies/residential-proxies/session-control?utm_source=github&utm_medium=referral&utm_content=proxy-integrations&groupid=877).

### What happens if that IP goes offline?

A standard sticky session continues on any available address. Residential Proxies also support lookalike
sessions (`sessid_similar_ip`), which pick a replacement matched on city, ISP and device platform instead,
so multi-step flows that expect a consistent connection are not disrupted by an unrelated IP. Swap it
in wherever a guide uses `sessid`:

```bash
curl -x pr.oxylabs.io:7777 \
  -U "customer-USERNAME-cc-US-city-los_angeles-sessid_similar_ip-abc123-sesstime-30:PASSWORD" \
  https://ip.oxylabs.io/location
```

The session control page above documents the parameter in full.

### Can I set the country a request comes from?

Yes, through the proxy username or a country-specific entry node. The
[location settings documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/location-settings?utm_source=github&utm_medium=referral&utm_content=proxy-integrations&groupid=877)
lists the parameters and the available entry nodes.

Residential and Mobile Proxies also accept several countries at once: list up to 20 ISO 3166-1 alpha-2
codes in `cc` and one rotating request set covers all of them, with IPs spread in proportion to the pool
available in each country. Swap it in wherever a guide sets a single country:

```bash
curl -x pr.oxylabs.io:7777 \
  -U "customer-USERNAME-cc-DE,FR,GB,US,LT:PASSWORD" \
  https://ip.oxylabs.io/location
```

City, state, continent, ZIP, ASN and coordinate targeting do not apply alongside a country list. The mobile
equivalent is documented on the [Mobile Proxies country page](https://developers.oxylabs.io/products/proxies/mobile-proxies/location-settings/country?utm_source=github&utm_medium=referral&utm_content=proxy-integrations&groupid=877).

### Where do I find my proxy credentials?

In the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=proxy-integrations&groupid=877), under the product you have access to. They are the same
credentials every guide here asks for.

## Learn more

- [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=proxy-integrations&groupid=877), [Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=proxy-integrations&groupid=877), [ISP Proxies](https://oxylabs.io/products/isp-proxies?utm_source=github&utm_medium=referral&utm_content=proxy-integrations&groupid=877) and [Mobile Proxies](https://oxylabs.io/products/mobile-proxies?utm_source=github&utm_medium=referral&utm_content=proxy-integrations&groupid=877)
- [Proxies documentation](https://developers.oxylabs.io/products/proxies?utm_source=github&utm_medium=referral&utm_content=proxy-integrations&groupid=877)
- [Integration guides on oxylabs.io](https://oxylabs.io/resources/integrations?utm_source=github&utm_medium=referral&utm_content=proxy-integrations&groupid=877)
- [Pricing](https://oxylabs.io/pricing/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=proxy-integrations&groupid=877)
- [Oxylabs documentation](https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=proxy-integrations&groupid=877)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=proxy-integrations&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
