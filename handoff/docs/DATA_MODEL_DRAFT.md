# 数据模型草案

## User

```json
{
  "id": "u_001",
  "name": "王雪",
  "role": "sales",
  "status": "active",
  "lastLoginAt": "2026-06-30T09:18:00+08:00"
}
```

角色：

- `admin` 管理员
- `finance` 财务
- `sales` 销售

## Customer

```json
{
  "id": "c_001",
  "name": "杭州知行科技有限公司",
  "currentPlan": "enterprise",
  "serviceStatus": "active",
  "expiresAt": "2027-06-10",
  "pluginCount": 3,
  "channel": "offline_sales",
  "ownerId": "u_sales_001",
  "ownerName": "王雪"
}
```

## Order

```json
{
  "id": "o_001",
  "orderNo": "SO202606110018",
  "customerId": "c_001",
  "customerName": "杭州知行科技有限公司",
  "plan": "enterprise",
  "pluginCount": 3,
  "source": "offline_sales",
  "manualPrice": 29800,
  "ownerId": "u_sales_001",
  "ownerName": "王雪",
  "status": "active",
  "proofNo": "HT-20260611-001",
  "expiresAt": "2027-06-10",
  "createdAt": "2026-06-11T10:32:00+08:00",
  "auditedBy": "u_finance_001",
  "auditedAt": "2026-06-11T10:35:00+08:00"
}
```

订单状态：

- `pending_audit`
- `active`
- `rejected`
- `expired`

## Plan

```json
{
  "id": "plan_enterprise",
  "name": "企业版",
  "pricePerYear": 29800,
  "defaultPluginCount": 3,
  "status": "on_sale",
  "description": "适合同时保护多个系统或多台服务器"
}
```

## OperationLog

```json
{
  "id": "log_001",
  "actorId": "u_finance_001",
  "actorName": "周财务",
  "actorRole": "finance",
  "action": "audit_order",
  "target": "SO202606110017",
  "result": "success",
  "createdAt": "2026-06-30T15:30:00+08:00"
}
```
