---
title: Der Bot von wallabag.it
slug: bot
description: "Was der Bot von wallabag.it ist, wann er deine Seiten abruft und wie du uns erreichst, wenn du eine Website betreibst."
hero:
  color: primary
---

Wenn du diesen User-Agent in deinen Logs siehst, sind wir das:

```
Mozilla/5.0 (compatible; wallabag; +https://wallabag.it)
```

Die Anfragen kommen von diesen IP-Adressen:

```
2a01:4f8:172:25b0::2
138.201.122.115
```

Dieselbe Liste als JSON: [wallabag.it/bot/ips.json](https://wallabag.it/bot/ips.json).

## Was er macht

wallabag.it ist ein Dienst zum späteren Lesen. Wenn jemand bei uns einen Link speichert, ruft unser Server die Seite ab und behält den Text des Artikels, damit er später auf jedem Gerät gelesen werden kann.

- Er ruft nur Seiten ab, die ein Nutzer speichern wollte. Er crawlt deine Website nicht und folgt keinen Links.
- Er handelt im Auftrag unserer Nutzer: Jede Seite wird von einem Menschen ausgewählt, und unser Server ruft sie für ihn ab.
- Ein Nutzer kann einen Artikel neu laden: Dann wird die Seite erneut abgerufen.
- Wenn ein Nutzer einem deiner RSS-Feeds in wallabag.it folgt, wird der Feed höchstens einmal pro Stunde geprüft.
- Der Artikel wird nur der Person angezeigt, die ihn gespeichert hat. Wir veröffentlichen ihn nicht weiter, wir verkaufen ihn nicht, und wir trainieren damit keine KI-Modelle.
- Wir bewahren eine vollständige Kopie des Artikels im Konto dieses Nutzers auf, mit einem Link zur Originalseite, bis er sie löscht.

## robots.txt

Der Bot beachtet die Regeln in der `robots.txt`, die ihn namentlich nennen. Damit er deine Website oder einen Teil davon nicht abruft:

```
User-agent: wallabag
Disallow: /
```

Regeln für alle Bots (`User-agent: *`) gelten nicht: Sie sind für Crawler gedacht, während hier jeder Artikel von einem Menschen gespeichert wird und ein Feed nur geprüft wird, weil ein Nutzer ihm folgt.

## Warum ein eigener User-Agent

Wir sagen lieber, wer wir sind, als uns als Browser auszugeben. Wenn deine Website diesen User-Agent blockiert, bekommen unsere Nutzer statt des Textes einen leeren Artikel.

## Du betreibst eine Website?

- wallabag.it ist ein [von Cloudflare verifizierter Bot](https://radar.cloudflare.com/bots/directory/wallabag-it). Damit unsere Nutzer deine Artikel speichern können, blockiere ihn nicht in deinem Bot-Schutz.
- Falls er trotzdem blockiert wird, lege in Cloudflare eine benutzerdefinierte WAF-Regel mit der Aktion „Skip“ an:

  ```
  (cf.client.bot and http.user_agent contains "compatible; wallabag; +https://wallabag.it")
  ```

- Ein Artikel wird schlecht extrahiert, oder du möchtest nicht, dass wir deine Website abrufen? Schreib an [helpdesk@wallabag.it](mailto:helpdesk@wallabag.it). Wir können auch die Extraktionsregeln für deine Website anpassen.

wallabag ist Open Source: Der Code zum Abrufen und Extrahieren steckt in [wallabag](https://github.com/wallabag/wallabag) und [Graby](https://github.com/j0k3r/graby).
