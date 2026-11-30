---
title: "Verbesserungen beim Speichern per E-Mail und bei RSS-Feeds"
slug: verbesserungen-e-mail-und-rss-feeds
date: 2026-11-03
author: Nicolas Lœuillet
description: "Korrekturen beim Speichern von Artikeln per E-Mail und beim Import von RSS-Feeds auf wallabag.it: wie beide Funktionen arbeiten und was sich geändert hat."
categories: ["News"]
---

Hallo zusammen,

das Speichern von Artikeln per E-Mail und den Import von RSS-Feeds gibt es auf wallabag.it schon seit ein paar Jahren. Seit der Veröffentlichung hatte ich mich nicht richtig darum gekümmert, deshalb gab es von Anfang an ein paar ärgerliche Fehler.

Ich habe gerade einige Korrekturen veröffentlicht.

## Speichern per E-Mail

### So funktioniert es

Aktiviere die Funktion auf der [Konfigurationsseite](https://app.wallabag.it/imap/config) und erstelle ein Token. Du bekommst dann eine private Adresse, etwa `save+dein-benutzername+token@wallabag.it`.

Um einen Artikel zu speichern, schickst du eine E-Mail mit dem Link im Text an diese Adresse. Das war’s.

Ein paar Details:

- Jeder Link mit `http://` oder `https://` in der Nachricht wird gespeichert, du kannst also mehrere hineinschreiben (und bekommst dann auch mehrere Artikel!)
- Der Betreff und die Anhänge werden ignoriert
- Hat die E-Mail eine Text- und eine HTML-Version, wird die Textversion gelesen
- Ein Link, der schon in deinem Konto ist, wird nicht ein zweites Mal hinzugefügt

Manche von euch nutzen die Adresse, um Newsletter zu empfangen. Das funktioniert, aber Vorsicht ⚠️: Jeder Link des Newsletters wird gespeichert, auch die in der Fußzeile (ich gebe zu, dafür ist es nicht wirklich gedacht).

> **Und einen Newsletter in wallabag lesen?**
>
> Das wurde ich schon mehrmals gefragt: einen Newsletter abonnieren und ihn vollständig als Artikel in wallabag wiederfinden. Das macht das Speichern per E-Mail heute nicht, es sammelt nur die Links ein.
>
> Aber ja, es ist geplant. Wann? Wenn es fertig ist 😅

### Was behoben wurde

- Manche E-Mails wurden nicht richtig gelesen, vor allem HTML-E-Mails oder E-Mails aus bestimmten Mailprogrammen. Links wurden manchmal abgeschnitten.
- Schlug das Speichern eines Artikels fehl, galt die E-Mail trotzdem als verarbeitet, und der Artikel war verloren. Jetzt wird die E-Mail behalten, und wallabag.it versucht es später erneut.
- Kommt ein Link in derselben E-Mail mehrmals vor, wird er nur einmal gespeichert.

Außerdem habe ich auf dem Server aufgeräumt. E-Mails an ein nicht mehr existierendes Konto blieben im Posteingang und wurden immer wieder gelesen.

## RSS-Feeds

Der ärgerlichste Fehler betraf die automatischen Feeds (bei denen wallabag.it neue Artikel direkt speichert): Dieselben Artikel wurden bei jedem Abruf erneut gespeichert. Wenn du einen gelöscht hast, konnte er wiederkommen. Nicht gerade ideal, aber jetzt sollte es behoben sein.

Weitere Korrekturen:

- Wenn eine Website einen alten Artikel wieder an den Anfang ihres Feeds gesetzt hat, wurden die danach veröffentlichten neuen Artikel ignoriert
- Ein einzelner defekter Feed (Website nicht erreichbar, fehlerhafter Feed usw.) konnte den Abruf aller anderen blockieren. Ups.
- Manche Websites ließen sich von wallabag.it nicht lesen. Das sollte jetzt besser sein, probier also ruhig einen Feed noch einmal aus, der nicht funktioniert hat. Und sag mir Bescheid, wenn du einen kaputten Feed bemerkst!
- Lässt sich die Seite eines Artikels nicht abrufen, behält der Artikel wenigstens den Titel aus dem Feed

Und zwei kleine neue Funktionen:

- Du musst nicht mehr die genaue Adresse des Feeds suchen: Füg die Adresse der Website ein, und wallabag.it findet den Feed selbst 🎉
- In deiner Feed-Liste siehst du jetzt das Datum des letzten erfolgreichen Abrufs, und es erscheint ein Hinweis, wenn ein Feed seit ein paar Tagen nicht funktioniert

(Eine kleine Anmerkung: Beim ersten Abruf nach dem Update werden die 10 neuesten Artikel deiner automatischen Feeds vielleicht ein letztes Mal hinzugefügt. Das sollte nicht wieder passieren, es diente nur dazu, alles in Ordnung zu bringen.)

## Stimmt etwas nicht?

Wenn dir bei den E-Mails oder RSS-Feeds noch etwas Seltsames auffällt, schreib mir an <nicolas@wallabag.it>.

Danke an alle Abonnentinnen und Abonnenten, euretwegen kann ich Zeit in solche Korrekturen stecken 🦘 ❤️

Einen schönen Tag

Nicolas
