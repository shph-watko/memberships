# Feature map

## Customer
- Home, catalog, search and category filters
- App premium / manual game top-up / fonts
- Product details, package variants, cart and checkout
- Thunder QR, slip upload and payment status
- Live-ish order tracking (refresh polling)
- Member profile, order history, notifications
- Coupons, points, VIP tier and loyalty ledger
- Reviews from customers with completed purchases
- Ticket and support conversations
- Claims, returns and refund status
- Affiliate application, referral code, commission and withdrawal
- Secure download delivery for eligible digital products

## Admin
- Overview / sales / order queues / risk alerts
- Order management filtered by category and status
- Payments and slip review with Thunder response
- Product, variant, stock code, font asset and game package management
- Manual fulfillment queue for games and app services
- Coupons, VIP tiers and points settings
- Flash Sale schedule, products, pricing and limits
- Members and account status
- Affiliate approvals, commission review and withdrawal
- Reviews, Tickets and Claims
- Manual refund confirmation and proof
- Email log / test email / notifications
- Activity log and admin action trail
- System settings and Worker configuration checklist

## Business rules
- Game category is always manual; Auto Delivery cannot be enabled for games.
- Paid status and fulfillment status are separate.
- Only a verified payment can trigger file/stock delivery.
- Coupon use, points consumption, loyalty reward and affiliate commission are written to ledgers.
- Refunds require a manual bank transfer and admin confirmation.
- Admin-only notes are never exposed to customers.
