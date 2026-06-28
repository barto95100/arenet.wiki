# Country Block

[English](Country-Block) · **🌐 Français**

Filtrage géographique par route utilisant la base **MaxMind GeoLite2-Country** embarquée. Allow-list ou deny-list de n'importe quelle combinaison de codes pays ISO 3166 pour n'importe quelle route.

À utiliser quand : l'audience visée par ton homelab est géographiquement bornée (ex. services famille France-only) et tu veux dropper le trafic hors de la bulle avant qu'il n'atteigne le WAF ou ton backend.

---

## Quick start

1. Sidebar → **Routes** → clique ta route → **Edit**
2. Déploie la section **Pays bloqués** (Country Block)
3. Choisis un mode :
   - **Désactivé** (off) — défaut, pas de filtrage
   - **Allow** — seulement les pays listés peuvent accéder
   - **Deny** — les pays listés sont bloqués, tout le monde passe
4. Tape un nom de pays dans l'autocomplete (ex. `France`, `Brazil`) — les picks résolvent en codes ISO (`FR`, `BR`)
5. Clique chaque entrée pour l'ajouter à la liste de chips ; clique le ✕ du chip pour retirer
6. **Save**

En 5s le filtre pays est actif. Les requêtes depuis les pays bloqués reçoivent **403 Forbidden** avec la page d'erreur brandée de la route (ou la page d'erreur Arenet par défaut).

---

## Quand utiliser Allow vs Deny

| Stratégie | Idéal pour |
| --------- | ---------- |
| **Allow** (whitelist) | Services personnels / famille, domotique, outils d'admin internes — ton audience EST géographiquement bornée |
| **Deny** (blacklist) | Services publics avec audience globale mais des régions connues comme mauvaises que tu veux dropper |

Allow est plus safe (posture default-deny). Deny est plus permissif mais plus facile à maintenir (pas de risque de te locker out accidentellement quand tu voyages — ajoute juste ton pays transient temporairement).

---

## Comment la résolution pays fonctionne

Pour chaque requête :

1. Get l'IP source (après trust X-Forwarded-For si configuré)
2. Look up l'IP dans la DB MaxMind GeoLite2-Country embarquée
3. Match le code pays résolu contre la liste allow/deny de la route
4. Décision : pass-through ou 403

La DB MaxMind est bundled dans le binaire Arenet (~6 Mo) et refresh à chaque release. Pas d'appel API externe, pas de coût réseau par requête.

---

## Ce qui se fait bloquer

Le block fire **avant les handlers WAF et reverse-proxy** dans la chain. Une requête bloquée :
- Retourne 403 Forbidden
- Émet une ligne `decision_event` (visible dans `/security/decisions`)
- Ne compte PAS contre les rate limits (elle ne les atteint jamais)
- N'apparaît PAS dans les événements WAF (elle n'atteint jamais Coraza)

---

## Edge cases

### IP inconnue (privée, réservée, CGNAT)

Le GeoLite2 de MaxMind ne couvre pas les IPs privées (RFC1918), réservées, ou CGNAT. Pour celles-ci, le code pays résout à `""` (vide).

**Mode Allow** : pays vide est **rejeté** (l'IP n'est pas dans la liste allow). Comportement utile pour les routes publiques — des IPs de range privé atteignant une route publique est suspect.

**Mode Deny** : pays vide est **passé** (pas dans la liste deny).

Si ta route est censée être LAN-only ET que tu veux autoriser les ranges privés en mode Allow, le workaround est de bind cette route à un listener spécifique sur l'interface LAN uniquement (avancé, pas exposé UI). Le pattern standard est de garder les routes LAN-only entièrement hors du listener public.

### IPv6

Entièrement supporté — MaxMind GeoLite2 couvre les ranges IPv6.

### Proxies anonymes / VPNs

Le GeoLite2 gratuit de MaxMind ne flag pas les proxies anonymes. Si tu as besoin de ça, la [DB MaxMind GeoIP2 Anonymous IP payante](https://www.maxmind.com/en/geoip2-anonymous-ip-database) s'intègre séparément (pas exposée actuellement dans l'UI Arenet ; config manuelle requise).

Pour la plupart des cas d'usage homelab, layerer Country Block + [CrowdSec](CrowdSec-FR) (qui DOES flag les nodes de sortie VPN connus via scenarios communauté) te donne ~90% de la valeur d'une DB anonymous-IP payante.

---

## Observabilité

Chaque requête bloquée émet un `decision_event` avec `origin=country_block`. La page `/security/decisions` filtre ces événements. Le `/logs` unifié les montre avec le badge COUNTRY.

La **GeoIP World Map** du dashboard visualise la distribution live du trafic bloqué par pays — utile pour comprendre ce que tes routes voient sans plonger dans les événements individuels.

---

## Référence API

```bash
# Update le country block d'une route via API
curl -b /tmp/jar -X PUT -H "Content-Type: application/json" \
  -d '{
    ...other route fields...,
    "countryBlock": {
      "mode": "allow",
      "countryList": ["FR", "BE", "CH", "LU"]
    }
  }' \
  http://localhost:8001/api/v1/routes/<route-id>
```

Modes disponibles : `"off"` (ou vide), `"allow"`, `"deny"`. Les codes pays sont 2-letter ISO 3166-1 alpha-2, uppercase.

---

## Update de la base GeoLite2

La base ship embarquée dans chaque release Arenet. Pour refresh entre releases (ex. l'allocation IP d'un pays a shifté), upgrade vers un build Arenet plus récent — le binaire porte toujours la dernière DB au moment du build.

Pas de hook "update the DB" runtime exposé dans l'UI ; le fichier n'est pas user-replaceable dans le binaire qui tourne.

---

## See also

- [Routes](Routes-FR) — où trouver la section Country Block dans l'UI
- [CrowdSec](CrowdSec-FR) — réputation IP communautaire, layered avec country blocking
- [WAF](WAF-FR) — détection d'attaque layer 7 après pass-through country + CrowdSec
- [MaxMind GeoLite2](https://dev.maxmind.com/geoip/geolite2-free-geolocation-data) — la base upstream
- `internal/countryblock/` — implémentation Arenet
- `internal/geo/` — DB MaxMind embarquée + lookup IP
