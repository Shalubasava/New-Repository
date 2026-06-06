# JWT API Documentation - Postman Testing Guide

**Base URL:** `http://127.0.0.1:8000`

---

## How to Set Authorization Header in Postman

1. Go to **Headers** tab
2. Add key: `Authorization`
3. Add value: `Bearer <your_access_token>`

---

## 1. AUTHENTICATION APIS

### 1.1 Login (Get JWT Token)
```
POST {{base_url}}/api/login/
Content-Type: application/json

Body (raw JSON):
{
    "username": "admin",
    "password": "your_password"
}
```

**Success Response (200):**
```json
{
    "access": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...",
    "refresh": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9..."
}
```

---

### 1.2 Refresh Token (Get new access token)
```
POST {{base_url}}/api/refresh/
Content-Type: application/json

Body:
{
    "refresh": "paste_refresh_token_here"
}
```

**Success Response (200):**
```json
{
    "access": "new_access_token_here"
}
```

---

### 1.3 Test Authentication
```
GET {{base_url}}/api/protected/
Authorization: Bearer <access_token>
```

**Success Response (200):**
```json
{
    "message": "JWT Authentication successful!",
    "user": "admin",
    "user_id": 1,
    "email": "admin@example.com"
}
```

---

## 2. PRODUCT APIS

### 2.1 Get All Products (No Auth Required)
```
GET {{base_url}}/api/products/
```

**Response:**
```json
{
    "status": "success",
    "count": 2,
    "data": [
        {
            "id": 1,
            "name": "Laptop",
            "price": 50000,
            "description": "High performance laptop"
        }
    ]
}
```

---

### 2.2 Add Product (Admin Only)
```
POST {{base_url}}/api/products/add/
Authorization: Bearer <admin_access_token>
Content-Type: application/json

Body:
{
    "name": "iPhone 15",
    "price": 70000,
    "description": "Latest Apple iPhone"
}
```

**Success Response (201):**
```json
{
    "status": "success",
    "message": "Product added successfully!",
    "data": {
        "id": 3,
        "name": "iPhone 15",
        "price": 70000,
        "description": "Latest Apple iPhone"
    }
}
```

**Error Response (403 - Non-admin):**
```json
{
    "detail": "You do not have permission to perform this action."
}
```

---

### 2.3 Update Product (Admin Only)
```
PUT {{base_url}}/api/products/1/update/
Authorization: Bearer <admin_access_token>
Content-Type: application/json

Body:
{
    "name": "Updated Product Name",
    "price": 55000
}
```

**Success Response (200):**
```json
{
    "status": "success",
    "message": "Product updated successfully!",
    "data": {
        "id": 1,
        "name": "Updated Product Name",
        "price": 55000,
        "description": "High performance laptop"
    }
}
```

---

### 2.4 Delete Product (Admin Only)
```
DELETE {{base_url}}/api/products/1/delete/
Authorization: Bearer <admin_access_token>
```

**Success Response (200):**
```json
{
    "status": "success",
    "message": "Product deleted successfully!"
}
```

---

## 3. CART APIS

### 3.1 View My Cart
```
GET {{base_url}}/api/cart/
Authorization: Bearer <access_token>
```

**Response:**
```json
{
    "status": "success",
    "count": 2,
    "total": 120000,
    "data": [
        {
            "id": 1,
            "product": {
                "id": 1,
                "name": "Laptop",
                "price": 50000,
                "description": "High performance laptop"
            },
            "quantity": 1,
            "total_price": 50000,
            "added_at": "2024-01-15T10:30:00Z"
        }
    ]
}
```

---

### 3.2 Add to Cart
```
POST {{base_url}}/api/cart/add/
Authorization: Bearer <access_token>
Content-Type: application/json

Body:
{
    "product_id": 1,
    "quantity": 2
}
```

**Success Response (201):**
```json
{
    "status": "success",
    "message": "Added to cart successfully!",
    "cart_count": 3,
    "data": {
        "id": 3,
        "product": {...},
        "quantity": 2,
        "total_price": 100000
    }
}
```

---

### 3.3 Update Cart Quantity
```
PUT {{base_url}}/api/cart/1/update/
Authorization: Bearer <access_token>
Content-Type: application/json

Body:
{
    "quantity": 5
}
```

**Success Response (200):**
```json
{
    "status": "success",
    "message": "Quantity updated!",
    "data": {
        "id": 1,
        "quantity": 5,
        "total_price": 250000
    }
}
```

---

### 3.4 Remove from Cart
```
DELETE {{base_url}}/api/cart/1/remove/
Authorization: Bearer <access_token>
```

**Success Response (200):**
```json
{
    "status": "success",
    "message": "Item removed from cart!",
    "cart_count": 2
}
```

---

## 4. WISHLIST APIS

### 4.1 View My Wishlist
```
GET {{base_url}}/api/wishlist/
Authorization: Bearer <access_token>
```

