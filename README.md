# SmartSplit — Full Stack App (PostgreSQL + Razorpay)

## ⚡ Quick Start

### Step 1 — Create PostgreSQL database (one time only)
  psql -U postgres
  CREATE DATABASE smartsplit;
  \q

### Step 2 — Configure Razorpay (optional but recommended)
  Get FREE test keys at: https://dashboard.razorpay.com/app/keys
  Edit backend/.env:
    RAZORPAY_KEY_ID=rzp_test_...
    RAZORPAY_KEY_SECRET=...
  Without keys, app works fine — just use "Manual / Cash" settlement.

### Step 3 — Start Backend (new terminal)
  cd smartsplit/backend
  npm install
  npm run dev

  Should print:
    PostgreSQL connected
    Tables synced  <-- auto-creates ALL tables, no migrations needed
    Server → http://localhost:5000

### Step 4 — Start Frontend (another terminal)
  cd smartsplit/frontend
  rm -rf node_modules
  npm install
  npm start

  Opens at http://localhost:3000

---

## ✨ Features

  EXPENSES
  - Add expenses with equal / custom (₹) / percentage split
  - Shows per-person breakdown on each expense row
  - Voice input: say "Hotel 4000 paid by Aman"
  - "PAYER" badge highlights who paid in participant list
  - Search and delete expenses

  SETTLEMENTS
  - Smart settle tab: greedy algorithm (minimum transactions)
  - "You owe" badge highlights YOUR debts
  - Red warning banner shows total you owe with "Pay Now" CTA
  - "Pay Now" button on each debt you owe

  RAZORPAY PAYMENTS
  - Click "Pay Now" → choose Razorpay or Manual
  - Razorpay: full checkout (UPI, Cards, Net Banking, Wallets)
  - HMAC signature verification on backend for security
  - Balances update automatically after payment

  MANUAL / CASH PAYMENTS
  - Mark any debt as paid (cash, GPay, bank transfer etc.)
  - Add optional note (e.g. "Paid via GPay")
  - Appears in payment history immediately

  PAYMENT HISTORY TAB
  - All settlements for the group (cash + Razorpay)
  - Status: Completed / Processing / Failed
  - Delete your own manual settlements

  MEMBERS
  - Search users by name OR email
  - Add members to existing groups (creator only)
  - Member avatars with OWNER badge

---

## Database Tables (auto-created by Sequelize)

  Users               id, name, email, password, avatar
  Groups              id, name, emoji, color, createdById
  GroupMembers        groupId, userId
  Expenses            id, description, amount, paidById, groupId, splitType, category, notes
  ExpenseParticipants expenseId, userId, share
  Settlements         id, groupId, payerId, receiverId, amount, status, paymentMethod,
                      razorpayOrderId, razorpayPaymentId, razorpaySignature, settledAt, note

---

## API Endpoints

  POST /api/auth/signup
  POST /api/auth/login
  GET  /api/auth/me

  GET  /api/users/search?q=...   search by name OR email
  GET  /api/users/:id

  GET    /api/groups
  POST   /api/groups
  GET    /api/groups/:id         returns balances + smart settlements
  POST   /api/groups/:id/add-member
  DELETE /api/groups/:id

  POST   /api/expenses
  DELETE /api/expenses/:id

  GET    /api/settlements/group/:groupId
  POST   /api/settlements/manual
  POST   /api/settlements/razorpay/create-order
  POST   /api/settlements/razorpay/verify
  DELETE /api/settlements/:id

---

## Razorpay Test Cards
  Card: 4111 1111 1111 1111  Expiry: any future  CVV: any
  UPI:  success@razorpay
# v2
