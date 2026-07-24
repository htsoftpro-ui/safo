# 11 - أمثلة برمجية جاهزة (Ready Code Examples)

## 1. Backend - Laravel API

### 1.1 Model: Product
```php
<?php
// app/Models/Product.php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\SoftDeletes;

class Product extends Model
{
    use HasFactory, SoftDeletes;

    protected $fillable = [
        'supplier_id',
        'category_id',
        'name',
        'name_en',
        'slug',
        'description',
        'description_en',
        'sku',
        'barcode',
        'price',
        'compare_price',
        'cost_price',
        'unit',
        'unit_quantity',
        'min_order_quantity',
        'stock_quantity',
        'low_stock_threshold',
        'weight',
        'weight_unit',
        'images',
        'thumbnail',
        'is_active',
        'is_featured',
        'is_new',
        'views_count',
        'sales_count',
        'rating',
        'total_ratings',
        'tags',
        'attributes',
        'expiry_date',
        'manufacturer',
        'country_of_origin',
    ];

    protected $casts = [
        'price' => 'decimal:2',
        'compare_price' => 'decimal:2',
        'cost_price' => 'decimal:2',
        'images' => 'array',
        'tags' => 'array',
        'attributes' => 'array',
        'is_active' => 'boolean',
        'is_featured' => 'boolean',
        'is_new' => 'boolean',
        'expiry_date' => 'date',
    ];

    // Relationships
    public function supplier()
    {
        return $this->belongsTo(Supplier::class);
    }

    public function category()
    {
        return $this->belongsTo(Category::class);
    }

    public function reviews()
    {
        return $this->hasMany(Review::class);
    }

    public function cartItems()
    {
        return $this->hasMany(CartItem::class);
    }

    public function orderItems()
    {
        return $this->hasMany(OrderItem::class);
    }

    // Scopes
    public function scopeActive($query)
    {
        return $query->where('is_active', true);
    }

    public function scopeFeatured($query)
    {
        return $query->where('is_featured', true);
    }

    public function scopeInStock($query)
    {
        return $query->where('stock_quantity', '>', 0);
    }

    public function scopeByCategory($query, $categoryId)
    {
        return $query->where('category_id', $categoryId);
    }

    public function scopeBySupplier($query, $supplierId)
    {
        return $query->where('supplier_id', $supplierId);
    }

    public function scopeSearch($query, $term)
    {
        return $query->where(function ($q) use ($term) {
            $q->where('name', 'like', "%{$term}%")
              ->orWhere('name_en', 'like', "%{$term}%")
              ->orWhere('description', 'like', "%{$term}%")
              ->orWhere('barcode', $term)
              ->orWhere('sku', $term);
        });
    }

    // Accessors
    public function getDiscountPercentAttribute()
    {
        if (!$this->compare_price || $this->compare_price <= $this->price) {
            return 0;
        }
        return round((($this->compare_price - $this->price) / $this->compare_price) * 100);
    }

    public function getIsLowStockAttribute()
    {
        return $this->stock_quantity <= $this->low_stock_threshold;
    }

    public function getIsOutOfStockAttribute()
    {
        return $this->stock_quantity <= 0;
    }
}
```

### 1.2 Controller: ProductController
```php
<?php
// app/Http/Controllers/API/ProductController.php

namespace App\Http\Controllers\API;

use App\Http\Controllers\Controller;
use App\Models\Product;
use App\Http\Resources\ProductResource;
use App\Http\Resources\ProductCollection;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Cache;

class ProductController extends Controller
{
    /**
     * عرض قائمة المنتجات
     */
    public function index(Request $request)
    {
        $query = Product::with(['supplier', 'category'])
            ->active()
            ->inStock();

        // التصفية حسب الفئة
        if ($request->has('category_id')) {
            $query->byCategory($request->category_id);
        }

        // التصفية حسب المورد
        if ($request->has('supplier_id')) {
            $query->bySupplier($request->supplier_id);
        }

        // البحث
        if ($request->has('search')) {
            $query->search($request->search);
        }

        // تصفية السعر
        if ($request->has('min_price')) {
            $query->where('price', '>=', $request->min_price);
        }
        if ($request->has('max_price')) {
            $query->where('price', '<=', $request->max_price);
        }

        // المنتجات المتوفرة فقط
        if ($request->boolean('in_stock')) {
            $query->inStock();
        }

        // المنتجات المميزة فقط
        if ($request->boolean('featured')) {
            $query->featured();
        }

        // الترتيب
        $sort = $request->get('sort', 'created_at');
        $order = $request->get('order', 'desc');
        
        $allowedSorts = ['price', 'rating', 'sales_count', 'created_at', 'name'];
        if (in_array($sort, $allowedSorts)) {
            $query->orderBy($sort, $order);
        }

        $perPage = min($request->get('per_page', 20), 100);
        $products = $query->paginate($perPage);

        return new ProductCollection($products);
    }

    /**
     * عرض تفاصيل منتج
     */
    public function show($id)
    {
        $product = Cache::remember("product_{$id}", 3600, function () use ($id) {
            return Product::with(['supplier', 'category', 'reviews' => function ($query) {
                $query->latest()->limit(5)->with('user:id,name,avatar');
            }])->findOrFail($id);
        });

        // زيادة عدد المشاهدات
        Product::where('id', $id)->increment('views_count');

        return new ProductResource($product);
    }

    /**
     * المنتجات المميزة
     */
    public function featured()
    {
        $products = Cache::remember('featured_products', 1800, function () {
            return Product::with(['supplier', 'category'])
                ->active()
                ->featured()
                ->inStock()
                ->limit(20)
                ->get();
        });

        return ProductResource::collection($products);
    }

    /**
     * المنتجات الجديدة
     */
    public function newArrivals()
    {
        $products = Product::with(['supplier', 'category'])
            ->active()
            ->inStock()
            ->orderBy('created_at', 'desc')
            ->limit(20)
            ->get();

        return ProductResource::collection($products);
    }

    /**
     * الأكثر مبيعاً
     */
    public function bestSellers()
    {
        $products = Cache::remember('best_sellers', 1800, function () {
            return Product::with(['supplier', 'category'])
                ->active()
                ->inStock()
                ->orderBy('sales_count', 'desc')
                ->limit(20)
                ->get();
        });

        return ProductResource::collection($products);
    }

    /**
     * البحث عن منتجات
     */
    public function search(Request $request)
    {
        $request->validate([
            'q' => 'required|string|min:2|max:100',
        ]);

        $term = $request->q;

        $products = Product::with(['supplier', 'category'])
            ->active()
            ->search($term)
            ->limit(50)
            ->get();

        // اقتراحات البحث
        $suggestions = Product::where('name', 'like', "%{$term}%")
            ->orWhere('name_en', 'like', "%{$term}%")
            ->pluck('name')
            ->unique()
            ->take(10);

        return response()->json([
            'success' => true,
            'data' => [
                'products' => ProductResource::collection($products),
                'suggestions' => $suggestions,
            ],
        ]);
    }
}
```

