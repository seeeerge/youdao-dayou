# Mes dossiers · 文件夹

Site statique (HTML + CSS, sans dépendance) pour un GitHub Pages.
Fond de hanzi + 5 boîtes en bois flottantes cliquables vers des sous-pages.

## Arborescence
```
index.html            → accueil (5 boîtes)
dossier-1/index.html  → Vocabulaire  (词汇)
dossier-2/index.html  → Grammaire   (语法)
dossier-3/index.html  → Culture     (文化)
dossier-4/index.html  → Exercices   (练习)
dossier-5/index.html  → Histoires   (故事)
css/style.css
assets/fond.webp      → fond optimisé (WebP)
assets/fond.png       → fallback (PNG quantisé)
fond.png              → source originale (1,76 Mo) — à NE PAS publier
```

## Poids de la page
- `fond.webp` : ~410 Ko (chargé en priorité)
- `fond.png` : ~296 Ko (fallback si WebP non supporté)
- CSS : ~7 Ko · HTML : quelques Ko
- **Total ≈ 420 Ko** → rapide sur le CDN GitHub Pages.

## Test local
```bash
python3 -m http.server 8377
# puis ouvrir http://localhost:8377
```
(Le lien `../` et les chemins relatifs exigent un serveur, pas le `file://`.)

## Déployer sur GitHub Pages
1. Poussez ce dossier dans un dépôt GitHub.
2. **Settings → Pages → Build and deployment → Source : Deploy from a branch**.
3. Branche `main`, dossier `/ (root)` → Save.
4. Le site sera servi sur `https://<utilisateur>.github.io/<repo>/`.

> Astuce : excluez `fond.png` (source lourde) de l'index si vous voulez alléger le repo
> — il n'est référencé nulle part par les pages.

## Ajouter une 6ᵉ boîte (ou plus)
- Créez `dossier-6/index.html` (copie d'une existante, modifiez titre + hanzi).
- Ajoutez un bloc `<a class="slot">…</a>` dans `index.html` (la grille passe
  automatiquement en 3 colonnes → 2×3, puis 2 colonnes, puis 1 colonne sur mobile).
