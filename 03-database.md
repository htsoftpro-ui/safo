# 03 - قواعد البيانات (Database Schema)

## 1. نظرة عامة على قاعدة البيانات

### 1.1 نوع قاعدة البيانات
- **النظام**: MySQL / PostgreSQL
- **النمط**: Relational Database
- **التخزين المؤقت**: Redis (Sessions & Cache)

### 1.2 مخطط العلاقات (ERD)
```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   users      │────▶│   orders    │────▶│order_items  │
│              │     │             │     │             │
│ id           │     │ id          │     │ id          │
│ name         │     │ user_id     │     │ order_id    │
│ phone        │     │ supplier_id │     │ product_id  │
│ password     │     │ status      │     │ quantity    │
│ type         │     │ total       │     │ price       │
│ ...          │     │ ...         │     │ ...         │
└─────────────┘     └─────────────┘     └─────────────┘
       │                   │
       │                   │
       ▼                   ▼
┌─────────────┐     ┌─────────────┐
│  addresses  │     │  payments   │
│             │     │             │
│ id          │     │ id          │
│ user_id     │     │ order_id    │
│ title       │     │ amount      │
│ address     │     │ method      │
│ lat         │     │ status      │
│ lng         │     │ ...         │
│ ...         │     └─────────────┘
└─────────────┘
```

---

## 2. جداول قاعدة البيانات

### 2.1 جدول المستخدمين (users)
```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    phone VARCHAR(20) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE,
    password VARCHAR(255) NOT NULL,
    type ENUM('customer', 'supplier', 'admin') DEFAULT 'customer',
    store_name VARCHAR(255),
    store_type ENUM('grocery', 'supermarket', 'restaurant', 'cafe', 'other'),
    avatar VARCHAR(500),
    description TEXT,
    city VARCHAR(100),
    area VARCHAR(100),
    is_verified BOOLEAN DEFAULT FALSE,
    is_active BOOLEAN DEFAULT TRUE,
    fcm_token VARCHAR(500),
    otp_code VARCHAR(10),
    otp_expires_at TIMESTAMP,
    last_login_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    INDEX idx_phone (phone),
    INDEX idx_type (type),
    INDEX idx_city (city),
    INDEX idx_is_active (is_active)
);
```

### 2.2 جدول العناوين (addresses)
```sql
CREATE TABLE addresses (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT NOT NULL,
    title VARCHAR(100) NOT NULL,
    address TEXT NOT NULL,
    city VARCHAR(100),
    area VARCHAR(100),
    building VARCHAR(100),
    floor VARCHAR(50),
    apartment VARCHAR(50),
    landmark VARCHAR(255),
    latitude DECIMAL(10, 8),
    longitude DECIMAL(11, 8),
    is_default BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_user_id (user_id),
    INDEX idx_is_default (is_default)
);
```

### 2.3 جدول الفئات (categories)
```sql
CREATE TABLE categories (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    parent_id BIGINT,
    name VARCHAR(255) NOT NULL,
    name_en VARCHAR(255),
    slug VARCHAR(255) UNIQUE,
    description TEXT,
    image VARCHAR(500),
    icon VARCHAR(500),
    sort_order INT DEFAULT 0,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (parent_id) REFERENCES categories(id) ON DELETE SET NULL,
    INDEX idx_parent_id (parent_id),
    INDEX idx_slug (slug),
    INDEX idx_is_active (is_active),
    INDEX idx_sort_order (sort_order)
);
```

