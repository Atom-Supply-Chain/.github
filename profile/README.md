# Atom Supply Chain (ASC)

Plateforme web progressive d'achats, de logistique, de paiements et de suivi des colis entre la Chine et le Cameroun : centrale d'achat, marketplace B2B, ordres d'expédition, traçabilité par QR code, entrepôts, paiements Mobile Money et espèces, commissions des partenaires et suivi client.

## Dépôts

| Dépôt | Rôle |
|---|---|
| [ASC-Backend](https://github.com/Atom-Supply-Chain/ASC-Backend) | API FastAPI, modules métier, moteur de règles configurables, tâches asynchrones |
| [ASC-Frontend-client](https://github.com/Atom-Supply-Chain/ASC-Frontend-client) | PWA des clients, partenaires et fournisseurs |
| [ASC-Frontend-admin](https://github.com/Atom-Supply-Chain/ASC-Frontend-admin) | PWA de l'équipe interne |
| [ASC-UI](https://github.com/Atom-Supply-Chain/ASC-UI) | Design system partagé |

Les dépôts sont privés ; leur accès est réservé aux membres de l'organisation.

## Stack

React et Vite, FastAPI, PostgreSQL, Redis, Celery, SeaweedFS, Docker.

## Démarrage rapide

```
git clone <dépôt> && cd <dépôt> && make init-env
docker compose up
```

## Organisation du travail

Sprints hebdomadaires suivis dans GitHub (milestones, issues par story avec critères d'acceptation). Branches courtes depuis `main`, commits conventionnels, revue obligatoire avant fusion, CI complète (tests, lint, types, analyse de sécurité, image).

## Documentation

Chaque dépôt contient un README, un guide de contribution, un journal des modifications et une politique de sécurité. La documentation transverse (architecture, modèle de données, statuts, règles configurables, exploitation) est tenue par l'équipe projet.

## État d'avancement

Sprint 0 terminé : socle backend, design system et deux applications initialisés. Mise en production du socle prévue fin décembre 2026.

---

Réalisé par MEZES Corporation pour ATOM SUPPLY CHAIN.
