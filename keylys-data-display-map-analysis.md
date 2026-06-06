# Keylys 数据展示地图分析

来源文档：`Keylys_Data_Display_Map.docx.pdf`

## 概要

该文档定义了 Keylys 客户端 App 在 MVP Phase 1 阶段的数据展示范围。它将每一个面向客户展示的数据点映射到对应的数据源、建议的 UI 展示方式，以及 MVP 阶段是否保留。

最重要的架构结论是：后端应作为一个受控的数据聚合层，统一整合外部供应商 API 与 BFCH 自有的客户端交互数据，而不是把供应商系统直接暴露给客户端。

## 数据源

### Qplix

Qplix 是投资组合管理系统的数据源。

它提供：

- 持仓
- 估值
- 资产类别
- 绩效数据
- 财富结构，例如 PPLI、LIE、Direct
- 托管方数据

文档提到，Qplix 也包含一个顾问端 CRM 模块，用于 KYC、开户流程和客户主数据管理。该 CRM 数据属于内部或运营用途，不应直接暴露给 Keylys 客户端 App。

### APA

APA 提供支付和现金相关数据。

它提供：

- 支付账户
- 现金余额
- 交易历史
- FX 相关数据

APA 的具体集成范围仍需在拿到 API 凭证和接口细节后进一步确认。

### BFCH Backend

BFCH 应构建自己的轻量级后端，用于承载面向客户的交互数据。

它应处理：

- 任务管理
- 安全消息
- BTC 转换流程
- PPLI 步骤追踪
- 文档交付
- 客户资料
- App 设置
- 客户经理联系方式

文档明确建议：BFCH 应自建后端，而不是依赖 Qplix CRM API 来提供客户端侧数据。

## MVP 范围

文档列出了约 39 个可展示数据项。

- Keep：23 项
- Skip：16 项

MVP 的重点是提供有用的客户可见性和交互能力，而不是复杂的投资分析功能。

MVP 重点区域：

- 基础投资组合总览
- 资产类别和持仓明细
- 现金余额和交易历史
- BTC 价值和转换流程状态
- PPLI 转账追踪
- 任务追踪
- 安全消息
- 资料和偏好管理
- 密钥展示
- 最近文档交付

## 建议的 NestJS 模块边界

### Portfolio Module

数据源：Qplix

职责：

- 总投资组合价值
- 按资产类别分组的持仓
- 单个持仓明细
- 各资产类别的资产配置比例
- 财富结构筛选：All、PPLI、LIE、Direct
- 非流动性资产和另类资产持仓

建议接口：

- `GET /portfolio/summary`
- `GET /portfolio/asset-classes`
- `GET /portfolio/positions`
- `GET /portfolio/structures`

### Cash Module

数据源：APA

职责：

- 按 APA 账户和币种展示现金余额
- 汇总可用流动性
- 支付交易历史

建议接口：

- `GET /cash/accounts`
- `GET /cash/liquidity`
- `GET /cash/transactions`

### Crypto Module

数据源：Qplix、外部价格源、BFCH Backend

职责：

- BTC 持仓价值
- BTC 实时市场价格
- BTC 24 小时价格变化
- Crypto-to-fiat 转换状态
- BTC-to-PPLI 出资转账状态

建议接口：

- `GET /crypto/btc/summary`
- `GET /crypto/conversions`
- `GET /crypto/ppli-transfers`

### Tasks Module

数据源：BFCH Backend

职责：

- 客户行动清单
- 负责人分配
- 任务状态
- 截止日期
- 下一步追踪

建议接口：

- `GET /tasks`
- `POST /tasks`
- `PATCH /tasks/:id`

### Messages Module

数据源：BFCH Backend

职责：

- 安全消息线程
- 与客户经理或私人银行家的消息沟通

建议接口：

- `GET /messages/threads`
- `GET /messages/threads/:id`
- `POST /messages/threads/:id/messages`

### Documents Module

数据源：BFCH Backend

职责：

- 最近文档
- 报告
- 对账单
- 确认文件
- 安全下载链接

建议接口：

- `GET /documents/recent`
- `GET /documents`
- `GET /documents/:id/download`

### Profile Module

数据源：BFCH Backend

职责：

