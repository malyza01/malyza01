# Stéphane Mabiala

**Je construis les outils des équipes de terrain, et je les fais tourner en production.**

Avant le code, j'ai passé plus de trois ans en maintenance industrielle : L'Oréal, Safran Nacelle, Actemium. J'y ai appris ce que coûte une machine à l'arrêt. Aujourd'hui, chez Kumo, je conçois, je code et j'exploite les applications de la logistique : un WMS web, l'appli mobile des préparateurs et leur infrastructure cloud. En alternance, Mastère CESI (2025-2027).

## Ce que j'ai livré chez Kumo

**WMS Dispatch** : le pilotage quotidien de la préparation et de la livraison de plusieurs centaines de magasins.
- API NestJS et PostgreSQL, synchronisée avec BigQuery : commandes, articles, clients, tournées.
- Board d'affectation des préparateurs par tournée, substitutions de produits annoncées sur Slack, tableaux de bord : taux de service, retours livreurs, écarts à la réception.
- Plus de 3 800 tests automatisés, et une CI qui vérifie chaque pull request.

**KumoLog** : l'appli Android des préparateurs, en Flutter.
- Scan, picking guidé dans l'ordre de l'entrepôt, réception.
- Hors ligne : chaque geste part dans une file locale et repart seul au retour du réseau.
- En production depuis juillet 2026. Je publie les mises à jour moi-même.

**Migration vers Google Cloud et Supabase** (novembre 2026) : j'ai sorti le WMS d'un serveur Windows.
- VM Linux durcie, HTTPS, secrets dans Secret Manager, SSH par le tunnel IAP seulement.
- Chaque version est construite à part puis activée d'un coup : 6 secondes de coupure, retour arrière en une commande.
- Sauvegardes deux fois par jour vers Cloud Storage, contrôlées automatiquement, alertes sur Slack.
- Répétition complète et plan de retour écrits avant la bascule. Bascule faite un dimanche matin, sans perte de données, base restaurée en moins de 2 minutes.
- Juste après : une requête de 2,4 s qui tournait 12 fois par heure, repérée dans les statistiques de PostgreSQL. Elle ne tourne plus qu'une fois par heure.

## Mes autres projets en cours

- **GMAO** : la maintenance d'un parc de bennes preneuses dans un port du Gabon. Préventif, pannes, stock de pièces, et une appli de terrain pour les techniciens.
- **Akewa Cosmétiques** : la boutique en ligne d'une marque de soins naturels, vendus en France et à Libreville. Next.js et Cloudflare, paiement par carte, PayPal et Mobile Money.
- **GPAO des kiosques** : le prototype d'une API et d'une appli tablette pour planifier la production d'un réseau de kiosques.
- **[LG webOS Home Screen](https://github.com/malyza01/lg-webos-home-screen)** : l'écran d'accueil de ma TV LG, l'heure sur les toits d'une ville sous le vrai ciel. Code public.

Le code des projets professionnels est privé : je le montre en démo sur demande.

## Mes outils

TypeScript, NestJS, Node.js · PostgreSQL, Supabase, BigQuery · Flutter, Dart · Next.js, React · Google Cloud, Linux, systemd · Git, GitHub Actions · Slack API · automatisme industriel (TIA Portal), GMAO

Je travaille au quotidien avec des assistants de code et des agents d'IA (Claude Code, ChatGPT, Codex). Je les pilote pour concevoir, coder, tester et documenter plus vite, et je relis et valide chaque changement avant la mise en production.

## Me joindre

[Mon site](https://stephane-mabiala.pages.dev) · [LinkedIn](https://www.linkedin.com/in/st%C3%A9phane-mabiala-6964651aa/)
