# 🎓 Thesis Timeline App — AIMS 2026

**Un seul fichier `index.html` — zéro dépendance, déploiement en 3 commandes.**

## 🚀 Déploiement GitHub Pages (3 étapes)

### Étape 1 — Créer le repo GitHub
1. Va sur https://github.com/new
2. Nom du repo : `thesis-aims-2026`
3. Visibilité : **Public** (requis pour GitHub Pages gratuit)
4. Coche **"Add a README file"** → Create repository

### Étape 2 — Uploader le fichier
**Option A — Interface web (plus simple) :**
1. Dans ton repo, clique **"Add file"** → **"Upload files"**
2. Glisse-dépose le fichier `index.html`
3. Clique **"Commit changes"**

**Option B — Terminal (si Git installé) :**
```bash
git clone https://github.com/TON_USERNAME/thesis-aims-2026.git
cd thesis-aims-2026
cp /chemin/vers/index.html .
git add index.html
git commit -m "feat: thesis app"
git push
```

### Étape 3 — Activer GitHub Pages
1. Dans ton repo → **Settings** → **Pages** (menu gauche)
2. Source : **"Deploy from a branch"**
3. Branch : **main** / **/ (root)**
4. Clique **Save**
5. Attends ~2 minutes

✅ Ton app sera live sur :
**`https://TON_USERNAME.github.io/thesis-aims-2026/`**

---

## 📱 Fonctionnalités

| Page | Fonctionnalités |
|------|-----------------|
| **Gantt** | Timeline W1–W12, add/edit/delete activités, stats en temps réel, semaine actuelle surlignée |
| **Timeline** | Grille Lun–Dim, tâches par jour, toggle done/undone, rapports & journal |
| **Files** | Gestionnaire de fichiers, drag & drop, lien aux activités, filtres par type |
| **Supervisor Q&A** | Conversations multi-topics, rôle Me/Superviseur, historique |

## 💾 Données
Tout est stocké en **localStorage** — persistant entre sessions, sur le même navigateur.

## 🎨 Thème
Bouton ☀️/🌙 en haut à droite pour basculer dark/light.