### 1.3 Controller: CartController
```php
<?php
// app/Http/Controllers/API/CartController.php

namespace App\Http\Controllers\API;

use App\Http\Controllers\Controller;
use App\Models\CartItem;
use App\Models\Product;
use App\Http\Resources\CartResource;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;

class CartController extends Controller
{
    /**
     * عرض السلة
     */
    public function index()
    {
        $user = Auth::user();
        
        $cartItems = CartItem::with(['product.supplier', 'product.category'])
            ->where('user_id', $user->id)
            ->get();

        $summary = $this->calculateSummary($cartItems);

        return response()->json([
            'success' => true,
            'data' => [
                'items' => CartResource::collection($cartItems),
                'summary' => $summary,
            ],
        ]);
    }

    /**
     * إضافة منتج للسلة
     */
    public function add(Request $request)
    {
        $request->validate([
            'product_id' => 'required|exists:products,id',
            'quantity' => 'required|integer|min:1',
            'notes' => 'nullable|string|max:500',
        ]);

        $user = Auth::user();
        $product = Product::findOrFail($request->product_id);

        // التحقق من المخزون
        if ($product->stock_quantity < $request->quantity) {
            return response()->json([
                'success' => false,
                'message' => 'الكمية المطلوبة غير متوفرة',
            ], 422);
        }

        // التحقق من الحد الأدنى للطلب
        if ($request->quantity < $product->min_order_quantity) {
            return response()->json([
                'success' => false,
                'message' => "الحد الأدنى للطلب هو {$product->min_order_quantity} {$product->unit}",
            ], 422);
        }

        // إضافة أو تحديث
        $cartItem = CartItem::updateOrCreate(
            [
                'user_id' => $user->id,
                'product_id' => $product->id,
            ],
            [
                'supplier_id' => $product->supplier_id,
                'quantity' => $request->quantity,
                'unit_price' => $product->price,
                'total_price' => $product->price * $request->quantity,
                'notes' => $request->notes,
            ]
        );

        $cartCount = CartItem::where('user_id', $user->id)->count();

        return response()->json([
            'success' => true,
            'message' => 'تمت الإضافة للسلة',
            'data' => [
                'cart_item' => new CartResource($cartItem->load('product')),
                'cart_count' => $cartCount,
            ],
        ]);
    }

    /**
     * تحديث الكمية
     */
    public function update(Request $request, $id)
    {
        $request->validate([
            'quantity' => 'required|integer|min:1',
        ]);

        $user = Auth::user();
        $cartItem = CartItem::where('user_id', $user->id)->findOrFail($id);

        // التحقق من المخزون
        if ($cartItem->product->stock_quantity < $request->quantity) {
            return response()->json([
                'success' => false,
                'message' => 'الكمية المطلوبة غير متوفرة',
            ], 422);
        }

        $cartItem->update([
            'quantity' => $request->quantity,
            'total_price' => $cartItem->unit_price * $request->quantity,
        ]);

        $cartItems = CartItem::where('user_id', $user->id)->get();
        $summary = $this->calculateSummary($cartItems);

        return response()->json([
            'success' => true,
            'message' => 'تم تحديث الكمية',
            'data' => [
                'cart_item' => new CartResource($cartItem),
                'summary' => $summary,
            ],
        ]);
    }

    /**
     * حذف منتج من السلة
     */
    public function destroy($id)
    {
        $user = Auth::user();
        $cartItem = CartItem::where('user_id', $user->id)->findOrFail($id);
        $cartItem->delete();

        $cartItems = CartItem::where('user_id', $user->id)->get();
        $summary = $this->calculateSummary($cartItems);

        return response()->json([
            'success' => true,
            'message' => 'تم الحذف من السلة',
            'data' => ['summary' => $summary],
        ]);
    }

    /**
     * إفراغ السلة
     */
    public function clear()
    {
        $user = Auth::user();
        CartItem::where('user_id', $user->id)->delete();

        return response()->json([
            'success' => true,
            'message' => 'تم إفراغ السلة',
        ]);
    }

    /**
     * عدد العناصر
     */
    public function count()
    {
        $count = CartItem::where('user_id', Auth::id())->count();

        return response()->json([
            'success' => true,
            'data' => ['count' => $count],
        ]);
    }

    /**
     * حساب ملخص السلة
     */
    private function calculateSummary($cartItems)
    {
        $subtotal = $cartItems->sum('total_price');
        $itemsCount = $cartItems->count();

        return [
            'items_count' => $itemsCount,
            'subtotal' => $subtotal,
            'delivery_fee' => 500, // رسوم التوصيل
            'discount' => 0,
            'tax' => 0,
            'total' => $subtotal + 500,
        ];
    }
}
```

