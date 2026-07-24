# 01 - البنية المعمارية (Architecture)

## 1. نظرة عامة على النظام

### 1.1 نمط العمارة (Architecture Pattern)
```
┌─────────────────────────────────────────────────────────────┐
│                      العميل (Client)                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  Android App │  │  Web Portal  │  │ Supplier Web │      │
│  │  (Customer)  │  │  (Landing)   │  │   (Admin)    │      │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │
└─────────┼─────────────────┼─────────────────┼───────────────┘
          │                 │                 │
          ▼                 ▼                 ▼
┌─────────────────────────────────────────────────────────────┐
│                    الخادم (Backend)                          │
│  ┌──────────────────────────────────────────────────────┐  │
│  │                 REST API Server                       │  │
│  │           (Node.js / PHP / Python)                    │  │
│  └──────────────────────────┬───────────────────────────┘  │
│                             │                               │
│  ┌──────────────┐  ┌───────┴──────┐  ┌──────────────┐     │
│  │   Database   │  │   Storage    │  │   Services   │     │
│  │  (MySQL/     │  │  (Files/     │  │  (SMS/Push/  │     │
│  │   MongoDB)   │  │   Images)    │  │   Payment)   │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 نمط التطوير
- **نمط العميل**: Native Android (Java/Kotlin)
- **نمط الخادم**: RESTful API
- **نمط قاعدة البيانات**: Relational (MySQL احتمالاً)
- **نمط التخزين**: Cloud Storage للصور والملفات

---

## 2. هيكل الملفات المتوقع

### 2.1 تطبيق Android (Customer App)
```
com.my_goods.my_goods_customer/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/my_goods/my_goods_customer/
│   │   │   │   ├── activities/
│   │   │   │   │   ├── SplashActivity.java
│   │   │   │   │   ├── LoginActivity.java
│   │   │   │   │   ├── RegisterActivity.java
│   │   │   │   │   ├── MainActivity.java
│   │   │   │   │   ├── ProductListActivity.java
│   │   │   │   │   ├── ProductDetailActivity.java
│   │   │   │   │   ├── CartActivity.java
│   │   │   │   │   ├── CheckoutActivity.java
│   │   │   │   │   ├── OrderHistoryActivity.java
│   │   │   │   │   ├── OrderDetailActivity.java
│   │   │   │   │   ├── ProfileActivity.java
│   │   │   │   │   ├── SearchActivity.java
│   │   │   │   │   └── CategoryActivity.java
│   │   │   │   ├── fragments/
│   │   │   │   │   ├── HomeFragment.java
│   │   │   │   │   ├── CategoriesFragment.java
│   │   │   │   │   ├── CartFragment.java
│   │   │   │   │   ├── OrdersFragment.java
│   │   │   │   │   └── ProfileFragment.java
│   │   │   │   ├── adapters/
│   │   │   │   │   ├── ProductAdapter.java
│   │   │   │   │   ├── CategoryAdapter.java
│   │   │   │   │   ├── OrderAdapter.java
│   │   │   │   │   └── CartAdapter.java
│   │   │   │   ├── models/
│   │   │   │   │   ├── User.java
│   │   │   │   │   ├── Product.java
│   │   │   │   │   ├── Category.java
│   │   │   │   │   ├── Order.java
│   │   │   │   │   ├── CartItem.java
│   │   │   │   │   ├── Supplier.java
│   │   │   │   │   └── Offer.java
│   │   │   │   ├── network/
│   │   │   │   │   ├── ApiClient.java
│   │   │   │   │   ├── ApiService.java
│   │   │   │   │   └── NetworkUtils.java
│   │   │   │   ├── utils/
│   │   │   │   │   ├── Constants.java
│   │   │   │   │   ├── SharedPrefsManager.java
│   │   │   │   │   ├── LocationHelper.java
│   │   │   │   │   └── NotificationHelper.java
│   │   │   │   └── MyApplication.java
│   │   │   ├── res/
│   │   │   │   ├── layout/
│   │   │   │   ├── values/
│   │   │   │   ├── drawable/
│   │   │   │   ├── mipmap/
│   │   │   │   └── menu/
│   │   │   └── AndroidManifest.xml
│   │   └── test/
│   ├── build.gradle
│   └── proguard-rules.pro
├── build.gradle
├── settings.gradle
└── gradle.properties
```

### 2.2 ويب التطبيق (Web)
```
mersalmygoods.com.ye/
├── web_pages/
│   ├── index.html                    # صفحة الهبوط الرئيسية
│   ├── delete-account.html           # سياسة حذف الحساب
│   ├── privacy-policy.html           # سياسة الخصوصية
│   ├── terms.html                    # شروط الاستخدام
│   └── assets/
│       ├── css/
│       ├── js/
│       └── images/
├── api/                              # API endpoints
│   ├── auth/
│   ├── products/
│   ├── orders/
│   ├── users/
│   └── suppliers/
├── admin/                            # لوحة تحكم الإدارة
├── supplier/                         # لوحة تحكم الموردين
└── config/
```

---

## 3. التقنيات المستخدمة (Technology Stack)

### 3.1 Frontend (الواجهة الأمامية)
| التقنية | الاستخدام |
|---------|----------|
| **Android SDK** | تطبيق الجوال |
| **Java/Kotlin** | لغة البرمجة |
| **XML Layouts** | تصميم الواجهات |
| **Material Design** | نظام التصميم |
| **Retrofit/Volley** | طلبات الشبكة |
| **Glide/Picasso** | تحميل الصور |
| **RecyclerView** | قوائم البيانات |
| **ViewPager2** | الشرائح والإعلانات |
| **Bottom Navigation** | التنقل السفلي |
| **WebView** | عرض صفحات الويب |

### 3.2 Backend (الخادم)
| التقنية | الاستخدام |
|---------|----------|
| **Node.js/PHP** | خادم API |
| **Express/Laravel** | إطار العمل |
| **MySQL/MongoDB** | قاعدة البيانات |
| **Redis** | التخزين المؤقت |
| **JWT** | المصادقة |
| **REST API** | واجهة البرمجة |
| **Cloud Storage** | تخزين الملفات |
| **SMTP** | البريد الإلكتروني |

### 3.3 البنية التحتية
| التقنية | الاستخدام |
|---------|----------|
| **Cloudflare** | CDN + حماية DDoS |
| **Linux Server** | استضافة الخادم |
| **SSL/TLS** | تشفير الاتصال |
| **Domain** | mersalmygoods.com.ye |

---

## 4. أنماط التصميم (Design Patterns)

### 4.1 نمط MVC أو MVVM
```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│    View      │────▶│  Controller │────▶│    Model    │
│  (Activity/  │     │  /ViewModel │     │  (Data/     │
│   Fragment)  │◀────│             │◀────│   API)      │
└─────────────┘     └─────────────┘     └─────────────┘
```

### 4.2 نمط Repository
```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  ViewModel  │────▶│  Repository │────▶│  Data Source │
│             │     │             │     │  (Local/    │
│             │◀────│             │◀────│   Remote)   │
└─────────────┘     └─────────────┘     └─────────────┘
```

### 4.3 نمط Singleton (ApiClient)
```java
public class ApiClient {
    private static ApiClient instance;
    private ApiService apiService;
    
