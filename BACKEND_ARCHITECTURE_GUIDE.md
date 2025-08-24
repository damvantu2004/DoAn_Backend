# 🏗️ **FUNPLAY BACKEND - HƯỚNG DẪN KIẾN TRÚC TOÀN DIỆN**

## 📋 **MỤC LỤC**

1. [Tổng quan hệ thống](#-tổng-quan-hệ-thống)
2. [Kiến trúc Backend](#-kiến-trúc-backend)
3. [Node.js API Gateway](#-nodejs-api-gateway)
4. [Python Microservices](#-python-microservices)
5. [Database Schema](#️-database-schema)
6. [Authentication System](#-authentication-system)
7. [API Endpoints](#-api-endpoints)
8. [Workflow tổng thể](#-workflow-tổng-thể)
9. [Setup và Deployment](#-setup-và-deployment)

---

## 🌟 **TỔNG QUAN HỆ THỐNG**

Funplay Backend được thiết kế theo kiến trúc **Microservices** với:
- **Node.js API Gateway** làm trung tâm xử lý request
- **5 Python Microservices** chuyên biệt cho từng chức năng
- **MySQL Database** lưu trữ dữ liệu
- **JWT Authentication** bảo mật

### **🎯 Mục tiêu:**
- Thu thập và phân tích dữ liệu từ Facebook
- Cung cấp API cho ứng dụng mobile Flutter
- Hỗ trợ admin panel quản lý dữ liệu
- Phân tích sentiment và gắn vị trí địa lý

---

## 🏛️ **KIẾN TRÚC BACKEND**

```mermaid
graph TB
    subgraph "🌐 Client Layer"
        A[📱 Flutter Mobile App]
        B[💻 React Admin Panel]
    end
    
    subgraph "🔄 API Gateway Layer"
        C[🚀 Node.js Express Server<br/>Port: 8085]
    end
    
    subgraph "🐍 Microservices Layer"
        D[🕷️ Crawl Module<br/>Port: 5010]
        E[🧹 Preprocess Module<br/>Port: 5015] 
        F[🏷️ Tag Data Module<br/>Port: 5030]
        G[📍 Position Module<br/>Port: 5025]
        H[🤖 Recommendation Module<br/>Port: 5020]
    end
    
    subgraph "🗄️ Data Layer"
        I[(🗃️ MySQL Database<br/>funplay)]
    end
    
    A -.->|REST API| C
    B -.->|REST API| C
    C -->|/auth, /post, /search| I
    B -->|Data Pipeline| D
    B -->|Data Pipeline| E
    B -->|Data Pipeline| F
    B -->|Data Pipeline| G
    A -->|Recommendations| H
    
    D -->|Store Posts| I
    E -->|Clean Data| I
    F -->|AI Analysis| I
    G -->|Location Tags| I
    H -->|Read Data| I
    
    style C fill:#4CAF50,stroke:#333,color:#fff
    style D fill:#FF9800,stroke:#333,color:#fff
    style F fill:#9C27B0,stroke:#333,color:#fff
```

---

## 🚀 **NODE.JS API GATEWAY**

### **📁 Cấu trúc thư mục:**
```
backend/
├── index.js              # Entry point chính
├── config/
│   └── db.js             # Cấu hình MySQL connection pool
├── models/
│   ├── user.js           # User data operations
│   ├── post.js           # Post data operations
│   ├── comment.js        # Comment operations
│   ├── favorite.js       # User favorites
│   └── token.js          # JWT refresh tokens
├── controllers/
│   ├── authController.js # Authentication logic
│   ├── postController.js # Post business logic
│   ├── searchController.js # Search functionality
│   ├── favoriteController.js # Favorites management
│   └── profileController.js # User profile
├── routes/
│   ├── index.js          # Routes aggregation
│   ├── authRoutes.js     # Auth endpoints
│   ├── postRoutes.js     # Post endpoints
│   ├── searchRoutes.js   # Search endpoints
│   ├── favoriteRoutes.js # Favorite endpoints
│   └── profileRoutes.js  # Profile endpoints
├── middleware/
│   └── authMiddleware.js # JWT verification
└── utils/
    └── validator.js      # Input validation
```

### **🔧 Entry Point (index.js):**
```javascript
require('dotenv').config();
const express = require('express');
const cors = require('cors');
const routes = require('./routes');

const app = express();

// Middleware setup
app.use(cors());
app.use(express.json());
app.use(express.urlencoded({ extended: true }));

// Routes mounting
app.use('/api', routes);

// Health check
app.get('/health', (req, res) => {
  res.status(200).json({ status: 'OK' });
});

// Error handling
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).json({
    success: false,
    message: 'Something broke!'
  });
});

// Server start
const PORT = process.env.PORT || 5000;
app.listen(PORT, () => {
  console.log(`Server is running on port ${PORT}`);
});
```

### **💾 Database Connection (config/db.js):**
```javascript
const mysql = require('mysql2/promise');
require('dotenv').config();

const pool = mysql.createPool({
    host: process.env.DB_HOST || 'localhost',
    user: process.env.DB_USER || 'root', 
    password: process.env.DB_PASSWORD || '',
    database: process.env.DB_NAME || 'funplay',
    waitForConnections: true,
    connectionLimit: 10,
    queueLimit: 0
});

module.exports = pool;
```

### **📊 User Model (models/user.js):**
```javascript
const pool = require('../config/db');
const bcrypt = require('bcrypt');

class User {
  // Tìm user theo email hoặc ID
  static async findOne(condition) {
    try {
      let query, params;
      
      if (condition.email) {
        query = 'SELECT * FROM users WHERE email = ? LIMIT 1';
        params = [condition.email]; 
      } else if (condition.id) {
        query = 'SELECT * FROM users WHERE id = ? LIMIT 1';
        params = [condition.id];
      } else {
        return null;
      }
      
      const [rows] = await pool.execute(query, params);
      return rows.length ? rows[0] : null;
    } catch (error) {
      console.error('Error finding user:', error);
      throw error;
    }
  }
  
  // Tạo user mới
  static async create(userData) {
    try {
      const hashedPassword = await bcrypt.hash(userData.password, 10);
      
      const query = `
        INSERT INTO users (email, name_account, password, date_of_birth, address) 
        VALUES (?, ?, ?, ?, ?)
      `;
      
      const [result] = await pool.execute(query, [
        userData.email,
        userData.name_account,
        hashedPassword,
        userData.date_of_birth,
        userData.address
      ]);
      
      if (result.insertId) {
        return {
          _id: result.insertId,
          ...userData,
          password: undefined
        };
      }
      return null;
    } catch (error) {
      console.error('Error creating user:', error);
      throw error;
    }
  }
  
  // So sánh password
  static async comparePassword(user, candidatePassword) {
    return await bcrypt.compare(candidatePassword, user.password);
  }
}

module.exports = User;
```

### **📝 Post Model (models/post.js):**
```javascript
const pool = require('../config/db');

class Post {
    // Tìm kiếm posts theo từ khóa
    static async searchByWord(search) {
        try {
            if (!search) return [];

            const searchTerm = search.trim();
            
            // Tìm trong posts, comments, sub_comments
            const postQuery = 'SELECT * FROM posts WHERE message REGEXP ?';
            const [posts] = await pool.execute(postQuery, [`[[:<:]]${searchTerm}[[:>:]]`]);

            const commentQuery = 'SELECT * FROM comments WHERE message REGEXP ?';
            const [comments] = await pool.execute(commentQuery, [`[[:<:]]${searchTerm}[[:>:]]`]);

            const subCommentQuery = 'SELECT * FROM sub_comments WHERE message REGEXP ?';
            const [subComments] = await pool.execute(subCommentQuery, [`[[:<:]]${searchTerm}[[:>:]]`]);

            return {
                posts,
                comments,
                subComments,
                totalResults: posts.length + comments.length + subComments.length
            };
        } catch (error) {
            console.error('Error finding result match search word: ', error);
            throw error;
        }
    }
    
    // Lấy chi tiết post theo ID
    static async getDetailByPostId(post_id) {
        try {
            if (!post_id) return [];

            const getPostQuery = "SELECT * FROM posts WHERE id = ?";
            const [posts] = await pool.execute(getPostQuery, [post_id]);

            for (let i = 0; i < posts.length; i++) {
                const post = posts[i];

                // Lấy images, comments, sub_comments đầy đủ
                const [images] = await pool.execute('SELECT * FROM post_images WHERE post_id = ?', [post.id]);
                const [sub_images] = await pool.execute('SELECT * FROM sub_post_images WHERE post_id = ?', [post.id]);
                const [comments] = await pool.execute('SELECT * FROM comments WHERE post_id = ?', [post.id]);
                
                post.images = images;
                post.sub_images = sub_images;
                post.comments = comments;

                // Lấy sub-comments cho mỗi comment
                for (let j = 0; j < comments.length; j++) {
                    const comment = comments[j];
                    const [sub_comments] = await pool.execute('SELECT * FROM sub_comments WHERE parent_comment_id = ?', [comment.id]);
                    comment.sub_comments = sub_comments;
                }
            }

            return posts;
        } catch (error) {
            console.error('Error getting data: ', error);
            throw error;
        }
    }
    
    // Lấy tất cả posts với pagination
    static async getAllPost(limit = 10, page = 1) {
        try {
            const offset = (page - 1) * limit;
            const getPostQuery = `SELECT * FROM posts LIMIT ? OFFSET ?`;
            const [posts] = await pool.execute(getPostQuery, [limit, offset]);

            if (posts.length === 0) return [];

            // Parallel loading cho performance
            await Promise.all(posts.map(async (post) => {
                const [images, sub_images, comments] = await Promise.all([
                    pool.execute('SELECT * FROM post_images WHERE post_id = ?', [post.id]),
                    pool.execute('SELECT * FROM sub_post_images WHERE post_id = ?', [post.id]),
                    pool.execute('SELECT * FROM comments WHERE post_id = ?', [post.id])
                ]);

                post.images = images[0];
                post.sub_images = sub_images[0];
                post.comments = comments[0];

                // Load sub_comments
                await Promise.all(post.comments.map(async (comment) => {
                    const [sub_comments] = await pool.execute(
                        'SELECT * FROM sub_comments WHERE parent_comment_id = ?',
                        [comment.id]
                    );
                    comment.sub_comments = sub_comments;
                }));
            }));

            // Đếm tổng số posts
            const [[{ total }]] = await pool.execute("SELECT COUNT(*) as total FROM posts");
            const totalPages = Math.ceil(total / limit);

            return { posts, total, totalPages, currentPage: page };
        } catch (error) {
            console.error('Error getting data: ', error);
            throw error;
        }
    }
}

module.exports = Post;
```

---

## 🔐 **AUTHENTICATION SYSTEM**

### **🎫 JWT Token Generation:**
```javascript
const jwt = require('jsonwebtoken');

const generateAccessToken = (id) => {
    return jwt.sign({ id }, process.env.JWT_SECRET, {
        expiresIn: '30d',
    });
};

const generateRefreshToken = (id) => {
    return jwt.sign({ id }, process.env.JWT_SECRET, {
        expiresIn: '30d',
    });
};
```

### **🔒 Auth Middleware (middleware/authMiddleware.js):**
```javascript
const jwt = require('jsonwebtoken');
const User = require('../models/user');

const protect = async (req, res, next) => {
  try {
    let token;

    // Lấy token từ Authorization header
    if (req.headers.authorization && req.headers.authorization.startsWith('Bearer')) {
      token = req.headers.authorization.split(' ')[1];
    }

    if (!token) {
      return res.status(401).json({
        success: false,
        message: 'Not authorized, no token',
        code: 'NO_TOKEN'
      });
    }

    try {
      // Verify JWT token
      const decoded = jwt.verify(token, process.env.JWT_SECRET);
      
      // Lấy user từ database
      const user = await User.findById(decoded.id);

      if (!user) {
        return res.status(401).json({
          success: false,
          message: 'Not authorized, user not found',
          code: 'USER_NOT_FOUND'
        });
      }

      // Gắn user vào request
      req.user = user;
      next();
    } catch (error) {
      return res.status(401).json({
        success: false,
        message: 'Not authorized, token failed',
        code: 'TOKEN_EXPIRED'
      });
    }
  } catch (error) {
    return res.status(401).json({
      success: false,
      message: 'Not authorized, server error',
      code: 'SERVER_ERROR'
    });
  }
};

module.exports = { protect };
```

### **👤 Auth Controller Flow:**
```javascript
// Register flow
const register = async (req, res) => {
    try {
        const { email, name_account, password, date_of_birth, address } = req.body;
        
        // 1. Kiểm tra user đã tồn tại
        const userExists = await User.findOne({ email });
        if (userExists) {
            return res.status(400).json({
                success: false,
                message: 'Email already exists'
            });
        }

        // 2. Validate email và password
        if (!validator.verifyEmail(email)) {
            return res.status(400).json({
                success: false,
                message: 'Invalid email'
            });
        }

        // 3. Tạo user mới
        const user = await User.create({
            email,
            name_account,
            password,
            date_of_birth: formattedDOB,
            address
        });

        // 4. Generate tokens
        const accessToken = generateAccessToken(user._id);
        const refreshToken = generateRefreshToken(user._id);

        // 5. Lưu refresh token vào DB
        await Token.create({
            userId: user._id,
            refreshToken,
            expiresAt: new Date(Date.now() + 30 * 24 * 60 * 60 * 1000)
        });

        // 6. Trả về response
        res.status(201).json({
            success: true,
            data: {
                _id: user._id,
                username: user.name_account,
                email: user.email,
                accessToken,
                refreshToken
            }
        });
    } catch (error) {
        res.status(500).json({
            success: false,
            message: error.message
        });
    }
};
```

---

## 🐍 **PYTHON MICROSERVICES**

### **🕷️ Module Crawl Data (Port: 5010)**

**Chức năng:** Thu thập dữ liệu từ Facebook
**Công nghệ:** Flask, Requests, Facebook Graph API

```python
from flask import Flask, Blueprint, jsonify, request
from facebook_scraper import FacebookScraper
from facebook_update import FacebookUpdater
import threading

app = Flask(__name__)
api_v1 = Blueprint('api_v1', __name__, url_prefix='/api/v1')

# API Endpoints:
# GET  /api/v1/scrape     - Crawl posts mới
# PUT  /api/v1/update     - Update posts cũ
# POST /api/v1/stop-crawl - Dừng crawl
# POST /api/v1/stop-update - Dừng update
```

**🔄 Crawl Logic:**
1. Lấy Facebook cookie từ request
2. Gọi Facebook Graph API để fetch posts mới nhất
3. Kiểm tra post đã tồn tại trong DB chưa
4. Nếu chưa có → INSERT vào database
5. Nếu đã có → SKIP

**🔄 Update Logic:**
1. Lấy tất cả post_id từ database
2. Với mỗi post_id, gọi Facebook API riêng
3. So sánh dữ liệu mới với dữ liệu cũ
4. Nếu có thay đổi → UPDATE database
5. Nếu không thay đổi → SKIP

### **🧹 Module Preprocess Data (Port: 5015)**

**Chức năng:** Làm sạch và tiền xử lý dữ liệu
**Công nghệ:** Flask, NLTK, Regex

```python
# API Endpoints:
# POST /preprocess  - Làm sạch dữ liệu posts
# POST /summarize   - Tóm tắt nội dung dài
```

**🧹 Preprocess Logic:**
1. Loại bỏ ký tự đặc biệt, emoji
2. Chuẩn hóa encoding
3. Xóa spam, nội dung không phù hợp
4. Chuẩn hóa format date/time

### **🏷️ Module Tag Data (Port: 5030)**

**Chức năng:** Phân tích sentiment bằng AI
**Công nghệ:** Flask, PyTorch, RNN, underthesea

```python
import torch
from RNN import RNN
import underthesea

# Model Loading
model = torch.load(config["model_fpath"])
vocab = torch.load(config["vocab_fpath"])

# API Endpoints:
# POST /tag-data        - Bắt đầu phân tích sentiment
# POST /stop-tag-data   - Dừng phân tích
# GET  /tag-data-status - Trạng thái phân tích
```

**🤖 AI Processing Logic:**
1. Lấy posts chưa được phân tích (`isTaggedSentiment = 0`)
2. Tokenize văn bản Vietnamese với underthesea
3. Chạy qua RNN model để predict sentiment
4. Chuyển đổi score thành rating 1-5 và status (positive/negative/neutral)
5. Cập nhật vào database

**⚠️ Error Handling:**
- Xử lý Rust panic từ underthesea library
- Commit incremental để tránh mất dữ liệu
- Skip posts gây lỗi và tiếp tục xử lý

### **📍 Module Tag Position (Port: 5025)**

**Chức năng:** Trích xuất địa chỉ và tọa độ
**Công nghệ:** Flask, Regex, Geocoding API

```python
# API Endpoints:
# GET /tag-position - Gắn vị trí địa lý cho posts
```

**📍 Location Logic:**
1. Phân tích text để tìm tên địa điểm
2. So sánh với database địa danh Việt Nam
3. Gọi Geocoding API để lấy lat/lng
4. Cập nhật `address`, `latitude`, `longitude`

### **🤖 Module Recommendation (Port: 5020)**

**Chức năng:** Hệ thống gợi ý thông minh
**Công nghệ:** Flask, Machine Learning, Collaborative Filtering

```python
# API Endpoints:
# GET /api/v1/recommend - Lấy posts gợi ý cho user
```

**🎯 Recommendation Algorithms:**
1. **Location-based:** Gợi ý theo vị trí gần user
2. **Popularity-based:** Posts có nhiều reactions/comments
3. **Collaborative Filtering:** Dựa trên hành vi user tương tự
4. **Hybrid:** Kết hợp các phương pháp trên

---

## 🗄️ **DATABASE SCHEMA**

### **👤 Users Table:**
```sql
CREATE TABLE `users` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `email` varchar(255) NOT NULL UNIQUE,
  `name_account` varchar(255) NOT NULL,
  `password` varchar(255) NOT NULL,
  `date_of_birth` date DEFAULT NULL,
  `address` text DEFAULT NULL,
  `search_distance` int(11) DEFAULT 10,
  `created_at` timestamp DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

### **📝 Posts Table:**
```sql
CREATE TABLE `posts` (
  `id` varchar(50) NOT NULL,
  `created_time` datetime NOT NULL,
  `permalink_url` varchar(1000) NOT NULL,
  `full_picture` varchar(1000) NOT NULL,
  `shares_count` int(11) DEFAULT 0,
  `reactions_total_count` int(11) DEFAULT 0,
  `message` text NOT NULL,
  `status` varchar(20) DEFAULT 'neutral',
  `rate` double DEFAULT 0,
  `isTaggedSentiment` tinyint(1) DEFAULT 0,
  `address` varchar(255) DEFAULT '',
  `isTaggedPosition` tinyint(1) DEFAULT 0,
  `latitude` double DEFAULT 0,
  `longitude` double DEFAULT 0,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

### **💬 Comments & Sub_Comments:**
```sql
CREATE TABLE `comments` (
  `id` varchar(50) NOT NULL,
  `post_id` varchar(50) DEFAULT NULL,
  `created_time` datetime DEFAULT NULL,
  `message` text DEFAULT NULL,
  `status` varchar(20) DEFAULT 'neutral',
  `rate` double DEFAULT 0,
  `reactions_total_count` int(11) DEFAULT 0,
  `comment_count` int(11) DEFAULT 0,
  `isTaggedSentiment` tinyint(1) DEFAULT 0,
  PRIMARY KEY (`id`),
  FOREIGN KEY (`post_id`) REFERENCES `posts`(`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE `sub_comments` (
  `id` varchar(50) NOT NULL,
  `parent_comment_id` varchar(50) DEFAULT NULL,
  `created_time` datetime DEFAULT NULL,
  `message` text DEFAULT NULL,
  `status` varchar(20) DEFAULT 'neutral',
  `rate` double DEFAULT 0,
  `reactions_total_count` int(11) DEFAULT 0,
  PRIMARY KEY (`id`),
  FOREIGN KEY (`parent_comment_id`) REFERENCES `comments`(`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

### **🖼️ Images Tables:**
```sql
CREATE TABLE `post_images` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `post_id` varchar(50) DEFAULT NULL,
  `full_picture_src` varchar(1000) DEFAULT NULL,
  PRIMARY KEY (`id`),
  FOREIGN KEY (`post_id`) REFERENCES `posts`(`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE `sub_post_images` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `post_id` varchar(50) DEFAULT NULL,
  `full_picture_src` varchar(1000) DEFAULT NULL,
  PRIMARY KEY (`id`),
  FOREIGN KEY (`post_id`) REFERENCES `posts`(`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

### **❤️ Favorites & Tokens:**
```sql
CREATE TABLE `favorites` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `user_id` int(11) DEFAULT NULL,
  `post_id` varchar(50) DEFAULT NULL,
  `created_at` timestamp DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  FOREIGN KEY (`user_id`) REFERENCES `users`(`id`) ON DELETE CASCADE,
  FOREIGN KEY (`post_id`) REFERENCES `posts`(`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE `tokens` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `userId` int(11) NOT NULL,
  `refreshToken` text NOT NULL,
  `expiresAt` datetime NOT NULL,
  `createdAt` timestamp DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  FOREIGN KEY (`userId`) REFERENCES `users`(`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

---

## 📡 **API ENDPOINTS**

### **🔐 Authentication APIs:**
```
POST /api/auth/register     - Đăng ký user mới
POST /api/auth/login        - Đăng nhập
GET  /api/auth/profile      - Lấy thông tin profile (protected)
POST /api/auth/logout       - Đăng xuất (protected)
POST /api/auth/refresh      - Refresh access token
```

### **📝 Post APIs:**
```
GET /api/post/getAll        - Lấy tất cả posts (pagination)
GET /api/post/getDetail/:id - Lấy chi tiết post theo ID
```

### **🔍 Search APIs:**
```
GET /api/getData/search     - Tìm kiếm posts theo từ khóa
```

### **❤️ Favorite APIs:**
```
POST /api/favorite/add      - Thêm post vào favorites (protected)
POST /api/favorite/remove   - Xóa post khỏi favorites (protected)
GET  /api/favorite/list     - Lấy danh sách favorites (protected)
```

### **👤 Profile APIs:**
```
GET  /api/profile/info      - Lấy thông tin user (protected)
PUT  /api/profile/update    - Cập nhật thông tin user (protected)
```

### **🕷️ Crawl APIs:**
```
GET  /api/v1/scrape         - Crawl posts mới từ Facebook
PUT  /api/v1/update         - Update posts cũ
POST /api/v1/stop-crawl     - Dừng quá trình crawl
POST /api/v1/stop-update    - Dừng quá trình update
```

### **🧹 Data Processing APIs:**
```
POST /preprocess            - Làm sạch dữ liệu posts
POST /summarize             - Tóm tắt nội dung dài
```

### **🏷️ AI Analysis APIs:**
```
POST /tag-data              - Bắt đầu phân tích sentiment
POST /stop-tag-data         - Dừng phân tích sentiment
GET  /tag-data-status       - Kiểm tra trạng thái phân tích
```

### **📍 Location APIs:**
```
GET /tag-position           - Gắn vị trí địa lý cho posts
```

### **🤖 Recommendation APIs:**
```
GET /api/v1/recommend       - Lấy posts gợi ý cho user
```

---

## 🔄 **WORKFLOW TỔNG THỂ**

```mermaid
sequenceDiagram
    participant Admin as 👨‍💼 Admin Panel
    participant API as 🚀 Node.js API
    participant DB as 🗄️ MySQL DB
    participant Crawl as 🕷️ Crawl Module
    participant Preprocess as 🧹 Preprocess Module
    participant TagData as 🏷️ AI Module
    participant TagPos as 📍 Position Module
    participant Mobile as 📱 Mobile App
    participant Recommend as 🤖 Recommend Module

    Note over Admin, Recommend: Data Collection & Processing Pipeline
    
    Admin->>Crawl: 1. Bắt đầu Crawl
    Crawl->>DB: 2. Lưu posts mới từ Facebook
    
    Admin->>Preprocess: 3. Làm sạch dữ liệu
    Preprocess->>DB: 4. Cập nhật posts đã cleaned
    
    Admin->>TagData: 5. Phân tích sentiment
    TagData->>DB: 6. Cập nhật rate & status
    
    Admin->>TagPos: 7. Gắn vị trí
    TagPos->>DB: 8. Cập nhật address & coordinates
    
    Note over Mobile, API: User Interaction
    
    Mobile->>API: 9. Login/Register
    API->>DB: 10. Verify user
    DB-->>API: 11. User data
    API-->>Mobile: 12. JWT tokens
    
    Mobile->>API: 13. Get posts
    API->>DB: 14. Query posts
    DB-->>API: 15. Posts data
    API-->>Mobile: 16. Posts với đầy đủ thông tin
    
    Mobile->>Recommend: 17. Get recommendations
    Recommend->>DB: 18. Analyze user behavior
    DB-->>Recommend: 19. User & posts data
    Recommend-->>Mobile: 20. Personalized recommendations
```

### **📋 Data Processing Pipeline:**

**1️⃣ Data Collection (Crawl):**
- Thu thập posts mới từ Facebook
- Lưu raw data vào database
- Skip posts đã tồn tại

**2️⃣ Data Cleaning (Preprocess):**
- Loại bỏ spam, nội dung không phù hợp
- Chuẩn hóa format text, emoji
- Tóm tắt nội dung quá dài

**3️⃣ AI Analysis (Tag Data):**
- Phân tích sentiment với RNN model
- Gán rating 1-5 và status
- Xử lý lỗi và skip posts problematic

**4️⃣ Location Tagging (Tag Position):**
- Trích xuất địa danh từ text
- Geocoding để lấy tọa độ
- Cập nhật address, latitude, longitude

**5️⃣ User Interaction:**
- Mobile app gọi API để lấy data
- Authentication với JWT
- Search, favorites, recommendations

---

## ⚙️ **SETUP VÀ DEPLOYMENT**

### **🔧 Environment Variables (.env):**
```env
# Database Configuration
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=funplay

# JWT Configuration
JWT_SECRET=your_super_secret_jwt_key

# Server Configuration
PORT=8085

# Python Modules Ports
CRAWL_PORT=5010
PREPROCESS_PORT=5015
TAG_DATA_PORT=5030
TAG_POSITION_PORT=5025
RECOMMENDATION_PORT=5020
```

### **📦 Dependencies:**

**Node.js (package.json):**
```json
{
  "dependencies": {
    "express": "^4.18.0",
    "mysql2": "^3.0.0",
    "bcrypt": "^5.1.0",
    "jsonwebtoken": "^9.0.0",
    "cors": "^2.8.5",
    "dotenv": "^16.0.0"
  }
}
```

**Python (requirements.txt):**
```txt
Flask==2.3.0
flask-cors==4.0.0
mysql-connector-python==8.1.0
torch==2.0.0
underthesea==6.5.0
requests==2.31.0
python-dotenv==1.0.0
```

### **🚀 Startup Commands:**

**1. Start MySQL Database:**
```bash
mysql -u root -p < database/funplay.sql
```

**2. Start Node.js API:**
```bash
cd backend
npm install
npm start
```

**3. Start Python Modules:**
```bash
# Terminal 1 - Crawl Module
cd module_crawl_data
pip install -r requirements.txt
python main.py

# Terminal 2 - Preprocess Module  
cd module_preprocess_data
pip install -r requirements.txt
python main.py

# Terminal 3 - AI Module
cd module_tag_data
pip install -r requirements.txt
python main.py

# Terminal 4 - Position Module
cd module_tag_position
pip install -r requirements.txt
python main.py

# Terminal 5 - Recommendation Module
cd module_recommendation
pip install -r requirements.txt
python main.py
```

### **🔍 Health Checks:**
```bash
# Check Node.js API
curl http://localhost:8085/health

# Check Python Modules
curl http://localhost:5010/api/v1/status
curl http://localhost:5015/status  
curl http://localhost:5030/status
curl http://localhost:5025/status
curl http://localhost:5020/status
```

---

## 🎯 **KẾT LUẬN**

Backend Funplay được thiết kế với kiến trúc **Microservices** hiện đại, mỗi module có trách nhiệm riêng biệt:

- **🚀 Node.js API Gateway:** Trung tâm xử lý requests từ mobile/admin
- **🕷️ Crawl Module:** Thu thập dữ liệu Facebook
- **🧹 Preprocess Module:** Làm sạch và tiền xử lý
- **🏷️ AI Module:** Phân tích sentiment với PyTorch
- **📍 Position Module:** Gắn vị trí địa lý
- **🤖 Recommendation Module:** Gợi ý thông minh

Hệ thống có khả năng **scale độc lập** từng module, **error handling** robust, và **data consistency** cao. Architecture này đảm bảo maintainability và extensibility cho tương lai.

**🎉 Happy Coding!** 🚀
