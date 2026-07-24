# 04 - واجهات برمجة التطبيقات (API Documentation)

## 1. نظرة عامة على API

### 1.1 معلومات الاتصال
```
Base URL: https://mersalmygoods.com.ye/api/v1
Authentication: Bearer Token (JWT)
Content-Type: application/json
Accept-Language: ar, en
```

### 1.2 هيكل الاستجابة
```json
{
    "success": true,
    "message": "تمت العملية بنجاح",
    "data": {
        // البيانات المطلوبة
    },
    "meta": {
        "current_page": 1,
        "last_page": 10,
        "per_page": 20,
        "total": 200
    }
}
```

### 1.3 أكواد الحالة (HTTP Status Codes)
```
200 OK - نجاح العملية
201 Created - تم الإنشاء بنجاح
204 No Content - تم الحذف بنجاح
400 Bad Request - طلب غير صالح
401 Unauthorized - غير مصرح
403 Forbidden - محظور
404 Not Found - غير موجود
422 Unprocessable Entity - خطأ في التحقق
429 Too Many Requests - تجاوز الحد المسموح
500 Internal Server Error - خطأ في الخادم
```

### 1.4 أكواد الأخطاء
```json
{
    "success": false,
    "message": "خطأ في التحقق",
    "errors": {
        "phone": ["رقم الهاتف مطلوب"],
        "password": ["كلمة المرور يجب أن تكون 6 أحرف على الأقل"]
    }
}
```

---

## 2. endpoints المصادقة (Authentication)

### 2.1 تسجيل حساب جديد
```
POST /auth/register

Request Body:
{
    "name": "أحمد محمد",
    "phone": "777123456",
    "password": "password123",
    "password_confirmation": "password123",
    "store_name": "بقالة أحمد",
    "store_type": "grocery",
    "city": "صنعاء",
    "area": "الحصبة"
}

Response (201):
{
    "success": true,
    "message": "تم التسجيل بنجاح",
    "data": {
        "user": {
            "id": 1,
            "name": "أحمد محمد",
            "phone": "777123456",
            "store_name": "بقالة أحمد",
            "type": "customer"
        },
        "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...",
        "token_type": "Bearer",
        "expires_in": 604800
    }
}
```

### 2.2 تسجيل الدخول
```
POST /auth/login

Request Body:
{
    "phone": "777123456",
    "password": "password123",
    "fcm_token": "dQw4w9WgXcQ:APA91b..."
}

Response (200):
{
    "success": true,
    "message": "تم تسجيل الدخول بنجاح",
    "data": {
        "user": {
            "id": 1,
            "name": "أحمد محمد",
            "phone": "777123456",
            "store_name": "بقالة أحمد",
            "type": "customer",
            "avatar": "https://..."
        },
        "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...",
        "token_type": "Bearer",
        "expires_in": 604800
    }
}
```

### 2.3 إرسال رمز OTP
```
POST /auth/send-otp

Request Body:
{
    "phone": "777123456"
}

Response (200):
{
    "success": true,
    "message": "تم إرسال رمز التحقق",
    "data": {
        "expires_in": 300
    }
}
```

### 2.4 التحقق من رمز OTP
```
POST /auth/verify-otp

Request Body:
{
    "phone": "777123456",
    "otp": "123456"
}

Response (200):
{
    "success": true,
    "message": "تم التحقق بنجاح",
    "data": {
        "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...",
        "token_type": "Bearer",
        "expires_in": 604800
    }
}
```

### 2.5 استعادة كلمة المرور
```
POST /auth/forgot-password

Request Body:
{
    "phone": "777123456"
}

Response (200):
{
    "success": true,
    "message": "تم إرسال رمز التحقق",
    "data": {
        "expires_in": 300
    }
}
```

### 2.6 إعادة تعيين كلمة المرور
```
POST /auth/reset-password

Request Body:
{
    "phone": "777123456",
    "otp": "123456",
    "password": "newpassword123",
    "password_confirmation": "newpassword123"
}

Response (200):
{
    "success": true,
    "message": "تم تغيير كلمة المرور بنجاح",
    "data": {
        "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...",
        "token_type": "Bearer",
        "expires_in": 604800
    }
}
```

### 2.7 تسجيل الخروج
```
POST /auth/logout
Authorization: Bearer {token}

Response (200):
{
    "success": true,
    "message": "تم تسجيل الخروج بنجاح"
}
```

