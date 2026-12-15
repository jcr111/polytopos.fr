# polytopos.fr

Redirection du domaine principal de Polytopos vers le site [music.polytopos.fr](https://music.polytopos.fr),
servie par GitHub Pages (HTTPS fourni par GitHub). Le chemin est conservé :
`polytopos.fr/mentions-legales.html` mène à `music.polytopos.fr/mentions-legales.html`.

| Fichier | Rôle |
|---|---|
| `CNAME` | domaine servi par GitHub Pages (`polytopos.fr` ; `www` y est renvoyé par GitHub) |
| `index.html` | page d'accueil : redirection immédiate (script, avec repli `meta refresh` et lien) |
| `404.html` | même page, servie par GitHub pour toute autre adresse : la redirection garde le chemin |

## Architecture

```mermaid
flowchart LR
  V[Visiteur] -->|polytopos.fr / www| DNS[DNS OVH<br>A → GitHub Pages<br>www CNAME → jcr111.github.io]
  DNS --> R[GitHub Pages<br>dépôt polytopos.fr]
  R -->|redirection, chemin conservé| M[GitHub Pages<br>music.polytopos.fr]
  DNS -.->|MX inchangé| G[Messagerie Google]
```

## Zone DNS (OVH)

| Sous-domaine | Type | Cible |
|---|---|---|
| (vide) | A | 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153 |
| (vide) | AAAA | 2606:50c0:8000::153, 2606:50c0:8001::153, 2606:50c0:8002::153, 2606:50c0:8003::153 |
| www | CNAME | jcr111.github.io. |

Les anciens A/AAAA vers l'hébergement OVH (cluster121) sont supprimés ; les MX (Google) et autres enregistrements ne changent pas.
