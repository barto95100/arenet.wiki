# Custom Error Pages

[English](Custom-Error-Pages) · **🌐 Français**

Out of the box, Arenet sert des **pages d'erreur brandées** pour les 8 codes d'erreur HTTP standards : 401, 403, 404, 429, 500, 502, 503, 504. Les templates par défaut sont des pages dark-themed minimales avec le request method/URI/UUID + un footer "powered by Arenet".

Tu peux override avec ton propre HTML par template ou par route. Step R (Phase 2).

---

## Trois couches de résolution

Quand Caddy a besoin de servir une page d'erreur pour un status code, il walk la stack de résolution dans l'ordre :

1. **Override de route** — si la route a un override par status code (Route.ErrorPageOverrides), utilise ça
2. **Template** — si la route a un template attaché (Route.ErrorPageTemplateID), utilise le body du template pour ce status code
3. **Built-in default** — fallback Arenet brandé

Le premier match non-vide gagne.

---

## Built-in default

Le built-in default vit dans `internal/caddymgr/error_pages.go` comme `arenetDefaultErrorPages` — une map Go-level de `int → HTML string`. Pour "modifier le défaut" tu éditerais la source Go et rebuild le binaire. La plupart des opérateurs n'auront pas besoin de ça ; **préfère le chemin template ci-dessous** pour toute customization.

---

## Templates (chemin operator-friendly)

Un **template** est une collection nommée de bodies HTML, un par status code. Tu crées N templates, attache chacun à N routes.

### Crée un template

1. Sidebar → **Settings** → **Pages d'erreur** (`/settings/error-pages`)
2. Clique **+ Nouveau template**
3. **Nom** : ex. `homelab-branded`
4. **Description** (optionnelle)
5. Pour chacun des 8 onglets de status code (401/403/404/429/500/502/503/504), remplis le body HTML dans l'éditeur CodeMirror à gauche
6. L'iframe **Preview** à droite montre l'output rendu avec de la mock data
7. La section **Variables Caddy disponibles** liste chaque placeholder que tu peux utiliser ; clique pour insérer au cursor
8. Clique **Enregistrer**

### Attache un template à une route

1. Sidebar → **Routes** → édite la route → section **Pages d'erreur**
2. Dropdown **Template** : choisis `homelab-branded`
3. Optionnellement, remplis les **per-status overrides** pour tout code que tu veux override le body du template
4. Save

En 5s la route sert le HTML de ton template sur les status codes matchés.

---

## Placeholders Caddy

À l'intérieur du body HTML, tu peux utiliser des placeholders Caddy qui expand au serve time :

| Placeholder | Expand vers |
| ----------- | ----------- |
| `{http.request.method}` | GET / POST / etc. |
| `{http.request.uri}` | L'URI requested |
| `{http.request.host}` | La valeur du header Host |
| `{http.request.uuid}` | Un UUID par-requête (utile pour les tickets de support) |
| `{http.error.status_code}` | Le status code servi |
| `{http.error.status_text}` | "Not Found" / "Internal Server Error" / etc. |
| `{http.error.message}` | Message d'erreur de l'upstream handler si présent |
| `{time.now.iso8601}` | Timestamp ISO 8601 courant |
| `{time.now.year}` | Année courante (pour les lignes de copyright) |