### 2.8 تجديد التوكن
```
POST /auth/refresh
Authorization: Bearer {token}

Response (200):
{
    "success": true,
    "data": {
        "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...",
        "token_type": "Bearer",
        "expires_in": 604800
    }
}
```

---

## 3. endpoints المنتجات (Products)

### 3.1 قائمة المنتجات
```
GET /products
Authorization: Bearer {token}

Query Parameters:
- page (int): رقم الصفحة
- per_page (int): عدد العناصر (default: 20)
- category_id (int): معرف الفئة
- supplier_id (int): معرف المورد
- search (string): كلمة البحث
- min_price (decimal): أقل سعر
- max_price (decimal): أعلى سعر
- sort (string): الترتيب (price, rating, sales, newest)
- order (string): التسلسل (asc, desc)
- in_stock (boolean): متوفر فقط
- featured (boolean): المميزة فقط

Response (200):
{
    "success": true,
    "data": [
        {
            "id": 1,
            "name": "زيت طبخ 1 لتر",
            "name_en": "Cooking Oil 1L",
            "slug": "cooking-oil-1l",
            "description": "زيت طبخ نباتي عالي الجودة",
            "price": 2500,
            "compare_price": 3000,
            "unit": "كرتون",
            "unit_quantity": 12,
            "min_order_quantity": 1,
            "stock_quantity": 100,
            "thumbnail": "https://...",
            "images": ["https://...", "https://..."],
            "rating": 4.5,
            "total_ratings": 25,
            "sales_count": 150,
            "is_featured": true,
            "is_new": false,
            "supplier": {
                "id": 1,
                "company_name": "شركة النور للتجارة",
                "rating": 4.8,
                "is_verified": true
            },
            "category": {
                "id": 1,
                "name": "أغذية ومشروبات"
            },
            "created_at": "2026-01-15T10:30:00.000000Z"
        }
    ],
    "meta": {
        "current_page": 1,
        "last_page": 50,
        "per_page": 20,
        "total": 1000
    }
}
```

### 3.2 تفاصيل المنتج
```
GET /products/{id}
Authorization: Bearer {token}

Response (200):
{
    "success": true,
    "data": {
        "id": 1,
        "name": "زيت طبخ 1 لتر",
        "name_en": "Cooking Oil 1L",
        "slug": "cooking-oil-1l",
        "description": "زيت طبخ نباتي عالي الجودة، مناسب للقلي والطبخ",
        "description_en": "High quality vegetable oil, suitable for frying and cooking",
        "sku": "OIL-001",
        "barcode": "1234567890123",
        "price": 2500,
        "compare_price": 3000,
        "unit": "كرتون",
        "unit_quantity": 12,
        "min_order_quantity": 1,
        "stock_quantity": 100,
        "weight": 12,
        "weight_unit": "kg",
        "thumbnail": "https://...",
        "images": [
            "https://...",
            "https://...",
            "https://..."
        ],
        "is_featured": true,
        "is_new": false,
        "views_count": 500,
        "sales_count": 150,
        "rating": 4.5,
        "total_ratings": 25,
        "tags": ["زيت", "طبخ", "نباتي"],
        "attributes": {
            "الحجم": "1 لتر",
            "النوع": "نباتي",
            "المنشأ": "يمني"
        },
        "expiry_date": "2027-12-31",
        "manufacturer": "شركة النور",
        "country_of_origin": "اليمن",
        "supplier": {
            "id": 1,
            "company_name": "شركة النور للتجارة",
            "logo": "https://...",
            "rating": 4.8,
            "total_orders": 500,
            "is_verified": true,
            "delivery_time_hours": 24,
            "min_order_amount": 5000
        },
        "category": {
            "id": 1,
            "name": "أغذية ومشروبات",
            "slug": "food-beverages"
        },
        "related_products": [...],
        "created_at": "2026-01-15T10:30:00.000000Z",
        "updated_at": "2026-06-20T15:45:00.000000Z"
    }
}
```

### 3.3 البحث عن منتجات
```
GET /products/search
Authorization: Bearer {token}

Query Parameters:
- q (string): كلمة البحث (required)
- category_id (int): معرف الفئة
- supplier_id (int): معرف المورد

Response (200):
{
    "success": true,
    "data": [...],
    "meta": {
        "current_page": 1,
        "last_page": 5,
        "per_page": 20,
        "total": 100
    }
}
```

