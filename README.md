# WhatToBuy - 上架資料與網頁部署說明

## 📁 文件結構

```
docs/
├── index.html      # 首頁
├── privacy.html    # 隱私權政策
├── support.html    # 支援頁面
└── README.md       # 本文件
```

## 🚀 部署到 GitHub Pages

### 步驟 1：初始化 Git Repository（如果還沒有）

```bash
cd /Users/weihuachao/Documents/xcode/WhatToBuy
git init
```

### 步驟 2：創建 .gitignore 文件

```bash
cat > .gitignore << 'EOF'
# Xcode
*.xcuserstate
*.xcworkspace/xcuserdata/
DerivedData/
*.hmap
*.ipa
*.dSYM.zip
*.dSYM

# CocoaPods
Pods/

# macOS
.DS_Store
EOF
```

### 步驟 3：提交檔案到 Git

```bash
git add docs/
git add .gitignore
git commit -m "Add GitHub Pages website for App Store submission"
```

### 步驟 4：在 GitHub 上創建 Repository

1. 前往 https://github.com/new
2. Repository name 輸入：`WhatToBuy` 或 `whattobuy-app`
3. 設定為 Public（GitHub Pages 需要）
4. 不要勾選 "Initialize this repository with a README"
5. 點擊 "Create repository"

### 步驟 5：連結並推送到 GitHub

將下面的 `YOUR_GITHUB_USERNAME` 替換為你的 GitHub 用戶名：

```bash
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/WhatToBuy.git
git branch -M main
git push -u origin main
```

### 步驟 6：啟用 GitHub Pages

1. 前往你的 GitHub Repository 頁面
2. 點擊 "Settings"（右上角）
3. 在左側選單找到 "Pages"
4. 在 "Source" 下拉選單選擇 `main` 分支
5. 在資料夾選擇 `/docs`
6. 點擊 "Save"
7. 等待約 1-2 分鐘，頁面會顯示網站 URL

### 步驟 7：取得網站 URL

GitHub Pages 網站 URL 格式為：
```
https://YOUR_GITHUB_USERNAME.github.io/WhatToBuy/
```

對應的頁面：
- 首頁：`https://YOUR_GITHUB_USERNAME.github.io/WhatToBuy/`
- 隱私權政策：`https://YOUR_GITHUB_USERNAME.github.io/WhatToBuy/privacy.html`
- 支援頁面：`https://YOUR_GITHUB_USERNAME.github.io/WhatToBuy/support.html`

## 📝 填寫 App Store Connect

### 1. 隱私權政策 URL
```
https://YOUR_GITHUB_USERNAME.github.io/WhatToBuy/privacy.html
```

### 2. 支援 URL（選填）
```
https://YOUR_GITHUB_USERNAME.github.io/WhatToBuy/support.html
```

### 3. 行銷 URL（選填）
```
https://YOUR_GITHUB_USERNAME.github.io/WhatToBuy/
```

## 🔄 更新網頁內容

如果需要修改網頁內容：

```bash
# 1. 編輯檔案（使用任何編輯器）
# 2. 提交變更
git add docs/
git commit -m "Update website content"

# 3. 推送到 GitHub
git push origin main

# 4. 等待 1-2 分鐘，GitHub Pages 會自動更新
```

## ✅ 檢查清單

在提交 App Store 審查前，請確認：

- [ ] GitHub Pages 網站已成功部署
- [ ] 隱私權政策頁面可以正常訪問
- [ ] 支援頁面可以正常訪問
- [ ] 所有連結都正常運作
- [ ] 在手機瀏覽器測試頁面顯示正常
- [ ] 已將正確的 URL 填寫到 App Store Connect

## 🌐 測試網站

在瀏覽器開啟以下 URL 進行測試：
1. https://YOUR_GITHUB_USERNAME.github.io/WhatToBuy/
2. https://YOUR_GITHUB_USERNAME.github.io/WhatToBuy/privacy.html
3. https://YOUR_GITHUB_USERNAME.github.io/WhatToBuy/support.html

## 💡 提示

1. **Repository 必須是 Public**：GitHub Pages 免費版只支援公開的 repository
2. **等待時間**：首次部署可能需要幾分鐘，請耐心等待
3. **自訂網域**（選填）：如果你有自己的網域，可以在 GitHub Pages 設定中配置
4. **HTTPS**：GitHub Pages 自動提供 HTTPS，Apple 審查要求隱私權政策必須使用 HTTPS

## 📧 聯絡資訊

如果你需要在支援頁面或隱私權政策中添加實際的聯絡郵箱：

1. 編輯 `docs/support.html` 和 `docs/privacy.html`
2. 找到 `[你的郵箱]` 或類似文字
3. 替換為你的實際郵箱地址
4. 提交並推送變更

## 🎯 完整指令摘要

```bash
# 1. 初始化（只需執行一次）
cd /Users/weihuachao/Documents/xcode/WhatToBuy
git init

# 2. 創建 .gitignore
cat > .gitignore << 'EOF'
# Xcode
*.xcuserstate
*.xcworkspace/xcuserdata/
DerivedData/
*.hmap
*.ipa
*.dSYM.zip
*.dSYM
# CocoaPods
Pods/
# macOS
.DS_Store
EOF

# 3. 提交檔案
git add docs/
git add .gitignore
git commit -m "Add GitHub Pages website for App Store submission"

# 4. 連結到 GitHub（替換 YOUR_GITHUB_USERNAME）
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/WhatToBuy.git
git branch -M main
git push -u origin main

# 5. 前往 GitHub 網站啟用 GitHub Pages
# Settings -> Pages -> Source: main branch, /docs folder -> Save
```

## 📱 App Store Connect 需要填寫的資訊

### App 資訊
- **名稱**：WhatToBuy - 旅行購物清單
- **副標題**：旅程規劃與代購清單管理神器
- **類別**：旅遊（Travel）、生產力工具（Productivity）
- **版權**：© 2025 WeihuaChao

### URL
- **隱私權政策**：`https://YOUR_GITHUB_USERNAME.github.io/WhatToBuy/privacy.html`
- **支援 URL**：`https://YOUR_GITHUB_USERNAME.github.io/WhatToBuy/support.html`
- **行銷 URL**：`https://YOUR_GITHUB_USERNAME.github.io/WhatToBuy/`

### 關鍵字
```
旅行,購物清單,代購,行程規劃,旅遊,清單,待買,出國,導航,旅程管理,購物助手,代買,伴手禮,行程表,旅行清單
```

記得將所有的 `YOUR_GITHUB_USERNAME` 替換為你實際的 GitHub 用戶名！
