# Web RPG - Root Deploy

Play after deploying to GitHub Pages (root): https://0118ERIC.github.io/RPG/

## 結構
- index.html（入口）
- main.js
- scenes/、systems/
- assets/（tiles/sprites/audio/maps）
- data/（dialogs/items）

## 發佈設定
Settings → Pages → Source: Deploy from a branch; Branch: main; Folder: /(root)

## 本機測試
```bash
python3 -m http.server 5500
# 瀏覽 http://localhost:5500/
```
