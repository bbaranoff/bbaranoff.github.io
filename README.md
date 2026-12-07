# bbaranoff.github.io

Portfolio et notes de recherche de **Bastien Baranoff** — cybersécurité en radio
logicielle (SDR). Site Jekyll publié sur GitHub Pages :
<https://bbaranoff.github.io/>.

## Contenu

| Dossier | Rôle |
|---|---|
| `index.md` | Page d'accueil |
| `whoami.md` | Page « À propos » : parcours, expérience, quotes, contributions |
| `cours/` | Cours : `methodes/` (Agile, UML, Git) et `telco/` (GSM, baseband, A5/1) |
| `projects/` | Pages projets (télécom, radio, cryptanalyse) et leurs médias (`projects/assets/`) |
| `exemples/` | Pages HTML autonomes (wallpaper GSM) |
| `archives/` | Documents de référence |
| `ctf/` | Mini-CTF statique |
| `privacy.md` | Confidentialité, cookies et mentions légales |

## Structure du site

Pas de thème externe : tout est dans le dépôt, sans dépendance front.

| Fichier | Rôle |
|---|---|
| `_layouts/default.html` | Gabarit unique : barre latérale, fil d'Ariane, contenu, pied de page |
| `_layouts/shortcodes.liquid` | Convertit les blocs ```` ```note ````, `tip`, `warning`, `danger`, `mermaid` en encadrés |
| `_includes/nav.html` | Menu généré depuis l'arborescence des pages |
| `_includes/consent.html` + `assets/js/consent.js` | Consentement aux cookies (Google Analytics, YouTube) |
| `assets/css/site.css` | Feuille de style unique (clair / sombre automatique) |
| `assets/js/site.js` | Menu mobile, sommaire, recherche |
| `search.html` + `search.json` | Recherche côté client |

### Ajouter une page

Créer un fichier `.md` commençant par un titre `# …` : il apparaît tout seul dans
le menu de son dossier, trié par nom de fichier. Un dossier devient une section
dès qu'il contient un `index.md`. Front matter optionnel :

```yaml
---
nav_order: 2        # ordre d'une section (dans son index.md)
nav_exclude: true   # retire la page du menu et de la recherche
---
```

## Développement local

```bash
bundle install
bundle exec jekyll serve   # http://127.0.0.1:4000
```

## Licence

Voir [LICENSE](LICENSE) (EUPL 1.2).
