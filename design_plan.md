# Dianleduo 员工福利电商网站设计规划

## 项目概述
基于已确认的需求文档，设计 Dianleduo 员工福利电商网站的技术架构。系统将采用微服务架构，包含多个后端服务和一个前端应用，确保各功能模块的独立性和可扩展性。

## 设计阶段步骤

### 第一阶段：数据库设计（优先级最高）
- [x] 1. 分析需求确定数据实体
- [x] 2. 设计用户相关数据表
- [x] 3. 设计积分相关数据表
- [x] 4. 设计商品相关数据表
- [x] 5. 设计订单相关数据表
- [x] 6. 设计系统配置相关数据表
- [x] 7. 确定表间关系和外键约束
- [x] 8. 设计数据库索引策略

### 第二阶段：架构设计
- [x] 9. 确定整体系统架构模式
- [x] 10. 定义微服务划分策略
- [x] 11. 设计服务间通信方式
- [x] 12. 确定数据存储策略

### 第三阶段：服务设计
- [x] 13. 用户认证服务设计
- [x] 14. 积分管理服务设计
- [x] 15. 商品管理服务设计
- [x] 16. 订单管理服务设计
- [x] 17. 报表统计服务设计

### 第四阶段：接口设计
- [x] 18. RESTful API 设计规范
- [x] 19. 各服务 API 接口定义
- [x] 20. 前后端数据交互协议

### 第五阶段：前端设计
- [x] 21. 前端技术栈选择
- [x] 22. 页面结构和路由设计
- [x] 23. 组件架构设计
- [x] 24. 状态管理设计

### 第六阶段：非功能性设计
- [x] 25. 安全性设计
- [x] 26. 性能优化设计
- [x] 27. 错误处理和日志设计
- [x] 28. 部署和运维设计

## 需要澄清的数据库设计问题

### 关于数据库基础设置
[Question] 25. 数据库字符编码设置？（建议 UTF-8 支持中文）
[Answer] UTF-8

[Question] 26. 主键策略偏好？（自增ID、UUID、雪花算法等）
[Answer] UUID

[Question] 27. 是否需要为所有表添加通用字段？（如 created_at, updated_at, deleted_at 等）
[Answer] created_at

### 关于数据表设计细节
[Question] 28. 软删除策略？（是否使用 deleted_at 字段而不是物理删除）
[Answer] 暂时不需要

[Question] 29. 积分数据类型？（INT、DECIMAL 等，考虑是否支持小数积分）
[Answer] DECIMAL

[Question] 30. 商品价格（积分）的最大值限制？
[Answer] 1000000

[Question] 31. 用户工号的格式要求？（纯数字、字母数字组合、长度限制等）
[Answer] 纯数字

### 关于扩展性考虑
[Question] 32. 是否需要预留扩展字段？（如 JSON 类型的 extra_data 字段）
[Answer] 暂时不需要

[Question] 33. 商品分类是否需要支持多级分类？（影响分类表设计）
[Answer] 暂时不需要

[Question] 34. 是否需要记录用户操作日志？（登录、兑换等行为记录）
[Answer] 暂时不需要

### 需要进一步澄清的问题
[Question] 35. Updated: 您选择了UUID作为主键策略，但考虑到系统规模较小（500用户），是否确认使用UUID？还是改用自增ID更简单？
[Answer] 可以用自增ID，这样比较简单

## 基于需求分析的数据表设计方案

基于需求文档，我建议设计以下数据表结构：

### 1. 用户表 (users)
```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    employee_id VARCHAR(50) UNIQUE NOT NULL COMMENT '员工工号',
    username VARCHAR(100) UNIQUE NOT NULL COMMENT '用户名',
    password_hash VARCHAR(255) NOT NULL COMMENT '密码哈希',
    real_name VARCHAR(100) NOT NULL COMMENT '真实姓名',
    department VARCHAR(100) NOT NULL COMMENT '部门',
    email VARCHAR(255) NOT NULL COMMENT '邮箱',
    role ENUM('employee', 'admin') DEFAULT 'employee' COMMENT '用户角色',
    status ENUM('active', 'inactive') DEFAULT 'active' COMMENT '账户状态',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP NULL COMMENT '软删除时间'
);
```

