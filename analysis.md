我看完了这份 **《Keylys App — Data Display Map & Recommendations》** 文档。它本质上是一份 **财富管理 App（Keylys）的 MVP 产品设计说明书**，定义了：

* 数据来自哪里（Qplix、APA、BFCH）
* 哪些数据要展示给客户
* 前端应该怎么展示
* MVP 第一阶段哪些功能做（Keep）
* 哪些功能以后再做（Skip）

文档来源：

---

# 一、先理解三个核心角色

## 1. Keylys App

面向客户的移动端 App。

类似：

* 瑞银（UBS）财富管理 App
* 瑞士私人银行 App
* Family Office 财富管理门户

客户登录后查看：

* 资产
* 投资组合
* 现金账户
* BTC资产
* 财富结构
* 消息和任务

---

## 2. Qplix（核心数据源）

Qplix 是德国的一套 PMS（Portfolio Management System）。

负责：

* 持仓
* 估值
* 收益率
* 资产配置
* PPLI
* LIE
* Custodian（托管银行）

可以理解成：

```text
Qplix
=
财富管理核心数据库
```

Keylys 主要展示的数据都来自这里。

---

## 3. APA

APA 提供：

```text
现金账户
支付
交易流水
FX
```

类似：

```text
银行账户接口
```

---

## 4. BFCH Backend

文档明确建议：

> 不要直接依赖 Qplix CRM
>
> 自己建设 BFCH Backend

原因：

Qplix CRM 更适合内部顾问使用。

客户 App 需要自己的业务逻辑。

---

BFCH Backend 管理：

```text
任务
消息
文档
BTC转换流程
PPLI流程
用户资料
通知
```

---

# 二、整体系统架构

我帮你画成技术架构：

```text
                ┌──────────┐
                │  Qplix   │
                │ PMS      │
                └────┬─────┘
                     │
                     ▼

               ┌───────────┐
               │ BFCH API  │
               │ Backend   │
               └────┬──────┘
                    │

        ┌───────────┼───────────┐
        ▼                       ▼

   APA API                 BTC Price API
 (现金账户)                (Coingecko)

        ▼                       ▼

             ┌────────────┐
             │ Keylys App │
             └────────────┘
```

---

# 三、MVP要做什么

我统计了一下。

## Portfolio（投资组合）

### 保留

✅ 总资产

```text
Total Portfolio Value
```

首页最大数字。

---

✅ 资产分类

```text
股票
债券
另类资产
Crypto
现金
```

---

✅ 持仓详情

```text
Apple
Tesla
BTC
...
```

---

✅ 资产配置比例

```text
股票 40%
债券 30%
...
```

---

✅ 按结构查看

```text
全部
PPLI
LIE
Direct
```

切换标签。

---

✅ 另类资产

```text
PE
VC
房地产
```

---

### 不做

❌ 收益率曲线

```text
1M
3M
YTD
1Y
```

---

❌ Benchmark

```text
对标SP500
```

---

❌ Performance Attribution

```text
哪个资产贡献收益
```

---

# 四、Cash & Payment

来自 APA。

MVP保留：

## 现金余额

```text
USD Account
CHF Account
EUR Account
```

---

## 可用流动资金

```text
Available Liquidity
```

---

## 交易流水

```text
收入
支出
转账
```

类似银行流水。

---

不做：

❌ 信用卡消费

❌ 支出分析

❌ 汇率展示

---

# 五、Crypto模块

这是文档里比较有意思的部分。

---

## BTC持仓

来源：

```text
Qplix + Price Feed
```

文档明确写：

```text
Qplix保存BTC数量
Coingecko提供实时价格
```

即：

```text
BTC数量 × 实时价格
```

计算总价值。

---

例如：

```text
2 BTC

BTC:
100,000 USD

资产:
200,000 USD
```

---

## Crypto → Fiat

保留

```text
Requested
Executing
Settled
```

进度条。

---

例如：

```text
Step1 提交申请
Step2 审核
Step3 执行
Step4 到账
```

---

## BTC → PPLI

也保留。

说明：

客户可能把 BTC 转入保险结构。

这是 Keylys 的核心业务流程之一。

---

# 六、Wealth Structure（财富结构）

这部分很符合私人银行业务。

---

保留：

```text
All
PPLI
LIE
Direct
```

过滤器。

---

说明：

客户可能同时拥有：

```text
PPLI
LIE
Foundation
Direct Account
```

Keylys 要统一展示。

---

不做：

❌ 结构关系图

```text
客户
 ↓
BFCH
 ↓
保险公司
 ↓
托管银行
```

---

# 七、Communication & Tasks

这一部分全部来自 BFCH Backend。

---

## Task

保留

首页核心模块。

例如：

```text
上传护照
等待签字
确认BTC转换
完成KYC
```

---

## Secure Messaging

保留。

类似：

```text
客户 ↔ 客户经理
```

聊天功能。

---

# 八、My Info

全部由 BFCH Backend 提供。

---

## 保留

### 货币切换

```text
USD
CHF
EUR
HKD
SGD
```

切换后：

```text
所有金额统一换算
```

---

### 通知设置

```text
任务
消息
资产变化
```

---

### Profile

```text
姓名
邮箱
电话
等级
```

---

### KYC状态

```text
Active
Pending
Renewal Due
```

---

### API Key

这里比较特别。

客户可以看到：

```text
API Key
Public Key
```

---

但：

```text
Private Key
```

明确不能展示。

只能服务器保管。

---

### 客户经理

```text
姓名
联系方式
```

---

### 文档中心

```text
报告
对账单
确认函
```

可下载。

---

# 九、如果你是开发团队，我会这样拆解

结合你前端开发背景，这份文档实际上对应下面几个模块：

| 模块                | 数据源               |
| ----------------- | ----------------- |
| Dashboard         | Qplix + APA       |
| Portfolio         | Qplix             |
| Holdings Detail   | Qplix             |
| Cash Accounts     | APA               |
| Transactions      | APA               |
| BTC Module        | Qplix + Coingecko |
| Advisory Workflow | BFCH              |
| Tasks             | BFCH              |
| Messaging         | BFCH              |
| Documents         | BFCH              |
| Profile           | BFCH              |

---

# 十、技术实现建议

如果让我设计 MVP：

### 前端

你熟悉的技术就足够：

```text
Vue3
Vite
Pinia
Axios
Vant
```

---

### Backend

```text
NestJS
MySQL/PostgreSQL
Redis
```

---

### 第三方集成

```text
Qplix API
APA API
Coingecko API
```

---

### 核心表

```text
users
tasks
messages
documents
notifications
btc_conversion_requests
ppli_transfer_requests
```

---

从产品角度看，这个 MVP 的重点不是投资分析，而是：

> **把 Qplix 的财富数据 + APA 的现金数据 + BFCH 的客户服务流程整合到一个私人银行客户门户中。**

换句话说，Keylys 更像一个 **数字化 Family Office / Private Banking App**，而不是一个普通的股票交易软件。