### 2.4 جدول الموردين (suppliers)
```sql
CREATE TABLE suppliers (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT UNIQUE NOT NULL,
    company_name VARCHAR(255) NOT NULL,
    company_name_en VARCHAR(255),
    commercial_register VARCHAR(100),
    tax_number VARCHAR(100),
    logo VARCHAR(500),
    banner VARCHAR(500),
    description TEXT,
    min_order_amount DECIMAL(10, 2) DEFAULT 0,
    delivery_fee DECIMAL(10, 2) DEFAULT 0,
    free_delivery_threshold DECIMAL(10, 2),
    delivery_time_hours INT,
    rating DECIMAL(3, 2) DEFAULT 0,
    total_ratings INT DEFAULT 0,
    total_orders INT DEFAULT 0,
    is_verified BOOLEAN DEFAULT FALSE,
    is_active BOOLEAN DEFAULT TRUE,
    working_hours JSON,
    delivery_areas JSON,
    payment_methods JSON,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_user_id (user_id),
    INDEX idx_is_verified (is_verified),
    INDEX idx_is_active (is_active),
    INDEX idx_rating (rating)
);
```

### 2.5 جدول المنتجات (products)
```sql
CREATE TABLE products (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    supplier_id BIGINT NOT NULL,
    category_id BIGINT,
    name VARCHAR(255) NOT NULL,
    name_en VARCHAR(255),
    slug VARCHAR(255) UNIQUE,
    description TEXT,
    description_en TEXT,
    sku VARCHAR(100),
    barcode VARCHAR(100),
    price DECIMAL(10, 2) NOT NULL,
    compare_price DECIMAL(10, 2),
    cost_price DECIMAL(10, 2),
    unit VARCHAR(50) NOT NULL,
    unit_quantity INT DEFAULT 1,
    min_order_quantity INT DEFAULT 1,
    stock_quantity INT DEFAULT 0,
    low_stock_threshold INT DEFAULT 10,
    weight DECIMAL(8, 2),
    weight_unit VARCHAR(20),
    images JSON,
    thumbnail VARCHAR(500),
    is_active BOOLEAN DEFAULT TRUE,
    is_featured BOOLEAN DEFAULT FALSE,
    is_new BOOLEAN DEFAULT FALSE,
    views_count INT DEFAULT 0,
    sales_count INT DEFAULT 0,
    rating DECIMAL(3, 2) DEFAULT 0,
    total_ratings INT DEFAULT 0,
    tags JSON,
    attributes JSON,
    expiry_date DATE,
    manufacturer VARCHAR(255),
    country_of_origin VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (supplier_id) REFERENCES suppliers(id) ON DELETE CASCADE,
    FOREIGN KEY (category_id) REFERENCES categories(id) ON DELETE SET NULL,
    INDEX idx_supplier_id (supplier_id),
    INDEX idx_category_id (category_id),
    INDEX idx_slug (slug),
    INDEX idx_barcode (barcode),
    INDEX idx_sku (sku),
    INDEX idx_is_active (is_active),
    INDEX idx_is_featured (is_featured),
    INDEX idx_price (price),
    INDEX idx_rating (rating),
    INDEX idx_sales_count (sales_count),
    FULLTEXT INDEX ft_name_description (name, description)
);
```

### 2.6 جدول عروض المجموعات (group_offers)
```sql
CREATE TABLE group_offers (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    product_id BIGINT NOT NULL,
    supplier_id BIGINT NOT NULL,
    title VARCHAR(255) NOT NULL,
    description TEXT,
    original_price DECIMAL(10, 2) NOT NULL,
    group_price DECIMAL(10, 2) NOT NULL,
    min_quantity INT NOT NULL,
    current_quantity INT DEFAULT 0,
    max_quantity INT,
    start_date TIMESTAMP NOT NULL,
    end_date TIMESTAMP NOT NULL,
    status ENUM('active', 'completed', 'expired', 'cancelled') DEFAULT 'active',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE CASCADE,
    FOREIGN KEY (supplier_id) REFERENCES suppliers(id) ON DELETE CASCADE,
    INDEX idx_product_id (product_id),
    INDEX idx_supplier_id (supplier_id),
    INDEX idx_status (status),
    INDEX idx_end_date (end_date)
);
```

### 2.7 جدول انضمام المجموعات (group_offer_joins)
```sql
CREATE TABLE group_offer_joins (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    group_offer_id BIGINT NOT NULL,
    user_id BIGINT NOT NULL,
    quantity INT NOT NULL,
    status ENUM('joined', 'confirmed', 'cancelled') DEFAULT 'joined',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (group_offer_id) REFERENCES group_offers(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    UNIQUE KEY unique_offer_user (group_offer_id, user_id),
    INDEX idx_group_offer_id (group_offer_id),
    INDEX idx_user_id (user_id)
);
```

