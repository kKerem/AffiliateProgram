# 🎯 Kerem - Affiliate Program

A professional affiliate management system for your WordPress WooCommerce website.

## ✨ Features

### 🔄 Automated System
- **Customer role users are automatically enrolled in the affiliate program**
- Automatic Affiliate ID generation for new customer registrations
- Automatic conversion of existing customers to affiliates

### 📊 Comprehensive Tracking System
- Cookie-based referral tracking (30 days default)
- Campaign-based tracking (`?ref=AFF123&campaign=kampanya`)
- IP address and browser information recording
- Conversion rate calculation

### 💰 Flexible Commission System
- Global commission rate (10% default)
- Product-based custom commission rates
- Automatic calculation upon WooCommerce order completion
- Commission confirmation based on order status

### 🎛️ Powerful Admin Panel
- **Affiliates**: View and manage all affiliates
- **Referrals**: Track referral records
- **Visits**: Analyze visit statistics
- **Payouts**: Process payment requests Manage
- **Reports**: Detailed reports and charts
- **Settings**: Extensive settings options

### 👤 Affiliate Dashboard
- Modern and user-friendly interface
- Real-time statistics
- View referral history
- Link builder tool
- Payment request system
- Profile management

### 🛡️ Security Features
- **Fraud Protection**: General security measures
- **Self-Referral Protection**: Prevent affiliates from receiving commissions from their own orders
- **IP Protection**: Prevent multiple clicks from the same IP
- **CAPTCHA**: Security code in the registration form
- **Nonce Protection**: Protection against CSRF attacks

### 📧 Email Notifications
- New affiliate registration notification
- Referral created notification
- Status change notifications
- Payment request notifications
- Customizable email templates

### 🔗 Shortcode Support
- `[affiliate_register]` - Registration form
- `[affiliate_dashboard]` - Dashboard
- `[affiliate_login]` - Login form
- `[affiliate_stats]` - Statistics
- `[affiliate_link_generator]` - Link generator

### 📈 Reporting and Analytics
- Detailed statistics
- Date-based reports
- Best performance analysis
- Campaign-based reports
- CSV export feature

### 🔌 WooCommerce Integration
- Full WooCommerce compatibility
- Affiliate information in the order meta box
- Product-based commission settings
- Automatic updates on order status changes

## ⚙️ Basic Settings

### General Settings
- **Commission Rate**: 10% (default)
- **Cookie Expiration**: 30 days
- **Currency**: TRY
- **Automatic Approval**: Enabled
- **Minimum Payout**: 100 TL

### Security Settings
- **Fraud Protection**: Enabled
- **Self-Referral Protection**: Enabled
- **IP Protection**: Enabled
- **CAPTCHA**: Optional

## 📊 Database Structure

The plugin creates the following tables:
- `wp_kerem_affiliates` - Affiliate information
- `wp_kerem_affiliate_referrals` - Referral records
- `wp_kerem_affiliate_visits` - Visit statistics
- `wp_kerem_affiliate_payouts` - Payment records
- `wp_kerem_affiliate_campaigns` - Campaign data
- `wp_kerem_affiliate_creatives` - Creative materials
- `wp_kerem_affiliate_settings` - Plugin settings

## 🎯 Usage Scenarios

### E-commerce Sites
- Earning commissions on product sales
- Increasing customer loyalty
- Viral marketing campaigns

### Digital Product Sales
- Commissions on course and e-book sales
- Affiliate partnerships in subscription services
- Commissions on software license sales

### Service Providers
- Commissions on consulting services
- Affiliate partnerships in reservation systems
- Affiliate programs for special services

## 🔧 Developer Support

### Hooks and Filters
```php
// After affiliate registration
do_action('kerem_affiliate_registered', $user_id, $affiliate_id);

// When a referral is created
do_action('kerem_affiliate_referral_created', $referral_id);

// When a commission is calculated
do_action('kerem_affiliate_commission_calculated', $affiliate_id, $amount);

// When the payment is completed
do_action('kerem_affiliate_payout_completed', $payout_id);
```

### API Endpoints
- `GET /wp-json/kerem-affiliate/v1/affiliates`
- `GET /wp-json/kerem-affiliate/v1/referrals`
- `GET /wp-json/kerem-affiliate/v1/stats`
- `POST /wp-json/kerem-affiliate/v1/payouts`

## 📋 System Requirements

- **WordPress**: 5.0+
- **WooCommerce**: 5.0+
- **PHP**: 8.0+
- **MySQL**: 5.6+
- **Memory**: 128MB+

## 🛠️ Technical Details

### Security
- SQL injection protection
- XSS protection
- CSRF protection
- Nonce validation
- User authorization control

### Performance
- Database query optimization
- Transient API usage
- AJAX loading
- Pagination support

### Compatibility
- Full compatibility with WordPress core
- Compatibility with WooCommerce updates
- Theme compatibility
- Plugin compatibility
