# SMS Gateway 短信网关系统 — 项目需求与技术方案

## 一、项目概述

SMS Gateway 是一个企业级短信网关系统，负责对接多家短信服务商（如阿里云、腾讯云、华为云），为上游业务系统提供统一的短信发送接口，并具备路由调度、失败重试、状态回调、流量控制、发送记录查询等核心能力。

---

## 二、功能需求

### 2.1 核心功能

| 模块 | 功能描述 |
|------|----------|
| 短信发送 | 支持单发、批量发送；支持验证码、通知、营销等消息类型 |
| 供应商路由 | 按规则（优先级、权重、成功率）选择下游供应商 |
| 失败重试 | 发送失败后自动切换备用供应商重试，支持退避策略 |
| 状态回调 | 接收供应商的状态报告，更新发送状态并回调业务方 |
| 消息模板 | 管理短信模板，变量替换，审核状态维护 |
| 流量控制 | 按手机号、账号维度限频，防止刷量 |
| 黑名单 | 支持手机号黑名单，拦截违规发送 |
| 发送记录 | 完整记录每条短信的发送过程及最终状态 |
| 账号管理 | 多租户接入，AppKey/AppSecret 鉴权 |
| 统计报表 | 按供应商、时间、业务方统计发送量、成功率、费用 |

### 2.2 非功能需求

- **高可用**：核心链路无单点，支持水平扩展
- **高吞吐**：峰值支持 1000 TPS 发送请求
- **低延迟**：API 响应 P99 < 200ms（不含供应商耗时）
- **可观测**：集成 Micrometer + Prometheus，关键指标可监控
- **安全**：接口鉴权、签名验证、敏感数据脱敏

---

## 三、技术选型

| 技术 | 选型 | 说明 |
|------|------|------|
| 语言 | Java 17 | LTS 版本，支持 Record、Sealed Class |
| 框架 | Spring Boot 3.2 | 主框架 |
| ORM | MyBatis-Plus 3.5 | 数据访问层 |
| 数据库 | MySQL 8.0 | 主存储，UTF8MB4 |
| 缓存 | Redis 7.x | 限频、黑名单、幂等去重 |
| 消息队列 | RabbitMQ / RocketMQ | 异步发送、状态回调解耦 |
| 任务调度 | XXL-Job | 失败重试、统计任务 |
| API 文档 | SpringDoc (OpenAPI 3) | 接口文档 |
| 日志 | Logback + ELK | 结构化日志 |
| 监控 | Micrometer + Prometheus + Grafana | 指标采集与展示 |
| 容器化 | Docker + Docker Compose | 本地开发及部署 |
| 构建 | Maven 3.9 | 项目构建 |

---

## 四、系统架构

```
┌─────────────────────────────────────────────────────────────────┐
│                        业务系统（调用方）                         │
└───────────────────────────┬─────────────────────────────────────┘
                            │ HTTP REST API
┌───────────────────────────▼─────────────────────────────────────┐
│                    API Gateway / Nginx                           │
└───────────────────────────┬─────────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────────┐
│                    sms-gateway-api（接入层）                      │
│  - 鉴权 / 限频 / 幂等 / 参数校验 / 黑名单拦截                     │
└───────────────┬───────────────────────────┬─────────────────────┘
                │ 同步写库                   │ 投递 MQ
┌───────────────▼────────────┐  ┌───────────▼─────────────────────┐
│       MySQL（发送记录）      │  │        消息队列（发送任务）        │
└────────────────────────────┘  └───────────┬─────────────────────┘
                                            │ 消费
                            ┌───────────────▼─────────────────────┐
                            │   sms-gateway-worker（发送处理层）    │
                            │  - 路由选择 / 供应商调用 / 重试逻辑   │
                            └───────────────┬─────────────────────┘
                                            │
              ┌─────────────┬───────────────┼──────────────────────┐
┌─────────────▼──┐  ┌───────▼──────┐  ┌────▼──────────┐  ┌────────▼──────┐
│  阿里云 SMS     │  │ 腾讯云 SMS    │  │  华为云 SMS   │  │   其他供应商   │
└────────────────┘  └──────────────┘  └───────────────┘  └───────────────┘
                                            │ 状态回调
                            ┌───────────────▼─────────────────────┐
                            │    sms-gateway-callback（回调层）     │
                            │  - 签名验证 / 状态更新 / 业务回调     │
                            └─────────────────────────────────────┘
```