### 2.8 جدول سلة التسوق (cart_items)
```sql
CREATE TABLE cart_items (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT NOT NULL,
    product_id BIGINT NOT NULL,
    supplier_id BIGINT NOT NULL,
    quantity INT NOT NULL DEFAULT 1,
    unit_price DECIMAL(10, 2) NOT NULL,
    total_price DECIMAL(10, 2) NOT NULL,
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE CASCADE,
    FOREIGN KEY (supplier_id) REFERENCES suppliers(id) ON DELETE CASCADE,
    UNIQUE KEY unique_user_product (user_id, product_id),
    INDEX idx_user_id (user_id),
    INDEX idx_supplier_id (supplier_id)
);
```

### 2.9 جدول الطلبات (orders)
```sql
CREATE TABLE orders (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    order_number VARCHAR(50) UNIQUE NOT NULL,
    user_id BIGINT NOT NULL,
    supplier_id BIGINT NOT NULL,
    address_id BIGINT,
    status ENUM(
        'pending',
        'confirmed',
        'processing',
        'ready',
        'shipped',
        'delivered',
        'cancelled',
        'refunded'
    ) DEFAULT 'pending',
    subtotal DECIMAL(10, 2) NOT NULL,
    delivery_fee DECIMAL(10, 2) DEFAULT 0,
    discount_amount DECIMAL(10, 2) DEFAULT 0,
    tax_amount DECIMAL(10, 2) DEFAULT 0,
    total_amount DECIMAL(10, 2) NOT NULL,
    payment_method ENUM('cash', 'credit', 'wallet') DEFAULT 'cash',
    payment_status ENUM('pending', 'paid', 'failed', 'refunded') DEFAULT 'pending',
    delivery_address TEXT,
    delivery_latitude DECIMAL(10, 8),
    delivery_longitude DECIMAL(11, 8),
    delivery_notes TEXT,
    estimated_delivery_time TIMESTAMP,
    actual_delivery_time TIMESTAMP,
    cancellation_reason TEXT,
    cancelled_by ENUM('customer', 'supplier', 'admin'),
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (supplier_id) REFERENCES suppliers(id) ON DELETE CASCADE,
    FOREIGN KEY (address_id) REFERENCES addresses(id) ON DELETE SET NULL,
    INDEX idx_order_number (order_number),
    INDEX idx_user_id (user_id),
    INDEX idx_supplier_id (supplier_id),
    INDEX idx_status (status),
    INDEX idx_payment_status (payment_status),
    INDEX idx_created_at (created_at)
);
```

### 2.10 جدول عناصر الطلب (order_items)
```sql
CREATE TABLE order_items (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    order_id BIGINT NOT NULL,
    product_id BIGINT NOT NULL,
    product_name VARCHAR(255) NOT NULL,
    product_image VARCHAR(500),
    quantity INT NOT NULL,
    unit_price DECIMAL(10, 2) NOT NULL,
    total_price DECIMAL(10, 2) NOT NULL,
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE,
    FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE CASCADE,
    INDEX idx_order_id (order_id),
    INDEX idx_product_id (product_id)
);
```

### 2.11 جدول الدفعات (payments)
```sql
CREATE TABLE payments (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    order_id BIGINT NOT NULL,
    user_id BIGINT NOT NULL,
    amount DECIMAL(10, 2) NOT NULL,
    method ENUM('cash', 'credit', 'wallet', 'bank_transfer') NOT NULL,
    status ENUM('pending', 'completed', 'failed', 'refunded') DEFAULT 'pending',
    transaction_id VARCHAR(255),
    payment_gateway VARCHAR(100),
    payment_gateway_response JSON,
    paid_at TIMESTAMP,
    refunded_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_order_id (order_id),
    INDEX idx_user_id (user_id),
    INDEX idx_status (status),
    INDEX idx_transaction_id (transaction_id)
);
```

