# Communauté de jeux — application web Flask + PostgreSQL

Application web full-stack permettant de parcourir un catalogue de jeux par
catégorie, de consulter des fiches, de gérer des membres et de publier des
avis. Toutes les données sont stockées dans une base **PostgreSQL**.

> Projet S4 — ENISE (2026)

<!-- Ajoute une capture d'écran : dépose une image dans le repo puis décommente -->
<!-- ![Aperçu de l'accueil](rapport/1.png) -->

## Fonctionnalités
- Navigation du catalogue par catégorie
- Fiche détaillée d'un jeu
- Inscription des membres (formulaire `POST`, mot de passe transmis dans le corps de la requête)
- Page communauté : liste des membres
- Ajout d'un jeu au catalogue
- Avis et notes des membres (affichés via une jointure SQL)

## Stack technique
- **Python** / **Flask** (routes, templates)
- **PostgreSQL** via **psycopg2**
- **HTML** + **CSS** (framework Picnic.css, icônes Fontello)

## Architecture
- `app.py` — routes et logique applicative (GET/POST)
- `sgbd.py` — couche d'accès aux données (toutes les requêtes SQL)
- `html/` — templates des pages
- `css/` — styles et polices

## Lancer le projet
```bash
pip install flask psycopg2
# Configurer la connexion à la base dans sgbd.py (chaineConnexion)
python app.py
# Puis ouvrir http://localhost
```

## Notions mises en œuvre
Routes GET/POST, séparation logique / présentation, **requêtes paramétrées**
(protection contre l'injection SQL), jointures entre tables.

> Note : les identifiants de connexion à la base sont en clair dans `sgbd.py`
> (base locale d'école). En production, on les placerait dans un fichier de
> configuration non versionné (`.env`).
