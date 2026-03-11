# URL Shortener 短链接服务

一个基于 Spring Boot 构建的短链接服务，能够将长网址转换为短链接。

## 技术栈

- Java 17
- Spring Boot 3.2.0
- Spring Data JPA
- MySQL 8.x
- Maven

## 数据库设计

### 表结构：url_mapping

| 字段名 | 类型 | 说明 |
|--------|------|------|
| id | BIGINT | 主键，自增 |
| original_url | VARCHAR(2048) | 原始长链接 |
| short_code | VARCHAR(10) | 短码，唯一索引 |
| created_at | DATETIME | 创建时间 |

## 快速开始

### 1. 环境准备

- JDK 17+
- Maven 3.6+
- MySQL 8.x

### 2. 创建数据库

打开MySQL命令行工具，执行以下SQL脚本：

```bash
mysql -u root -p
```

登录后执行以下SQL：

```sql
CREATE DATABASE IF NOT EXISTS url_shortener;

USE url_shortener;

CREATE TABLE IF NOT EXISTS url_mapping (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    original_url VARCHAR(2048) NOT NULL,
    short_code VARCHAR(10) NOT NULL UNIQUE,
    created_at DATETIME NOT NULL
);

CREATE INDEX idx_short_code ON url_mapping(short_code);

EXIT;
```

或者直接在命令行执行：

```bash
mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS url_shortener; USE url_shortener; CREATE TABLE IF NOT EXISTS url_mapping (id BIGINT AUTO_INCREMENT PRIMARY KEY, original_url VARCHAR(2048) NOT NULL, short_code VARCHAR(10) NOT NULL UNIQUE, created_at DATETIME NOT NULL); CREATE INDEX idx_short_code ON url_mapping(short_code);"
```

### 3. 配置数据库连接

编辑 `src/main/resources/application.properties`，修改数据库连接信息：

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/url_shortener?useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true
spring.datasource.username=root  # 使用本地MySQL的root用户
spring.datasource.password=root  # 这里需要修改为你的MySQL root用户密码
```

**注意**：如果使用本地MySQL的root用户，必须将 `spring.datasource.password` 的值修改为你的MySQL root用户的实际密码。

### 4. 构建项目

```bash
mvn clean package
```

### 5. 运行项目

```bash
java -jar target/url-shortener-1.0.0.jar
```

或者使用 Maven 直接运行：

```bash
mvn spring-boot:run
```

服务将在 `http://localhost:8080` 启动。

## API 接口说明

### 1. 创建短链接

**请求**

```
POST /api/shorten
Content-Type: application/json
```

**请求体**

```json
{
    "url": "https://www.example.com/a-very-long-url-that-needs-to-be-shortened"
}
```

**成功响应**

```json
{
    "shortUrl": "http://localhost:8080/6a8Bcd"
}
```

### 2. 重定向到原始链接

**请求**

```
GET /{short_code}
```

**响应**

- 找到对应链接：返回 `302 Found`，Location 头指向原始长链接
- 未找到链接：返回 `404 Not Found`

## 测试示例

### 使用 PowerShell 测试（Windows推荐）

1. **创建短链接**

```powershell
Invoke-WebRequest -Uri "http://localhost:8080/api/shorten" -Method POST -ContentType "application/json" -Body '{"url": "https://www.google.com"}' -UseBasicParsing
```

**预期响应**：
```json
{"shortUrl":"http://localhost:8080/hpmoDf"}
```

2. **访问短链接（重定向）**

```powershell
Invoke-WebRequest -Uri "http://localhost:8080/hpmoDf" -Method GET -UseBasicParsing -MaximumRedirection 0
```

**预期响应**：
- 状态码：302
- Location头：`https://www.google.com`

3. **测试不存在的短码**

```powershell
Invoke-WebRequest -Uri "http://localhost:8080/invalidCode" -Method GET -UseBasicParsing -MaximumRedirection 0
```

**预期响应**：
- 状态码：404

### 使用 curl 测试（Linux/Mac）

1. 创建短链接

```bash
curl -X POST http://localhost:8080/api/shorten \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.google.com"}'
```

2. 访问短链接（重定向）

```bash
curl -I http://localhost:8080/6a8Bcd
```

### 使用浏览器测试

1. **创建短链接**
   - 使用 Postman 或其他API测试工具
   - 发送 POST 请求到 `http://localhost:8080/api/shorten`
   - 请求体：`{"url": "https://www.example.com"}`
   - 复制返回的短链接

2. **访问短链接**
   - 直接在浏览器地址栏输入短链接
   - 浏览器会自动跳转到原始网址

### 测试验证

以下是完整的测试流程示例：

```powershell
# 测试1：创建短链接
Invoke-WebRequest -Uri "http://localhost:8080/api/shorten" -Method POST -ContentType "application/json" -Body '{"url": "https://www.google.com"}' -UseBasicParsing

# 测试2：重定向到原始链接（将上面的短码替换为实际返回的短码）
Invoke-WebRequest -Uri "http://localhost:8080/hpmoDf" -Method GET -UseBasicParsing -MaximumRedirection 0

# 测试3：测试不存在的短码
Invoke-WebRequest -Uri "http://localhost:8080/invalidCode" -Method GET -UseBasicParsing -MaximumRedirection 0

# 测试4：验证短码唯一性
Invoke-WebRequest -Uri "http://localhost:8080/api/shorten" -Method POST -ContentType "application/json" -Body '{"url": "https://www.baidu.com"}' -UseBasicParsing
```

## 项目结构

```
src/main/java/com/example/urlshortener/
├── UrlShortenerApplication.java    # 启动类
├── controller/
│   └── UrlShortenerController.java # 控制器层
├── service/
│   └── UrlShortenerService.java    # 服务层
├── repository/
│   └── UrlMappingRepository.java   # 数据访问层
├── entity/
│   └── UrlMapping.java             # 实体类
├── dto/
│   ├── ShortenRequest.java         # 请求DTO
│   └── ShortenResponse.java        # 响应DTO
└── exception/
    └── GlobalExceptionHandler.java # 全局异常处理
```
