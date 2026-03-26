# Personal ERP (Odoo)

## Description

**Personal ERP** est un projet personnel basé sur **Odoo**, visant à construire un système de gestion du quotidien modulaire (abonnements, tâches, finances, dashboard, etc.).

L’objectif principal est de se **former à l’écosystème Odoo**, tout en développant une application réellement **utile au quotidien**.

---

## Objectifs

- Se familiariser avec l’architecture et la personnalisation d’Odoo
- Monter en compétence sur **Python** et l’ORM Odoo
- Manipuler des **modules Odoo custom**
- Utiliser **Docker** pour un environnement de développement propre
- Construire un projet évolutif et concret

---

## Modules prévus

### Modules validés

#### 📦 `life_subscription`

Gestion des abonnements (Netflix, Spotify, etc.)

- Nom
- Prix
- Cycle de facturation (mensuel, annuel)
- Date de renouvellement
- Catégorie
- Calcul du coût mensuel total
- Notifications de renouvellement

---

#### `life_task`

Gestion de tâches personnelle (todo list)

- Titre
- Description
- Statut (todo / en cours / terminé)
- Priorité
- Date d’échéance
- Vue Kanban

---

#### `life_dashboard`

Dashboard central regroupant les informations clés

- Résumé des abonnements
- Tâches en cours
- Widgets dynamiques
- Vue globale du système

---

#### `life_market_watch`

Suivi de marchés financiers et crypto

Suivi de valeurs comme :

- Bitcoin (BTC)
- Indices (ex: CAC 40)
- Actions spécifiques

Fonctionnalités :

- Prix actuel
- Variation (%)
- Rafraîchissement automatique (cron)
- Intégration API externe

---

#### `life_weather`

Widget météo multi-localisation

- Température actuelle
- Conditions météo
- Support de 2 à 3 localisations
- API météo (ex: OpenWeather)

---

#### `life_calendar`

Agenda personnel

- Événements
- Rappels
- Lien avec tâches

---

#### `life_notification`

Centre de notifications centralisé

Regroupe :

- Renouvellements d’abonnements
- Tâches en retard
- Alertes marché (prix crypto / actions)

---

## Roadmap de développement

Ordre de développement prévu :

1. Subscription Tracker (`life_subscription`)
2. Todo List (`life_task`)
3. Dashboard basique (`life_dashboard`)
4. Market Watch (`life_market_watch`)
5. Notification Center (`life_notification`)

---

## Stack technique

- **Odoo**
- **Python**
- **PostgreSQL**
- **Docker / Docker Compose**
- XML (views Odoo)
- JavaScript (OWL, à terme)

---

## Environnement de développement

Le projet est conçu pour être lancé via Docker :

- Conteneur Odoo
- Conteneur PostgreSQL
- Modules custom montés en volume

---

## Évolutions possibles

- Gestion des dépenses (budget / finances personnelles)
- Upload et gestion de documents (factures)
- OCR de documents
- Dashboard avancé (graphiques)
- API externe supplémentaires
- Application mobile / PWA

---

## Philosophie du projet

Ce projet est volontairement construit de manière **progressive** :

> Un module = une fonctionnalité = une montée en compétence

L’objectif n’est pas de tout développer d’un coup, mais de :

- comprendre chaque brique
- construire un système cohérent
- itérer progressivement

---

## Statut du projet

🛠️ En cours de développement

---

## Contribution

Projet personnel — pas de contribution externe prévue pour le moment.

---

## Licence

Ce projet est distribué sous licence MIT.  

Vous êtes libre de :  

- utiliser  
- modifier  
- distribuer  

ce logiciel, sous réserve d’inclure la licence d’origine.  

Voir le fichier `LICENSE` pour plus de détails.
