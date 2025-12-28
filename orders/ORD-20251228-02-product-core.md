# 虎符 (Tiger Tally)
**令號**：ORD-20251228-02
**發令者**：諸葛亮
**接令者**：關羽 (Coding Agent) / 趙雲 (UI Agent)
**任務類型**：IMPLEMENT_FEATURE

## 🎯 戰略目標 (Directive)
實作核心商品功能：資料庫環境建置、商品管理 API 與前台展示頁面。

## 📜 依據 (Context)
- BRD: specs/business/20251227_ecommerce_BRD.md
- SD: specs/system/20251227_ecommerce_SD.md
- Pre-req: orders/ORD-20251227-01-init-project.md

## 🚧 禁令與邊界 (Constraints)
- **Database**: 必須建立 `docker-compose.yml` 以啟動 PostgreSQL。
- **Backend**: 使用 Next.js Server Actions 處理資料存取 (`app/actions/product.ts`)。
- **Frontend**: 首頁 (`app/page.tsx`) 需展示商品列表。
- **UI**: 使用 Tailwind CSS + Shadcn/UI Components (Card, Button)。
- **Type Safety**: 必須定義並使用 TypeScript Interface。

## ✅ 驗收標準 (Acceptance Criteria)
1.  `docker-compose.yml` 可成功啟動 PostgreSQL 資料庫。
2.  `npx prisma migrate dev` 執行成功，資料表建立無誤。
3.  `createProduct` Action 可成功寫入資料。
4.  `getProducts` Action 可正確讀取資料。
5.  首頁能顯示商品卡片列表（包含圖片、名稱、價格）。
6.  提供一個 `seed.ts` 或簡單的 Admin 頁面用來新增測試商品。

## ⚠️ 升級條件 (Escalation)
若資料庫連線失敗或 Migration 錯誤，請檢查 .env 設定。