### 3.4 المنتجات المميزة
```
GET /products/featured
Authorization: Bearer {token}

Response (200):
{
    "success": true,
    "data": [...]
}
```

### 3.5 المنتجات الجديدة
```
GET /products/new
Authorization: Bearer {token}

Response (200):
{
    "success": true,
    "data": [...]
}
```

### 3.6 المنتجات الأكثر مبيعاً
```
GET /products/best-sellers
Authorization: Bearer {token}

Response (200):
{
    "success": true,
    "data": [...]
}
```

---

## 4. endpoints الفئات (Categories)

### 4.1 قائمة الفئات
```
GET /categories
Authorization: Bearer {token}

Response (200):
{
    "success": true,
    "data": [
        {
            "id": 1,
            "name": "أغذية ومشروبات",
            "name_en": "Food & Beverages",
            "slug": "food-beverages",
            "image": "https://...",
            "icon": "🍕",
            "products_count": 500,
            "children": [
                {
                    "id": 11,
                    "name": "منتحات ألبان",
                    "name_en": "Dairy Products",
                    "slug": "dairy",
                    "products_count": 50
                }
            ]
        }
    ]
}
```

### 4.2 تفاصيل الفئة
```
GET /categories/{id}
Authorization: Bearer {token}

Response (200):
{
    "success": true,
    "data": {
        "id": 1,
        "name": "أغذية ومشروبات",
        "name_en": "Food & Beverages",
        "slug": "food-beverages",
        "description": "جميع أنواع الأغذية والمشروبات",
        "image": "https://...",
        "icon": "🍕",
        "parent": null,
        "children": [...],
        "products_count": 500
    }
}
```

### 4.3 منتجات فئة معينة
```
GET /categories/{id}/products
Authorization: Bearer {token}

Query Parameters:
- page (int): رقم الصفحة
- per_page (int): عدد العناصر
- sort (string): الترتيب
- order (string): التسلسل

Response (200):
{
    "success": true,
    "data": [...],
    "meta": {...}
}
```

---

## 5. endpoints سلة التسوق (Cart)

### 5.1 عرض السلة
```
GET /cart
Authorization: Bearer {token}

Response (200):
{
    "success": true,
    "data": {
        "items": [
            {
                "id": 1,
                "product": {
                    "id": 1,
                    "name": "زيت طبخ 1 لتر",
                    "thumbnail": "https://...",
                    "price": 2500,
                    "unit": "كرتون",
                    "stock_quantity": 100
                },
                "supplier": {
                    "id": 1,
                    "company_name": "شركة النور للتجارة"
                },
                "quantity": 2,
                "unit_price": 2500,
                "total_price": 5000,
                "notes": ""
            }
        ],
        "summary": {
            "items_count": 3,
            "subtotal": 15000,
            "delivery_fee": 500,
            "discount": 0,
            "tax": 0,
            "total": 15500
        }
    }
}
```

### 5.2 إضافة منتج للسلة
```
POST /cart/add
Authorization: Bearer {token}

Request Body:
{
    "product_id": 1,
    "quantity": 2,
    "notes": "أرجو التوصيل قبل الظهر"
}

Response (200):
{
    "success": true,
    "message": "تمت الإضافة للسلة",
    "data": {
        "cart_item": {
            "id": 1,
            "product_id": 1,
            "quantity": 2,
            "unit_price": 2500,
            "total_price": 5000
        },
        "cart_summary": {
            "items_count": 3,
            "total": 15500
        }
    }
}
```

### 5.3 تحديث كمية المنتج
```
PUT /cart/{id}
Authorization: Bearer {token}

Request Body:
{
    "quantity": 5
}

Response (200):
{
    "success": true,
    "message": "تم تحديث الكمية",
    "data": {
        "cart_item": {
            "id": 1,
            "quantity": 5,
            "total_price": 12500
        },
        "cart_summary": {
            "items_count": 6,
            "total": 22500
        }
    }
}
```

### 5.4 حذف منتج من السلة
```
DELETE /cart/{id}
Authorization: Bearer {token}

Response (200):
{
    "success": true,
    "message": "تم الحذف من السلة",
    "data": {
        "cart_summary": {
            "items_count": 4,
            "total": 10000
        }
    }
}
```

### 5.5 إفراغ السلة
```
DELETE /cart/clear
Authorization: Bearer {token}

Response (200):
{
    "success": true,
    "message": "تم إفراغ السلة"
}
```