### 2.12 جدول الائتمان (credit_accounts)
```sql
CREATE TABLE credit_accounts (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT NOT NULL,
    supplier_id BIGINT NOT NULL,
    credit_limit DECIMAL(10, 2) DEFAULT 0,
    current_balance DECIMAL(10, 2) DEFAULT 0,
    available_credit DECIMAL(10, 2) DEFAULT 0,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (supplier_id) REFERENCES suppliers(id) ON DELETE CASCADE,
    UNIQUE KEY unique_user_supplier (user_id, supplier_id),
    INDEX idx_user_id (user_id),
    INDEX idx_supplier_id (supplier_id)
);
```

### 2.13 جدول المعاملات الائتمانية (credit_transactions)
```sql
CREATE TABLE credit_transactions (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    credit_account_id BIGINT NOT NULL,
    order_id BIGINT,
    type ENUM('charge', 'payment', 'adjustment') NOT NULL,
    amount DECIMAL(10, 2) NOT NULL,
    balance_before DECIMAL(10, 2) NOT NULL,
    balance_after DECIMAL(10, 2) NOT NULL,
    description TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (credit_account_id) REFERENCES credit_accounts(id) ON DELETE CASCADE,
    FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE SET NULL,
    INDEX idx_credit_account_id (credit_account_id),
    INDEX idx_order_id (order_id),
    INDEX idx_type (type)
);
```

### 2.14 جدول التقييمات (reviews)
```sql
CREATE TABLE reviews (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT NOT NULL,
    product_id BIGINT,
    supplier_id BIGINT,
    order_id BIGINT,
    rating DECIMAL(2, 1) NOT NULL,
    comment TEXT,
    images JSON,
    is_anonymous BOOLEAN DEFAULT FALSE,
    is_approved BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE CASCADE,
    FOREIGN KEY (supplier_id) REFERENCES suppliers(id) ON DELETE CASCADE,
    FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE SET NULL,
    INDEX idx_user_id (user_id),
    INDEX idx_product_id (product_id),
    INDEX idx_supplier_id (supplier_id),
    INDEX idx_rating (rating)
);
```

### 2.15 جدول الإشعارات (notifications)
```sql
CREATE TABLE notifications (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT NOT NULL,
    type VARCHAR(100) NOT NULL,
    title VARCHAR(255) NOT NULL,
    message TEXT NOT NULL,
    data JSON,
    is_read BOOLEAN DEFAULT FALSE,
    read_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_user_id (user_id),
    INDEX idx_type (type),
    INDEX idx_is_read (is_read),
    INDEX idx_created_at (created_at)
);
```

### 2.16 جدول العروض (offers)
```sql
CREATE TABLE offers (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    supplier_id BIGINT,
    title VARCHAR(255) NOT NULL,
    description TEXT,
    type ENUM('percentage', 'fixed', 'buy_x_get_y', 'free_shipping') NOT NULL,
    value DECIMAL(10, 2),
    min_order_amount DECIMAL(10, 2),
    max_discount_amount DECIMAL(10, 2),
    start_date TIMESTAMP NOT NULL,
    end_date TIMESTAMP NOT NULL,
    usage_limit INT,
    used_count INT DEFAULT 0,
    is_active BOOLEAN DEFAULT TRUE,
    code VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (supplier_id) REFERENCES suppliers(id) ON DELETE CASCADE,
    INDEX idx_supplier_id (supplier_id),
    INDEX idx_code (code),
    INDEX idx_is_active (is_active),
    INDEX idx_start_date (start_date),
    INDEX idx_end_date (end_date)
);
```