- 只读客户资料
- 展示币种偏好
- 通知偏好
- KYC 状态
- 客户经理联系方式

建议接口：

- `GET /profile`
- `PATCH /profile/preferences`
- `GET /profile/account-manager`

### Keys Module

数据源：BFCH Backend

职责：

- 脱敏展示 API key
- API key 复制流程
- 展示 public key
- 从普通 UI 展示中排除 private key

建议接口：

- `GET /keys/api-key`
- `GET /keys/public-key`

Private key 不应直接展示。若业务确实需要导出，应通过单独的安全流程完成。

## MVP 保留项

### Portfolio and Holdings

- 跨所有结构的总投资组合价值
- 按资产类别展示持仓
- 单个持仓明细
- 每个资产类别的资产配置比例
- 汇总结构筛选：All、PPLI、LIE、Direct
- 非流动性资产和另类资产持仓

### Cash and Payments

- 按 APA 账户和币种展示现金余额
- 汇总可用流动性
- 支付交易历史

### Crypto and BTC

- 使用 Qplix 声明持仓和外部实时市场价格计算 BTC 持仓价值
- Crypto-to-fiat 转换状态
- BTC-to-PPLI 出资转账状态

### Wealth Structure

- 以结构筛选器形式展示财富实体列表

### Communication and Tasks

- 任务和下一步追踪器
- 与客户经理或私人银行家的安全消息

### My Info

- 展示币种偏好
- 通知偏好
- 只读客户资料
- KYC 状态
- API key
- Public key
- 客户经理或私人银行家联系方式
- 最近文档

## MVP 跳过项

以下项目明确不在 MVP 范围内：

- 未偿还贷款和担保
- 时间加权收益率 TWR
- 资金加权收益率 MWR 或 IRR
- 绩效贡献
- 基准比较
- 投资组合构成随时间变化
- FX 头寸和指示性汇率
- 卡余额和近期卡消费
- 支出分类
- 钱包声明状态和所有权上下文
- 转换报价和指示性价格
- 实体结构图
- 托管方开户状态
- PPLI 资格评估结果
- 按结构划分的文档室
- Private key 展示

## 关键产品和技术风险

### 币种转换定义不清

文档将“展示币种偏好”保留在 MVP 中，但同时跳过了 FX 头寸和指示性汇率。

如果所有展示金额都需要在 CHF、USD、EUR、HKD、SGD 之间转换，后端仍然需要可靠的 FX 汇率来源和清晰的转换规则。

### API Key 安全风险

文档保留了 API key 的脱敏展示和复制按钮。

这需要谨慎的安全控制：

- 身份认证和授权
- 审计日志
- 默认脱敏展示
- 显式 reveal 或 copy 动作
- 密钥轮换支持
- 过期和吊销支持

### BTC 价格源依赖

BTC 价值依赖 Qplix 声明持仓乘以实时市场价格。

外部价格源不属于三大主数据源之一，需要单独选型，并设计缓存、错误处理和降级行为。

### BFCH Backend 是关键路径

BFCH Backend 承载了大量 MVP 关键交互，包括任务、消息、流程、文档、资料、设置和密钥展示。

这意味着后端不是 Qplix 和 APA 的薄代理。它需要自己的持久化模型和授权层。

### 供应商数据隔离

Qplix CRM 属于内部系统，不应直接暴露给客户端 App。

后端应强制执行：

- 数据最小化
- 按客户维度授权
- 过滤供应商响应
- 基于 DTO 返回客户端响应
- 便于审计的数据访问模式

## 建议的实现优先级

1. 建立身份认证、授权和客户范围隔离。
2. 为资料、偏好、任务、消息、文档和流程状态构建 BFCH 自有持久化。
3. 增加 Qplix 集成门面，用于投资组合和持仓。
4. 增加 APA 集成门面，用于现金余额和交易。
5. 增加外部价格源集成，用于 BTC 估值。
6. 增加安全密钥处理和审计日志。
7. 增加匹配 MVP 展示模型的 DTO，避免泄露供应商原始 schema。

## 后端设计原则

Keylys 后端应是一个对客户端安全的编排层。

它应将 Qplix、APA、外部市场数据和 BFCH 自有记录组合成稳定的 App-facing API，同时向客户端隐藏供应商复杂性和敏感的内部系统。