### 5.6 عدد عناصر السلة
```
GET /cart/count
Authorization: Bearer {token}

Response (200):
{
    "success": true,
    "data": {
        "count": 5
    }
}
```

---

## 6. endpoints الطلبات (Orders)

### 6.1 إنشاء طلب جديد
```
POST /orders
Authorization: Bearer {token}

Request Body:
{
    "address_id": 1,
    "payment_method": "cash",
    "delivery_notes": "أرجو التوصيل قبل الظهر",
    "coupon_code": "WELCOME10"
}

Response (201):
{
    "success": true,
    "message": "تم إنشاء الطلب بنجاح",
    "data": {
        "order": {
            "id": 1,
            "order_number": "ORD-20260725-001",
            "status": "pending",
            "subtotal": 15000,
            "delivery_fee": 500,
            "discount": 1500,
            "tax": 0,
            "total": 14000,
            "payment_method": "cash",
            "payment_status": "pending",
            "delivery_address": "صنعاء، الحصبة، شارع الزبيري",
            "items": [...],
            "supplier": {
                "id": 1,
                "company_name": "شركة النور للتجارة"
            },
            "created_at": "2026-07-25T10:30:00.000000Z"
        }
    }
}
```

### 6.2 قائمة الطلبات
```
GET /orders
Authorization: Bearer {token}

Query Parameters:
- page (int): رقم الصفحة
- per_page (int): عدد العناصر
- status (string): حالة الطلب
- date_from (date): من تاريخ
- date_to (date): إلى تاريخ

Response (200):
{
    "success": true,
    "data": [...],
    "meta": {...}
}
```

### 6.3 تفاصيل الطلب
```
GET /orders/{id}
Authorization: Bearer {token}

Response (200):
{
    "success": true,
    "data": {
        "id": 1,
        "order_number": "ORD-20260725-001",
        "status": "confirmed",
        "status_history": [
            {
                "status": "pending",
                "created_at": "2026-07-25T10:30:00.000000Z",
                "note": "تم استلام الطلب"
            },
            {
                "status": "confirmed",
                "created_at": "2026-07-25T10:35:00.000000Z",
                "note": "تم تأكيد الطلب من المورد"
            }
        ],
        "subtotal": 15000,
        "delivery_fee": 500,
        "discount": 1500,
        "tax": 0,
        "total": 14000,
        "payment_method": "cash",
        "payment_status": "pending",
        "delivery_address": "صنعاء، الحصبة، شارع الزبيري",
        "delivery_notes": "أرجو التوصيل قبل الظهر",
        "estimated_delivery_time": "2026-07-26T10:00:00.000000Z",
        "items": [
            {
                "id": 1,
                "product": {
                    "id": 1,
                    "name": "زيت طبخ 1 لتر",
                    "thumbnail": "https://..."
                },
                "quantity": 2,
                "unit_price": 2500,
                "total_price": 5000
            }
        ],
        "supplier": {
            "id": 1,
            "company_name": "شركة النور للتجارة",
            "phone": "777987654"
        },
        "created_at": "2026-07-25T10:30:00.000000Z",
        "updated_at": "2026-07-25T10:35:00.000000Z"
    }
}
```

### 6.4 إلغاء الطلب
```
POST /orders/{id}/cancel
Authorization: Bearer {token}

Request Body:
{
    "reason": "لم أعد بحاجة للطلب"
}

Response (200):
{
    "success": true,
    "message": "تم إلغاء الطلب",
    "data": {
        "id": 1,
        "status": "cancelled",
        "cancellation_reason": "لم أعد بحاجة للطلب"
    }
}
```

### 6.5 تأكيد الاستلام
```
POST /orders/{id}/confirm-delivery
Authorization: Bearer {token}

Response (200):
{
    "success": true,
    "message": "تم تأكيد الاستلام",
    "data": {
        "id": 1,
        "status": "delivered",
        "actual_delivery_time": "2026-07-26T09:30:00.000000Z"
    }
}
```

---

## 7. endpoints العناوين (Addresses)

### 7.1 قائمة العناوين
```
GET /addresses
Authorization: Bearer {token}

Response (200):
{
    "success": true,
    "data": [
        {
            "id": 1,
            "title": "المتجر",
            "address": "صنعاء، الحصبة، شارع الزبيري",
            "city": "صنعاء",
            "area": "الحصبة",
            "building": "بناية السلام",
            "floor": "الطابق الأول",
            "apartment": "محل 5",
            "landmark": "بجانب مسجد الرحمة",
            "latitude": 15.3694,
            "longitude": 44.191,
            "is_default": true
        }
    ]
}
```

