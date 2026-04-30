# MediStore Frontend

Next.js (App Router) frontend for MediStore, a premium OTC medicine e-commerce platform with specialized role-based experiences for Customers, Sellers, and Admins.

## ✨ Key Features

- **🤖 AI Prescription Scanning**: Upload medical prescriptions and let our AI (Tesseract.js OCR) automatically detect and suggest medicines to add to your cart.
- **📊 Custom Analytics Engine**: Lightweight, high-performance dashboards for all roles using a custom SVG-based charting engine (no heavy external chart libraries).
- **🔔 Real-Time Notifications**: Instant updates for order status, inventory alerts, and platform events via Socket.IO.
- **🛍️ Complete E-commerce Flow**: Responsive shop with advanced filtering, debounced search, persistent cart (Redux), and secure checkout.
- **👨‍💼 Seller Hub**: Specialized portal for inventory management, medicine listings, and order fulfillment tracking.
- **🛠️ Admin Command Center**: Platform-wide control over users, orders, categories, and brand management.
- **🔐 Secure Auth**: Robust session management powered by Better Auth.

## 🛠️ Tech Stack

- **Framework**: [Next.js 15+](https://nextjs.org/) (App Router)
- **Styling**: [Tailwind CSS 4](https://tailwindcss.com/)
- **State Management**: [Redux Toolkit](https://redux-toolkit.js.org/) + redux-persist
- **Authentication**: [Better Auth](https://www.better-auth.com/)
- **Real-time**: [Socket.IO Client](https://socket.io/)
- **AI/OCR**: [Tesseract.js](https://tesseract.projectnaptha.com/)
- **Icons**: [Lucide React](https://lucide.dev/)

## 🚀 Getting Started

### Environment Variables

Create a `.env` file in the root directory:

```env
BACKEND_URL=http://localhost:5000/api
FRONTEND_URL=http://localhost:3000/

API_URL=http://localhost:5000/api
AUTH_URL=http://localhost:5000/api/auth

NEXT_PUBLIC_API_URL=http://localhost:5000/api
```

### Installation

```bash
# Install dependencies
pnpm install

# Run development server
pnpm run dev
```

The app will be available at `http://localhost:3000`.

## 📂 Project Structure

- `src/app`: App Router pages and layouts.
- `src/components/modules`: Feature-specific UI components (Dashboard, Shop, Prescription, etc.).
- `src/components/ui`: Reusable design system components (Shadcn UI).
- `src/services`: API integration layer.
- `src/redux`: Global state management for cart and UI preferences.

## 🛣️ Navigation

| Access | Routes |
| :--- | :--- |
| **Public** | `/`, `/shop`, `/shop/[id]`, `/signin`, `/signup` |
| **Customer** | `/dashboard`, `/profile`, `/cart`, `/checkout`, `/orders` |
| **Seller** | `/seller/dashboard`, `/seller/medicines`, `/seller/orders` |
| **Admin** | `/admin`, `/admin/users`, `/admin/orders`, `/admin/categories`, `/admin/brands` |

## 🧪 Test Journeys

1. **AI Flow**: From the homepage, click "Upload Prescription", choose an image, and see detected medicines matched with the store inventory.
2. **Checkout Flow**: Browse `/shop`, add items to cart, and complete checkout.
3. **Analytics Flow**: Sign in as Seller or Admin to view real-time revenue trends and distribution charts.

