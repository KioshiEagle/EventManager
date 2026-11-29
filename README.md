# EventManager — Agenda Unifié Lorraine

[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-%E2%89%A51.27-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Beautiful Soup](https://img.shields.io/badge/scraping-Beautiful%20Soup%204-4B8BBE)](https://www.crummy.com/software/BeautifulSoup/)
[![Sources](https://img.shields.io/badge/sources-9%20agendas-2ECC71)](#sources-supportées)
[![Licence: MIT](https://img.shields.io/badge/licence-MIT-yellow.svg)](LICENSE)
[![Région](https://img.shields.io/badge/r%C3%A9gion-Nancy%20%2F%20Lorraine-E74C3C)](#sources-supportées)

> Un seul écran pour tous les événements étudiants, scientifiques et entrepreneuriaux
> de Nancy et de la Lorraine.

Application [Streamlit](https://streamlit.io/) qui agrège les événements de plusieurs
agendas de Nancy / Lorraine (université, entrepreneuriat, culture, tech) dans une
seule interface de tri. On scanne les sources, on parcourt les cartes d'événements,
on garde ou on jette, et on exporte vers Google Agenda en un clic.

![Vue d'ensemble : barre de scan, onglets de tri et filtre par source](docs/screenshots/apercu.png)

## Aperçu

**Onglet « À Trier »** : les événements sont affichés en grille de deux colonnes,
triés par date. Sous chaque carte, *Passer* l'envoie à la poubelle et
*Google Agenda* ouvre un événement pré-rempli.

![Cartes d'événements de plusieurs sources (LORIA, ENACT, Sciences & Société)](docs/screenshots/cartes.png)

### Lire une carte

![Détail d'une carte événement](docs/screenshots/carte.png)

| Élément | Signification |
|---|---|
| **Étiquette de type** (en haut à gauche, ex. `EXPOSITION`) | Nature de l'événement. Pour Factuel, elle reprend la catégorie du site (exposition, conférence, atelier…) ; pour les autres sources, elle est fixée par le scraper (`CONFÉRENCE`, `ENTREPRENEURIAT`, `RECHERCHE`…). |
| **Badge de source** (en haut à droite, ex. `FACTUEL`) | Le site d'où vient l'événement, avec une couleur par source (voir ci-dessous). |
| **Liseré coloré** (bord gauche) | Couleur du type pour Factuel, couleur de la source pour les autres. |
| 📍 | Lieu (vide si le site ne le donne pas). |
| 📅 | Date normalisée `JJ/MM/AAAA`, avec l'horaire `HHhMM - HHhMM` quand il est connu. |
| 🎫 *Sur réservation* | L'événement demande une inscription. |
| Image | Visuel de l'événement ; à défaut, le logo de la source ou une icône 📅. |

#### Couleurs des badges de source

| Badge | Source |
|---|---|
| ![](https://img.shields.io/badge/-FACTUEL-e74c3c) | Factuel — agenda de l'Université de Lorraine |
| ![](https://img.shields.io/badge/-PEPITE-8e44ad) | Pépite PEEL — entrepreneuriat étudiant |
| ![](https://img.shields.io/badge/-SCIENCES-16a085) | Conférences Sciences & Société |
| ![](https://img.shields.io/badge/-MEETUP-F64060) | Meetup (Nancy) |
| ![](https://img.shields.io/badge/-ALS-2c3e50) | Académie Lorraine des Sciences |
| ![](https://img.shields.io/badge/-MUSEUM-00A896) | Muséum-Aquarium de Nancy |
| ![](https://img.shields.io/badge/-MEDEF-154360) | MEDEF Meurthe-et-Moselle |
| ![](https://img.shields.io/badge/-LORIA-6C3483) | LORIA (laboratoire de recherche) |
| ![](https://img.shields.io/badge/-ENACT-D35400) | Cluster IA ENACT |

#### Couleurs des types (Factuel)

| Type | Couleur |
|---|---|
| Exposition | ![](https://img.shields.io/badge/-EXPOSITION-FFAD33) |
| Concert, spectacle | ![](https://img.shields.io/badge/-CONCERT%20%2F%20SPECTACLE-E74C3C) |
| Conférence, séminaire | ![](https://img.shields.io/badge/-CONF%C3%89RENCE%20%2F%20S%C3%89MINAIRE-3498DB) |
| Atelier | ![](https://img.shields.io/badge/-ATELIER-2ECC71) |
| Sport, formation | ![](https://img.shields.io/badge/-SPORT%20%2F%20FORMATION-9B59B6) |
| Afterwork | ![](https://img.shields.io/badge/-AFTERWORK-E67E22) |
| Autre | ![](https://img.shields.io/badge/-AUTRE-95A5A6) |

> Captures réalisées avec de vrais événements scannés le 29/11/2026. Les images
> affichées dans les cartes appartiennent aux sites sources.

## Fonctionnalités

- **Scraping multi-sources** — un scraper dédié par site, lancé individuellement ou
  tous en même temps via « Scanner Tout ».
- **Déduplication** — chaque événement a un `id` (hash MD5 de son URL ou de sa
  date + titre) ; un événement déjà connu n'est jamais réimporté.
- **Tri manuel** — deux onglets : « À Trier » et « Poubelle ». Chaque carte a un
  bouton *Passer* / *Restaurer*.
- **Nettoyage automatique** — au démarrage, les événements dont la date est passée
  de plus de 7 jours sont supprimés de la base.
- **Normalisation des dates** — formats hétérogènes (français `14h30`, anglais
  `am/pm`, ISO, fuseaux Meetup) ramenés à `JJ/MM/AAAA | HHhMM - HHhMM`.
- **Export Google Agenda** — lien `TEMPLATE` pré-rempli (titre, dates, lieu, URL)
  généré par carte quand la date est connue.
- **Filtres** — sélection des sources actives (persistée dans `config.json`) et
  filtre par source dans l'onglet de tri.

## Sources supportées

| Source   | Site                                              | Type              |
|----------|---------------------------------------------------|-------------------|
| Factuel  | factuel.univ-lorraine.fr/agenda                   | Université (10 pages) |
| Pépite   | pepite-peel.pepitizy.fr                           | Entrepreneuriat étudiant (5 pages) |
| Sciences | conferences-sciences-et-societe.univ-lorraine.fr  | Conférences       |
| Meetup   | meetup.com (recherche Nancy, 10 miles)            | Meetups           |
| ALS      | als.univ-lorraine.fr                              | Académie Lorraine des Sciences |
| Museum   | museumaquariumdenancy.eu                          | Expo / conférences (ateliers exclus) |
| MEDEF    | medef-meurthe-moselle.fr                          | Entrepreneuriat   |
| LORIA    | loria.fr/events                                   | Recherche (The Events Calendar) |
| ENACT    | cluster-ia-enact.ai/events                        | Innovation IA (The Events Calendar) |

## Installation

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Lancement

```bash
streamlit run eventmanager.py
```

L'application s'ouvre dans le navigateur. Cliquer sur **🌍 Scanner Tout** (ou
**Scanner <source>**) pour récupérer les événements, puis trier dans l'onglet
**À Trier**.

## Fichiers de données

| Fichier          | Rôle                                                        |
|------------------|------------------------------------------------------------|
| `eventdata.json` | Base des événements (créée / mise à jour automatiquement).  |
| `config.json`    | Sources actives retenues pour « Scanner Tout ». Optionnel.  |

Les deux sont générés au runtime ; ne pas les versionner si l'on veut repartir
d'une base vierge.

## Structure du code

`eventmanager.py` est organisé en sections :

1. **Configuration & style** — `st.set_page_config`, CSS des cartes, couleurs par type.
2. **Fonctions utilitaires** — chargement / sauvegarde JSON, nettoyage HTML,
   parsing et normalisation des dates.
3. **Scrapers** — une fonction `fetch_*` par source + un routeur `scan_source`.
4. **Rendu** — `render_card` produit le HTML d'une carte événement.
5. **App principale** — titre, contrôles de scan, onglets de tri.

Les erreurs de scraping sont collectées dans `SCRAPE_ERRORS` et affichées après
chaque scan sans interrompre les autres sources.

## Limites connues

- Les scrapers dépendent du HTML des sites cibles : un changement de structure
  côté source casse le scraper concerné (les autres continuent de fonctionner).
- Meetup : les horaires renvoyés par l'API sont traités comme de l'UTC puis
  convertis en `Europe/Paris` (contournement d'une incohérence de fuseau).
- Pas de tests automatisés à ce stade.

## Licence

Distribué sous licence [MIT](LICENSE). Outil à usage personnel : respecter les
conditions d'utilisation des sites sources.
