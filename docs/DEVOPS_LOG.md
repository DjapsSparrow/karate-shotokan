# 🛠️ Journal SysAdmin & DevOps (Pa)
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
