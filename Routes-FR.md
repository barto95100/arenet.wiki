# Routes

[English](Routes) · **🌐 Français**

Une **route** dans Arenet mappe un `host` entrant (FQDN) à un ou plusieurs `upstreams` (backends). Chaque route porte aussi sa configuration TLS, WAF, auth, rate-limit, country-block et health-check.

Cette page couvre le cycle de vie d'une route : création, configuration, alias, debug.

---

## Créer ta première route

1. Ouvre l'UI d'admin : `http://<your-host>:8001`
2. Sidebar → **Routes**
3. Clique **+ Add route**
4. Remplis :
   - **Host** : le hostname public, ex. `vault.example.com`
   - **Upstreams** : un ou plusieurs backends. Clique **+ Add upstream** pour ajouter. Format : `http://<lan-ip>:<port>` ou `https://<host>:<port>` pour des backends HTTPS. Chaque upstream a un `weight` (utilisé quand la LB policy est weighted-round-robin).
   - **LB Policy** : `round_robin` (défaut) ou `weighted_round_robin`
   - **TLS** : coche ✅ pour activer HTTPS + auto-cert via ACME. Choisis le **ACME challenge** : `http-01` (défaut, fonctionne pour tout domaine pointant sur ton host) ou `dns-01` (requis pour les certs wildcard, nécessite les creds DNS provider dans Settings).
5. Clique **Save**

En ~5 secondes, Caddy reload et la route est live :
- Les requêtes HTTP vers `http://vault.example.com` sont redirigées vers `https://`
- Les requêtes HTTPS reçoivent un cert Let's Encrypt auto-émis (la première requête peut prendre 5-15s pendant que ACME complète)
- La requête est reverse-proxifiée vers ton upstream

---

## Anatomie d'une route

Chaque route stocke les champs suivants (bucket BoltDB `routes`) :

| Champ | Défaut | Rôle |
| ----- | ------ | ---- |
| `host` | — (requis) | Matcher FQDN primaire |
| `aliases` | `[]` | FQDNs additionnels qui matchent la même route |
| `upstreams[]` | — (requis) | Pool de backends (`url` + `weight`) |
| `lbPolicy` | `round_robin` | Politique de load balancing |
| `tlsEnabled` | `false` | Auto-HTTPS via ACME |
| `redirectToHttps` | `false` | Si TLS, force le redirect HTTP→HTTPS |
| `acmeChallenge` | `http-01` | `http-01` / `dns-01` / `inherited` (depuis apex managed) |
| `useDedicatedCert` | `false` | Force un cert par route vs le cert wildcard apex |
| `insecureSkipVerify` | `false` | Trust les certs upstream auto-signés |
| `uploadStreamingMode` | `false` | Ne pas buffer les bodies d'upload (gros PUT, push de registry) |
| `requestHeaders` | `{}` | Headers extra forwardés à l'upstream |
| `responseHeaders` | `{}` | Headers extra ajoutés à la réponse client |
| `wafMode` | `off` | `off` / `detect` / `block` ([voir WAF](WAF-FR)) |
| `wafDisableCRS` | `false` | Ne pas charger l'OWASP CRS sur cette route |
| `wafExcludeRules[]` | `[]` | IDs de règles CRS à exclure |
| `wafExcludeTags[]` | `[]` | Familles de tags CRS à exclure |
| `authMode` | `none` | `none` / `basic` / `forward` ([voir OIDC-SSO](OIDC-SSO)) |
| `countryBlock` | `{mode:off}` | Liste allow/deny GeoIP |
| `rateLimit` | `null` | Throttle par route |
| `healthCheck` | `{enabled:false}` | Health checks actifs (URI + status + body regex) |
| `errorPageTemplateId` | `""` | Template de pages d'erreur personnalisées |
| `errorPageOverrides` | `{}` | Overrides HTML par status code |

Le schéma complet vit dans `internal/storage/routes.go`.

---

## Aliases : une route, plusieurs hostnames

Utilise les aliases quand tu as plusieurs FQDNs qui doivent hit le même backend avec la même config (WAF, auth, TLS).

Exemple : un seul backend Traefik derrière Arenet qui sert 20 apps de la *arr-stack :
- **Host** : `traefik.example.com`
- **Aliases** : `sonarr.example.com`, `radarr.example.com`, `prowlarr.example.com`, ...

Caddy auto-acquiert des certs SAN couvrant tous les aliases. Le dashboard `/topology` les groupe visuellement en un container avec N nodes alias.

---

## Certificats wildcard

Pour une route comme `*.example.com`, tu as besoin d'un **managed apex** :

1. Sidebar → **Certificates** (`/certs`)
2. Section **Wildcard policies per apex** → **+ Wildcard apex**
3. Apex : `example.com`
4. DNS provider : OVH (plus de providers prévus) — colle tes API keys
5. Save

Les routes dont le host tombe sous `*.example.com` (ex. `vault.example.com`, `cloud.example.com`) hériteront du cert wildcard automatiquement. Set leur `acmeChallenge` à `inherited` pour déclaration explicite, ou laisse en défaut et Caddy choisira le cert wildcard via SNI matching au handshake.

---

## Health checks

Les health checks actifs monitorent chaque upstream et retirent ceux unhealthy du pool. Pour activer :