### 7.2 إضافة عنوان
```
POST /addresses
Authorization: Bearer {token}

Request Body:
{
    "title": "المنزل",
    "address": "صنعاء، التحرير، شارع الستين",
    "city": "صنعاء",
    "area": "التحرير",
    "building": "بناية النور",
    "floor": "الطابق الثالث",
    "apartment": "شقة 12",
    "landmark": "بجانب مدرسة التحرير",
    "latitude": 15.3721,
    "longitude": 44.1822,
    "is_default": false
}

Response (201):
{
    "success": true,
    "message": "تمت إضافة العنوان",
    "data": {
        "id": 2,
        "title": "المنزل",
        ...
    }
}
```

### 7.3 تحديث العنوان
```
PUT /addresses/{id}
Authorization: Bearer {token}

Request Body:
{
    "title": "المنزل",
    "address": "عنوان محدث",
    "is_default": true
}

Response (200):
{
    "success": true,
    "message": "تم تحديث العنوان",
    "data": {...}
}
```

### 7.4 حذف العنوان
```
DELETE /addresses/{id}
Authorization: Bearer {token}

Response (200):
{
    "success": true,
    "message": "تم حذف العنوان"
}
```

---

## 8. endpoints الملف الشخصي (Profile)

### 8.1 عرض الملف الشخصي
```
GET /profile
Authorization: Bearer {token}

Response (200):
{
    "success": true,
    "data": {
        "id": 1,
        "name": "أحمد محمد",
        "phone": "777123456",
        "email": "ahmed@example.com",
        "store_name": "بقالة أحمد",
        "store_type": "grocery",
        "avatar": "https://...",
        "description": "بقالة عامة",
        "city": "صنعاء",
        "area": "الحصبة",
        "is_verified": true,
        "created_at": "2026-01-15T10:30:00.000000Z"
    }
}
```

### 8.2 تحديث الملف الشخصي
```
PUT /profile
Authorization: Bearer {token}

Request Body:
{
    "name": "أحمد محمد علي",
    "email": "ahmed@example.com",
    "store_name": "بقالة أحمد المميزة",
    "description": "بقالة عامة - جميع أنواع البضائع"
}

Response (200):
{
    "success": true,
    "message": "تم تحديث الملف الشخصي",
    "data": {...}
}
```

### 8.3 تحديث الصورة
```
POST /profile/avatar
Authorization: Bearer {token}
Content-Type: multipart/form-data

Request Body:
- avatar (file): صورة الملف الشخصي

Response (200):
{
    "success": true,
    "message": "تم تحديث الصورة",
    "data": {
        "avatar": "https://..."
    }
}
```

### 8.4 تغيير كلمة المرور
```
POST /profile/change-password
Authorization: Bearer {token}

Request Body:
{
    "current_password": "oldpassword",
    "password": "newpassword123",
    "password_confirmation": "newpassword123"
}

Response (200):
{
    "success": true,
    "message": "تم تغيير كلمة المرور بنجاح"
}
```

### 8.5 حذف الحساب
```
DELETE /profile
Authorization: Bearer {token}

Request Body:
{
    "password": "password123",
    "reason": "لم أعد بحاجة للحساب"
}

Response (200):
{
    "success": true,
    "message": "تم حذف الحساب بنجاح"
}
```

---

## 9. endpoints التقييمات (Reviews)

### 9.1 إضافة تقييم
```
POST /reviews
Authorization: Bearer {token}

Request Body:
{
    "product_id": 1,
    "order_id": 1,
    "rating": 4.5,
    "comment": "منتج ممتاز وأسعار مناسبة",
    "images": ["https://..."]
}

Response (201):
{
    "success": true,
    "message": "تمت إضافة التقييم",
    "data": {
        "id": 1,
        "rating": 4.5,
        "comment": "منتج ممتاز وأسعار مناسبة",
        "created_at": "2026-07-25T10:30:00.000000Z"
    }
}
```