### 2. 积分账户表 (point_accounts)
```sql
CREATE TABLE point_accounts (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT NOT NULL COMMENT '用户ID',
    current_points INT DEFAULT 0 COMMENT '当前积分余额',
    total_earned INT DEFAULT 0 COMMENT '累计获得积分',
    total_spent INT DEFAULT 0 COMMENT '累计消费积分',
    monthly_transfer_used INT DEFAULT 0 COMMENT '本月已转赠积分',
    last_transfer_reset DATE COMMENT '转赠限额重置日期',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

### 3. 积分历史记录表 (point_transactions)
```sql
CREATE TABLE point_transactions (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT NOT NULL COMMENT '用户ID',
    transaction_type ENUM('earn', 'spend', 'transfer_out', 'transfer_in', 'admin_adjust') NOT NULL COMMENT '交易类型',
    points INT NOT NULL COMMENT '积分数量（正数为增加，负数为减少）',
    balance_after INT NOT NULL COMMENT '交易后余额',
    reason VARCHAR(500) COMMENT '交易原因/说明',
    related_user_id BIGINT NULL COMMENT '相关用户ID（转赠时使用）',
    related_order_id BIGINT NULL COMMENT '相关订单ID',
    admin_user_id BIGINT NULL COMMENT '操作管理员ID',
    expires_at TIMESTAMP NULL COMMENT '积分过期时间',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (related_user_id) REFERENCES users(id),
    FOREIGN KEY (admin_user_id) REFERENCES users(id)
);
```

### 4. 商品分类表 (product_categories)
```sql
CREATE TABLE product_categories (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL COMMENT '分类名称',
    description TEXT COMMENT '分类描述',
    sort_order INT DEFAULT 0 COMMENT '排序权重',
    status ENUM('active', 'inactive') DEFAULT 'active' COMMENT '分类状态',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP NULL
);
```

### 5. 商品表 (products)
```sql
CREATE TABLE products (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(200) NOT NULL COMMENT '商品名称',
    description TEXT COMMENT '商品描述',
    category_id BIGINT NOT NULL COMMENT '商品分类ID',
    points_required INT NOT NULL COMMENT '所需积分',
    stock_quantity INT DEFAULT 0 COMMENT '库存数量',
    image_url VARCHAR(500) COMMENT '商品图片URL',
    product_type ENUM('physical', 'virtual') DEFAULT 'physical' COMMENT '商品类型',
    status ENUM('active', 'inactive', 'out_of_stock') DEFAULT 'active' COMMENT '商品状态',
    sort_order INT DEFAULT 0 COMMENT '排序权重',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP NULL,
    FOREIGN KEY (category_id) REFERENCES product_categories(id)
);
```

### 6. 购物车表 (shopping_carts)
```sql
CREATE TABLE shopping_carts (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT NOT NULL COMMENT '用户ID',
    product_id BIGINT NOT NULL COMMENT '商品ID',
    quantity INT DEFAULT 1 COMMENT '商品数量',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (product_id) REFERENCES products(id),
    UNIQUE KEY unique_user_product (user_id, product_id)
);
```

### 7. 收藏夹表 (favorites)
```sql
CREATE TABLE favorites (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT NOT NULL COMMENT '用户ID',
    product_id BIGINT NOT NULL COMMENT '商品ID',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (product_id) REFERENCES products(id),
    UNIQUE KEY unique_user_product (user_id, product_id)
);
```

### 8. 配送地址表 (shipping_addresses)
```sql
CREATE TABLE shipping_addresses (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT NOT NULL COMMENT '用户ID',
    recipient_name VARCHAR(100) NOT NULL COMMENT '收件人姓名',
    phone VARCHAR(20) NOT NULL COMMENT '联系电话',
    province VARCHAR(50) NOT NULL COMMENT '省份',
    city VARCHAR(50) NOT NULL COMMENT '城市',
    district VARCHAR(50) NOT NULL COMMENT '区县',
    detailed_address VARCHAR(500) NOT NULL COMMENT '详细地址',
    postal_code VARCHAR(10) COMMENT '邮政编码',
    is_default BOOLEAN DEFAULT TRUE COMMENT '是否默认地址',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP NULL,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

### 9. 订单表 (orders)
```sql
CREATE TABLE orders (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    order_number VARCHAR(50) UNIQUE NOT NULL COMMENT '订单号',
    user_id BIGINT NOT NULL COMMENT '用户ID',
    total_points INT NOT NULL COMMENT '总积分消费',
    total_items INT NOT NULL COMMENT '商品总数量',
    status ENUM('pending', 'confirmed', 'shipped', 'delivered', 'cancelled') DEFAULT 'pending' COMMENT '订单状态',
    shipping_address_id BIGINT NOT NULL COMMENT '配送地址ID',
    notes TEXT COMMENT '订单备注',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (shipping_address_id) REFERENCES shipping_addresses(id)
);
```

### 10. 订单商品表 (order_items)
```sql
CREATE TABLE order_items (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    order_id BIGINT NOT NULL COMMENT '订单ID',
    product_id BIGINT NOT NULL COMMENT '商品ID',
    product_name VARCHAR(200) NOT NULL COMMENT '商品名称（冗余存储）',
    product_image VARCHAR(500) COMMENT '商品图片（冗余存储）',
    points_per_item INT NOT NULL COMMENT '单价积分',
    quantity INT NOT NULL COMMENT '数量',
    total_points INT NOT NULL COMMENT '小计积分',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (order_id) REFERENCES orders(id),
    FOREIGN KEY (product_id) REFERENCES products(id)
);
```

## 已确认的技术选型
基于您的回答，确认以下技术选型：
- **后端技术栈**: Java Spring Boot
- **数据库**: MySQL
- **前端技术栈**: Vue.js + Vuex
- **UI组件库**: 简单组件库
- **部署方式**: 本地直接运行
- **图片存储**: 本地文件夹存储
- **认证方式**: 简单的用户名密码认证

### 关于技术架构
[Question] 1. 您希望使用哪种技术栈？（如 Java Spring Boot、Node.js、Python Django/FastAPI、.NET Core 等）
[Answer] Java

[Question] 2. 数据库选择偏好？（如 MySQL、PostgreSQL、MongoDB 等）
[Answer] Mysql

[Question] 3. 是否需要使用消息队列？（如 RabbitMQ、Apache Kafka、Redis 等）
[Answer] 暂时不需要

[Question] 4. 是否需要使用缓存系统？（如 Redis、Memcached 等）
[Answer] 暂时不需要

### 关于微服务划分
[Question] 5. 您认为应该如何划分微服务？我建议按以下方式划分，您是否同意？
- 用户认证服务（User Authentication Service）
- 积分管理服务（Points Management Service）
- 商品管理服务（Product Management Service）
- 订单管理服务（Order Management Service）
- 报表统计服务（Analytics Service）
[Answer] 可以

[Question] 6. 是否需要独立的文件存储服务来处理商品图片？
[Answer] 暂时不需要，先存储在本地某个文件夹

[Question] 7. 是否需要独立的通知服务（虽然当前不需要通知功能，但为未来扩展考虑）？
[Answer] 暂时不需要

### 关于前端技术
[Question] 8. 前端技术栈偏好？（如 React、Vue.js、Angular 等）
[Answer] Vue.js

[Question] 9. 是否需要使用 UI 组件库？（如 Ant Design、Element UI、Material-UI 等）
[Answer] 简单一点就行

[Question] 10. 前端状态管理偏好？（如 Redux、Vuex、Zustand 等）
[Answer] Vuex

### 关于部署和环境
[Question] 11. 部署环境偏好？（如 Docker 容器化、云服务、传统服务器等）
[Answer] 暂时就在本地直接运行服务

[Question] 12. 是否需要 API 网关来统一管理各个微服务的接口？
[Answer] 暂时不需要

[Question] 13. 开发环境和生产环境是否需要分离？
[Answer] 暂时先做开发环境

### 关于数据设计
[Question] 14. 积分转赠记录是否需要支持撤销功能？（影响数据模型设计）
[Answer] 不支持撤销功能

[Question] 15. 商品图片存储方式偏好？（本地存储、云存储如阿里云OSS、AWS S3等）
[Answer] 先在本地存储

[Question] 16. 是否需要考虑数据备份和恢复策略？
[Answer] 暂时不需要

### 关于性能和扩展性
[Question] 17. 预期的系统响应时间要求？（如页面加载时间、API响应时间等）
[Answer] 页面加载时间在5s之内

[Question] 18. 是否需要考虑系统的水平扩展能力？
[Answer] 暂时不需要

[Question] 19. 是否需要实现读写分离来提高数据库性能？
[Answer] 暂时不需要

### 关于安全性
[Question] 20. 用户密码加密方式偏好？（如 BCrypt、PBKDF2、Argon2 等）
[Answer] 简单的就行

[Question] 21. 是否需要实现 JWT Token 认证？
[Answer] 不需要

[Question] 22. 是否需要实现 HTTPS 加密传输？
[Answer] 暂时不需要

### 关于监控和日志
[Question] 23. 是否需要实现系统监控和健康检查？
[Answer] 暂时不需要

[Question] 24. 日志记录级别和存储方式偏好？
[Answer] 暂时不需要

## 下一步行动
请您回答上述设计相关问题，我将根据您的回答制定详细的技术设计方案。如果有任何问题需要进一步澄清，我会在相应问题处添加"Updated"标记并追加更详细的问题。