### 1.4 Controller: OrderController
```php
<?php
// app/Http/Controllers/API/OrderController.php

namespace App\Http\Controllers\API;

use App\Http\Controllers\Controller;
use App\Models\Order;
use App\Models\OrderItem;
use App\Models\CartItem;
use App\Models\Product;
use App\Http\Resources\OrderResource;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Str;

class OrderController extends Controller
{
    /**
     * إنشاء طلب جديد
     */
    public function store(Request $request)
    {
        $request->validate([
            'address_id' => 'required|exists:addresses,id',
            'payment_method' => 'required|in:cash,credit,wallet',
            'delivery_notes' => 'nullable|string|max:500',
            'coupon_code' => 'nullable|string',
        ]);

        $user = Auth::user();
        $cartItems = CartItem::with('product')
            ->where('user_id', $user->id)
            ->get();

        if ($cartItems->isEmpty()) {
            return response()->json([
                'success' => false,
                'message' => 'السلة فارغة',
            ], 422);
        }

        // التحقق من المخزون
        foreach ($cartItems as $item) {
            if ($item->product->stock_quantity < $item->quantity) {
                return response()->json([
                    'success' => false,
                    'message' => "الكمية المطلوبة من '{$item->product->name}' غير متوفرة",
                ], 422);
            }
        }

        DB::beginTransaction();

        try {
            // حساب الإجمالي
            $subtotal = $cartItems->sum('total_price');
            $deliveryFee = 500;
            $discount = 0;

            // تطبيق الكوبون
            if ($request->coupon_code) {
                $discount = $this->applyCoupon($request->coupon_code, $subtotal);
            }

            $total = $subtotal + $deliveryFee - $discount;

            // إنشاء الطلب
            $order = Order::create([
                'order_number' => $this->generateOrderNumber(),
                'user_id' => $user->id,
                'supplier_id' => $cartItems->first()->supplier_id,
                'address_id' => $request->address_id,
                'status' => 'pending',
                'subtotal' => $subtotal,
                'delivery_fee' => $deliveryFee,
                'discount_amount' => $discount,
                'tax_amount' => 0,
                'total_amount' => $total,
                'payment_method' => $request->payment_method,
                'payment_status' => 'pending',
                'delivery_notes' => $request->delivery_notes,
            ]);

            // إنشاء عناصر الطلب
            foreach ($cartItems as $item) {
                OrderItem::create([
                    'order_id' => $order->id,
                    'product_id' => $item->product_id,
                    'product_name' => $item->product->name,
                    'product_image' => $item->product->thumbnail,
                    'quantity' => $item->quantity,
                    'unit_price' => $item->unit_price,
                    'total_price' => $item->total_price,
                    'notes' => $item->notes,
                ]);

                // تحديث المخزون
                Product::where('id', $item->product_id)
                    ->decrement('stock_quantity', $item->quantity);
                
                // تحديث عدد المبيعات
                Product::where('id', $item->product_id)
                    ->increment('sales_count', $item->quantity);
            }

            // إفراغ السلة
            CartItem::where('user_id', $user->id)->delete();

            DB::commit();

            // إرسال إشعار للمورد
            // NotificationService::notifySupplier($order);

            return response()->json([
                'success' => true,
                'message' => 'تم إنشاء الطلب بنجاح',
                'data' => [
                    'order' => new OrderResource($order->load(['items', 'supplier', 'address'])),
                ],
            ], 201);

        } catch (\Exception $e) {
            DB::rollBack();
            
            return response()->json([
                'success' => false,
                'message' => 'حدث خطأ أثناء إنشاء الطلب',
                'error' => $e->getMessage(),
            ], 500);
        }
    }

    /**
     * قائمة الطلبات
     */
    public function index(Request $request)
    {
        $user = Auth::user();
        
        $query = Order::with(['items', 'supplier'])
            ->where('user_id', $user->id);

        // فلتر حسب الحالة
        if ($request->has('status')) {
            $query->where('status', $request->status);
        }

        // فلتر حسب التاريخ
        if ($request->has('date_from')) {
            $query->whereDate('created_at', '>=', $request->date_from);
        }
        if ($request->has('date_to')) {
            $query->whereDate('created_at', '<=', $request->date_to);
        }

        $orders = $query->latest()->paginate(20);

        return OrderResource::collection($orders);
    }

    /**
     * تفاصيل الطلب
     */
    public function show($id)
    {
        $user = Auth::user();
        
        $order = Order::with(['items', 'supplier', 'address', 'statusHistory'])
            ->where('user_id', $user->id)
            ->findOrFail($id);

        return new OrderResource($order);
    }

    /**
     * إلغاء الطلب
     */
    public function cancel(Request $request, $id)
    {
        $request->validate([
            'reason' => 'required|string|max:500',
        ]);

        $user = Auth::user();
        $order = Order::where('user_id', $user->id)->findOrFail($id);

        if (!in_array($order->status, ['pending', 'confirmed'])) {
            return response()->json([
                'success' => false,
                'message' => 'لا يمكن إلغاء الطلب في هذه المرحلة',
            ], 422);
        }

        $order->update([
            'status' => 'cancelled',
            'cancellation_reason' => $request->reason,
            'cancelled_by' => 'customer',
        ]);

        // إعادة المخزون
        foreach ($order->items as $item) {
            Product::where('id', $item->product_id)
                ->increment('stock_quantity', $item->quantity);
        }

        return response()->json([
            'success' => true,
            'message' => 'تم إلغاء الطلب',
            'data' => ['order' => new OrderResource($order)],
        ]);
    }

    /**
     * تأكيد الاستلام
     */
    public function confirmDelivery($id)
    {
        $user = Auth::user();
        $order = Order::where('user_id', $user->id)->findOrFail($id);

        if ($order->status !== 'shipped') {
            return response()->json([
                'success' => false,
                'message' => 'لا يمكن تأكيد الاستلام في هذه المرحلة',
            ], 422);
        }

        $order->update([
            'status' => 'delivered',
            'actual_delivery_time' => now(),
            'payment_status' => 'paid',
        ]);

        return response()->json([
            'success' => true,
            'message' => 'تم تأكيد الاستلام',
            'data' => ['order' => new OrderResource($order)],
        ]);
    }

    /**
     * توليد رقم الطلب
     */
    private function generateOrderNumber()
    {
        $date = now()->format('Ymd');
        $sequence = Order::whereDate('created_at', today())->count() + 1;
        
        return "ORD-{$date}-" . str_pad($sequence, 3, '0', STR_PAD_LEFT);
    }

    /**
     * تطبيق كوبون الخصم
     */
    private function applyCoupon($code, $subtotal)
    {
        $coupon = \App\Models\Coupon::where('code', $code)
            ->where('is_active', true)
            ->where('start_date', '<=', now())
            ->where('end_date', '>=', now())
            ->first();

        if (!$coupon) {
            return 0;
        }

        if ($coupon->usage_limit && $coupon->used_count >= $coupon->usage_limit) {
            return 0;
        }

        if ($coupon->min_order_amount && $subtotal < $coupon->min_order_amount) {
            return 0;
        }

        if ($coupon->type === 'percentage') {
            $discount = $subtotal * ($coupon->value / 100);
        } else {
            $discount = $coupon->value;
        }

        if ($coupon->max_discount_amount) {
            $discount = min($discount, $coupon->max_discount_amount);
        }

        $coupon->increment('used_count');

        return $discount;
    }
}
```

