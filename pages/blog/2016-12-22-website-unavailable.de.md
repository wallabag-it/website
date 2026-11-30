---
title: "Alle wallabag.it-Websites am 22. Dezember 8 Stunden lang nicht erreichbar"
slug: alle-websites-am-22-dezember-nicht-erreichbar
date: 2016-12-22
author: Nicolas Lœuillet
description: "Unsere Websites waren heute 8 Stunden lang nicht erreichbar. Wir bitten die Unannehmlichkeiten zu entschuldigen."
categories: ["The service"]
---

Am 21. Dezember um 22 Uhr (Pariser Zeit) hat unser Server nicht mehr geantwortet. Unser Monitoring hat uns alarmiert, und unsere Websites waren schnell wieder erreichbar (sie waren 17 Minuten und 7 Sekunden lang offline).

Wenige Minuten später der nächste Ausfall. Als unser Server neu startete, waren die Websites weiterhin nicht erreichbar.

Das Problem wurde nicht sofort bemerkt. Als wir es gesehen haben (dank einiger Nutzer auf unserem Twitter-Konto), haben wir unseren Webserver neu gestartet, und um 8 Uhr (Pariser Zeit) lief wieder alles.

Nicht vergessen: Auf wallabag.it gibt es im Footer einen Link zum Dienststatus, der den aktuellen Zustand unserer Websites zeigt. Wir haben ihn gerade auch in diesem Blog ergänzt (im Header).

Der technische Teil: Als unser Server um 23 Uhr neu startete, konnte Nginx nicht starten, weil der Port schon belegt war. Und das Problem war … Apache, der auf unserem Webserver nicht genutzt wird, aber installiert war. Wir haben die Apache-Prozesse beendet, und Nginx ist endlich gestartet.