---

## 五、模块划分

```
sms-gateway/
├── sms-gateway-api/          # 对外 REST 接口层
├── sms-gateway-core/         # 核心业务逻辑（路由、重试、模板）
├── sms-gateway-provider/     # 供应商适配层（策略模式）
│   ├── provider-aliyun/
│   ├── provider-tencent/
│   └── provider-huawei/
├── sms-gateway-worker/       # MQ 消费者，执行实际发送
├── sms-gateway-callback/     # 供应商状态回调接收
├── sms-gateway-admin/        # 管理后台接口
├── sms-gateway-common/       # 公共模块（枚举、常量、工具类、异常）
└── sms-gateway-dal/          # 数据访问层（Mapper、Entity、Repository）
```

---

## 六、数据库设计

### 6.1 主要表结构

#### `sms_send_record` — 发送记录

```sql
CREATE TABLE sms_send_record (
    id            BIGINT       NOT NULL AUTO_INCREMENT COMMENT '主键',
    biz_id        VARCHAR(64)  NOT NULL COMMENT '业务方消息唯一ID（幂等键）',
    app_id        VARCHAR(32)  NOT NULL COMMENT '接入应用ID',
    phone         VARCHAR(20)  NOT NULL COMMENT '手机号（脱敏存储）',
    template_id   VARCHAR(64)  NOT NULL COMMENT '模板ID',
    content       TEXT         NOT NULL COMMENT '短信内容',
    msg_type      TINYINT      NOT NULL COMMENT '类型: 1验证码 2通知 3营销',
    provider_code VARCHAR(32)  COMMENT '最终使用的供应商',
    provider_msg_id VARCHAR(64) COMMENT '供应商返回的消息ID',
    status        TINYINT      NOT NULL DEFAULT 0 COMMENT '状态: 0待发 1发送中 2成功 3失败',
    retry_count   TINYINT      NOT NULL DEFAULT 0 COMMENT '已重试次数',
    send_time     DATETIME     COMMENT '实际发送时间',
    report_time   DATETIME     COMMENT '状态报告时间',
    error_msg     VARCHAR(512) COMMENT '失败原因',
    created_at    DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at    DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    PRIMARY KEY (id),
    UNIQUE KEY uk_biz_id (biz_id),
    KEY idx_phone (phone),
    KEY idx_app_created (app_id, created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='短信发送记录';
```

#### `sms_template` — 短信模板

```sql
CREATE TABLE sms_template (
    id              BIGINT      NOT NULL AUTO_INCREMENT,
    template_code   VARCHAR(64) NOT NULL COMMENT '模板编码（全局唯一）',
    app_id          VARCHAR(32) NOT NULL,
    template_name   VARCHAR(128) NOT NULL,
    content         VARCHAR(500) NOT NULL COMMENT '模板内容，变量用${var}占位',
    msg_type        TINYINT     NOT NULL,
    audit_status    TINYINT     NOT NULL DEFAULT 0 COMMENT '0待审 1通过 2拒绝',
    provider_mappings JSON       COMMENT '各供应商对应的模板ID映射',
    created_at      DATETIME    NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at      DATETIME    NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    PRIMARY KEY (id),
    UNIQUE KEY uk_template_code (template_code)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='短信模板';
```

#### `sms_provider_config` — 供应商配置

```sql
CREATE TABLE sms_provider_config (
    id            BIGINT      NOT NULL AUTO_INCREMENT,
    provider_code VARCHAR(32) NOT NULL COMMENT '供应商编码',
    provider_name VARCHAR(64) NOT NULL,
    access_key    VARCHAR(128) NOT NULL COMMENT '加密存储',
    secret_key    VARCHAR(256) NOT NULL COMMENT '加密存储',
    sign_name     VARCHAR(64) COMMENT '默认签名',
    priority      INT         NOT NULL DEFAULT 100 COMMENT '路由优先级，越小越优先',
    weight        INT         NOT NULL DEFAULT 1 COMMENT '权重路由权重',
    enabled       TINYINT     NOT NULL DEFAULT 1,
    config_ext    JSON        COMMENT '扩展配置（region、endpoint等）',
    PRIMARY KEY (id),
    UNIQUE KEY uk_provider_code (provider_code)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='供应商配置';
```