    public static synchronized ApiClient getInstance() {
        if (instance == null) {
            instance = new ApiClient();
        }
        return instance;
    }
}
```

---

## 5. تدفق البيانات (Data Flow)

### 5.1 تدفق طلب المنتج
```
1. المستخدم يتصفح الفئات
2. يختار فئة → GET /api/categories/{id}/products
3. يعرض قائمة المنتجات
4. يختار منتج → GET /api/products/{id}
5. يضيف للسلة → POST /api/cart/add
6. يراجع السلة → GET /api/cart
7. يؤكد الطلب → POST /api/orders
8. تتبع الطلب → GET /api/orders/{id}/status
```

### 5.2 تدفق المصادقة
```
1. المستخدم يفتح التطبيق
2. يتحقق من التوكن المحفوظ
3. إذا غير موجود → صفحة تسجيل الدخول
4. إدخال البيانات → POST /api/auth/login
5. استلام التوكن → حفظ في SharedPreferences
6. إرسال التوكن مع كل طلب
7. عند انتهاء الصلاحية → تجديد التوكن
```

---

## 6. الأذونات المطلوبة (Permissions)

### 6.1 أذونات Android
| الأذن | الاستخدام |
|-------|----------|
| `ACCESS_FINE_LOCATION` | تحديد موقع التوصيل |
| `ACCESS_COARSE_LOCATION` | تقريب الموقع |
| `READ_EXTERNAL_STORAGE` | رفع الصور |
| `WRITE_EXTERNAL_STORAGE` | حفظ الملفات |
| `INTERNET` | الاتصال بالخادم |
| `ACCESS_NETWORK_STATE` | التحقق من الشبكة |
| `RECEIVE_BOOT_COMPLETED` | إشعارات عند التشغيل |
| `VIBRATE` | اهتزاز الإشعارات |
| `WAKE_LOCK` | إبقاء الشاشة |
| `com.google.android.gms.permission.ACTIVITY_RECOGNITION` | تتبع النشاط |

### 6.2 أذونات الشبكة
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
```

---

## 7. التكاملات الخارجية

### 7.1 خدمات الدفع (محتملة)
- **الدفع النقدي**: عند الاستلام
- **الدفع بالآجل**: ائتمان للموردين الموثوقين
- **محفظة إلكترونية**: (محتمل - بنوك يمنية)

### 7.2 خدمات الإشعارات
- **Firebase Cloud Messaging (FCM)**: إشعارات فورية
- **SMS**: رسائل نصية للتأكيد

### 7.3 خدمات الموقع
- **Google Maps API**: تحديد الموقع
- **Geocoding**: تحويل العنوان لإحداثيات

### 7.4 خدمات التخزين
- **Cloud Storage**: تخزين الصور والملفات
- **CDN**: توصيل المحتوى

---

## 8. ملخص البنية المعمارية

### 8.1 المكونات الرئيسية
1. **تطبيق العميل** (Android) - الواجهة الأساسية للمتسوقين
2. **لوحة الموردين** (Web) - إدارة المنتجين والمستودعات
3. **لوحة الإدارة** (Web) - إدارة النظام بالكامل
4. **API Server** - معالجة جميع الطلبات
5. **قاعدة البيانات** - تخزين البيانات
6. **خدمات خارجية** - دفع، إشعارات، موقع

### 8.2 مبادئ التصميم
- **فصل الاهتمامات**: كل مكون له دور محدد
- **قابلية التوسع**: إمكانية إضافة ميزات جديدة
- **الأمان**: حماية البيانات والمعاملات
- **الأداء**: استجابة سريعة وتجربة سلسة
- **الموثوقية**: عمل مستقر ومتاح 24/7
