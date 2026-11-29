<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>REDWHITE FASHION - Cửa Hàng Thời Trang Online</title>
    <style>
        /* --- RESET & BASIC STYLES --- */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #f8f9fa;
            color: #333;
            line-height: 1.6;
        }

        a {
            text-decoration: none;
            color: inherit;
        }

        /* --- HEADER & NAVIGATION --- */
        header {
            background-color: #ffffff;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        .header-container {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 20px;
        }

        .logo {
            font-size: 24px;
            font-weight: 700;
            color: #d90429;
            letter-spacing: 1px;
        }

        .search-bar {
            display: flex;
            flex: 0 1 400px;
        }

        .search-bar input {
            width: 100%;
            padding: 8px 15px;
            border: 1px solid #ddd;
            border-radius: 4px 0 0 4px;
            outline: none;
        }

        .search-bar button {
            padding: 8px 15px;
            background-color: #d90429;
            color: white;
            border: none;
            border-radius: 0 4px 4px 0;
            cursor: pointer;
            transition: background 0.3s;
        }

        .search-bar button:hover {
            background-color: #ef233c;
        }

        .user-actions {
            display: flex;
            gap: 15px;
            align-items: center;
        }

        .btn-auth {
            padding: 6px 12px;
            border: 1px solid #d90429;
            border-radius: 4px;
            color: #d90429;
            font-weight: 600;
            font-size: 14px;
            transition: all 0.3s;
        }

        .btn-auth:hover {
            background-color: #d90429;
            color: white;
        }

        .cart-icon {
            position: relative;
            font-size: 20px;
            cursor: pointer;
        }

        .cart-badge {
            position: absolute;
            top: -8px;
            right: -10px;
            background-color: #d90429;
            color: white;
            font-size: 11px;
            font-weight: bold;
            padding: 2px 6px;
            border-radius: 50%;
        }

        /* --- NAVBAR MENU --- */
        nav {
            background-color: #d90429;
        }

        .nav-links {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            list-style: none;
            padding: 0 20px;
        }

        .nav-links li a {
            display: block;
            padding: 12px 20px;
            color: white;
            font-weight: 600;
            font-size: 15px;
            transition: background 0.3s;
        }

        .nav-links li a:hover {
            background-color: #ef233c;
        }

        /* --- BANNER HERO --- */
        .hero-banner {
            background: linear-gradient(rgba(0,0,0,0.4), rgba(0,0,0,0.4)), url('https://images.unsplash.com/photo-1441986300917-64674bd600d8?auto=format&fit=crop&w=1200&q=80');
            background-size: cover;
            background-position: center;
            height: 350px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            color: white;
            text-align: center;
            padding: 0 20px;
        }

        .hero-banner h1 {
            font-size: 38px;
            margin-bottom: 10px;
            text-transform: uppercase;
        }

        .hero-banner p {
            font-size: 18px;
            margin-bottom: 20px;
        }

        .btn-shop-now {
            padding: 10px 25px;
            background-color: #ffffff;
            color: #d90429;
            font-weight: bold;
            border-radius: 25px;
            transition: transform 0.2s, background 0.3s;
        }

        .btn-shop-now:hover {
            transform: scale(1.05);
            background-color: #f8f9fa;
        }

        /* --- PRODUCT SECTION --- */
        .main-container {
            max-width: 1200px;
            margin: 40px auto;
            padding: 0 20px;
        }

        .section-title {
            text-align: center;
            font-size: 26px;
            margin-bottom: 30px;
            position: relative;
            color: #2b2d42;
        }

        .section-title::after {
            content: '';
            width: 60px;
            height: 3px;
            background-color: #d90429;
            display: block;
            margin: 8px auto 0;
            border-radius: 2px;
        }

        .product-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
            gap: 25px;
        }

        .product-card {
            background: white;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 4px 12px rgba(0,0,0,0.05);
            transition: transform 0.3s, box-shadow 0.3s;
            display: flex;
            flex-direction: column;
        }

        .product-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 20px rgba(0,0,0,0.12);
        }

        .product-img {
            width: 100%;
            height: 280px;
            object-fit: cover;
        }

        .product-info {
            padding: 15px;
            display: flex;
            flex-direction: column;
            flex-grow: 1;
        }

        .product-title {
            font-size: 15px;
            font-weight: 600;
            margin-bottom: 6px;
            color: #2b2d42;
        }

        .product-desc {
            font-size: 13px;
            color: #6c757d;
            margin-bottom: 12px;
            flex-grow: 1;
        }

        .product-price {
            font-size: 17px;
            font-weight: 700;
            color: #d90429;
            margin-bottom: 12px;
        }

        .product-actions {
            display: flex;
            gap: 8px;
        }

        .btn-add-cart, .btn-buy {
            flex: 1;
            padding: 8px 0;
            border: none;
            border-radius: 4px;
            font-weight: 600;
            font-size: 13px;
            cursor: pointer;
            transition: background 0.3s;
        }

        .btn-add-cart {
            background-color: #edf2f4;
            color: #2b2d42;
        }

        .btn-add-cart:hover {
            background-color: #8d99ae;
            color: white;
        }

        .btn-buy {
            background-color: #d90429;
            color: white;
        }

        .btn-buy:hover {
            background-color: #ef233c;
        }

        /* --- FOOTER --- */
        footer {
            background-color: #2b2d42;
            color: white;
            padding: 40px 0 20px;
            margin-top: 60px;
        }

        .footer-container {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 30px;
            padding: 0 20px;
        }

        .footer-col h4 {
            font-size: 18px;
            margin-bottom: 15px;
            color: #edf2f4;
        }

        .footer-col p, .footer-col li {
            font-size: 14px;
            color: #8d99ae;
            margin-bottom: 8px;
            list-style: none;
        }

        .footer-bottom {
            text-align: center;
            border-top: 1px solid #3d405b;
            padding-top: 20px;
            margin-top: 30px;
            font-size: 13px;
            color: #8d99ae;
        }

        /* --- RESPONSIVE MOBILE --- */
        @media (max-width: 768px) {
            .header-container {
                flex-direction: column;
                gap: 15px;
            }

            .search-bar {
                width: 100%;
            }

            .nav-links {
                justify-content: center;
                flex-wrap: wrap;
            }

            .hero-banner h1 {
                font-size: 26px;
            }
        }
    </style>
