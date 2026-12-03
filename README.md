# FoodHub – Online Food Ordering and Restaurant Management Platform

# Project Overview
FoodHub allows customers to browse food items, search by category, manage a shopping cart, place orders and view order history. Administrators can manage food categories, menu items and customer orders.

# Key Features
- Customer registration, login and logout
- Food menu browsing, category filtering and search
- Session-based shopping cart
- Checkout with delivery address and phone validation
- Delivery fee calculation (৳60; free delivery on orders of ৳500 or more)
- Cash on Delivery, card and bKash demo payment options
- Customer order history and order details
- Admin dashboard, menu/category management and order-status updates
- Fetch API for live menu search and asynchronous cart updates

# 🏗️ Architecture

                         🌍 Client Browser (Desktop / Mobile)
                                      |
                         [ HTTP GET / POST / Fetch ]
                                      |
                                      v
                       🌐 PHP Web Server (Local / Apache)
                                      |
                                      v
                         public/index.php (Router)
                                      |
                 +--------------------+--------------------+
                 |                    |                    |
                 v                    v                    v
           [ Storefront ]       [ Cart & Orders ]      [ Admin Portal ]
          HomeController       CartController          AdminController
          MenuController      CheckoutController      AdminMenuController
                              OrderController          AdminCategoryController
                              AuthController           AdminOrderController
                 |                    |                    |
                 +--------------------+--------------------+
                                      |
                               [ Model Layer ]
                                      |
                  User | Category | MenuItem | Order
                                      |
                             [ PDO Database Layer ]
                                      |
                                      v
                              🗄️ MySQL Database
             users | categories | menu_items | orders
                         order_items | payments

# 🗄️Database Design
FoodHub uses six MySQL tables:
- users – customer and admin accounts
- categories – food categories
- menu_items – food details, prices and availability
- orders – customer order and delivery information
- order_items – items included in each order
- payments – payment method and status

# Technologies Used
- Backend: PHP 8
- Database: MySQL / MariaDB, PDO
- Frontend: HTML5, CSS3, JavaScript
- Communication: Fetch API and JSON
- Server: PHP development server / Apache (XAMPP)

# 🔐 Security
- PDO prepared statements against SQL injection
- Password hashing with password_hash() and password_verify()
- CSRF token validation
- Output escaping against XSS
- Secure session configuration
- Login throttling and role-based admin access
- Server-side validation of checkout details

# 🧪Testing
The project review confirms PHP syntax checks and JavaScript syntax validation. Functional checks should include login, menu search, cart operations, checkout, order history, admin access and CSRF validation. Full MySQL end-to-end testing should be verified on the target XAMPP setup.

# 📂 Project Structure
foodhub/
├── app/
│   ├── controllers/
│   ├── core/
│   ├── models/
│   ├── views/
│   └── bootstrap.php
├── config/
├── database/
│   ├── schema.sql
│   └── seed.sql
├── docs/
├── public/
│   ├── assets/
│   ├── index.php
│   ├── setup.php
│   └── diagnostic.php
├── start.bat
├── start.sh
└── README.md

# Limitations & Future Improvements
Card and bKash payments are simulations, not real transactions. Future improvements include real payment gateway integration, email/SMS notifications, customer reviews, sales reports and production HTTPS deployment.

# 🎓Academic Project Information
- Project Name: FoodHub – Online Food Ordering and Restaurant Management System
- Course: CIS324 – Web Engineering
- Project Type: Full-Stack Web Application
- Architecture: PHP MVC
- Database: MySQL

# 📜 Project Note
FoodHub is an academic web engineering project. The current implementation demonstrates online food ordering, order management and simulated payment workflows. It is not a live commercial payment platform; real payment gateway integration and production deployment configuration are future improvements.
