# polytopos.fr

Site de l'entreprise Polytopos (SASU, conseil en ingénierie logicielle, arrangements musicaux, édition de logiciels musicaux), servi par GitHub Pages (HTTPS fourni par GitHub). C'est le site déclaré à Apple pour le compte développeur de l'organisation : il doit rester public, complet et sans page « en construction ».

| Fichier | Rôle |
|---|---|
| `CNAME` | domaine servi par GitHub Pages (`polytopos.fr` ; `www` y est renvoyé par GitHub) |
| `index.html`, `en.html` | accueil en français et en anglais : activités (conseil, arrangements, édition, avec un lien vers music.polytopos.fr), fondateur, contact (contact@polytopos.fr seul) |
| `mentions-legales.html`, `legal.html` | mentions légales (français, version de référence) et traduction anglaise, pour polytopos.fr et music.polytopos.fr : seul endroit du site avec les coordonnées complètes |
| `404.html` | page introuvable (français et anglais) |
| `style.css` | style commun, identique à celui des pages de GG Tuner |
| `gg-tuner.png` | icône de GG Tuner |

Les pages des applications (assistance, confidentialité, à propos) sont sur [music.polytopos.fr](https://music.polytopos.fr) (dépôt `jcr111/music.polytopos.fr`), à des adresses fixées dans les applications.

## Architecture

```mermaid
flowchart LR
  V[Visiteur, Apple] -->|polytopos.fr / www| DNS[DNS OVH<br>A et AAAA → GitHub Pages<br>www CNAME → jcr111.github.io]
  DNS --> P[GitHub Pages<br>dépôt polytopos.fr<br>site de l'entreprise]
  P -->|liens « Assistance », « Confidentialité »| M[GitHub Pages<br>music.polytopos.fr<br>pages des applications]
  M -->|lien « Polytopos »| P
  DNS -.->|MX inchangé| G[Messagerie Google<br>contact@ et music@polytopos.fr]
```

## Zone DNS (OVH)

| Sous-domaine | Type | Cible |
|---|---|---|
| (vide) | A | 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153 |
| (vide) | AAAA | 2606:50c0:8000::153, 2606:50c0:8001::153, 2606:50c0:8002::153, 2606:50c0:8003::153 |
| www | CNAME | jcr111.github.io. |

Les MX (Google) et autres enregistrements ne changent pas.

## Historique

Jusqu'au 18 décembre 2026, polytopos.fr ne faisait que rediriger vers music.polytopos.fr, dont l'accueil affichait « Site en construction ». Apple a refusé l'inscription de l'organisation pour ce motif (site au contenu minimal). Le site actuel le remplace.
