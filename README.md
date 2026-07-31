# 2026 AI×STEAM 自走車夏令營 — 第三梯

國立高雄科技大學 推廣教育處｜2026/8/26–8/28｜建工校區

靜態網站（無建置步驟），部署於 Cloudflare Pages。

## 檔案結構

| 檔案 | 用途 |
|---|---|
| `index.html` | 整站內容（designcode `x-dc` 模板 + 頁面資料） |
| `support.js` | designcode 執行環境（勿手動修改） |
| `assets/` | 網頁用照片（WebP，長邊 1600px） |
| `docs/第三梯簡章.pdf` | 對外簡章 |
| `favicon.svg` / `robots.txt` / `sitemap.xml` | 站台基本檔 |

## 部署（Cloudflare Pages）

- Framework preset：**None**
- Build command：**留空**
- Build output directory：**`/`**

推上 `main` 後自動部署，不需要環境變數。

## 內容怎麼改

頁面資料集中在 `index.html` 末段的 `class Component` 裡：

- `get days()` — 三日課表
- `get gallery()` — 活動花絮輪播（圖檔 + 說明）
- `renderVals()` 裡的 `infoCards` — 日期／時間／對象／費用四張卡
- `renderVals()` 裡的 `goals`、`features`、`notes` — 學習目標、特色、注意事項

報名連結由 `registerUrl` 這個 prop 控制，預設為高科大教推處課程列表。

## 從原始封包做了哪些整理

原始 zip 為 163MB，實際上線版本 1.7MB：

- 移除 `uploads/`（79MB，與 `assets/` 完全重複的 16 個檔案）
- 移除 8 張未被引用的圖（a01, a03, a05, img1, l1, l2, l3, l6，約 34MB）
- 實際使用的 8 張由原始檔（7008×4672、每張 6.8–8.5MB）壓為 WebP，合計 1.19MB
- 補上 `<title>`、description、OG tags、canonical、`lang="zh-Hant"`（原本完全沒有）
- 圖片加上 `loading="lazy"` 與 `decoding="async"`
- 補上手機／平板斷點（原本 0 個 media query，靠 `overflow-x:hidden` 遮蔽溢出）

## 已知待辦

- 報名連結是高科大教推處的**課程總列表**，家長需自行找到本梯次。
  若教推處有本課程的固定網址，改 `registerUrl` 的預設值會更好。