---

## 2. Android - Kotlin

### 2.1 ApiService Interface
```kotlin
// app/src/main/java/com/my_goods/my_goods_customer/data/remote/api/ApiService.kt

package com.my_goods.my_goods_customer.data.remote.api

import com.my_goods.my_goods_customer.data.remote.dto.*
import retrofit2.Response
import retrofit2.http.*

interface ApiService {

    // ==================== Auth ====================
    @POST("auth/register")
    suspend fun register(@Body request: RegisterRequest): Response<AuthResponse>

    @POST("auth/login")
    suspend fun login(@Body request: LoginRequest): Response<AuthResponse>

    @POST("auth/send-otp")
    suspend fun sendOtp(@Body request: SendOtpRequest): Response<BaseResponse>

    @POST("auth/verify-otp")
    suspend fun verifyOtp(@Body request: VerifyOtpRequest): Response<AuthResponse>

    @POST("auth/forgot-password")
    suspend fun forgotPassword(@Body request: ForgotPasswordRequest): Response<BaseResponse>

    @POST("auth/reset-password")
    suspend fun resetPassword(@Body request: ResetPasswordRequest): Response<AuthResponse>

    @POST("auth/logout")
    suspend fun logout(): Response<BaseResponse>

    @POST("auth/refresh")
    suspend fun refreshToken(): Response<AuthResponse>

    // ==================== Products ====================
    @GET("products")
    suspend fun getProducts(
        @Query("page") page: Int = 1,
        @Query("per_page") perPage: Int = 20,
        @Query("category_id") categoryId: Int? = null,
        @Query("supplier_id") supplierId: Int? = null,
        @Query("search") search: String? = null,
        @Query("min_price") minPrice: Double? = null,
        @Query("max_price") maxPrice: Double? = null,
        @Query("sort") sort: String? = null,
        @Query("order") order: String? = null,
        @Query("in_stock") inStock: Boolean? = null,
        @Query("featured") featured: Boolean? = null,
    ): Response<PaginatedResponse<ProductDto>>

    @GET("products/{id}")
    suspend fun getProductDetail(@Path("id") id: Int): Response<DataResponse<ProductDto>>

    @GET("products/featured")
    suspend fun getFeaturedProducts(): Response<DataResponse<List<ProductDto>>>

    @GET("products/new")
    suspend fun getNewProducts(): Response<DataResponse<List<ProductDto>>>

    @GET("products/best-sellers")
    suspend fun getBestSellers(): Response<DataResponse<List<ProductDto>>>

    @GET("products/search")
    suspend fun searchProducts(
        @Query("q") query: String,
        @Query("category_id") categoryId: Int? = null,
    ): Response<DataResponse<SearchResponse>>

    // ==================== Categories ====================
    @GET("categories")
    suspend fun getCategories(): Response<DataResponse<List<CategoryDto>>>

    @GET("categories/{id}")
    suspend fun getCategoryDetail(@Path("id") id: Int): Response<DataResponse<CategoryDto>>

    @GET("categories/{id}/products")
    suspend fun getCategoryProducts(
        @Path("id") id: Int,
        @Query("page") page: Int = 1,
    ): Response<PaginatedResponse<ProductDto>>

    // ==================== Cart ====================
    @GET("cart")
    suspend fun getCart(): Response<DataResponse<CartResponse>>

    @POST("cart/add")
    suspend fun addToCart(@Body request: AddToCartRequest): Response<DataResponse<CartAddResponse>>

    @PUT("cart/{id}")
    suspend fun updateCartItem(
        @Path("id") id: Int,
        @Body request: UpdateCartRequest,
    ): Response<DataResponse<CartUpdateResponse>>

    @DELETE("cart/{id}")
    suspend fun removeCartItem(@Path("id") id: Int): Response<DataResponse<CartSummary>>

    @DELETE("cart/clear")
    suspend fun clearCart(): Response<BaseResponse>

    @GET("cart/count")
    suspend fun getCartCount(): Response<DataResponse<CartCountResponse>>

    // ==================== Orders ====================
    @POST("orders")
    suspend fun createOrder(@Body request: CreateOrderRequest): Response<DataResponse<OrderDto>>

    @GET("orders")
    suspend fun getOrders(
        @Query("page") page: Int = 1,
        @Query("status") status: String? = null,
    ): Response<PaginatedResponse<OrderDto>>

    @GET("orders/{id}")
    suspend fun getOrderDetail(@Path("id") id: Int): Response<DataResponse<OrderDto>>

    @POST("orders/{id}/cancel")
    suspend fun cancelOrder(
        @Path("id") id: Int,
        @Body request: CancelOrderRequest,
    ): Response<DataResponse<OrderDto>>

    @POST("orders/{id}/confirm-delivery")
    suspend fun confirmDelivery(@Path("id") id: Int): Response<DataResponse<OrderDto>>

    // ==================== Addresses ====================
    @GET("addresses")
    suspend fun getAddresses(): Response<DataResponse<List<AddressDto>>>

    @POST("addresses")
    suspend fun createAddress(@Body request: CreateAddressRequest): Response<DataResponse<AddressDto>>

    @PUT("addresses/{id}")
    suspend fun updateAddress(
        @Path("id") id: Int,
        @Body request: UpdateAddressRequest,
    ): Response<DataResponse<AddressDto>>

    @DELETE("addresses/{id}")
    suspend fun deleteAddress(@Path("id") id: Int): Response<BaseResponse>

    // ==================== Profile ====================
    @GET("profile")
    suspend fun getProfile(): Response<DataResponse<UserDto>>

    @PUT("profile")
    suspend fun updateProfile(@Body request: UpdateProfileRequest): Response<DataResponse<UserDto>>

    @Multipart
    @POST("profile/avatar")
    suspend fun uploadAvatar(@Part avatar: MultipartBody.Part): Response<DataResponse<AvatarResponse>>

    @POST("profile/change-password")
    suspend fun changePassword(@Body request: ChangePasswordRequest): Response<BaseResponse>

    // ==================== Reviews ====================
    @POST("reviews")
    suspend fun createReview(@Body request: CreateReviewRequest): Response<DataResponse<ReviewDto>>

    @GET("products/{id}/reviews")
    suspend fun getProductReviews(
        @Path("id") productId: Int,
        @Query("page") page: Int = 1,
    ): Response<PaginatedResponse<ReviewDto>>

    // ==================== Offers ====================
    @GET("offers")
    suspend fun getOffers(): Response<DataResponse<List<OfferDto>>>

    @POST("offers/verify-coupon")
    suspend fun verifyCoupon(@Body request: VerifyCouponRequest): Response<DataResponse<CouponResponse>>

    // ==================== Notifications ====================
    @GET("notifications")
    suspend fun getNotifications(
        @Query("page") page: Int = 1,
    ): Response<PaginatedResponse<NotificationDto>>

    @POST("notifications/{id}/read")
    suspend fun markAsRead(@Path("id") id: Int): Response<BaseResponse>

    @POST("notifications/read-all")
    suspend fun markAllAsRead(): Response<BaseResponse>

    @GET("notifications/unread-count")
    suspend fun getUnreadCount(): Response<DataResponse<UnreadCountResponse>>

    // ==================== Suppliers ====================
    @GET("suppliers")
    suspend fun getSuppliers(
        @Query("page") page: Int = 1,
        @Query("search") search: String? = null,
    ): Response<PaginatedResponse<SupplierDto>>

    @GET("suppliers/{id}")
    suspend fun getSupplierDetail(@Path("id") id: Int): Response<DataResponse<SupplierDto>>

    @GET("suppliers/{id}/products")
    suspend fun getSupplierProducts(
        @Path("id") id: Int,
        @Query("page") page: Int = 1,
    ): Response<PaginatedResponse<ProductDto>>

    // ==================== Settings ====================
    @GET("settings")
    suspend fun getSettings(): Response<DataResponse<SettingsDto>>
}
```

