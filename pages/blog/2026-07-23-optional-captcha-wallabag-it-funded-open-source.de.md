---
title: "Dank wallabag.it bekommt wallabag einen optionalen CAPTCHA-Schutz"
slug: optionales-captcha-von-wallabag-it-finanziert
date: 2026-07-23
author: Nicolas Lœuillet
description: "Die ersten drei von wallabag.it finanzierten Beiträge sind in das Open-Source-Projekt wallabag eingeflossen, darunter ein optionaler CAPTCHA-Schutz."
categories: ["News"]
trial:
  title: ""
  lead: "Ab 11 Euro im Jahr, ohne Werbung und ohne Datenverkauf."
  button: "Die Tarife von wallabag.it ansehen"
  page: pricing
  icon: heart
---

Vor ein paar Wochen habe ich erklärt, dass [wallabag.it Entwicklungsarbeit finanziert, die in wallabag einfließt](/de/blog/2026/06/30/wallabag-it-finanziert-open-source-entwicklung/).

Die ersten drei Beiträge sind übernommen. [Yassine Guedidi](https://github.com/yguedidi) hat die Arbeit gemacht, dank der Finanzierung durch wallabag.it.

## Ein optionales CAPTCHA

[Dieser Beitrag](https://github.com/wallabag/wallabag/pull/8960) ergänzt ein CAPTCHA für die öffentliche Registrierung und für das Anlegen von Konten in der Administration. Manche öffentlichen Instanzen bekommen automatisierte Anmeldungen, und bisher musste man das außerhalb von wallabag lösen (Reverse Proxy, WAF, selbst gebauter Patch).

Es ist standardmäßig deaktiviert und wird mit `WALLABAG_CAPTCHA_ENABLED` eingeschaltet. Das CAPTCHA läuft lokal, ohne externen Dienst. Die API zur Registrierung ändert sich nicht, und die Dokumentation erklärt die Grenzen dieses Schutzes, vor allem bei der Barrierefreiheit.

## Zwei weitere Kleinigkeiten

- [Die Meldeadresse ist konfigurierbar](https://github.com/wallabag/wallabag/pull/8958): Wenn ein Artikel schlecht angezeigt wird, bietet wallabag einen Link, um das zu melden. Administratoren können jetzt mit `WALLABAG_ARTICLE_REPORTING_URL` festlegen, wohin er führt (eine Support-E-Mail-Adresse oder ein HTTPS-Formular).
- [Das Log-Level in Produktion ist einstellbar](https://github.com/wallabag/wallabag/pull/8957), mit `WALLABAG_LOG_LEVEL`. Der Standard bleibt zurückhaltend, aber du kannst mehr Details anfordern, wenn eine Anfrage mit einem Fehler endet.

Das macht nicht den größten Lärm, aber genau dafür soll wallabag.it da sein: Hosting und Support bezahlen und auch Arbeit, von der alle profitieren, die wallabag nutzen, ob mit Abo oder ohne.

Danke an alle Abonnentinnen und Abonnenten, diese Beiträge gibt es dank euch 🦘 ❤️

Bis bald

Nicolas