### 2.17 جدول الكوبونات (coupons)
```sql
CREATE TABLE coupons (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    code VARCHAR(50) UNIQUE NOT NULL,
    type ENUM('percentage', 'fixed') NOT NULL,
    value DECIMAL(10, 2) NOT NULL,
    min_order_amount DECIMAL(10, 2),
    max_discount_amount DECIMAL(10, 2),
    usage_limit INT,
    used_count INT DEFAULT 0,
    user_limit INT DEFAULT 1,
    start_date TIMESTAMP NOT NULL,
    end_date TIMESTAMP NOT NULL,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    INDEX idx_code (code),
    INDEX idx_is_active (is_active),
    INDEX idx_start_date (start_date),
    INDEX idx_end_date (end_date)
);
```

### 2.18 جدول استخدام الكوبونات (coupon_usages)
```sql
CREATE TABLE coupon_usages (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    coupon_id BIGINT NOT NULL,
    user_id BIGINT NOT NULL,
    order_id BIGINT NOT NULL,
    discount_amount DECIMAL(10, 2) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (coupon_id) REFERENCES coupons(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE,
    INDEX idx_coupon_id (coupon_id),
    INDEX idx_user_id (user_id)
);
```

### 2.19 جدول البانرات (banners)
```sql
CREATE TABLE banners (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(255),
    description TEXT,
    image VARCHAR(500) NOT NULL,
    link VARCHAR(500),
    link_type ENUM('product', 'category', 'offer', 'external'),
    link_id BIGINT,
    position VARCHAR(50) DEFAULT 'home',
    sort_order INT DEFAULT 0,
    is_active BOOLEAN DEFAULT TRUE,
    start_date TIMESTAMP,
    end_date TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    INDEX idx_position (position),
    INDEX idx_is_active (is_active),
    INDEX idx_sort_order (sort_order)
);
```

### 2.20 جدول الإعدادات (settings)
```sql
CREATE TABLE settings (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    key VARCHAR(100) UNIQUE NOT NULL,
    value TEXT,
    type ENUM('string', 'number', 'boolean', 'json') DEFAULT 'string',
    description VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    INDEX idx_key (key)
);
```

---

## 3. العلاقات (Relationships)

### 3.1 العلاقات الرئيسية
```
users (1) ──────── (N) addresses
users (1) ──────── (N) orders
users (1) ──────── (N) cart_items
users (1) ──────── (N) reviews
users (1) ──────── (N) notifications
users (1) ──────── (1) suppliers

suppliers (1) ──── (N) products
suppliers (1) ──── (N) orders
suppliers (1) ──── (N) offers
suppliers (1) ──── (N) group_offers

categories (1) ─── (N) products
categories (1) ─── (N) categories (parent-child)

products (1) ───── (N) order_items
products (1) ───── (N) cart_items
products (1) ───── (N) reviews
products (1) ───── (N) group_offers

orders (1) ─────── (N) order_items
orders (1) ─────── (N) payments
orders (1) ─────── (1) addresses

group_offers (1) ── (N) group_offer_joins
```

---

## 4. الفهارس (Indexes)

### 4.1 الفهارس الرئيسية
```sql
-- فهارس البحث
CREATE INDEX idx_products_search ON products(name, category_id, supplier_id, is_active);
CREATE INDEX idx_orders_user_status ON orders(user_id, status);
CREATE INDEX idx_orders_supplier_status ON orders(supplier_id, status);
CREATE INDEX idx_products_category_active ON products(category_id, is_active);
CREATE INDEX idx_products_supplier_active ON products(supplier_id, is_active);

-- فهارس الترتيب
CREATE INDEX idx_products_price ON products(price);
CREATE INDEX idx_products_rating ON products(rating DESC);
CREATE INDEX idx_products_sales ON products(sales_count DESC);
CREATE INDEX idx_products_created ON products(created_at DESC);

-- فهارس التاريخ
CREATE INDEX idx_orders_created ON orders(created_at DESC);
CREATE INDEX idx_notifications_created ON notifications(created_at DESC);
```

---

## 5. البيانات الأولية (Seed Data)

