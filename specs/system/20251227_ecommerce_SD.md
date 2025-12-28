# SD: 商品陳列與會員管理平台系統設計

## 1. 系統架構 (System Architecture)

本系統採用 **Monorepo 全端架構**，利用 Next.js 同時處理前端視圖與後端 API 邏輯。

- **Frontend**: Next.js 15 (App Router), React, Tailwind CSS, Shadcn/UI.
- **Backend**: Next.js Server Actions / API Routes.
- **Database**: PostgreSQL.
- **ORM**: Prisma.
- **Authentication**: NextAuth.js (v5).
- **Validation**: Zod.

## 2. 資料庫設計 (Database Schema)

使用 Prisma Schema Language 描述。

```prisma
// 核心使用者
model User {
  id            String    @id @default(cuid())
  email         String    @unique
  passwordHash  String
  name          String?
  phone         String?   // 用於黑名單鎖定
  role          Role      @default(USER)

  // 違規與黑名單
  violationCount Int      @default(0)
  isBlacklisted  Boolean  @default(false)

  // 常用收件資訊 (JSON 儲存: { name, phone, storeName, storeId })
  savedShippingInfo Json?

  orders        Order[]
  cart          Cart?

  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt
}

enum Role {
  USER
  ADMIN
}

// 商品
model Product {
  id          String      @id @default(cuid())
  name        String
  description String?
  price       Int
  stock       Int         // 庫存
  images      String[]    // 圖片 URL 陣列
  isActive    Boolean     @default(true) // 上下架狀態

  orderItems  OrderItem[]
  cartItems   CartItem[]

  createdAt   DateTime    @default(now())
  updatedAt   DateTime    @updatedAt
}

// 購物車 (單一購物車設計)
model Cart {
  id        String     @id @default(cuid())
  userId    String     @unique
  user      User       @relation(fields: [userId], references: [id])
  items     CartItem[]

  updatedAt DateTime   @updatedAt
}

model CartItem {
  id        String   @id @default(cuid())
  cartId    String
  cart      Cart     @relation(fields: [cartId], references: [id])
  productId String
  product   Product  @relation(fields: [productId], references: [id])
  quantity  Int
}

// 訂單
model Order {
  id              String        @id @default(cuid())
  userId          String
  user            User          @relation(fields: [userId], references: [id])

  // 金額計算
  totalAmount     Int           // 商品總額 (不含運費)
  shippingFee     Int           // 運費
  finalAmount     Int           // 應付總額 (全額模式含運費，訂金模式為 80%)

  // 狀態管理
  status          OrderStatus   @default(PENDING_PAYMENT)

  // 付款與物流方式
  paymentMethod   PaymentMethod
  shippingMethod  ShippingMethod // NORMAL (交貨便), DISCOUNT (賣貨便)

  // 匯款回報資訊
  remitName       String?       // 匯款人姓名
  remitAccount    String?       // 帳號後五碼
  remittedAt      DateTime?     // 回報時間

  // 寄件資訊 (Snapshot)
  shippingName    String
  shippingPhone   String
  shippingStore   String        // 門市名稱/代號
  trackingNumber  String?       // 物流單號

  // 管理員備註 (異常標記)
  adminNote       String?

  items           OrderItem[]

  createdAt       DateTime      @default(now())
  updatedAt       DateTime      @updatedAt
}

model OrderItem {
  id        String  @id @default(cuid())
  orderId   String
  order     Order   @relation(fields: [orderId], references: [id])
  productId String
  product   Product @relation(fields: [productId], references: [id])

  quantity  Int
  price     Int     // 下單時的單價 (Snapshot)
}

enum OrderStatus {
  PENDING_PAYMENT   // 待匯款 (8hr)
  PENDING_AUDIT     // 已回報，待審核 (審核中)
  CONFIRMED         // 訂單已成立 (已查帳)
  PREPARING         // 準備出貨 (已拋轉物流)
  SHIPPED           // 已出貨
  COMPLETED         // 完成
  CANCELLED         // 取消 (逾時/庫存回補)
}

enum PaymentMethod {
  FULL_PAYMENT      // 全額匯款
  DEPOSIT           // 訂金匯款
}

enum ShippingMethod {
  NORMAL            // 交貨便
  DISCOUNT          // 賣貨便
}
```

## 3. API 設計 (Server Actions)

採用 Next.js Server Actions 直接在 Component 中呼叫後端邏輯。

### 3.1 Auth
- `login(email, password)`
- `register(email, password, name, phone)`
- `logout()`

### 3.2 Product (Public/Admin)
- `getProducts(page, category)`
- `getProductDetail(id)`
- `createProduct(data)` [Admin]
- `updateProduct(id, data)` [Admin]
- `deleteProduct(id)` [Admin]

### 3.3 Cart
- `addToCart(productId, quantity)`
- `removeFromCart(itemId)`
- `updateCartItemQuantity(itemId, quantity)`
- `getMyCart()`

### 3.4 Order
- `createOrder(data)`:
    - 驗證黑名單 -> 檢查庫存 -> 扣庫存 -> 建立訂單 -> 清空購物車 -> 發送 Email。
- `reportRemittance(orderId, remitName, remitAccount, shippingInfo)`:
    - 更新訂單狀態為 PENDING_AUDIT。
- `getMyOrders()`
- `getAdminOrders(filter)` [Admin]
- `updateOrderStatus(orderId, status)` [Admin]
- `updateTrackingNumber(orderId, number)` [Admin]
- `markOrderAnomaly(orderId, note)` [Admin]

### 3.5 User (Admin)
- `getUsers()`
- `updateUserViolation(userId, count, isBlacklisted)`

## 4. 安全性考量 (Security Considerations)
依據 `docs/hacker.md`：
1.  **Authentication**: 使用 HttpOnly Cookie 儲存 Session。
2.  **Authorization**: Server Actions 內部必須檢查 `session.user.role`。
3.  **Input Validation**: 所有輸入必須經過 Zod Schema 驗證。
4.  **SQL Injection**: Prisma ORM 原生防護。
5.  **Rate Limiting**: 針對登入與下單接口進行速率限制 (Middleware)。

## 5. 批次排程 (Cron Jobs)
- **庫存回補與訂單取消**: 每小時執行一次，檢查超過 24 小時未回報匯款的 `PENDING_PAYMENT` 訂單 -> 狀態改 `CANCELLED` -> 庫存 `+quantity` -> 記點 `+1`。

---

## Approval

| 欄位 | 值 |
|------|-----|
| **Status** | APPROVED |
| **Approved by** | User (Liu Bei) |
| **Approved at** | 2025-12-27 |
| **Reference** | Chat Session |
