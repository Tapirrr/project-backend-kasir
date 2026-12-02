# Sistem Backend Aplikasi Kasir (POS)

Backend sistem kasir menggunakan (Node.js, Express, TypeScript, MySQL2, Cloudinary, Multer).

## Endpoint API

### 1. Users & Hak Akses
- `POST /api/login`
- `POST /api/logout`
- `GET /api/me`
- `GET /api/users` 
- `GET /api/users/:id` 
- `POST /api/users`
- `PUT /api/users/:id` 
- `DELETE /api/users/:id` 

### 2. Kategori Produk
- `GET /api/categories`
- `GET /api/categories/:id`
- `POST /api/categories` 
- `PUT /api/categories/:id`
- `DELETE /api/categories/:id`

### 3. Produk & Gambar Cloudinary
- `GET /api/products`
- `GET /api/products/:id`
- `POST /api/products`
- `PUT /api/products/:id`
- `DELETE /api/products/:id` 
- `PATCH /api/products/:id/visibility` 
- `PATCH /api/products/:id/stock` 

### 4. Shift Kasir
- `POST /api/shifts/open` 
- `GET /api/shifts/current` 
- `POST /api/shifts/close` 
- `GET /api/shifts` 
- `GET /api/shifts/:id` 

### 5. Transaksi & Struk Digital
- `POST /api/orders` 
- `GET /api/orders` 
- `GET /api/orders/:id` 
- `PATCH /api/orders/:id/status` 
- `PATCH /api/orders/:id/payment` 
- `GET /api/orders/receipt/:token` 
