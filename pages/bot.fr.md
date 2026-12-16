---
title: Le robot de wallabag.it
slug: bot
description: "Ce qu'est le robot de wallabag.it, quand il récupère vos pages, et comment nous contacter si vous gérez un site."
hero:
  color: primary
---

Si vous voyez ce User-Agent dans vos logs, c’est nous :

```
Mozilla/5.0 (compatible; wallabag; +https://wallabag.it)
```

Les requêtes viennent de ces adresses IP :

```
2a01:4f8:172:25b0::2
138.201.122.115
```

La même liste en JSON : [wallabag.it/bot/ips.json](https://wallabag.it/bot/ips.json).

## Ce qu’il fait

wallabag.it est un service de lecture différée. Quand un de nos utilisateurs enregistre un lien, notre serveur récupère la page et garde le texte de l’article, pour qu’il puisse le lire plus tard, sur n’importe quel appareil.

- Il ne récupère que les pages qu’un utilisateur a demandé d’enregistrer. Il ne parcourt pas votre site et ne suit pas les liens.
- Il agit pour le compte de nos utilisateurs : chaque page est choisie par une personne, et notre serveur la récupère pour elle.
- Un utilisateur peut recharger un article : la page est alors récupérée à nouveau.
- Si un utilisateur suit un de vos flux RSS dans wallabag.it, le flux est consulté au plus une fois par heure.
- L’article n’est visible que par l’utilisateur qui l’a enregistré. Nous ne le republions pas, nous ne le revendons pas et nous ne l’utilisons pas pour entraîner des modèles d’IA.
- Nous gardons une copie complète de l’article dans le compte de cet utilisateur, avec un lien vers la page d’origine, jusqu’à ce qu’il la supprime.

## robots.txt

Le robot respecte les règles du `robots.txt` qui le nomment. Pour qu’il ne vienne pas sur votre site, ou sur une partie de celui-ci :

```
User-agent: wallabag
Disallow: /
```

Les règles destinées à tous les robots (`User-agent: *`) ne s’appliquent pas : elles visent les robots d’indexation, alors qu’ici chaque article est enregistré par une personne, et un flux n’est consulté que parce qu’un utilisateur le suit.

## Pourquoi son propre User-Agent

On préfère dire qui on est plutôt que se faire passer pour un navigateur. Si votre site bloque ce User-Agent, nos utilisateurs obtiennent un article vide au lieu du texte.

## Vous gérez un site ?

- wallabag.it est un [bot vérifié par Cloudflare](https://radar.cloudflare.com/bots/directory/wallabag-it). Pour que nos utilisateurs puissent enregistrer vos articles, ne le bloquez pas dans votre protection anti-bots.
- Si c’est le cas malgré tout, créez dans Cloudflare une règle WAF personnalisée avec l’action « Skip » :

  ```
  (cf.client.bot and http.user_agent contains "compatible; wallabag; +https://wallabag.it")
  ```

- Un article est mal extrait, ou vous préférez qu’on ne récupère pas votre site ? Écrivez à [helpdesk@wallabag.it](mailto:helpdesk@wallabag.it). On peut aussi ajuster les règles d’extraction pour votre site.

wallabag est open source : le code qui récupère et extrait les articles est dans [wallabag](https://github.com/wallabag/wallabag) et [Graby](https://github.com/j0k3r/graby).