**Response:**
```json
{
    "status": "success",
    "count": 2,
    "data": [
        {
            "id": 1,
            "product": {
                "id": 1,
                "name": "Laptop",
                "price": 50000,
                "description": "High performance laptop"
            },
            "added_at": "2024-01-15T10:30:00Z"
        }
    ]
}
```

---

### 4.2 Add to Wishlist
```
POST {{base_url}}/api/wishlist/add/
Authorization: Bearer <access_token>
Content-Type: application/json

Body:
{
    "product_id": 1
}
```

**Success Response (201):**
```json
{
    "status": "success",
    "message": "Added to wishlist!",
    "data": {...}
}
```

**Already Exists Response (200):**
```json
{
    "status": "success",
    "message": "Already in wishlist!",
    "data": {...}
}
```

---

### 4.3 Remove from Wishlist
```
DELETE {{base_url}}/api/wishlist/1/remove/
Authorization: Bearer <access_token>
```

**Success Response (200):**
```json
{
    "status": "success",
    "message": "Item removed from wishlist!"
}
```

---

## 5. ORDER APIS (USER)

### 5.1 View My Orders
```
GET {{base_url}}/api/orders/
Authorization: Bearer <access_token>
```

**Response:**
```json
{
    "status": "success",
    "count": 1,
    "data": [
        {
            "id": 1,
            "order_date": "2024-01-15T12:00:00Z",
            "total_amount": "100000.00",
            "status": "Pending",
            "tracking_id": null,
            "shipping_address": "123 Main St",
            "phone_number": "1234567890",
            "items": [
                {
                    "id": 1,
                    "product_name": "Laptop",
                    "quantity": 2,
                    "price": "50000.00",
                    "total_price": 100000
                }
            ]
        }
    ]
}
```

---

### 5.2 View Order Details
```
GET {{base_url}}/api/orders/1/
Authorization: Bearer <access_token>
```

**Response:**
```json
{
    "status": "success",
    "data": {
        "id": 1,
        "order_date": "2024-01-15T12:00:00Z",
        "total_amount": "100000.00",
        "status": "Pending",
        "items": [...]
    }
}
```

---

### 5.3 Create Order (from Cart)
```
POST {{base_url}}/api/orders/create/
Authorization: Bearer <access_token>
Content-Type: application/json

Body:
{
    "shipping_address": "123 Main Street, City, State",
    "phone_number": "9876543210"
}
```

**Success Response (201):**
```json
{
    "status": "success",
    "message": "Order placed successfully!",
    "data": {
        "id": 2,
        "total_amount": "100000.00",
        "status": "Pending",
        "items": [...]
    }
}
```

**Error Response - Empty Cart (400):**
```json
{
    "status": "error",
    "message": "Cart is empty!"
}
```

---

## 6. ADMIN ORDER APIS

### 6.1 View All Orders (Admin Only)
```
GET {{base_url}}/api/admin/orders/
Authorization: Bearer <admin_access_token>
```

**Response:**
```json
{
    "status": "success",
    "count": 10,
    "data": [...]
}
```

---

### 6.2 Update Order Status (Admin Only)
```
PUT {{base_url}}/api/admin/orders/1/update/
Authorization: Bearer <admin_access_token>
Content-Type: application/json

Body:
{
    "status": "Shipped",
    "tracking_id": "TRK123456",
    "tracking_details": "Package is on the way"
}
```

**Success Response (200):**
```json
{
    "status": "success",
    "message": "Order updated successfully!",
    "data": {
        "id": 1,
        "status": "Shipped",
        "tracking_id": "TRK123456",
        "tracking_details": "Package is on the way"
    }
}
```

**Available Status Values:**
- `Pending`
- `Processing`
- `Shipped`
- `Out for Delivery`
- `Delivered`
- `Cancelled`

---

## ERROR RESPONSES

### 401 Unauthorized
```json
{
    "detail": "Given token not valid for any token type",
    "code": "token_not_valid"
}
```

### 403 Forbidden
```json
{
    "detail": "You do not have permission to perform this action."
}
```

### 404 Not Found
```json
{
    "status": "error",
    "message": "Product not found"
}
```

### 400 Bad Request
```json
{
    "status": "error",
    "errors": {
        "price": ["This field is required."]
    }
}
```

---

## QUICK TEST FLOW

1. **Login as admin** → Get tokens
2. **Add product** → `/api/products/add/`
3. **Login as user** → Get tokens
4. **Add to cart** → `/api/cart/add/`
5. **View cart** → `/api/cart/`
6. **Create order** → `/api/orders/create/`
7. **View orders** → `/api/orders/`

---

## NOTES

- Access token expires in **60 minutes**
- Refresh token expires in **7 days**
- Use refresh token to get new access token without logging in again
- All cart/wishlist/order APIs require authentication
- Product management (add/update/delete) requires **admin** privileges