### 2.2 Repository: ProductRepository
```kotlin
// app/src/main/java/com/my_goods/my_goods_customer/data/repository/ProductRepository.kt

package com.my_goods.my_goods_customer.data.repository

import com.my_goods.my_goods_customer.data.remote.api.ApiService
import com.my_goods.my_goods_customer.data.remote.dto.*
import com.my_goods.my_goods_customer.utils.Resource
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.flow
import javax.inject.Inject
import javax.inject.Singleton

@Singleton
class ProductRepository @Inject constructor(
    private val api: ApiService
) {
    /**
     * جلب المنتجات مع التصفية
     */
    fun getProducts(
        page: Int = 1,
        categoryId: Int? = null,
        supplierId: Int? = null,
        search: String? = null,
        minPrice: Double? = null,
        maxPrice: Double? = null,
        sort: String? = null,
        inStock: Boolean? = null,
    ): Flow<Resource<PaginatedResponse<ProductDto>>> = flow {
        emit(Resource.Loading())
        try {
            val response = api.getProducts(
                page = page,
                categoryId = categoryId,
                supplierId = supplierId,
                search = search,
                minPrice = minPrice,
                maxPrice = maxPrice,
                sort = sort,
                inStock = inStock,
            )
            if (response.isSuccessful) {
                response.body()?.let {
                    emit(Resource.Success(it))
                } ?: emit(Resource.Error("استجابة فارغة"))
            } else {
                emit(Resource.Error("خطأ في تحميل المنتجات"))
            }
        } catch (e: Exception) {
            emit(Resource.Error(e.message ?: "خطأ غير متوقع"))
        }
    }

    /**
     * جلب تفاصيل منتج
     */
    fun getProductDetail(id: Int): Flow<Resource<ProductDto>> = flow {
        emit(Resource.Loading())
        try {
            val response = api.getProductDetail(id)
            if (response.isSuccessful) {
                response.body()?.data?.let {
                    emit(Resource.Success(it))
                } ?: emit(Resource.Error("المنتج غير موجود"))
            } else {
                emit(Resource.Error("خطأ في تحميل المنتج"))
            }
        } catch (e: Exception) {
            emit(Resource.Error(e.message ?: "خطأ غير متوقع"))
        }
    }

    /**
     * جلب المنتجات المميزة
     */
    fun getFeaturedProducts(): Flow<Resource<List<ProductDto>>> = flow {
        emit(Resource.Loading())
        try {
            val response = api.getFeaturedProducts()
            if (response.isSuccessful) {
                response.body()?.data?.let {
                    emit(Resource.Success(it))
                } ?: emit(Resource.Error("لا توجد منتجات"))
            } else {
                emit(Resource.Error("خطأ في تحميل المنتجات"))
            }
        } catch (e: Exception) {
            emit(Resource.Error(e.message ?: "خطأ غير متوقع"))
        }
    }

    /**
     * جلب المنتجات الجديدة
     */
    fun getNewProducts(): Flow<Resource<List<ProductDto>>> = flow {
        emit(Resource.Loading())
        try {
            val response = api.getNewProducts()
            if (response.isSuccessful) {
                response.body()?.data?.let {
                    emit(Resource.Success(it))
                } ?: emit(Resource.Error("لا توجد منتجات"))
            } else {
                emit(Resource.Error("خطأ في تحميل المنتجات"))
            }
        } catch (e: Exception) {
            emit(Resource.Error(e.message ?: "خطأ غير متوقع"))
        }
    }

    /**
     * جلب الأكثر مبيعاً
     */
    fun getBestSellers(): Flow<Resource<List<ProductDto>>> = flow {
        emit(Resource.Loading())
        try {
            val response = api.getBestSellers()
            if (response.isSuccessful) {
                response.body()?.data?.let {
                    emit(Resource.Success(it))
                } ?: emit(Resource.Error("لا توجد منتجات"))
            } else {
                emit(Resource.Error("خطأ في تحميل المنتجات"))
            }
        } catch (e: Exception) {
            emit(Resource.Error(e.message ?: "خطأ غير متوقع"))
        }
    }

    /**
     * البحث عن منتجات
     */
    fun searchProducts(
        query: String,
        categoryId: Int? = null,
    ): Flow<Resource<SearchResponse>> = flow {
        emit(Resource.Loading())
        try {
            val response = api.searchProducts(query, categoryId)
            if (response.isSuccessful) {
                response.body()?.data?.let {
                    emit(Resource.Success(it))
                } ?: emit(Resource.Error("لا توجد نتائج"))
            } else {
                emit(Resource.Error("خطأ في البحث"))
            }
        } catch (e: Exception) {
            emit(Resource.Error(e.message ?: "خطأ غير متوقع"))
        }
    }

    /**
     * جلب الفئات
     */
    fun getCategories(): Flow<Resource<List<CategoryDto>>> = flow {
        emit(Resource.Loading())
        try {
            val response = api.getCategories()
            if (response.isSuccessful) {
                response.body()?.data?.let {
                    emit(Resource.Success(it))
                } ?: emit(Resource.Error("لا توجد فئات"))
            } else {
                emit(Resource.Error("خطأ في تحميل الفئات"))
            }
        } catch (e: Exception) {
            emit(Resource.Error(e.message ?: "خطأ غير متوقع"))
        }
    }
}
```