1. Édite une route → section **Health check**
2. **Enabled** ✅
3. **URI** : le path que Caddy va GET sur l'upstream, ex. `/healthz` ou `/api/health`
4. **Method** : défaut `GET`
5. **Interval** : défaut `30s`
6. **Timeout** : défaut `5s` (doit être `<` interval)
7. **Expected status** : défaut `0` = "n'importe quel 2xx est OK", ou pin à ex. `200`
8. **Expected body** (regex) : optionnel, ex. `^\\{"status":"ok"\\}` pour un healthz JSON
9. **Passes** : checks consécutifs nécessaires pour marquer healthy (défaut `1`)
10. **Fails** : checks consécutifs nécessaires pour marquer unhealthy (défaut `1`)

Les upstreams unhealthy sont skippés par le load balancer ; le dashboard `/topology` les affiche en dimmed state.

---

## Knobs sécurité par route (cheat sheet)

Les combinaisons de configuration les plus communes :

### Site web public read-only

```
TLS: ✅ enabled, http-01
WAF: detect mode (observe attaques, ne bloque pas les users légitimes)
Rate limit: 60 req/min par IP distante
Country block: off
Auth: none
```

### Outil d'admin interne (Vault, Proxmox, Grafana)

```
TLS: ✅ enabled, dns-01 wildcard
WAF: off (ou detect avec attack-protocol exclu si le backend est REST-bruyant)
Rate limit: off
Country block: allow [FR, BE, CH] (tes pays de résidence)
Auth: forward (Authelia / Authentik) OU SSO OIDC au niveau route
```

### Endpoint d'API publique

```
TLS: ✅ enabled
WAF: block mode
Rate limit: 100 req/min par API key
Country block: deny [CN, RU, ...] ou allow [pays-de-tes-customers]
Auth: forward (ton API gateway) ou basic
```

### Receveur de webhook (source low-trust)

```
TLS: ✅ enabled
WAF: block mode + paranoia level 2
Rate limit: 10 req/min par IP distante
Country block: allow uniquement le pays source du webhook
upload streaming mode: ✅ (gros payloads ; skip body buffering WAF)
```

---

## Interception des erreurs upstream

Quand un upstream retourne une réponse 4xx ou 5xx, Arenet remplace automatiquement le body brut de l'upstream avec la page d'erreur configurée pour la route (voir [Custom Error Pages](Custom-Error-Pages)). Ça maintient l'expérience visuelle cohérente — les opérateurs voient le 404 brandé Arenet au lieu du 404 par défaut de nginx par exemple.

### Auto-passthrough sur les challenges d'auth

Deux status codes sont **intentionnellement NON interceptés** : **401 Unauthorized** et **407 Proxy Authentication Required**. La réponse complète de l'upstream — incluant le header `WWW-Authenticate` / `Proxy-Authenticate` portant le challenge — flow jusqu'au client intact.

C'est requis pour tout flow d'auth où le client retry avec des credentials après avoir lu le header de challenge. Remplacer le body avec un 401 HTML générique stripperait le header de challenge et casserait la négociation entièrement.

Si tu veux une page 401 brandée pour un de TES gates d'auth (BasicAuth, ForwardAuth, OIDC à la couche Arenet), ceux-là continuent à servir le body brandé — ils raise leur 401 AVANT que la requête atteigne l'upstream, donc l'auto-passthrough n'est pas sur le chemin. Seuls les 401/407 originated upstream traversent le passthrough.

### Codes interceptés

`400, 402, 403, 404, 405, 406, 408, 409, 410, 411, 412, 413, 414, 415, 416, 417, 418, 421, 422, 423, 424, 425, 426, 428, 429, 431, 451` (4xx sans 401+407) et `500, 501, 502, 503, 504, 505, 506, 507, 508, 510, 511` (range 5xx complet).

Pour chaque code intercepté, Arenet retourne sa propre réponse construite depuis le template de page d'erreur de la route, l'override par route, ou le défaut built-in Arenet (dans cet ordre de priorité).

---

## Hot-reload

Chaque changement de route s'applique en **< 5 secondes** sans dropper les connexions en cours. Caddy garde l'ancienne config en service jusqu'à ce que la nouvelle soit entièrement provisionnée, puis swap atomiquement.

Si un config emit échoue (ex. regex malformée dans `wafExcludeRules`), l'appel API retourne 400 avec l'erreur, la route n'est PAS sauvegardée, et la config live Caddy est inchangée. Loud-fail.

---

## Référence API

Pour l'automation (Ansible, Terraform, scripts), les mêmes opérations sont disponibles via REST :

```bash
# List
curl -b /tmp/jar http://localhost:8001/api/v1/routes

# Create
curl -b /tmp/jar -X POST -H "Content-Type: application/json" \
  -d '{"host":"vault.example.com","upstreams":[{"url":"http://192.168.1.50:8200","weight":1}],"lbPolicy":"round_robin","tlsEnabled":true}' \
  http://localhost:8001/api/v1/routes

# Update
curl -b /tmp/jar -X PUT -H "Content-Type: application/json" \
  -d '{...}' http://localhost:8001/api/v1/routes/<route-id>

# Delete
curl -b /tmp/jar -X DELETE http://localhost:8001/api/v1/routes/<route-id>
```

Auth : le cookie jar (`/tmp/jar`) doit contenir une session de `/api/v1/auth/login` (Content-Type `application/json`, body `{"username","password"}`).

---

## See also

- [Topology](Topology-FR) — visualise tes routes en graphe live
- [WAF](WAF-FR) — protège tes routes contre les attaques OWASP
- [Custom Error Pages](Custom-Error-Pages) — brande les pages 4xx/5xx par route
- [Rate Limit](Rate-Limit-FR) — throttle les clients abusifs
- [Country Block](Country-Block-FR) — geo-fence par route
- [OIDC SSO](OIDC-SSO) — single sign-on pour les outils d'admin
