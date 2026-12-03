# 🛠️ Journal SysAdmin & DevOps (Pa)
## 2026-12-03 — Migration Production Cloud (`4x9nbc`) → Mutualisé Infomaniak (`ky6gz` / `infomaniak-wp`)
- [x] Synchronisation des 22 Mo vers `infomaniak-wp:sites/karate-shotokan.fr` (IP `185.125.27.47`)
- [x] Retrait du site sur Cloud `Webomatik-Sites` + suppression du dossier `sites/karate-shotokan.fr` sur `4x9nbc.ftp.infomaniak.com`
- [x] Mise à jour des secrets GitHub (`SSH_HOST`, `SSH_USER`, `SSH_PATH`, `SSH_PRIVATE_KEY`) vers `ky6gz.ftp.infomaniak.com` / `ky6gz_antigravity` / `~/.ssh/infomaniak_mutualise_wp`
- [x] Vérification DNS (`A 185.125.27.47` / `AAAA 2001:1600:0:aaaa::80:8c`) et HTTP/2 200 OK

## 2026-11-17T13:38:00+01:00 — Migration Production Dédiée vers Cloud Managé Infomaniak (karate-shotokan.fr)

### Actions Réalisées
- [x] Déploiement / Push vers production (`https://karate-shotokan.fr/` et `https://www.karate-shotokan.fr/`)
- [x] Configuration Serveur (Infomaniak Cloud Managé `4x9nbc.ftp.infomaniak.com` dans `sites/karate-shotokan.fr`)
- [x] Secrets GitHub mis à jour (`SSH_HOST`, `SSH_USER`, `SSH_PATH`, `SSH_PRIVATE_KEY` pour `DjapsSparrow/karate-shotokan`)
- [x] Durcissement workflows `.github/workflows/deploy.yml` et `rollback.yml` (`-o StrictHostKeyChecking=accept-new`, exclusion `.user.ini`, `.infomaniak*`, etc.)
- [x] Vérification DNS (`A 84.16.72.11`), SSL Let's Encrypt et HTTP/2 200 OK
- [ ] Migration Data (PocketBase)

### Checklist Stabilité
- [x] Droits d'accès vérifiés
- [x] Sauvegarde effectuée si modification DB (Site SSG pur, ancien slot `pl0pg8` conservé intact en backup)
- [x] Test de connexion serveur réussi (HTTP/2 200 OK sur `karate-shotokan.fr` et `www.karate-shotokan.fr`)