#### `sms_app` — 接入应用

```sql
CREATE TABLE sms_app (
    id         BIGINT      NOT NULL AUTO_INCREMENT,
    app_id     VARCHAR(32) NOT NULL,
    app_name   VARCHAR(64) NOT NULL,
    app_key    VARCHAR(64) NOT NULL COMMENT 'API Key',
    app_secret VARCHAR(128) NOT NULL COMMENT 'API Secret（加密存储）',
    rate_limit INT         NOT NULL DEFAULT 100 COMMENT '每秒限流（QPS）',
    daily_limit INT        NOT NULL DEFAULT 10000 COMMENT '每日发送上限',
    enabled    TINYINT     NOT NULL DEFAULT 1,
    created_at DATETIME    NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (id),
    UNIQUE KEY uk_app_id (app_id),
    UNIQUE KEY uk_app_key (app_key)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='接入应用';
```

#### `sms_blacklist` — 黑名单

```sql
CREATE TABLE sms_blacklist (
    id         BIGINT      NOT NULL AUTO_INCREMENT,
    phone      VARCHAR(20) NOT NULL COMMENT '手机号（MD5存储）',
    reason     VARCHAR(256),
    created_at DATETIME    NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (id),
    UNIQUE KEY uk_phone (phone)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='黑名单';
```

---

## 七、核心流程设计

### 7.1 发送流程

```
调用方 → API接入层
  → 1. 鉴权（AppKey/AppSecret 签名验证）
  → 2. 幂等检查（biz_id Redis/DB 查重）
  → 3. 黑名单检查（phone MD5 → Redis Set）
  → 4. 限频检查（Lua 脚本原子操作 Redis）
  → 5. 模板渲染（变量替换 + 内容校验）
  → 6. 写入 sms_send_record（status=0）
  → 7. 发布消息到 MQ（SendTask）
  → 返回 202 Accepted + recordId

Worker 消费 MQ
  → 8. 路由选择（优先级/权重/实时成功率）
  → 9. 调用供应商 SDK 发送
  → 10. 更新 sms_send_record（status=1/3, provider_msg_id）
  → 11. 若失败 → 判断重试次数 → 切换供应商 → 重新入队（延迟消息）
```

### 7.2 状态回调流程

```
供应商推送 HTTP 回调
  → 1. 签名验证
  → 2. 根据 provider_msg_id 查 sms_send_record
  → 3. 更新 status / report_time
  → 4. 若业务方配置了回调URL → 异步 HTTP 推送
```

### 7.3 路由策略

- **Priority（默认）**：优先级最高且可用的供应商
- **Weighted Round Robin**：按权重轮询
- **Least Failure Rate**：实时统计窗口内成功率，优先选低故障率供应商
- 策略通过 `ProviderRouter` 接口扩展，配置中心动态切换

---

## 八、关键接口设计

### 8.1 发送短信

```
POST /api/v1/sms/send
Content-Type: application/json
Authorization: SMS-HMAC-SHA256 AppKey=xxx,Timestamp=xxx,Nonce=xxx,Signature=xxx

{
  "bizId": "ORDER_20240101_123456",
  "templateCode": "VERIFY_CODE_01",
  "phones": ["13800138000"],
  "variables": { "code": "889966", "expire": "5" }
}

Response 202:
{
  "code": "0",
  "data": { "recordId": "1234567890" }
}
```

### 8.2 查询发送状态

```
GET /api/v1/sms/record/{recordId}

Response 200:
{
  "code": "0",
  "data": {
    "recordId": "1234567890",
    "phone": "138****8000",
    "status": "SUCCESS",
    "providerCode": "ALIYUN",
    "sendTime": "2024-01-01T10:00:00",
    "reportTime": "2024-01-01T10:00:05"
  }
}
```