### 9.2 تقييمات منتج
```
GET /products/{id}/reviews
Authorization: Bearer {token}

Query Parameters:
- page (int): رقم الصفحة
- rating (float): تصفية حسب التقييم

Response (200):
{
    "success": true,
    "data": [
        {
            "id": 1,
            "user": {
                "id": 2,
                "name": "محمد علي",
                "avatar": "https://..."
            },
            "rating": 4.5,
            "comment": "منتج ممتاز",
            "images": ["https://..."],
            "created_at": "2026-07-20T10:30:00.000000Z"
        }
    ],
    "meta": {
        "average_rating": 4.5,
        "total_ratings": 25,
        "rating_distribution": {
            "5": 15,
            "4": 5,
            "3": 3,
            "2": 1,
            "1": 1
        }
    }
}
```

---

## 10. endpoints العروض (Offers)

### 10.1 العروض الحالية
```
GET /offers
Authorization: Bearer {token}

Response (200):
{
    "success": true,
    "data": [
        {
            "id": 1,
            "title": "خصم 20% على جميع المنتجات",
            "description": "خصم حصري لعملاء بضاعتي",
            "type": "percentage",
            "value": 20,
            "min_order_amount": 10000,
            "max_discount_amount": 5000,
            "code": "SAVE20",
            "end_date": "2026-08-31T23:59:59.000000Z",
            "supplier": {
                "id": 1,
                "company_name": "شركة النور"
            }
        }
    ]
}
```

### 10.2 التحقق من كوبون
```
POST /offers/verify-coupon
Authorization: Bearer {token}

Request Body:
{
    "code": "SAVE20",
    "subtotal": 15000
}

Response (200):
{
    "success": true,
    "data": {
        "coupon": {
            "id": 1,
            "code": "SAVE20",
            "type": "percentage",
            "value": 20
        },
        "discount": 3000,
        "new_total": 12000
    }
}
```

---

## 11. endpoints الإشعارات (Notifications)

### 11.1 قائمة الإشعارات
```
GET /notifications
Authorization: Bearer {token}

Query Parameters:
- page (int): رقم الصفحة
- is_read (boolean): مقروء/غير مقروء

Response (200):
{
    "success": true,
    "data": [
        {
            "id": 1,
            "type": "order_confirmed",
            "title": "تم تأكيد طلبك",
            "message": "تم تأكيد طلبك رقم ORD-20260725-001",
            "data": {
                "order_id": 1,
                "order_number": "ORD-20260725-001"
            },
            "is_read": false,
            "created_at": "2026-07-25T10:35:00.000000Z"
        }
    ],
    "meta": {
        "unread_count": 5
    }
}
```

### 11.2 تحديد كمقروء
```
POST /notifications/{id}/read
Authorization: Bearer {token}

Response (200):
{
    "success": true,
    "message": "تم تحديد الإشعار كمقروء"
}
```

### 11.3 تحديد الكل كمقروء
```
POST /notifications/read-all
Authorization: Bearer {token}

Response (200):
{
    "success": true,
    "message": "تم تحديد جميع الإشعارات كمقروءة"
}
```

### 11.4 عدد الإشعارات غير المقروءة
```
GET /notifications/unread-count
Authorization: Bearer {token}

Response (200):
{
    "success": true,
    "data": {
        "count": 5
    }
}
```

---

## 12. endpoints الموردين (Suppliers)

### 12.1 قائمة الموردين
```
GET /suppliers
Authorization: Bearer {token}

Query Parameters:
- page (int): رقم الصفحة
- search (string): كلمة البحث
- city (string): المدينة
- rating (float): التقييم الأدنى
- verified (boolean): الموثقين فقط

Response (200):
{
    "success": true,
    "data": [
        {
            "id": 1,
            "company_name": "شركة النور للتجارة",
            "logo": "https://...",
            "banner": "https://...",
            "description": "شركة متخصصة في توزيع المواد الغذائية",
            "rating": 4.8,
            "total_ratings": 150,
            "total_orders": 500,
            "is_verified": true,
            "delivery_time_hours": 24,
            "min_order_amount": 5000,
            "delivery_fee": 500,
            "city": "صنعاء",
            "products_count": 200
        }
    ],
    "meta": {...}
}
```

