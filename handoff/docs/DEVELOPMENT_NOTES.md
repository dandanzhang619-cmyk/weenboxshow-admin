# 开发落地建议

## 1. 建议拆分方式

当前 `index.html` 是静态原型，建议开发时拆成以下结构：

```text
src/
  app/
    routes/
      Dashboard
      Customers
      Orders
      Pricing
      Accounts
      Logs
      Agents
  components/
    Layout/
      Sidebar
      Topbar
    common/
      Button
      Card
      Modal
      Table
      Tag
      FilterBar
    business/
      RoleSwitcher
      OrderDetailModal
      OrderAuditModal
      PurchaseBackfillModal
      PricingPlanCard
  services/
    auth
    customers
    orders
    pricing
    accounts
    logs
  store/
    session
    permissions
```

## 2. 静态原型中的关键交互

- 左侧导航切换页面。
- 顶部角色切换，演示管理员、财务、销售三种视角。
- 销售视角过滤本人数据。
- 订单详情弹窗。
- 订单审核弹窗。
- 回填成交订单弹窗。
- 套餐编辑弹窗。
- 自定义时间筛选和图表展示。
- 套餐分布圆环悬停。

## 3. 需要从前端演示改为后端控制的部分

- 当前角色权限。
- 当前登录用户信息。
- 销售数据隔离。
- 订单审核权限。
- 客户列表筛选。
- 订单状态流转。
- 操作日志写入。
- 套餐价格和插件数量配置。

## 4. 权限控制建议

前端只做展示控制，后端必须做真实权限校验。

建议权限点：

- `dashboard:read:all`
- `dashboard:read:self`
- `customer:read:all`
- `customer:read:self`
- `order:read:all`
- `order:read:self`
- `order:create`
- `order:audit`
- `pricing:update`
- `account:manage`
- `log:read`
- `agent:read`

## 5. 订单状态建议

```text
draft             草稿
pending_audit     待财务审核
active            已生效
rejected          已驳回
expired           已到期
```

## 6. 注意事项

- 不要把审核权限放到管理员角色。
- 不要让销售看到其他销售的客户和订单。
- 不要在前端只靠隐藏按钮实现权限，接口也必须校验。
- 一个客户只保留一笔当前订单，新购、续费、升级和扩容都更新客户当前订单配置。
- 插件数量是核心统计口径。