### 2.3 ViewModel: HomeViewModel
```kotlin
// app/src/main/java/com/my_goods/my_goods_customer/presentation/viewmodel/HomeViewModel.kt

package com.my_goods.my_goods_customer.presentation.viewmodel

import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.my_goods.my_goods_customer.data.remote.dto.*
import com.my_goods.my_goods_customer.data.repository.ProductRepository
import com.my_goods.my_goods_customer.utils.Resource
import dagger.hilt.android.lifecycle.HiltViewModel
import kotlinx.coroutines.flow.*
import kotlinx.coroutines.launch
import javax.inject.Inject

@HiltViewModel
class HomeViewModel @Inject constructor(
    private val productRepository: ProductRepository
) : ViewModel() {

    // المنتجات المميزة
    private val _featuredProducts = MutableStateFlow<Resource<List<ProductDto>>>(Resource.Loading())
    val featuredProducts: StateFlow<Resource<List<ProductDto>>> = _featuredProducts.asStateFlow()

    // المنتجات الجديدة
    private val _newProducts = MutableStateFlow<Resource<List<ProductDto>>>(Resource.Loading())
    val newProducts: StateFlow<Resource<List<ProductDto>>> = _newProducts.asStateFlow()

    // الأكثر مبيعاً
    private val _bestSellers = MutableStateFlow<Resource<List<ProductDto>>>(Resource.Loading())
    val bestSellers: StateFlow<Resource<List<ProductDto>>> = _bestSellers.asStateFlow()

    // الفئات
    private val _categories = MutableStateFlow<Resource<List<CategoryDto>>>(Resource.Loading())
    val categories: StateFlow<Resource<List<CategoryDto>>> = _categories.asStateFlow()

    // عدد السلة
    private val _cartCount = MutableStateFlow(0)
    val cartCount: StateFlow<Int> = _cartCount.asStateFlow()

    // عدد الإشعارات
    private val _unreadNotifications = MutableStateFlow(0)
    val unreadNotifications: StateFlow<Int> = _unreadNotifications.asStateFlow()

    init {
        loadHomeData()
    }

    /**
     * تحميل بيانات الصفحة الرئيسية
     */
    fun loadHomeData() {
        getFeaturedProducts()
        getNewProducts()
        getBestSellers()
        getCategories()
    }

    /**
     * جلب المنتجات المميزة
     */
    private fun getFeaturedProducts() {
        viewModelScope.launch {
            productRepository.getFeaturedProducts().collect { result ->
                _featuredProducts.value = result
            }
        }
    }

    /**
     * جلب المنتجات الجديدة
     */
    private fun getNewProducts() {
        viewModelScope.launch {
            productRepository.getNewProducts().collect { result ->
                _newProducts.value = result
            }
        }
    }

    /**
     * جلب الأكثر مبيعاً
     */
    private fun getBestSellers() {
        viewModelScope.launch {
            productRepository.getBestSellers().collect { result ->
                _bestSellers.value = result
            }
        }
    }

    /**
     * جلب الفئات
     */
    private fun getCategories() {
        viewModelScope.launch {
            productRepository.getCategories().collect { result ->
                _categories.value = result
            }
        }
    }

    /**
     * تحديث عدد السلة
     */
    fun updateCartCount(count: Int) {
        _cartCount.value = count
    }

    /**
     * تحديث عدد الإشعارات
     */
    fun updateUnreadNotifications(count: Int) {
        _unreadNotifications.value = count
    }

    /**
     * إعادة تحميل البيانات
     */
    fun refresh() {
        loadHomeData()
    }
}
```

### 2.4 Data Class: ProductDto
```kotlin
// app/src/main/java/com/my_goods/my_goods_customer/data/remote/dto/ProductDto.kt

package com.my_goods.my_goods_customer.data.remote.dto

import com.google.gson.annotations.SerializedName

data class ProductDto(
    @SerializedName("id")
    val id: Int,
    
    @SerializedName("name")
    val name: String,
    
    @SerializedName("name_en")
    val nameEn: String?,
    
    @SerializedName("slug")
    val slug: String,
    
    @SerializedName("description")
    val description: String?,
    
    @SerializedName("sku")
    val sku: String?,
    
    @SerializedName("barcode")
    val barcode: String?,
    
    @SerializedName("price")
    val price: Double,
    
    @SerializedName("compare_price")
    val comparePrice: Double?,
    
    @SerializedName("unit")
    val unit: String,
    
    @SerializedName("unit_quantity")
    val unitQuantity: Int,
    
    @SerializedName("min_order_quantity")
    val minOrderQuantity: Int,
    
    @SerializedName("stock_quantity")
    val stockQuantity: Int,
    
    @SerializedName("thumbnail")
    val thumbnail: String?,
    
    @SerializedName("images")
    val images: List<String>?,
    
    @SerializedName("is_featured")
    val isFeatured: Boolean,
    
    @SerializedName("is_new")
    val isNew: Boolean,
    
    @SerializedName("views_count")
    val viewsCount: Int,
    
    @SerializedName("sales_count")
    val salesCount: Int,
    
    @SerializedName("rating")
    val rating: Double,
    
    @SerializedName("total_ratings")
    val totalRatings: Int,
    
    @SerializedName("tags")
    val tags: List<String>?,
    
    @SerializedName("attributes")
    val attributes: Map<String, String>?,
    
    @SerializedName("expiry_date")
    val expiryDate: String?,
    
    @SerializedName("manufacturer")
    val manufacturer: String?,
    
    @SerializedName("country_of_origin")
    val countryOfOrigin: String?,
    
    @SerializedName("supplier")
    val supplier: SupplierDto?,
    
    @SerializedName("category")
    val category: CategoryDto?,
    
    @SerializedName("created_at")
    val createdAt: String,
) {
    /**
     * حساب نسبة الخصم
     */
    val discountPercent: Int
        get() {
            if (comparePrice == null || comparePrice <= price) return 0
            return ((comparePrice - price) / comparePrice * 100).toInt()
        }
    
    /**
     * التحقق من التوفر
     */
    val isInStock: Boolean
        get() = stockQuantity > 0
    
    /**
     * التحقق من المخزون المنخفض
     */
    val isLowStock: Boolean
        get() = stockQuantity <= 10
    
    /**
     * تنسيق السعر
     */
    val formattedPrice: String
        get() = String.format("%,.0f ﷼", price)
    
    /**
     * تنسيق السعر القديم
     */
    val formattedComparePrice: String?
        get() = comparePrice?.let { String.format("%,.0f ﷼", it) }
}
```

