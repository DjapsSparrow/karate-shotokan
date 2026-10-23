# 🔒 Journal d'Audit Sécurité

## 2026-10-09 — Audit par Eboshi

### Périmètre
- Fichiers inspectés : `package.json`, `package-lock.json`, dépendances npm (`astro`, `vite`, `sharp`, `browserslist`, etc.)

### Findings
| # | Sévérité | Fichier | Problème | Action |
|---|----------|---------|----------|--------|
| 1 | 🔴 Critique | `astro` (<=7.2.7) | XSS, SSRF, bypass auth | Nécessite `astro@7.3.8` (breaking change / `--force`) |
| 2 | 🟠 Élevé | `vite` (7.0.0 - 7.3.3) | NTLMv2 disclosure & bypass server.fs.deny | ✅ Corrigé via `npm audit fix` |
| 3 | 🟠 Élevé | `browserslist` (<=4.28.6) | Fuite mémoire DoS & prototype pollution | ✅ Corrigé via `npm audit fix` |
| 4 | 🟠 Élevé | `sharp` (<=0.35.5-rc.1) | Failles libvips / libheif / librsvg | Dépendance transitif Astro (liée à astro@7.3.8) |
| 5 | 🟠 Élevé | `postcss` (<=8.5.22) | Path traversal sourceMappingURL | ✅ Corrigé via `npm audit fix` |
| 6 | 🟠 Élevé | `nanoid` (<=3.3.17) | Boucle infinie / DoS | ✅ Corrigé via `npm audit fix` |
| 7 | 🟠 Élevé | `devalue` (<=5.9.2) | DoS & fuite mémoire partagée | ✅ Corrigé via `npm audit fix` |
| 8 | 🟠 Élevé | `js-yaml` (4.0.0 - 4.3.1) | DoS complexité quadratique | ✅ Corrigé via `npm audit fix` |
| 9 | 🟠 Élevé | `svgo` (4.0.0 - 4.0.2) | Bypass sanitisation SVG / XSS | ✅ Corrigé via `npm audit fix` |
| 10 | 🟠 Élevé | `source-map-js` | DoS event-loop | ✅ Corrigé via `npm audit fix` |
| 11 | 🟠 Élevé | `smol-toml` | DoS via document malformé | ✅ Corrigé via `npm audit fix` |
| 12 | 🟠 Élevé | `http-cache-semantics` | Fuite de cache cross-user | ✅ Corrigé via `npm audit fix` |

### Corrections appliquées
- Exécution de `npm audit fix` (sans `--force`) : 12 vulnérabilités corrigées (dont `vite`, `browserslist`, `postcss`, etc.).
- Validation du build : `npm run build` exécuté avec succès (18 pages générées en 4.15s, 0 erreur).

### Statut
⚠️ Reste 3 points à traiter (transitifs/liés au passage à `astro@7.3.8` requérant `--force` ou upgrade de version majeure).