### 5.1 الفئات الأساسية
```sql
INSERT INTO categories (name, name_en, slug, sort_order) VALUES
('أغذية ومشروبات', 'Food & Beverages', 'food-beverages', 1),
('منتجات تنظيف', 'Cleaning Products', 'cleaning', 2),
('منتجات شخصية', 'Personal Care', 'personal-care', 3),
('سلع جافة', 'Dry Goods', 'dry-goods', 4),
('ألبان وبيض', 'Dairy & Eggs', 'dairy', 5),
('معلبات', 'Canned Food', 'canned', 6),
('توابل وبهارات', 'Spices', 'spices', 7),
('مشروبات', 'Beverages', 'beverages', 8),
('حلويات', 'Sweets', 'sweets', 9),
('منظفات', 'Detergents', 'detergents', 10);
```

### 5.2 إعدادات النظام
```sql
INSERT INTO settings (key, value, type, description) VALUES
('app_name', 'بضاعتي', 'string', 'اسم التطبيق'),
('app_name_en', 'My Goods', 'string', 'اسم التطبيق بالإنجليزي'),
('currency', 'YER', 'string', 'العملة'),
('currency_symbol', '﷼', 'string', 'رمز العملة'),
('default_language', 'ar', 'string', 'اللغة الافتراضية'),
('min_order_amount', '1000', 'number', 'الحد الأدنى للطلب'),
('delivery_fee', '500', 'number', 'رسوم التوصيل'),
('free_delivery_threshold', '10000', 'number', 'حد التوصيل المجاني'),
('tax_rate', '0', 'number', 'نسبة الضريبة'),
('support_phone', '+967730011080', 'string', 'رقم الدعم'),
('support_email', 'my.goods.ye@gmail.com', 'string', 'بريد الدعم');
```

---

## 6. النسخ الاحتياطي والاستعادة

### 6.1 stratégie النسخ الاحتياطي
```
┌─────────────────────────────────────────────────────────┐
│                  استراتيجية النسخ الاحتياطي              │
├─────────────────────────────────────────────────────────┤
│  النسخة اليومية:                                         │
│  ├── نسخة كاملة كل يوم الساعة 2:00 صباحاً              │
│  ├── الاحتفاظ بآخر 7 نسخ                               │
│  └── التخزين على cloud storage                          │
│                                                          │
│  النسخة الأسبوعية:                                       │
│  ├── نسخة كاملة كل يوم أحد الساعة 3:00 صباحاً          │
│  ├── الاحتفاظ بآخر 4 نسخ                               │
│  └── التخزين على cloud storage + محلي                   │
│                                                          │
│  النسخة الشهرية:                                         │
│  ├── نسخة كاملة أول كل شهر                              │
│  ├── الاحتفاظ بآخر 12 نسخة                             │
│  └── التخزين على multiple locations                     │
│                                                          │
│  النسخ التراكمية:                                        │
│  ├── كل ساعة (incremental)                              │
│  └── الاحتفاظ بآخر 24 نسخة                             │
└─────────────────────────────────────────────────────────┘
```

### 6.2 أمر النسخ الاحتياطي
```bash
# نسخة احتياطية يومية
mysqldump -u root -p my_goods_db | gzip > backup_$(date +%Y%m%d_%H%M%S).sql.gz

# نسخة احتياطية مع البيانات فقط
mysqldump -u root -p --no-create-info my_goods_db > data_backup.sql

# استعادة النسخة الاحتياطية
gunzip < backup_20260725_020000.sql.gz | mysql -u root -p my_goods_db
```

---

## 7. ملخص قاعدة البيانات

### 7.1 إحصائيات الجداول
| الجدول | الوصف | الحجم المتوقع |
|--------|-------|---------------|
| users | المستخدمين | 10,000+ |
| products | المنتجات | 50,000+ |
| orders | الطلبات | 100,000+ |
| order_items | عناصر الطلبات | 500,000+ |
| reviews | التقييمات | 50,000+ |
| notifications | الإشعارات | 1,000,000+ |

### 7.2 متطلبات الأداء
- **وقت الاستجابة**: < 100ms للاستعلامات البسيطة
- **الاستعلامات المعقدة**: < 500ms
- **التحميل المتزامن**: 1000+ مستخدم
- **حجم البيانات**: 10GB+ سنوياً