### 2.5 Firebase Messaging Service
```kotlin
// app/src/main/java/com/my_goods/my_goods_customer/service/MyFirebaseMessagingService.kt

package com.my_goods.my_goods_customer.service

import android.app.NotificationChannel
import android.app.NotificationManager
import android.app.PendingIntent
import android.content.Context
import android.content.Intent
import android.os.Build
import androidx.core.app.NotificationCompat
import com.google.firebase.messaging.FirebaseMessagingService
import com.google.firebase.messaging.RemoteMessage
import com.my_goods.my_goods_customer.R
import com.my_goods.my_goods_customer.presentation.ui.main.MainActivity
import com.my_goods.my_goods_customer.utils.PrefsManager
import dagger.hilt.android.AndroidEntryPoint
import javax.inject.Inject

@AndroidEntryPoint
class MyFirebaseMessagingService : FirebaseMessagingService() {

    @Inject
    lateinit var prefsManager: PrefsManager

    companion object {
        private const val CHANNEL_ID = "my_goods_notifications"
        private const val CHANNEL_NAME = "إشعارات بضاعتي"
        private const val CHANNEL_DESCRIPTION = "إشعارات الطلبات والعروض"
    }

    override fun onNewToken(token: String) {
        super.onNewToken(token)
        // حفظ التوكن الجديد
        prefsManager.saveFcmToken(token)
        // إرسال التوكن للخادم
        // api.updateFcmToken(token)
    }

    override fun onMessageReceived(remoteMessage: RemoteMessage) {
        super.onMessageReceived(remoteMessage)

        // إنشاء قناة الإشعارات
        createNotificationChannel()

        val data = remoteMessage.data
        val title = data["title"] ?: remoteMessage.notification?.title ?: "بضاعتي"
        val message = data["message"] ?: remoteMessage.notification?.body ?: ""
        val type = data["type"] ?: "general"
        val orderId = data["order_id"]

        showNotification(title, message, type, orderId)
    }

    /**
     * إنشاء قناة الإشعارات
     */
    private fun createNotificationChannel() {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            val channel = NotificationChannel(
                CHANNEL_ID,
                CHANNEL_NAME,
                NotificationManager.IMPORTANCE_HIGH
            ).apply {
                description = CHANNEL_DESCRIPTION
                enableLights(true)
                enableVibration(true)
            }

            val notificationManager = getSystemService(Context.NOTIFICATION_SERVICE) as NotificationManager
            notificationManager.createNotificationChannel(channel)
        }
    }

    /**
     * عرض الإشعار
     */
    private fun showNotification(
        title: String,
        message: String,
        type: String,
        orderId: String?
    ) {
        // Intent لفتح التطبيق
        val intent = Intent(this, MainActivity::class.java).apply {
            flags = Intent.FLAG_ACTIVITY_NEW_TASK or Intent.FLAG_ACTIVITY_CLEAR_TASK
            putExtra("notification_type", type)
            orderId?.let { putExtra("order_id", it) }
        }

        val pendingIntent = PendingIntent.getActivity(
            this,
            0,
            intent,
            PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE
        )

        // بناء الإشعار
        val notificationBuilder = NotificationCompat.Builder(this, CHANNEL_ID)
            .setSmallIcon(R.drawable.ic_notification)
            .setContentTitle(title)
            .setContentText(message)
            .setAutoCancel(true)
            .setPriority(NotificationCompat.PRIORITY_HIGH)
            .setContentIntent(pendingIntent)
            .setStyle(NotificationCompat.BigTextStyle().bigText(message))

        // عرض الإشعار
        val notificationManager = getSystemService(Context.NOTIFICATION_SERVICE) as NotificationManager
        notificationManager.notify(System.currentTimeMillis().toInt(), notificationBuilder.build())
    }
}
```

---

## 3. Frontend - Vue.js

### 3.1 Product Service
```javascript
// src/services/product.js

import api from './api'

export default {
  /**
   * جلب المنتجات
   */
  async getProducts(params = {}) {
    const response = await api.get('/products', { params })
    return response.data
  },

  /**
   * جلب تفاصيل منتج
   */
  async getProductDetail(id) {
    const response = await api.get(`/products/${id}`)
    return response.data
  },

  /**
   * المنتجات المميزة
   */
  async getFeaturedProducts() {
    const response = await api.get('/products/featured')
    return response.data
  },

  /**
   * المنتجات الجديدة
   */
  async getNewProducts() {
    const response = await api.get('/products/new')
    return response.data
  },

  /**
   * الأكثر مبيعاً
   */
  async getBestSellers() {
    const response = await api.get('/products/best-sellers')
    return response.data
  },

  /**
   * البحث
   */
  async searchProducts(query, categoryId = null) {
    const params = { q: query }
    if (categoryId) params.category_id = categoryId
    const response = await api.get('/products/search', { params })
    return response.data
  },

  /**
   * إنشاء منتج (للمورد)
   */
  async createProduct(data) {
    const response = await api.post('/supplier/products', data)
    return response.data
  },

  /**
   * تحديث منتج (للمورد)
   */
  async updateProduct(id, data) {
    const response = await api.put(`/supplier/products/${id}`, data)
    return response.data
  },

  /**
   * حذف منتج (للمورد)
   */
  async deleteProduct(id) {
    const response = await api.delete(`/supplier/products/${id}`)
    return response.data
  },

  /**
   * رفع صور المنتج
   */
  async uploadProductImages(id, images) {
    const formData = new FormData()
    images.forEach((image, index) => {
      formData.append(`images[${index}]`, image)
    })
    const response = await api.post(`/supplier/products/${id}/images`, formData, {
      headers: { 'Content-Type': 'multipart/form-data' }
    })
    return response.data
  }
}
```