</head>
<body>

    <!-- HEADER -->
    <header>
        <div class="header-container">
            <div class="logo">REDWHITE FASHION</div>
            <div class="search-bar">
                <input type="text" placeholder="Tìm kiếm trang phục, áo quần...">
                <button>Tìm kiếm</button>
            </div>
            <div class="user-actions">
                <a href="#" class="btn-auth">Đăng Nhập</a>
                <a href="#" class="btn-auth">Đăng Ký</a>
                <div class="cart-icon" title="Giỏ hàng">
                    🛒 <span class="cart-badge">30</span>
                </div>
            </div>
        </div>
    </header>

    <!-- MENU ĐIỀU HƯỚNG -->
    <nav>
        <ul class="nav-links">
            <li><a href="#">Trang Chủ</a></li>
            <li><a href="#">Thời Trang Nam</a></li>
            <li><a href="#">Thời Trang Nữ</a></li>
            <li><a href="#">Áo Khoác & Blazer</a></li>
            <li><a href="#">Đầm & Váy</a></li>
            <li><a href="#">Giảm Giá Hot</a></li>
        </ul>
    </nav>

    <!-- HERO BANNER -->
    <section class="hero-banner">
        <h1>Bộ Sưu Tập Thời Trang 2026</h1>
        <p>Hơn 30 mẫu trang phục mới nhất - Phong cách hiện đại & Sang trọng</p>
        <a href="#products" class="btn-shop-now">Khám Phá Ngay</a>
    </section>

    <!-- DANH SÁCH 30 SẢN PHẨM -->
    <main class="main-container" id="products">
        <h2 class="section-title">Bộ Sưu Tập 30 Sản Phẩm Nổi Bật</h2>
        
        <div class="product-grid">
            <!-- Sản phẩm 1 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1521572267360-ee0c2909d518?auto=format&fit=crop&w=500&q=80" alt="Áo thun nam" class="product-img">
                <div class="product-info">
                    <div class="product-title">Áo Thun Cotton Basic Nam</div>
                    <div class="product-desc">Thấm hút mồ hôi tốt, co giãn 4 chiều.</div>
                    <div class="product-price">199.000đ</div>
                    <div class="product-actions">
                        <button class="btn-add-cart">Thêm giỏ</button>
                        <button class="btn-buy">Mua ngay</button>
                    </div>
                </div>
            </div>

            <!-- Sản phẩm 2 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1618354691373-d851c5c3a990?auto=format&fit=crop&w=500&q=80" alt="Áo polo nam" class="product-img">
                <div class="product-info">
                    <div class="product-title">Áo Polo Nam Cổ Bẻ</div>
                    <div class="product-desc">Phong cách thể thao, chất vải cá sấu cao cấp.</div>
                    <div class="product-price">280.000đ</div>
                    <div class="product-actions">
                        <button class="btn-add-cart">Thêm giỏ</button>
                        <button class="btn-buy">Mua ngay</button>
                    </div>
                </div>
            </div>

            <!-- Sản phẩm 3 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1598033129183-c4f50c736f10?auto=format&fit=crop&w=500&q=80" alt="Áo sơ mi trắng" class="product-img">
                <div class="product-info">
                    <div class="product-title">Áo Sơ Mi Trắng Công Sở</div>
                    <div class="product-desc">Vải lụa chống nhăn, tay dài lịch lãm.</div>
                    <div class="product-price">350.000đ</div>
                    <div class="product-actions">
                        <button class="btn-add-cart">Thêm giỏ</button>
                        <button class="btn-buy">Mua ngay</button>
                    </div>
                </div>
            </div>

            <!-- Sản phẩm 4 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1541099649105-f69ad21f3246?auto=format&fit=crop&w=500&q=80" alt="Quần jeans nam" class="product-img">
                <div class="product-info">
                    <div class="product-title">Quần Jeans Slimfit Đen</div>
                    <div class="product-desc">Denim co giãn tốt, bền màu theo thời gian.</div>
                    <div class="product-price">420.000đ</div>
                    <div class="product-actions">
                        <button class="btn-add-cart">Thêm giỏ</button>
                        <button class="btn-buy">Mua ngay</button>
                    </div>
                </div>
            </div>

            <!-- Sản phẩm 5 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1591047139829-d91aecb6caea?auto=format&fit=crop&w=500&q=80" alt="Áo khoác bomber" class="product-img">
                <div class="product-info">
                    <div class="product-title">Áo Khoác Bomber Unisex</div>
                    <div class="product-desc">Chất liệu dù 2 lớp chống gió, giữ ấm tốt.</div>
                    <div class="product-price">490.000đ</div>
                    <div class="product-actions">
                        <button class="btn-add-cart">Thêm giỏ</button>
                        <button class="btn-buy">Mua ngay</button>
                    </div>
                </div>
            </div>

            <!-- Sản phẩm 6 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1576995853123-5a10305d93c0?auto=format&fit=crop&w=500&q=80" alt="Áo khoác denim" class="product-img">
                <div class="product-info">
                    <div class="product-title">Áo Khoác Jeans Vintage</div>
                    <div class="product-desc">Phong cách bụi bặm, đường may chắc chắn.</div>
                    <div class="product-price">550.000đ</div>
                    <div class="product-actions">
                        <button class="btn-add-cart">Thêm giỏ</button>
                        <button class="btn-buy">Mua ngay</button>
                    </div>
                </div>
            </div>

            <!-- Sản phẩm 7 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1556905055-8f358a7a47b2?auto=format&fit=crop&w=500&q=80" alt="Áo hoodie" class="product-img">
                <div class="product-info">
                    <div class="product-title">Áo Hoodie Nỉ Phom Rộng</div>
                    <div class="product-desc">Vải nỉ bông dày dặn, có nón phong cách.</div>
                    <div class="product-price">360.000đ</div>
                    <div class="product-actions">
                        <button class="btn-add-cart">Thêm giỏ</button>
                        <button class="btn-buy">Mua ngay</button>
                    </div>
                </div>
            </div>

            <!-- Sản phẩm 8 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1583743814966-8936f5b7be1a?auto=format&fit=crop&w=500&q=80" alt="Áo thun đen nữ" class="product-img">
                <div class="product-info">
                    <div class="product-title">Áo Thun Đen Nữ Minimalist</div>
                    <div class="product-desc">Thiết kế tối giản, dễ phối cùng chân váy.</div>
                    <div class="product-price">180.000đ</div>
                    <div class="product-actions">
                        <button class="btn-add-cart">Thêm giỏ</button>
                        <button class="btn-buy">Mua ngay</button>
                    </div>
                </div>
            </div>

            <!-- Sản phẩm 9 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1539109136881-3be0616acf4b?auto=format&fit=crop&w=500&q=80" alt="Áo blazer nữ" class="product-img">
                <div class="product-info">
                    <div class="product-title">Áo Blazer Nữ Hàn Quốc</div>
                    <div class="product-desc">Phom dáng chuẩn, phù hợp công sở và đi chơi.</div>
                    <div class="product-price">620.000đ</div>
                    <div class="product-actions">
                        <button class="btn-add-cart">Thêm giỏ</button>
                        <button class="btn-buy">Mua ngay</button>
                    </div>
                </div>
            </div>

            <!-- Sản phẩm 10 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1515886657613-9f3515b0c78f?auto=format&fit=crop&w=500&q=80" alt="Váy múa/thời trang" class="product-img">
                <div class="product-info">
                    <div class="product-title">Đầm Dạo Phố Mùa Hè</div>
                    <div class="product-desc">Chất liệu voan nhẹ nhàng, thoáng mát.</div>
                    <div class="product-price">390.000đ</div>
                    <div class="product-actions">
                        <button class="btn-add-cart">Thêm giỏ</button>
                        <button class="btn-buy">Mua ngay</button>
                    </div>
                </div>
            </div>

            <!-- Sản phẩm 11 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1572804013309-59a88b7e92f1?auto=format&fit=crop&w=500&q=80" alt="Đầm dạ hội" class="product-img">
                <div class="product-info">
                    <div class="product-title">Đầm Dự Tiệc Sang Trọng</div>
                    <div class="product-desc">Thiết kế ôm dáng tôn vinh đường cong.</div>
                    <div class="product-price">750.000đ</div>
                    <div class="product-actions">
                        <button class="btn-add-cart">Thêm giỏ</button>
                        <button class="btn-buy">Mua ngay</button>
                    </div>
                </div>
            </div>

            <!-- Sản phẩm 12 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1509631179647-0177331693ae?auto=format&fit=crop&w=500&q=80" alt="Thời trang cao cấp" class="product-img">
                <div class="product-info">
                    <div class="product-title">Áo Len Cổ Lọ Thu Đông</div>
                    <div class="product-desc">Vải len dệt kim mềm mại, không gây ngứa.</div>
                    <div class="product-price">450.000đ</div>
                    <div class="product-actions">
                        <button class="btn-add-cart">Thêm giỏ</button>
                        <button class="btn-buy">Mua ngay</button>
                    </div>
                </div>
            </div>

            <!-- Sản phẩm 13 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1434389677669-e08b4cac3105?auto=format&fit=crop&w=500&q=80" alt="Áo cardigan" class="product-img">
                <div class="product-info">
                    <div class="product-title">Áo Khoác Cardigan Nữ</div>
                    <div class="product-desc">Phong cách nhẹ nhàng, màu sắc pastel.</div>
                    <div class="product-price">320.000đ</div>
                    <div class="product-actions">
                        <button class="btn-add-cart">Thêm giỏ</button>
                        <button class="btn-buy">Mua ngay</button>
                    </div>
                </div>
            </div>

            <!-- Sản phẩm 14 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1562157873-818bc0726f68?auto=format&fit=crop&w=500&q=80" alt="Áo thun hoa văn" class="product-img">
                <div class="product-info">
                    <div class="product-title">Áo Sơ Mi Họa Tiết Caro</div>
                    <div class="product-desc">Vải thô đũi mát mẻ, phom unisex rộng rãi.</div>
                    <div class="product-price">290.000đ</div>
                    <div class="product-actions">
                        <button class="btn-add-cart">Thêm giỏ</button>
                        <button class="btn-buy">Mua ngay</button>
                    </div>
                </div>
            </div>

            <!-- Sản phẩm 15 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1582552938357-32b906df40cb?auto=format&fit=crop&w=500&q=80" alt="Quần jeans ống rộng" class="product-img">
                <div class="product-info">
                    <div class="product-title">Quần Jeans Nữ Ống Rộng</div>
                    <div class="product-desc">Lưng cao hách dáng, phong cách Y2K.</div>
                    <div class="product-price">380.000đ</div>
                    <div class="product-actions">
                        <button class="btn-add-cart">Thêm giỏ</button>
                        <button class="btn-buy">Mua ngay</button>
                    </div>
                </div>
            </div>

            <!-- Sản phẩm 16 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1578587018452-892bacefd3f2?auto=format&fit=crop&w=500&q=80" alt="Váy hoa nhí" class="product-img">
                <div class="product-info">
                    <div class="product-title">Váy Hoa Nhí Vintage</div>
                    <div class="product-desc">Họa tiết xinh xắn, chất lụa tơ tằm mềm mại.</div>
                    <div class="product-price">410.000đ</div>
                    <div class="product-actions">
                        <button class="btn-add-cart">Thêm giỏ</button>
                        <button class="btn-buy">Mua ngay</button>
                    </div>
                </div>
            </div>

            <!-- Sản phẩm 17 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1604176354204-9268737828e4?auto=format&fit=crop&w=500&q=80" alt="Quần kaki nam" class="product-img">
                <div class="product-info">
                    <div class="product-title">Quần Kaki Nam Tối Màu</div>
                    <div class="product-desc">Phom đứng thanh lịch, co giãn nhẹ.</div>
                    <div class="product-price">399.000đ</div>
                    <div class="product-actions">
                        <button class="btn-add-cart">Thêm giỏ</button>
                        <button class="btn-buy">Mua ngay</button>
                    </div>
                </div>
            </div>

            <!-- Sản phẩm 18 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1503342217505-b0a15ec3261c?auto=format&fit=crop&w=500&q=80" alt="Áo thun streetwear" class="product-img">
                <div class="product-info">
                    <div class="product-title">Áo Thun Streetwear Oversize</div>
                    <div class="product-desc">In hình cá tính, phom rộng tay lỡ.</div>
                    <div class="product-price">250.000đ</div>
                    <div class="product-actions">
                        <button class="btn-add-cart">Thêm giỏ</button>
                        <button class="btn-buy">Mua ngay</button>
                    </div>
                </div>
            </div>

            <!-- Sản phẩm 19 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1548883354-7622d03aca27?auto=format&fit=crop&w=500&q=80" alt="Áo nỉ sweater" class="product-img">
                <div class="product-info">
                    <div class="product-title">Áo Sweater Nỉ Cổ Tròn</div>
                    <div class="product-desc">Vải nỉ chân cua, giặt không xù lông.</div>
                    <div class="product-price">310.000đ</div>
                    <div class="product-actions">
                        <button class="btn-add-cart">Thêm giỏ</button>
                        <button class="btn-buy">Mua ngay</button>
                    </div>
                </div>
            </div>

            <!-- Sản phẩm 20 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1584370848010-d7fe6bc767ec?auto=format&fit=crop&w=500&q=80" alt="Bộ đồ thể thao" class="product-img">
                <div class="product-info">
                    <div class="product-title">Bộ Đồ Thể Thao Nam</div>
                    <div class="product-desc">Co giãn linh hoạt, thích hợp tập gym & chạy bộ.</div>
                    <div class="product-price">480.000đ</div>
                    <div class="product-actions">
                        <button class="btn-add-cart">Thêm giỏ</button>
                        <button class="btn-buy">Mua ngay</button>
                    </div>
                </div>
            </div>

            <!-- Sản phẩm 21 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1596755094514-f87e34085b2c?auto=format&fit=crop&w=500&q=80" alt="Áo sơ mi họa tiết" class="product-img">
                <div class="product-info">
                    <div class="product-title">Áo Sơ Mi Đi Biển Tropic</div>
                    <div class="product-desc">Họa tiết nhiệt đới rực rỡ, vải xô mát mẻ.</div>
                    <div class="product-price">260.000đ</div>
                    <div class="product-actions">
                        <button class="btn-add-cart">Thêm giỏ</button>
                        <button class="btn-buy">Mua ngay</button>
                    </div>
                </div>
            </div>

            <!-- Sản phẩm 22 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1551488831-00ddcb6c6bd3?auto=format&fit=crop&w=500&q=80" alt="Áo măng tô" class="product-img">
                <div class="product-info">
                    <div class="product-title">Áo Khoác Măng Tô Dạ</div>
                    <div class="product-desc">Dáng dài Hàn Quốc, tôn vẻ thanh lịch.</div>
                    <div class="product-price">890.000đ</div>
                    <div class="product-actions">
                        <button class="btn-add-cart">Thêm giỏ</button>
                        <button class="btn-buy">Mua ngay</button>
                    </div>
                </div>
            </div>

            <!-- Sản phẩm 23 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1516762689617-e1cffcef479d?auto=format&fit=crop&w=500&q=80" alt="Bộ trang phục nữ" class="product-img">
                <div class="product-info">
                    <div class="product-title">Set Bộ Công Sở Nữ</div>
                    <div class="product-desc">Áo kèm chân váy đồng bộ sang trọng.</div>
                    <div class="product-price">680.000đ</div>
                    <div class="product-actions">
                        <button class="btn-add-cart">Thêm giỏ</button>
                        <button class="btn-buy">Mua ngay</button>
                    </div>
                </div>
            </div>

            <!-- Sản phẩm 24 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1503341455253-b2e723bb3dbb?auto=format&fit=crop&w=500&q=80" alt="Áo phông xám" class="product-img">
                <div class="product-info">
                    <div class="product-title">Áo Phông Xám Melange</div>
                    <div class="product-desc">Chất vải mềm mịn, không bai dão sau giặt.</div>
                    <div class="product-price">210.000đ</div>
                    <div class="product-actions">
                        <button class="btn-add-cart">Thêm giỏ</button>
                        <button class="btn-buy">Mua ngay</button>
                    </div>
                </div>
            </div>

            <!-- Sản phẩm 25 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1529139574466-a303027c1d8b?auto=format&fit=crop&w=500&q=80" alt="Trang phục cá tính" class="product-img">
                <div class="product-info">
                    <div class="product-title">Chân Váy Xòe Xếp Ply</div>
                    <div class="product-desc">Chất vải tuyết mưa cao cấp, dáng chuẩn.</div>
                    <div class="product-price">270.000đ</div>
                    <div class="product-actions">
                        <button class="btn-add-cart">Thêm giỏ</button>
                        <button class="btn-buy">Mua ngay</button>
                    </div>
                </div>
            </div>

            <!-- Sản phẩm 26 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1602810318383-e386cc2a3ccf?auto=format&fit=crop&w=500&q=80" alt="Áo sơ mi oxford" class="product-img">
                <div class="product-info">
                    <div class="product-title">Áo Sơ Mi Oxford Xanh Biển</div>
                    <div class="product-desc">Vải Oxford dày dặn, đứng phom nam tính.</div>
                    <div class="product-price">370.000đ</div>
                    <div class="product-actions">
                        <button class="btn-add-cart">Thêm giỏ</button>
                        <button class="btn-buy">Mua ngay</button>
                    </div>
                </div>
            </div>

            <!-- Sản phẩm 27 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1552374196-1ab2a1c593e8?auto=format&fit=crop&w=500&q=80" alt="Suit vest nam" class="product-img">
                <div class="product-info">
                    <div class="product-title">Bộ Suit Vest Nam Cao Cấp</div>
                    <div class="product-desc">Cắt may tinh tế, may 2 lớp cao cấp.</div>
                    <div class="product-price">1.250.000đ</div>
                    <div class="product-actions">
                        <button class="btn-add-cart">Thêm giỏ</button>
                        <button class="btn-buy">Mua ngay</button>
                    </div>
                </div>
            </div>

            <!-- Sản phẩm 28 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1496747611176-843222e1e57c?auto=format&fit=crop&w=500&q=80" alt="Váy maxi" class="product-img">
                <div class="product-info">
                    <div class="product-title">Đầm Maxi Đi Biển Nữ</div>
                    <div class="product-desc">Thướt tha nữ tính, phù hợp chụp ảnh du lịch.</div>
                    <div class="product-price">430.000đ</div>
                    <div class="product-actions">
                        <button class="btn-add-cart">Thêm giỏ</button>
                        <button class="btn-buy">Mua ngay</button>
                    </div>
                </div>
            </div>

            <!-- Sản phẩm 29 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1508427953056-b00b8d78ebf5?auto=format&fit=crop&w=500&q=80" alt="Áo ba lỗ thể thao" class="product-img">
                <div class="product-info">
                    <div class="product-title">Áo Ba Lỗ Thể Thao Tanktop</div>
                    <div class="product-desc">Chất liệu thun lạnh, thoáng khí tối đa.</div>
                    <div class="product-price">150.000đ</div>
                    <div class="product-actions">
                        <button class="btn-add-cart">Thêm giỏ</button>
                        <button class="btn-buy">Mua ngay</button>
                    </div>
                </div>
            </div>

            <!-- Sản phẩm 30 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1506629082955-511b1aa562c8?auto=format&fit=crop&w=500&q=80" alt="Quần jogger" class="product-img">
                <div class="product-info">
                    <div class="product-title">Quần Jogger Thể Thao Nỉ</div>
                    <div class="product-desc">Bo chân năng động, túi khóa kéo tiện lợi.</div>
                    <div class="product-price">330.000đ</div>
                    <div class="product-actions">
                        <button class="btn-add-cart">Thêm giỏ</button>
                        <button class="btn-buy">Mua ngay</button>
                    </div>
                </div>
            </div>
        </div>
    </main>

    <!-- FOOTER -->
    <footer>
        <div class="footer-container">
            <div class="footer-col">
                <h4>REDWHITE FASHION</h4>
                <p>Thương hiệu thời trang ứng dụng dành cho giới trẻ năng động.</p>
                <p>Địa chỉ: Đường Nguyễn Viết Xuân, TP. Vinh, Nghệ An</p>
            </div>
            <div class="footer-col">
                <h4>Hỗ Trợ Khách Hàng</h4>
                <ul>
                    <li><a href="#">Hướng dẫn mua hàng</a></li>
                    <li><a href="#">Chính sách đổi trả 30 ngày</a></li>
                    <li><a href="#">Chính sách bảo mật</a></li>
                </ul>
            </div>
            <div class="footer-col">
                <h4>Liên Hệ</h4>
                <p>Hotline: 0987.654.321</p>
                <p>Email: hotro@redwhitefashion.com</p>
            </div>
        </div>
        <div class="footer-bottom">
            &copy; 2026 REDWHITE FASHION. Tất cả quyền được bảo lưu.
        </div>
    </footer>

</body>
</html>
