# Yunxi Premium Enjoyment

一个基于 Spring Boot、MyBatis-Plus、Redis 的大众点评类项目，围绕店铺信息、博客探店、关注关系、优惠券、秒杀下单、缓存优化与分布式锁等场景展开，适合作为 Redis 实战与后端业务项目练习样例。

## 项目简介

该项目实现了类似“大众点评”的核心后端能力，包括：

- 用户登录与 token 鉴权
- 店铺信息查询
- 店铺分类查询
- 探店博客发布与点赞
- 用户关注与共同关注
- 优惠券管理
- 秒杀券抢购下单
- Redis 缓存与缓存重建
- 分布式锁与并发控制

项目后端基于 Spring Boot 构建，结合 MyBatis-Plus、MySQL、Redis、Redisson 等组件完成核心业务逻辑。

## 技术栈

- Java 8
- Spring Boot 2.3.12.RELEASE
- MyBatis-Plus 3.4.3
- MySQL 5.7+/8.x
- Redis
- Redisson
- Hutool
- Maven

## 项目结构

```text
dianping/
└─ hm-dianping/
   ├─ src/main/java/com/hmdp
   │  ├─ controller   # 控制层
   │  ├─ service      # 业务接口
   │  ├─ service/impl # 业务实现
   │  ├─ mapper       # 数据访问层
   │  ├─ entity       # 实体类
   │  ├─ dto          # DTO/返回对象
   │  ├─ config       # 配置类
   │  └─ utils        # 工具类与拦截器
   ├─ src/main/resources
   │  ├─ application.yaml
   │  ├─ mapper
   │  ├─ db/hmdp.sql
   │  └─ *.lua
   ├─ pom.xml
   └─ README.md
```

## 主要功能

### 用户与社交
- 手机号登录
- Token 刷新与登录态维护
- 博客发布、点赞、分页滚动查询
- 关注用户
- 共同关注查询

### 店铺与点评
- 店铺详情查询
- 店铺类型查询
- 基于缓存的热点店铺查询优化
- 店铺信息更新

### 优惠券与秒杀
- 普通优惠券管理
- 秒杀券下单
- 一人一单控制
- Redis + Lua 脚本并发处理

### Redis 实战能力
- 缓存穿透防护
- 缓存击穿防护
- 缓存雪崩缓解思路
- 逻辑过期与缓存重建
- 分布式锁
- 全局唯一 ID 生成

## 运行环境

请提前准备：

- JDK 8+
- Maven 3.6+
- MySQL
- Redis

## 启动步骤

### 1. 克隆项目

```bash
git clone https://github.com/zykkk-power/Yunxi-Premium-Enjoyment.git
cd Yunxi-Premium-Enjoyment
```

### 2. 配置数据库与 Redis

项目中的敏感配置已经改为环境变量注入，请根据本地环境设置以下变量：

#### MySQL
- `HMDP_DATASOURCE_DRIVER_CLASS_NAME`
- `HMDP_DATASOURCE_HOST`
- `HMDP_DATASOURCE_PORT`
- `HMDP_DATASOURCE_DATABASE`
- `HMDP_DATASOURCE_USERNAME`
- `HMDP_DATASOURCE_PASSWORD`

#### Redis
- `HMDP_REDIS_HOST`
- `HMDP_REDIS_PORT`
- `HMDP_REDIS_PASSWORD`

### 3. 导入数据库

项目自带 SQL 文件：

```text
src/main/resources/db/hmdp.sql
```

将其导入到本地 MySQL 后，再启动项目。

### 4. 启动项目

```bash
mvn clean package
mvn spring-boot:run
```

或者在 IDE 中直接运行：

- `com.hmdp.HmDianPingApplication`

## 配置说明

核心配置文件：

- `src/main/resources/application.yaml`

当前已将明文密码改为环境变量方式，避免公开仓库泄露敏感信息。

## 项目亮点

- 使用 Redis 缓存优化热点数据访问
- 使用 Lua 脚本提升秒杀场景的原子性处理
- 使用 Redisson / 自定义锁进行并发控制
- 覆盖登录、社交、店铺、优惠券等典型业务模块
- 很适合用于学习 Redis 在业务项目中的落地方式

## 注意事项

- 启动前请确保 MySQL 和 Redis 已就绪
- 如需联调前端，请确认接口端口为 `8081`
- `target/`、IDE 配置等本地文件已通过 `.gitignore` 排除

## 后续可优化方向

- 增加前端项目说明
- 增加 Docker 部署方案
- 增加接口文档
- 增加单元测试与集成测试
- 增加 CI/CD 自动化流程

## License

如需正式开源，建议补充 `LICENSE` 文件。
