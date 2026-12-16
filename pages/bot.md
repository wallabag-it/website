---
title: The wallabag.it bot
slug: bot
description: "What the wallabag.it bot is, when it fetches your pages, and how to contact us if you run a website."
hero:
  color: primary
---

If you see this user agent in your logs, it’s us:

```
Mozilla/5.0 (compatible; wallabag; +https://wallabag.it)
```

Requests come from these IP addresses:

```
2a01:4f8:172:25b0::2
138.201.122.115
```

The same list in JSON: [wallabag.it/bot/ips.json](https://wallabag.it/bot/ips.json).

## What it does

wallabag.it is a read-it-later service. When one of our users saves a link, our server fetches the page and keeps the article text, so they can read it later, on any device.

- It only fetches pages that a user asked to save. It doesn’t crawl your site and doesn’t follow links.
- It acts on behalf of our users: each page is chosen by a person, and our server fetches it for them.
- A user can reload an article: the page is then fetched again.
- If a user follows one of your RSS feeds in wallabag.it, the feed is checked at most once an hour.
- The article is only shown to the user who saved it. We don’t republish it, we don’t sell it, and we don’t use it to train AI models.
- We keep a full copy of the article in that user’s account, with a link to the original page, until they delete it.

## robots.txt

The bot follows the `robots.txt` rules that name it. To keep it away from your site, or from a part of it:

```
User-agent: wallabag
Disallow: /
```

Rules for all robots (`User-agent: *`) don’t apply: they are meant for crawlers, while here every article is saved by a person, and feeds are only checked because a user follows them.

## Why its own user agent

We’d rather say who we are than pretend to be a browser. If your site blocks this user agent, our users get an empty article instead of the text.

## You run a website?

- wallabag.it is a [Cloudflare verified bot](https://radar.cloudflare.com/bots/directory/wallabag-it). To let our users save your articles, don’t block it in your bot protection.
- If it is blocked anyway, create a WAF custom rule in Cloudflare with the “Skip” action:

  ```
  (cf.client.bot and http.user_agent contains "compatible; wallabag; +https://wallabag.it")
  ```

- An article is badly extracted, or you’d rather we didn’t fetch your site? Write to [helpdesk@wallabag.it](mailto:helpdesk@wallabag.it). We can also adjust the extraction rules for your site.

wallabag is open source: the fetching and extraction code is in [wallabag](https://github.com/wallabag/wallabag) and [Graby](https://github.com/j0k3r/graby).
