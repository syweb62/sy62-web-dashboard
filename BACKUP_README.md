# Restaurant Dashboard - Complete Backup

This is a complete backup of the restaurant dashboard system. Below are all the files you need to integrate this dashboard into your website.

## Installation Instructions

1. Copy all files to your Next.js project
2. Install required dependencies:
   \`\`\`bash
   npm install @radix-ui/react-dialog @radix-ui/react-dropdown-menu @radix-ui/react-select @radix-ui/react-toast lucide-react recharts class-variance-authority clsx tailwind-merge
   \`\`\`
3. Update your tailwind.config.ts with the provided configuration
4. Import the NotificationProvider and RestaurantInfoProvider in your root layout

## File Structure

### Core Pages
- `app/dashboard/page.tsx` - Main dashboard with metrics
- `app/dashboard/orders/page.tsx` - Orders management
- `app/dashboard/menu/page.tsx` - Menu management
- `app/dashboard/reservations/page.tsx` - Reservations management
- `app/dashboard/settings/page.tsx` - Settings page
- `app/dashboard/layout.tsx` - Dashboard layout with sidebar

### Components
- `components/dashboard-overview.tsx` - Main dashboard metrics and charts
- `components/simple-orders-table.tsx` - Orders table with status management
- `components/menu-management.tsx` - Menu items management
- `components/reservations-table.tsx` - Reservations management
- `components/dashboard-sidebar.tsx` - Navigation sidebar
- `components/dashboard-header.tsx` - Header with notifications

### Context & Hooks
- `context/notification-context.tsx` - Real-time notifications system
- `context/restaurant-info-context.tsx` - Restaurant information management
- `hooks/use-notification-system.ts` - Notification system hook

### Features Included
- Real-time order status notifications
- Print functionality for receipts and reports
- Order countdown timers (20 minutes)
- Status change confirmations
- Menu item management with image upload
- Reservation system with preview
- Settings management
- Responsive design with shadows and proper spacing

## Integration Notes
- All print functions are optimized for POS thermal printers
- Notifications automatically update when order statuses change
- Currency is formatted as "Tk." (Bangladeshi Taka)
- All forms include proper validation and error handling
