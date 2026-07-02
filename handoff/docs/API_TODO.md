# 待接接口清单

## 1. 登录与权限

### 获取当前用户

`GET /api/me`

返回：

```json
{
  "id": "u_001",
  "name": "王雪",
  "role": "sales",
  "permissions": ["dashboard:read:self", "customer:read:self", "order:read:self", "order:create"]
}
```

## 2. 数据总览

### 获取总览指标

`GET /api/dashboard/metrics?scope=self&period=this_month`

返回：

```json
{
  "revenue": 127600,
  "pluginCount": 14,
  "orderCount": 9,
  "pendingAuditCount": 2
}
```

### 获取成交趋势

`GET /api/dashboard/revenue-trend?scope=self&start=2026-06-01&end=2026-06-30`

## 3. 客户管理

### 客户列表

`GET /api/customers?scope=self&plan=企业版&channel=销售回填&keyword=杭州`

### 客户详情

`GET /api/customers/{customerId}`

## 4. 订单管理

### 订单列表

`GET /api/orders?scope=self&status=pending_audit&keyword=SO2026`

### 订单详情

`GET /api/orders/{orderId}`

返回中需要包含订单授权码列表。待审核和已驳回订单返回空数组。

```json
{
  "orderNo": "SO202606110018",
  "status": "active",
  "pluginCount": 3,
  "authorizationCodes": [
    {
      "code": "WBS-202606-001-A8K3Q9",
      "pluginIndex": 1,
      "status": "unused"
    }
  ]
}
```

### 回填成交订单

`POST /api/orders/backfill`

请求：

```json
{
  "customerName": "上海映界传媒有限公司",
  "plan": "enterprise",
  "source": "offline_sales",
  "pluginCount": 3,
  "manualPrice": 29800,
  "paymentStatus": "paid",
  "proofNo": "HT-20260611-002",
  "note": "销售回填订单"
}
```

### 财务审核订单

`POST /api/orders/{orderId}/audit`

请求：

```json
{
  "result": "approved",
  "comment": "信息核对无误，同意订单生效"
}
```

规则：

- `result=approved` 时，后端按订单 `pluginCount` 生成授权码。
- 一个插件生成一个授权码，授权码数量必须等于插件数量。
- `result=rejected` 时不生成授权码。
- 审核完成后必须给订单回填销售生成一条审核结果通知。

### 销售订单通知

`GET /api/notifications?scope=self&type=order_audit`

返回：

```json
{
  "unreadCount": 2,
  "items": [
    {
      "id": "n_001",
      "orderNo": "SO202606110017",
      "companyName": "上海映界传媒有限公司",
      "result": "approved",
      "message": "订单已审核通过，已生成 3 个插件授权码。",
      "createdAt": "2026-06-11T10:35:00+08:00",
      "read": false
    }
  ]
}
```

### 标记通知已读

`POST /api/notifications/mark-read`

请求：

```json
{
  "ids": ["n_001", "n_002"]
}
```

## 5. 套餐定价

### 套餐列表

`GET /api/plans`

### 更新套餐

`PUT /api/plans/{planId}`

## 6. 内部账号

### 账号列表

`GET /api/accounts`

### 新增账号

`POST /api/accounts`

## 7. 操作日志

### 日志列表

`GET /api/logs?actor=&action=&start=&end=`

## 8. 代理管理，预留

### 代理商列表

`GET /api/agents`

当前页面为预留展示，正式接口可后置。
