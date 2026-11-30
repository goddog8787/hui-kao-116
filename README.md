# 116 會考衝刺站

明年（116 年，2027/5/15–16）國中教育會考的衝刺網站。

- 線上網站：https://116-xypyan-preview.freebuff.site
- 技術：Vite + React 19、Hono Worker API、Cloudflare D1、Sign in with Freebuff

## 功能

- **會考倒數**：首頁以最大字級顯示距離明年會考的天數。
- **題庫**：五科（國文、英文、數學、自然、社會）各 3,000 題，共 15,000 題，依科目與主題抽題，作答後立即看解析；數學與自然為參數化計算題（答案由公式算出），國文、英文、社會由字詞／國學／地理／歷史／公民事實庫組合出問答與配對題。
- **課程**：每科三門課（基礎免費、進階 120 點、精熟 220 點），附重點與測驗，批改在伺服器端。
- **考古題專欄**：12 卷 96 題，分會考題型、模擬考、段考與會員素養題組；`auditPapers()` 七項上架檢核，未通過的卷不會出現。
- **幾 A 幾 B 落點計算器**：每科加減答對題數，換算 A++–C 與 35 分制積分；可依 22 個縣市、高中／高職／綜合高中、公私立篩選全臺 371 所學校（97 所高職、138 所私立）。
- **理想高中與智慧任務**：設定目標學校後依最弱科目與分差產生任務，完成由伺服器驗證並發點數。
- **點數與會員**：起始 180 點，解鎖進階課程與模擬考／段考卷；會員 NT$99／30 天或以 900 點兌換，免費內容不受影響。
- **排行榜**：每日前 10 名、每週前 100 名有獎勵。

## 本機執行

```sh
bun install
bun run dev        # http://localhost:3000
bun run typecheck
bun test tests
bun run build      # dist/client + dist/study/index.js
```

本機不需要登入：`src/worker/auth.ts` 在 loopback 或 `.dev.vars` 有 `DEV_AUTH=1` 時使用開發帳號。

## 目錄

- `src/shared/`：`bank.ts`（15,000 題產生器）、`schools.ts`（全臺高中職落點）、`papers.ts`（考古題與檢核）、`curriculum.ts`（15 門課）、`exam.ts`（等級換算、排行）、`member.ts`。
- `src/worker/`：Hono API、D1 schema、登入與同源檢查、課程／考古題／會員／排行路由。
- `src/app/`：React 頁面，`pages/Bank.tsx` 題庫、`pages/Calculator.tsx` 落點、`pages/Papers.tsx` 考古題。
- `tests/`：44 個測試（題庫結構、學校資料、考古題檢核、等級換算、同源檢查等）。

## 部署

本站後端是 Hono Worker + D1，GitHub Pages 只能托管靜態檔、無法執行 API 與資料庫，因此線上版本部署在 Freebuff Sites（`sites_deploy`，`deploy.json`）。
