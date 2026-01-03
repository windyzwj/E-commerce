# Dianleduo 员工福利电商网站

## 项目概述

Dianleduo 是一个内部员工福利电商网站，旨在通过最小可行产品（MVP）验证员工积分兑换系统的商业模式。该系统支持约500名公司员工使用"Energy积分"浏览和兑换预选产品，同时为管理员提供完整的商品和积分管理功能。

## 技术架构

- **前端**: Vue.js 3 + Vuex + Vue Router + Element Plus
- **后端**: Java 17 + Spring Boot 3 + Spring Data JPA + Spring Web  
- **数据库**: MySQL 8.0 (UTF-8编码)
- **构建工具**: Maven (后端) + Vite (前端)
- **开发环境**: 本地直接运行

## 微服务架构

系统采用微服务架构，包含5个独立的后端服务：

1. **用户认证服务** (端口 8081) - 用户登录、会话管理、权限验证
2. **积分管理服务** (端口 8082) - 积分查询、转赠、历史记录管理
3. **商品管理服务** (端口 8083) - 商品CRUD、库存管理、分类管理
4. **订单管理服务** (端口 8084) - 订单生成、购物车管理、配送地址管理
5. **报表统计服务** (端口 8085) - 数据统计、报表生成、数据导出

## 开发团队分工

### 👥 **5人专业团队分工**：
- **后端开发 A**: 负责用户认证服务 + 积分管理服务 + 管理员功能
- **后端开发 B**: 负责商品管理服务 + 订单管理服务  
- **后端开发 C**: 负责报表统计服务 + 系统集成 + DevOps
- **前端开发 D**: 负责所有前端开发（员工端 + 管理员端）
- **测试人员 E**: 负责所有测试工作（单元测试 + 集成测试 + 属性测试）

### 🔄 **Git协作流程**：
1. 每个开发人员在独立的feature分支开发
2. 完成任务后提交到各自分支 (feature/auth-service, feature/product-service, feature/frontend等)
3. 通过Pull Request进行代码审查
4. 审查通过后合并到develop分支
5. 测试人员在develop分支进行集成测试
6. 测试通过后合并到main分支

## 项目文档

### 📋 核心文档
- **需求文档**: `.kiro/specs/dianleduo-employee-benefits/requirements.md`
- **设计文档**: `.kiro/specs/dianleduo-employee-benefits/design.md`
- **任务计划**: `.kiro/specs/dianleduo-employee-benefits/tasks.md`

### 📝 规划文档
- **需求规划**: `requirements_plan.md`
- **设计规划**: `design_plan.md`

## 快速开始

### 1. 克隆项目
```bash
git clone <repository-url>
cd dianleduo-employee-benefits
```

### 2. 查看任务分配
打开 `.kiro/specs/dianleduo-employee-benefits/tasks.md` 查看详细的任务分配和实施计划。

### 3. 创建开发分支
根据你的角色创建对应的feature分支：
```bash
# 后端开发 A
git checkout -b feature/auth-service

# 后端开发 B  
git checkout -b feature/product-service

# 后端开发 C
git checkout -b feature/analytics-service

# 前端开发 D
git checkout -b feature/frontend

# 测试人员 E
git checkout -b feature/testing
```

### 4. 开始开发
按照任务计划中的并行执行组开始开发工作。

## 预计交付时间

通过5人专业化分工，预计可以将开发时间缩短到**4周**，相比单人开发提升70%的效率：

- **第1周**: 基础设施搭建 (并行组 A)
- **第2周**: 核心服务开发 (并行组 B + E1)  
- **第3周**: 业务服务和前端开发 (并行组 C + E2)
- **第4周**: 前端完善和系统集成 (并行组 E3 + F1)

## 联系方式

如有问题，请通过以下方式联系：
- 项目负责人: [项目经理联系方式]
- 技术负责人: [技术负责人联系方式]

---

**让我们一起构建一个优秀的员工福利电商系统！** 🚀