### 12.2 تفاصيل المورد
```
GET /suppliers/{id}
Authorization: Bearer {token}

Response (200):
{
    "success": true,
    "data": {
        "id": 1,
        "company_name": "شركة النور للتجارة",
        "logo": "https://...",
        "banner": "https://...",
        "description": "شركة متخصصة في توزيع المواد الغذائية",
        "rating": 4.8,
        "total_ratings": 150,
        "total_orders": 500,
        "is_verified": true,
        "delivery_time_hours": 24,
        "min_order_amount": 5000,
        "delivery_fee": 500,
        "free_delivery_threshold": 10000,
        "working_hours": {
            "saturday": {"open": "08:00", "close": "22:00"},
            "sunday": {"open": "08:00", "close": "22:00"},
            ...
        },
        "delivery_areas": ["صنعاء", "عدن", "تعز"],
        "payment_methods": ["cash", "credit"],
        "city": "صنعاء",
        "area": "الحصبة",
        "address": "شارع الزبيري، بناية السلام",
        "phone": "777987654",
        "email": "noor@example.com",
        "products_count": 200,
        "categories": [...]
    }
}
```

### 12.3 منتجات المورد
```
GET /suppliers/{id}/products
Authorization: Bearer {token}

Query Parameters:
- page (int): رقم الصفحة
- category_id (int): معرف الفئة
- sort (string): الترتيب

Response (200):
{
    "success": true,
    "data": [...],
    "meta": {...}
}
```

---

## 13. endpoints البحث (Search)

### 13.1 البحث الشامل
```
GET /search
Authorization: Bearer {token}

Query Parameters:
- q (string): كلمة البحث (required)
- type (string): النوع (products, suppliers, all)

Response (200):
{
    "success": true,
    "data": {
        "products": [...],
        "suppliers": [...],
        "suggestions": ["زيت", "سكر", "أرز"]
    }
}
```

### 13.2 اقتراحات البحث
```
GET /search/suggestions
Authorization: Bearer {token}

Query Parameters:
- q (string): كلمة البحث

Response (200):
{
    "success": true,
    "data": [
        "زيت طبخ",
        "زيت زيتون",
        "زيت نباتي"
    ]
}
```

### 13.3 عمليات البحث الأخيرة
```
GET /search/recent
Authorization: Bearer {token}

Response (200):
{
    "success": true,
    "data": [
        "زيت طبخ",
        "سكر",
        "أرز بسمتي"
    ]
}
```

---

## 14. endpoints الإعدادات (Settings)

### 14.1 إعدادات التطبيق
```
GET /settings
Authorization: Bearer {token}

Response (200):
{
    "success": true,
    "data": {
        "app_name": "بضاعتي",
        "currency": "YER",
        "currency_symbol": "﷼",
        "min_order_amount": 1000,
        "delivery_fee": 500,
        "free_delivery_threshold": 10000,
        "support_phone": "+967730011080",
        "support_email": "my.goods.ye@gmail.com",
        "social_media": {
            "facebook": "https://facebook.com/mygoods",
            "instagram": "https://instagram.com/mygoods",
            "twitter": "https://twitter.com/mygoods"
        }
    }
}
```

---

## 15. Webhooks (Callbacks)

### 15.1 تحديث حالة الطلب
```
POST {callback_url}

Headers:
X-Webhook-Signature: {signature}

Body:
{
    "event": "order.status_changed",
    "data": {
        "order_id": 1,
        "order_number": "ORD-20260725-001",
        "old_status": "pending",
        "new_status": "confirmed",
        "timestamp": "2026-07-25T10:35:00.000000Z"
    }
}
```

---

## 16. Rate Limiting

### 16.1 حدود الطلبات
```
- المصادقة: 5 طلبات/دقيقة
- البحث: 30 طلب/دقيقة
- المنتجات: 60 طلب/دقيقة
- الطلبات: 30 طلب/دقيقة
- الإشعارات: 60 طلب/دقيقة
```

### 16.2 headers Rate Limiting
```
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 59
X-RateLimit-Reset: 1627234567
```

---

## 17. ملخص API

### 17.1 عدد Endpoints
| المجموعة | عدد Endpoints |
|----------|---------------|
| المصادقة | 8 |
| المنتجات | 6 |
| الفئات | 3 |
| السلة | 6 |
| الطلبات | 5 |
| العناوين | 4 |
| الملف الشخصي | 5 |
| التقييمات | 2 |
| العروض | 2 |
| الإشعارات | 4 |
| الموردين | 3 |
| البحث | 3 |
| الإعدادات | 1 |
| **المجموع** | **52** |

### 17.2 معايير الأمان
- JWT Token للمصادقة
- HTTPS إجباري
- Rate Limiting
- Input Validation
- CORS Policy
- XSS Protection
