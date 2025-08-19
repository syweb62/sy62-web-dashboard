# Restaurant Dashboard - Complete Backup Package

This is a complete backup of the restaurant dashboard system ready for integration into your website.

## 📁 File Structure

### Core Application Files
- `app/page.tsx` - Root page with redirect to orders
- `app/layout.tsx` - Root layout with providers
- `app/globals.css` - Global styles and theme variables
- `app/dashboard/layout.tsx` - Dashboard layout with sidebar
- `app/dashboard/page.tsx` - Main dashboard page
- `app/dashboard/orders/page.tsx` - Orders management page
- `app/dashboard/menu/page.tsx` - Menu management page
- `app/dashboard/reservations/page.tsx` - Reservations page
- `app/dashboard/settings/page.tsx` - Settings page

### Core Components
- `components/dashboard-overview.tsx` - Main dashboard with metrics and charts
- `components/simple-orders-table.tsx` - Orders table with status management
- `components/menu-management.tsx` - Menu items CRUD operations
- `components/reservations-table.tsx` - Reservations management
- `components/dashboard-sidebar.tsx` - Navigation sidebar
- `components/dashboard-header.tsx` - Header with notifications
- `components/order-stats.tsx` - Order statistics cards
- `components/order-filters.tsx` - Order filtering system

### Context & State Management
- `context/notification-context.tsx` - Real-time notifications system
- `context/restaurant-info-context.tsx` - Restaurant information management
- `hooks/use-notification-system.ts` - Notification system hook

## 🚀 Installation Instructions

1. **Install Dependencies:**
\`\`\`bash
npm install @radix-ui/react-dialog @radix-ui/react-dropdown-menu @radix-ui/react-select @radix-ui/react-toast @radix-ui/react-tabs lucide-react recharts class-variance-authority clsx tailwind-merge
\`\`\`

2. **Copy Files:**
   - Copy all files maintaining the exact folder structure
   - Ensure all component imports match your project structure

3. **Update Configuration:**
   - Use the provided `tailwind.config.ts` configuration
   - Import providers in your root layout as shown in `app/layout.tsx`

## ✨ Key Features

### Order Management
- Real-time order status tracking with countdown timers (20 minutes)
- Color-coded status system (Pending, Preparing, Ready, Completed, Cancelled)
- Automatic notifications when order status changes
- Print receipts optimized for thermal POS printers
- Order confirmation dialogs for cancellations

### Dashboard Analytics
- Revenue metrics with Bangladeshi Taka (Tk.) formatting
- Interactive charts with date range filtering
- Print reports for daily summaries
- Real-time statistics updates

### Menu Management
- Full CRUD operations for menu items
- Image upload functionality
- Category filtering and availability toggle
- Price management with proper validation

### Reservations System
- Complete reservation lifecycle management
- Preview functionality with customer details
- Status updates and filtering
- Table management integration

### Notification System
- Real-time notifications for orders and reservations
- Priority-based alerts with sound notifications
- Status-specific badges and colors
- Auto-dismiss functionality

### Settings Management
- Restaurant profile configuration
- Logo upload and management
- Notification preferences
- Discount and pricing settings

## 🎨 Design Features
- Responsive design with mobile-first approach
- Clean shadows on navigation bars
- Consistent spacing and typography
- Color-coded status indicators
- Professional print layouts

## 💾 Data Persistence
- LocalStorage for settings and preferences
- Real-time state management
- Proper error handling and validation
- Toast notifications for user feedback

## 🖨️ Print Functionality
- Thermal printer compatible (8cm width)
- Professional receipt formatting
- Daily report generation
- VAT and tax calculations included

## 🔔 Notification Features
- Automatic status change notifications
- Sound alerts for urgent orders
- Visual badges with counts
- Dismissible notifications
- Priority-based organization

This backup contains everything needed to run a complete restaurant management system with real-time features, print capabilities, and professional UI/UX design.