### 3.2 Vuex Store Module: products
```javascript
// src/store/modules/products.js

import productService from '@/services/product'

export default {
  namespaced: true,

  state: {
    products: [],
    featuredProducts: [],
    newProducts: [],
    bestSellers: [],
    currentProduct: null,
    categories: [],
    pagination: {
      currentPage: 1,
      lastPage: 1,
      perPage: 20,
      total: 0,
    },
    filters: {
      category_id: null,
      supplier_id: null,
      search: '',
      min_price: null,
      max_price: null,
      sort: 'created_at',
      order: 'desc',
    },
    loading: false,
    error: null,
  },

  getters: {
    isLoading: (state) => state.loading,
    getProducts: (state) => state.products,
    getFeaturedProducts: (state) => state.featuredProducts,
    getNewProducts: (state) => state.newProducts,
    getBestSellers: (state) => state.bestSellers,
    getCurrentProduct: (state) => state.currentProduct,
    getCategories: (state) => state.categories,
    getPagination: (state) => state.pagination,
    getFilters: (state) => state.filters,
    getError: (state) => state.error,
  },

  mutations: {
    SET_PRODUCTS(state, products) {
      state.products = products
    },
    SET_FEATURED_PRODUCTS(state, products) {
      state.featuredProducts = products
    },
    SET_NEW_PRODUCTS(state, products) {
      state.newProducts = products
    },
    SET_BEST_SELLERS(state, products) {
      state.bestSellers = products
    },
    SET_CURRENT_PRODUCT(state, product) {
      state.currentProduct = product
    },
    SET_CATEGORIES(state, categories) {
      state.categories = categories
    },
    SET_PAGINATION(state, pagination) {
      state.pagination = { ...state.pagination, ...pagination }
    },
    SET_FILTERS(state, filters) {
      state.filters = { ...state.filters, ...filters }
    },
    SET_LOADING(state, loading) {
      state.loading = loading
    },
    SET_ERROR(state, error) {
      state.error = error
    },
    RESET_FILTERS(state) {
      state.filters = {
        category_id: null,
        supplier_id: null,
        search: '',
        min_price: null,
        max_price: null,
        sort: 'created_at',
        order: 'desc',
      }
    },
  },

  actions: {
    /**
     * جلب المنتجات
     */
    async fetchProducts({ commit, state }, page = 1) {
      commit('SET_LOADING', true)
      commit('SET_ERROR', null)
      try {
        const params = { page, ...state.filters }
        const response = await productService.getProducts(params)
        commit('SET_PRODUCTS', response.data)
        commit('SET_PAGINATION', {
          currentPage: response.meta.current_page,
          lastPage: response.meta.last_page,
          total: response.meta.total,
        })
      } catch (error) {
        commit('SET_ERROR', error.response?.data?.message || 'خطأ في تحميل المنتجات')
      } finally {
        commit('SET_LOADING', false)
      }
    },

    /**
     * جلب تفاصيل منتج
     */
    async fetchProductDetail({ commit }, id) {
      commit('SET_LOADING', true)
      commit('SET_ERROR', null)
      try {
        const response = await productService.getProductDetail(id)
        commit('SET_CURRENT_PRODUCT', response.data)
      } catch (error) {
        commit('SET_ERROR', error.response?.data?.message || 'خطأ في تحميل المنتج')
      } finally {
        commit('SET_LOADING', false)
      }
    },

    /**
     * جلب المنتجات المميزة
     */
    async fetchFeaturedProducts({ commit }) {
      try {
        const response = await productService.getFeaturedProducts()
        commit('SET_FEATURED_PRODUCTS', response.data)
      } catch (error) {
        console.error('Error fetching featured products:', error)
      }
    },

    /**
     * جلب المنتجات الجديدة
     */
    async fetchNewProducts({ commit }) {
      try {
        const response = await productService.getNewProducts()
        commit('SET_NEW_PRODUCTS', response.data)
      } catch (error) {
        console.error('Error fetching new products:', error)
      }
    },

    /**
     * جلب الأكثر مبيعاً
     */
    async fetchBestSellers({ commit }) {
      try {
        const response = await productService.getBestSellers()
        commit('SET_BEST_SELLERS', response.data)
      } catch (error) {
        console.error('Error fetching best sellers:', error)
      }
    },

    /**
     * البحث
     */
    async searchProducts({ commit }, query) {
      commit('SET_LOADING', true)
      try {
        const response = await productService.searchProducts(query)
        commit('SET_PRODUCTS', response.data.products)
      } catch (error) {
        commit('SET_ERROR', error.response?.data?.message || 'خطأ في البحث')
      } finally {
        commit('SET_LOADING', false)
      }
    },

    /**
     * تحديث الفلاتر
     */
    updateFilters({ commit, dispatch }, filters) {
      commit('SET_FILTERS', filters)
      dispatch('fetchProducts')
    },

    /**
     * إعادة تعيين الفلاتر
     */
    resetFilters({ commit, dispatch }) {
      commit('RESET_FILTERS')
      dispatch('fetchProducts')
    },
  },
}
```

---

## 4. ملخص الأمثلة البرمجية

### 4.1 الملفات المشمولة
| الملف | التقنية | الوصف |
|-------|---------|-------|
| Product.php | Laravel | Model مع العلاقات |
| ProductController.php | Laravel | Controller كامل |
| CartController.php | Laravel | Controller السلة |
| OrderController.php | Laravel | Controller الطلبات |
| ApiService.kt | Kotlin | Retrofit Interface |
| ProductRepository.kt | Kotlin | Repository Pattern |
| HomeViewModel.kt | Kotlin | ViewModel |
| ProductDto.kt | Kotlin | Data Class |
| MyFirebaseMessagingService.kt | Kotlin | FCM Service |
| product.js | Vue.js | API Service |
| products.js | Vue.js | Vuex Store |

### 4.2 النمط المستخدم
- **Backend**: MVC مع Repository Pattern
- **Android**: MVVM مع Clean Architecture
- **Frontend**: Vuex + Service Layer
