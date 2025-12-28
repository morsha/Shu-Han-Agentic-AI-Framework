# 虎符 (Tiger Tally)
**令號**：ORD-20251227-01
**發令者**：諸葛亮
**接令者**：關羽 (Coding Agent) / 馬超 (Lab Agent)
**任務類型**：INIT_PROJECT

## 🎯 戰略目標 (Directive)
建立「商品陳列與會員管理平台」的專案基礎架構。
初始化 Next.js 專案，並安裝所需依賴套件。

## 📜 依據 (Context)
- BRD: specs/business/20251227_ecommerce_BRD.md (APPROVED)
- SD: specs/system/20251227_ecommerce_SD.md (APPROVED)
- Security: docs/hacker.md

## 🚧 禁令與邊界 (Constraints)
- **Framework**: 必須使用 Next.js 15 (App Router)。
- **Language**: 必須使用 TypeScript。
- **UI**: 必須安裝 Tailwind CSS 與 Shadcn/UI。
- **Database**: 必須初始化 Prisma ORM (PostgreSQL)。
- **Structure**: 程式碼必須置於 `code/ecommerce-platform` 目錄下（若 `code/` 下無此目錄請建立）。
- **嚴禁**：使用 Pages Router。

## ✅ 驗收標準 (Acceptance Criteria)
1.  在 `code/ecommerce-platform` 下成功建立 Next.js 專案。
2.  `npm run dev` 可正常啟動，並在首頁顯示 "Shu-Han Ecommerce Platform"。
3.  Tailwind CSS 與 Shadcn/UI 配置完成（可顯示一個 Shadcn Button）。
4.  Prisma 初始化完成，包含 `schema.prisma` 檔案（內容可先為空或範例）。
5.  專案無 TypeScript 錯誤。

## ⚠️ 升級條件 (Escalation)
若安裝過程失敗超過 2 次，停止嘗試，回報給丞相。
