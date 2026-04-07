# SMS Gateway 短信网关

企业级短信网关系统，对接多家短信服务商（阿里云、腾讯云、华为云），为上游业务系统提供统一的短信发送接口，具备路由调度、失败重试、状态回调、流量控制等核心能力。

---

## 功能特性

- **统一接入**：单一 API 接入，屏蔽底层多供应商差异
- **智能路由**：支持优先级、权重、最低故障率三种路由策略
- **失败重试**：自动切换备用供应商，指数退避重试
- **状态回调**：接收供应商状态报告，异步推送业务方
- **流量控制**：按手机号 / 账号维度滑动窗口限频
- **黑名单**：手机号黑名单拦截，防止违规发送
- **消息模板**：统一模板管理，变量替换，多供应商模板映射
- **多租户**：AppKey/AppSecret 鉴权，每租户独立限流配置
- **安全**：HMAC-SHA256 签名，手机号脱敏，敏感数据 AES-256 加密

---

## 技术栈

| 技术 | 版本 | 用途 |
|------|------|------|
| Java | 17 | 主语言 |
| Spring Boot | 3.2 | 应用框架 |
| MyBatis-Plus | 3.5 | ORM |
| MySQL | 8.0 | 主存储 |
| Redis | 7.x | 缓存、限频、幂等 |
| RabbitMQ | 3.12 | 异步发送任务 |
| Maven | 3.9 | 多模块构建 |
| Docker Compose | - | 本地环境编排 |

---

## 模块结构

```
sms-gateway/
├── sms-gateway-common/      # 公共模块：枚举、异常、工具类、通用模型
├── sms-gateway-dal/         # 数据访问层：Entity、Mapper、Repository
├── sms-gateway-core/        # 核心业务：路由、限频、模板渲染、发送服务
├── sms-gateway-provider/    # 供应商适配层
│   ├── provider-aliyun/     #   阿里云 SMS
│   ├── provider-tencent/    #   腾讯云 SMS
│   └── provider-huawei/     #   华为云 SMS
├── sms-gateway-api/         # 对外 REST 接口（发送、查询）
├── sms-gateway-worker/      # MQ 消费者，执行实际发送与重试
├── sms-gateway-callback/    # 供应商状态回调接收
└── sms-gateway-admin/       # 管理后台接口（供应商配置、模板审核）
```

---

## 快速开始

### 前置依赖

- JDK 17+
- Maven 3.9+
- Docker & Docker Compose

### 启动基础设施

```bash
docker compose -f docker/docker-compose.yml up -d
```

启动 MySQL、Redis、RabbitMQ。

### 初始化数据库

```bash
mysql -h 127.0.0.1 -u root -p sms_gateway < sql/schema.sql
mysql -h 127.0.0.1 -u root -p sms_gateway < sql/init_data.sql
```

### 编译运行

```bash
mvn clean package -DskipTests
java -jar sms-gateway-api/target/sms-gateway-api.jar --spring.profiles.active=dev
```

---

## 接口示例

### 发送短信

```bash
POST /api/v1/sms/send
Authorization: SMS-HMAC-SHA256 AppKey=xxx,Timestamp=xxx,Nonce=xxx,Signature=xxx
Content-Type: application/json

{
  "bizId": "ORDER_20240101_123456",
  "templateCode": "VERIFY_CODE_01",
  "phones": ["13800138000"],
  "variables": { "code": "889966", "expire": "5" }
}
```

响应：

```json
{
  "code": "0",
  "message": "success",
  "data": { "recordId": "1234567890" }
}
```

### 查询发送状态

```bash
GET /api/v1/sms/record/1234567890
```

---

## 系统架构

```
业务系统
   │ HTTP REST
   ▼
sms-gateway-api（鉴权 / 限频 / 幂等 / 黑名单）
   │                    │
写入 DB             投递 MQ
   │                    │
MySQL            sms-gateway-worker（路由 / 发送 / 重试）
                         │
              ┌──────────┼──────────┐
           阿里云      腾讯云      华为云
              └──────────┼──────────┘
                    状态回调
              sms-gateway-callback
```

---

## 文档

- [技术方案与实施计划](./plan.md)
- [代码规范](./CLAUDE.md)

---

## License

MIT
