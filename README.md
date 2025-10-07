# Piggy Metrics

> 本项目基于 [piggymetrics](https://github.com/sqshq/piggymetrics) 搬运，遵循其开源协议（MIT）。

Piggy Metrics 是一个简单的财务顾问应用程序，用于演示 [微服务架构模式](http://martinfowler.com/microservices/)，基于 Spring Boot、Spring Cloud 和 Docker 构建。该项目的主要目的是教学示例，但你也可以 Fork 它并将其扩展为自己的项目！

<br>

![](https://cloud.githubusercontent.com/assets/6069066/13864234/442d6faa-ecb9-11e5-9929-34a9539acde0.png)
![Piggy Metrics](https://cloud.githubusercontent.com/assets/6069066/13830155/572e7552-ebe4-11e5-918f-637a49dff9a2.gif)

## 功能服务

Piggy Metrics 被拆分为三个核心微服务。它们都是围绕特定业务领域构建的独立可部署应用程序。

<img width="880" alt="功能服务" src="https://cloud.githubusercontent.com/assets/6069066/13900465/730f2922-ee20-11e5-8df0-e7b51c668847.png">

#### Account 服务（账户服务）

包含一般输入逻辑和验证：收入/支出项目、储蓄和账户设置。

| 方法   | 路径                  | 描述                 | 用户验证 | UI可用 |
| ---- | ------------------- | ------------------ | :--: | :--: |
| GET  | /accounts/{account} | 获取指定账户数据           |      |      |
| GET  | /accounts/current   | 获取当前账户数据           |   ×  |   ×  |
| GET  | /accounts/demo      | 获取演示账户数据（预填充收入/支出） |      |   ×  |
| PUT  | /accounts/current   | 保存当前账户数据           |   ×  |   ×  |
| POST | /accounts/          | 注册新账户              |      |   ×  |

#### Statistics 服务（统计服务）

对主要统计参数进行计算，并为每个账户捕获时间序列数据。数据点包含标准化后的货币值和时间周期，用于跟踪账户生命周期中的现金流动态。

| 方法  | 路径                    | 描述              | 用户验证 | UI可用 |
| --- | --------------------- | --------------- | :--: | :--: |
| GET | /statistics/{account} | 获取指定账户的统计数据     |      |      |
| GET | /statistics/current   | 获取当前账户的统计数据     |   ×  |   ×  |
| GET | /statistics/demo      | 获取演示账户统计数据      |      |   ×  |
| PUT | /statistics/{account} | 创建或更新账户的时间序列数据点 |      |      |

#### Notification 服务（通知服务）

存储用户的联系方式和通知设置（提醒、备份频率等）。定时任务会从其他服务中收集信息并发送邮件给订阅用户。

| 方法  | 路径                              | 描述         | 用户验证 | UI可用 |
| --- | ------------------------------- | ---------- | :--: | :--: |
| GET | /notifications/settings/current | 获取当前账户通知设置 |   ×  |   ×  |
| PUT | /notifications/settings/current | 保存当前账户通知设置 |   ×  |   ×  |

#### 注意事项

* 每个微服务都有自己的数据库，因此无法绕过 API 直接访问数据。
* 每个服务都使用 MongoDB 作为主数据库。
* 所有服务之间通过 REST API 通信。

---

## 基础设施

[Spring Cloud](https://spring.io/projects/spring-cloud) 提供了强大的工具，用于快速实现常见的分布式系统模式。

<img width="880" alt="基础设施服务" src="https://cloud.githubusercontent.com/assets/6069066/13906840/365c0d94-eefa-11e5-90ad-9d74804ca412.png">

### Config 服务（配置服务）

[Spring Cloud Config](http://cloud.spring.io/spring-cloud-config/spring-cloud-config.html) 是一个水平可扩展的集中式配置服务。它支持本地、Git、Subversion 等存储。

在本项目中，使用 `native profile` 加载本地类路径中的配置文件。配置文件位于 [`config/src/main/resources/shared`](https://github.com/sqshq/PiggyMetrics/tree/master/config/src/main/resources)。

##### 客户端使用方式

Spring Boot 应用只需引入 `spring-cloud-starter-config` 依赖即可自动配置。

应用中只需提供 `bootstrap.yml`：

```yml
spring:
  application:
    name: notification-service
  cloud:
    config:
      uri: http://config:8888
      fail-fast: true
```

##### 动态配置刷新

`@RefreshScope` 注解允许无需重启即可更新配置，例如修改邮件标题内容后通过以下命令刷新：

```bash
curl -H "Authorization: Bearer #token#" -XPOST http://127.0.0.1:8000/notifications/refresh
```

##### 注意事项

* `@RefreshScope` 不适用于 `@Configuration` 类。
* `fail-fast` 表示如果连接配置服务失败，应用会立即停止启动。

---

### Auth 服务（授权服务）

单独的授权服务负责颁发 [OAuth2 token](https://tools.ietf.org/html/rfc6749)，用于用户认证和微服务间通信。

* 使用 Password Credentials 授权用户；
* 使用 Client Credentials 授权服务间访问。

通过 `@PreAuthorize` 控制访问权限：

```java
@PreAuthorize("#oauth2.hasScope('server')")
@RequestMapping(value = "accounts/{name}", method = RequestMethod.GET)
public List<DataPoint> getStatisticsByAccountName(@PathVariable String name) {
    return statisticsService.findByAccountName(name);
}
```

---

### API 网关

API Gateway 是系统的唯一入口，用于路由请求、聚合结果和身份验证。

Spring Cloud 集成了 Netflix 的 [Zuul 网关](http://techblog.netflix.com/2013/06/announcing-zuul-edge-service-in-cloud.html)，使用如下配置路由通知服务：

```yml
zuul:
  routes:
    notification-service:
        path: /notifications/**
        serviceId: notification-service
        stripPrefix: false
```

---

### 服务发现（Service Discovery）

使用 Netflix Eureka 实现。Eureka 允许微服务自动注册、心跳检测与实例发现。

Eureka 控制台可通过 `http://localhost:8761` 访问。

---

### 负载均衡与容错机制

* **Ribbon**：客户端负载均衡。
* **Hystrix**：断路器模式，防止级联故障。
* **Feign**：声明式 HTTP 客户端，简化服务间通信。

---

### 监控面板

使用 [Hystrix Dashboard](https://github.com/Netflix-Skunkworks/hystrix-dashboard) 与 [Turbine](https://github.com/Netflix/Turbine) 实现实时监控。

---

### 日志与分布式追踪

* **ELK（Elasticsearch + Logstash + Kibana）**：集中式日志管理。
* **Spring Cloud Sleuth**：提供分布式追踪 ID（`traceId`、`spanId`），可配合 [Zipkin](https://zipkin.io/) 可视化请求链路。

---

## 自动化部署

通过 Travis CI 实现持续集成与自动构建。每次成功推送后都会在 [Docker Hub](https://hub.docker.com/r/sqshq/) 生成带版本号的镜像。

---

## 快速开始

**系统需求**：至少 4GB RAM。

#### 1. 环境准备

* 安装 Docker 与 Docker Compose。
* 配置 `.env` 文件中的环境变量。
* 执行 `mvn package [-DskipTests]` 构建项目。

#### 2. 生产模式

```bash
docker-compose up
```

#### 3. 开发模式

```bash
docker-compose -f docker-compose.yml -f docker-compose.dev.yml up
```

#### 4. 主要访问端口

* 网关: [http://localhost:80](http://localhost:80)
* Eureka 控制台: [http://localhost:8761](http://localhost:8761)
* Hystrix Dashboard: [http://localhost:9000/hystrix](http://localhost:9000/hystrix)
* RabbitMQ 管理界面: [http://localhost:15672](http://localhost:15672)（账号密码：guest/guest）

---

## 欢迎贡献！

PiggyMetrics 是一个开源项目，欢迎任何形式的改进与贡献。