Exemple de body de template pour 404 :

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>404 — homelab.example.com</title>
  <style>
    body { background:#0d1117; color:#c9d1d9; font-family:system-ui,sans-serif;
           min-height:100vh; display:flex; align-items:center; justify-content:center;
           margin:0; padding:24px; }
    .card { max-width:540px; text-align:center; }
    .code { font-size:96px; font-weight:600; color:#58a6ff; margin:0; }
    .meta { margin-top:32px; font-size:12px; color:#6e7681; }
  </style>
</head>
<body>
  <div class="card">
    <p class="code">404</p>
    <h1>This page doesn't exist on homelab.example.com</h1>
    <p>If you got here by following a link, please report it.</p>
    <div class="meta">
      Request ID : <code>{http.request.uuid}</code><br>
      Method+URI : <code>{http.request.method} {http.request.uri}</code><br>
      Timestamp : <code>{time.now.iso8601}</code>
    </div>
  </div>
</body>
</html>
```

Les placeholders à l'intérieur des blocks `<code>` rendront les valeurs live par requête — utile pour le support : l'utilisateur peut paste le request UUID et tu peux grep `/logs` pour trouver sa requête exacte.

---

## Sanitization HTML

Les templates sont passés à travers un sanitizer avant persistence pour prévenir le stored XSS au cas où plusieurs admins partagent l'éditeur de template :

- Les tags `<script>` strippés
- Les handlers d'événements `on*` strippés
- Les attributs `style` inline préservés (on en a besoin pour le styling)
- Les placeholders Caddy préservés verbatim

Le sanitizer est bluemonday avec une policy custom ; voir `internal/storage/error_template.go`.

---

## Override par route (avancé)

Si une seule route a besoin d'un body différent pour un code spécifique (ex. la route de registry a besoin d'un 502 avec guidance Docker-spécifique), utilise l'override par status :

1. Édite la route → **Pages d'erreur**
2. **Template** : `homelab-branded` (ou aucun)
3. **Status code overrides** : ajoute `502` → colle le body 502 Docker-spécifique
4. Save

L'override prend précédence sur le 502 du template ; les autres codes utilisent toujours le template.

---

## Cap body 1 MiB

Chaque body HTML (page template OU override par route) est capped à 1 MiB pre-sanitization. Suffisant pour toute page HTML raisonnable (le défaut built-in fait ~1.5 KiB). Des images inline encodées base64 te pousseraient près du cap ; préfère linker vers des images servies par la route elle-même.

---

## Catch-all (host non configuré)

Quand une requête hit Arenet pour un hostname qui n'est **PAS** déclaré comme primary ou alias sur aucune route, Arenet sert un 404 — la réponse *catch-all*.

Par défaut ce body catch-all est la page 404 brandée built-in Arenet (same look que `arenetDefaultErrorPages[404]`, celle que les routes configurées voient sur un 404 upstream). Les opérateurs qui veulent leur propre branding partout — y compris sur les hosts non matchés — peuvent promouvoir un de leurs templates comme défaut catch-all.

### Promouvoir un template comme défaut catch-all

1. Sidebar → **Settings** → **Pages d'erreur**
2. Édite (ou crée) le template dont le body 404 devrait être servi sur les hosts non matchés
3. Tick la checkbox **Utiliser comme page catch-all par défaut** au-dessus des onglets de status code
4. **Enregistrer**

À partir de là le catch-all sert le **body 404 de ce template** (les autres status codes du template sont ignorés — le catch-all ne répond qu'avec 404).

### Mutual exclusion

Au plus **un template** peut porter le flag catch-all-default à tout moment. La storage layer enforce ça dans la même write transaction : ticker la box sur Template B clear automatiquement sur Template A. Pas de risque de deux templates fighting pour le slot catch-all ; le Save le plus récent gagne.

### Matrice de comportement

| State | Body catch-all servi |
| ----- | -------------------- |
| Aucun template n'est flagged | 404 built-in Arenet (same as `arenetDefaultErrorPages[404]`) |
| Un template est flagged + son `Pages[404]` est set | Body 404 operator-défini depuis ce template |
| Un template est flagged MAIS son `Pages[404]` est vide | Fallback au built-in Arenet (le catch-all ne sert jamais un body vide) |
| Le template flagged est supprimé | Le flag part avec ; le catch-all reverts au built-in au prochain reload |

### Pourquoi ça matter

Sans le flag le catch-all servait le plain text "Not Found - no route configured for this host" (pré-v2.9.10), qui était inconsistant avec les pages brandées sur les routes configurées. Avec le flag les opérateurs obtiennent un branding end-to-end même sur les requêtes typo'd / scan / DNS-leak.

---

## "Inspect built-in default"

Dans la page de liste des templates, le défaut built-in apparaît comme une ligne marquée **Built-in** (read-only). Clique **Aperçu** pour ouvrir l'éditeur en mode read-only et inspecter les templates par défaut side-by-side ; clique **Dupliquer** pour créer une copie éditable comme starting point pour ton propre template.

---

## See also

- [Routes](Routes-FR) — où attacher un template à une route
- `internal/caddymgr/error_pages.go` — le défaut built-in + 3-layer resolution au serve time
- `internal/storage/error_template.go` — sanitizer + couche de stockage
- `web/frontend/src/routes/settings/error-pages/+page.svelte` — l'UI éditeur de template
- [Référence placeholder Caddy](https://caddyserver.com/docs/conventions#placeholders) — liste complète des placeholders `{http.request.*}` et `{time.*}`