### 8.3 批量发送

```
POST /api/v1/sms/batch
{
  "templateCode": "NOTIFY_TEMPLATE_01",
  "items": [
    { "bizId": "...", "phone": "138...", "variables": {} },
    ...
  ]
}
```

---

## 九、实施计划

### Phase 1 — 基础框架搭建（第1-2周）

- [ ] Maven 多模块项目初始化（sms-gateway-common / dal / core / api）
- [ ] MySQL 建表脚本 + MyBatis-Plus 代码生成
- [ ] Redis 配置（连接池、序列化）
- [ ] 全局异常处理、统一响应格式
- [ ] API 鉴权过滤器（HMAC-SHA256）
- [ ] 日志框架配置（MDC TraceId）

### Phase 2 — 核心发送链路（第3-4周）

- [ ] 幂等检查实现（Redis + DB 双重）
- [ ] 黑名单模块（Redis Set + DB 同步）
- [ ] 限频模块（Redis Lua 滑动窗口）
- [ ] 模板渲染引擎
- [ ] 供应商适配器接口 + 阿里云实现
- [ ] MQ 发送任务投递与消费
- [ ] 路由策略（Priority）

### Phase 3 — 高级特性（第5-6周）

- [ ] 失败重试（延迟消息 + 退避策略）
- [ ] 腾讯云 / 华为云供应商适配
- [ ] 权重路由 + 最低故障率路由
- [ ] 状态回调接收模块
- [ ] 业务方回调推送（带重试）

### Phase 4 — 管理与监控（第7-8周）

- [ ] 管理后台接口（供应商配置 CRUD / 模板审核）
- [ ] Micrometer 指标埋点（发送量、成功率、延迟）
- [ ] 统计报表接口
- [ ] Docker Compose 编排（MySQL / Redis / RabbitMQ / App）
- [ ] 接口文档（SpringDoc）完善
- [ ] 单元测试 + 集成测试覆盖核心路径

---

## 十、目录结构（最终）

```
sms-gateway/
├── pom.xml                         # 父 POM
├── sms-gateway-common/
│   └── src/main/java/
│       └── com/smsgateway/common/
│           ├── enums/              # 枚举（MsgType, SendStatus, ProviderCode）
│           ├── exception/          # 业务异常体系
│           ├── model/              # 通用 DTO/VO（Result, PageResult）
│           └── util/               # 工具类（PhoneUtils, SignUtils）
├── sms-gateway-dal/
│   └── src/main/java/
│       └── com/smsgateway/dal/
│           ├── entity/             # DB 实体
│           ├── mapper/             # MyBatis Mapper
│           └── repository/         # Repository 封装
├── sms-gateway-core/
│   └── src/main/java/
│       └── com/smsgateway/core/
│           ├── service/            # 核心业务服务
│           ├── router/             # 路由策略
│           ├── provider/           # 供应商接口定义
│           ├── limiter/            # 限频
│           └── template/           # 模板渲染
├── sms-gateway-provider/
│   ├── provider-aliyun/
│   ├── provider-tencent/
│   └── provider-huawei/
├── sms-gateway-api/
│   └── src/main/java/
│       └── com/smsgateway/api/
│           ├── controller/
│           ├── filter/             # 鉴权过滤器
│           └── SmsGatewayApiApplication.java
├── sms-gateway-worker/
│   └── src/main/java/
│       └── com/smsgateway/worker/
│           ├── consumer/           # MQ 消费者
│           └── SmsGatewayWorkerApplication.java
├── sms-gateway-callback/
│   └── src/main/java/
│       └── com/smsgateway/callback/
│           ├── controller/
│           └── SmsGatewayCallbackApplication.java
├── sms-gateway-admin/
│   └── src/main/java/
│       └── com/smsgateway/admin/
│           ├── controller/
│           └── SmsGatewayAdminApplication.java
├── sql/
│   ├── schema.sql
│   └── init_data.sql
└── docker/
    ├── docker-compose.yml
    └── Dockerfile
```
