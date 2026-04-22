# ComptaAE Pro — PWA

Application de comptabilité pour auto-entrepreneur (VTC · Immobilier · Manutention).

## Contenu du dossier

```
index.html      → L'application complète (single-file)
manifest.json   → Manifeste PWA (installation sur mobile)
sw.js           → Service Worker (mode hors-ligne)
netlify.toml    → Config déploiement Netlify
icons/
  icon-192.png  → Icône PWA 192×192
  icon-512.png  → Icône PWA 512×512
README.md       → Ce fichier
```

---

## Déploiement sur Netlify (recommandé — gratuit)

1. Crée un compte sur [netlify.com](https://netlify.com)
2. Clique sur **"Add new site" → "Deploy manually"**
3. Glisse-dépose **tout ce dossier** dans la zone de dépôt
4. Ton app est en ligne en 30 secondes 🚀

**Ou via GitHub :**
1. Mets les fichiers dans un repo GitHub (public ou privé)
2. Dans Netlify → "Import from Git" → sélectionne le repo
3. Build command : *(laisser vide)*  
   Publish directory : `.`
4. Deploy → URL automatique genre `comptaae-xxx.netlify.app`

---

## Déploiement sur GitHub Pages (gratuit)

1. Crée un repo GitHub public
2. Upload tous les fichiers
3. Settings → Pages → Source : **Deploy from branch** → `main` → `/`
4. Ton app sera sur `https://tonpseudo.github.io/nom-du-repo/`

---

## Installer comme app mobile (PWA)

### iPhone / iPad
1. Ouvre l'URL dans **Safari**
2. Bouton partage (carré avec flèche) → **"Sur l'écran d'accueil"**
3. L'app s'installe comme une vraie appli — icône sur ton bureau

### Android
1. Ouvre l'URL dans **Chrome**
2. Menu (3 points) → **"Ajouter à l'écran d'accueil"** ou bannière automatique
3. L'app tourne en plein écran, sans barre de navigateur

---

## Fonctionnalités

- 📊 Tableau de bord avec CA, dépenses, résultat net, charges sociales
- ⚡ Simulateur TVA (franchise vs assujetti)
- 💰 Suivi revenus par activité (VTC / Immo / Manut)
- 💸 Suivi dépenses avec catégories dédiées
- 🧾 Gestion des factures avec alertes retard
- 🏛️ Cotisations URSSAF et déclarations trimestrielles
- 🤖 Assistant IA : analyse de documents (factures, reçus, courriers URSSAF)
- 💡 Conseiller IA : optimisation fiscale personnalisée
- 📰 Actualités entrepreneuriat générées par IA
- ☁️ Sauvegarde cloud automatique entre les sessions

---

## Notes

- Les données sont sauvegardées dans le **stockage de l'artifact Claude** (cloud persistant)
- L'app fonctionne hors-ligne (service worker) mais les fonctions IA nécessitent internet
- Export JSON disponible dans Paramètres pour sauvegarder localement
