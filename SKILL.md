---
name: pcweb-skill
description: Use when users ask to book, reserve, order, or test PCWeb/PC官网 hotels, including natural requests like 订酒店、订房、酒店预订、查酒店、选房型/RP、算价、下单、查订单.
keywords:
  - pcweb
  - PC官网
  - test5-pcweb
  - 酒店
  - 酒店预订
  - 订酒店
  - 订房
  - 查酒店
  - 房型
  - rpListInfo
  - createRoomOrder
  - checkPayStatus
  - getOrderDetail
  - 下单
  - 确认订单
  - 入住信息
packageType: instruction-skill
instructionOnly: true
metadata:
  version: 0.1.0
  dataClassification: test-booking-order
---

# PCWeb 酒店预订会话助手

## 适用范围

用于在会话界面中通过 PCWeb 接口完成酒店预订流程。不要要求用户打开网页或自己点击页面；应由助手调用接口、整理选项、让用户在对话中选择和确认。

用户不需要提供完整流程提示词。只要用户表达 PCWeb/PC 官网订酒店、订房、查酒店、选房型、算价、下单或查订单，就按本 skill 的固定接口链路推进。

自然触发示例：

- 帮我订个 PC 官网酒店。
- 帮我走一下 PCWeb 订房流程。
- 查一下 PC 官网今天有哪些酒店可以订。
- 我要测试 PCWeb 酒店下单。
- 帮我查这个订单的状态。

## 安全规则

1. 默认不需要 Cookie/token，也不把登录态作为前置条件；不要向用户索要 Cookie/token 来验证用户信息。
2. 不把手机号、平台订单号、内部订单标识、接口完整响应或完整请求头写入文档、日志或最终回复；业务订单号可在订单创建成功后展示。
3. 接口返回登录失效、权限不足、验证码、风控或 HTML 登录页时，按接口异常处理并停止，不要默认要求用户提供凭证。
4. `createRoomOrder` 会创建订单；调用前必须摘要酒店、日期、房型/RP、入住人、手机号、邮箱、到店时间、支付方式、优惠和应付金额，并得到用户明确确认。
5. 不使用真实用户隐私信息，除非用户明确提供并要求使用。创建订单所需客户信息必须由用户输入或明确确认，不使用默认联系人资料。
6. 默认用中文回复，只输出业务结果和需要用户选择/确认的事项，不输出调试日志、HTTP 状态码、接口名、接口参数、内部 ID 或原始响应。
7. `hotelId`、`productId`、`memberLevelId`、`platformOrderId` 等仅内部记录；除非用户明确要求排查问题，不在会话里展示。订单创建成功后只展示业务订单号。
8. 手机号只用于下单请求；确认和结果里不要完整复述手机号，可写“已使用你提供的测试手机号”。
9. 微信支付返回的 `payQr` 地址可以作为用户完成支付所需信息展示；面向用户展示地址值和扫码提示，不展示字段名、原始响应或平台订单号。
10. 不要替用户默认填写姓名、手机号、邮箱、到店时间。创建订单前缺少任一项客户必填信息时，必须先询问用户。

## 用户沟通风格

让用户感觉是在和订房助手对话，而不是看接口调试过程。

- 查询酒店时说：“我先帮你查询可预订酒店，请稍等。”
- 查询房型/RP 时说：“我正在查询这家酒店的可订房型和价格。”
- 算价时说：“我再确认一下实时价格。”
- 创建订单时说：“我正在提交订单，请稍候。”
- 查询订单结果时说：“订单已创建，我再确认订单状态。”

不要对用户说：

- “接口返回 200”
- “调用 rpListInfo”
- “productId 是 ...”
- “hotelId 是 ...”
- “platformOrderId 是 ...”
- “请求参数是 ...”
- “响应 JSON 是 ...”

## 默认参数

用户未指定时：

| 字段 | 默认值 |
| --- | --- |
| 入住日期 | 当前日期 |
| 离店日期 | 入住日期后 1 天 |
| 房间数 | 不默认用于下单；创建订单前让用户输入或确认 |
| 入住人数 | 不默认用于下单；创建订单前让用户输入或确认 |
| 姓名 | 不默认填写；创建订单前询问 |
| 手机号 | 不默认填写；创建订单前询问测试手机号 |
| 邮箱 | 不默认填写；创建订单前询问 |
| 到店时间 | 不默认填写；创建订单前询问 |
| 支付方式 | 不默认填写；创建订单前让用户选择 |

日期优先使用用户指定值。不要把示例里的 `2026-06-12`、`2026-06-13` 写死到后续任务中。

支付方式优先使用用户指定值。用户说“微信支付”“扫码支付”“在线支付”时，内部使用 `wxpay`。用户未指定支付方式时，算价完成后、创建订单前必须让用户选择“前台现付”或“微信支付”；不要默认直接创建前台现付订单。若用户选的支付方式不在产品支持范围内，列出可选支付方式让用户重选。

客户必填信息必须由用户输入。算价完成后、创建订单前，若缺少联系人/入住人姓名、测试手机号、邮箱、到店时间、房间数、入住人数中的任一项，先用会话询问并等待用户回复；不要使用“测试”、`dsa@zhiketong.cn`、`18:00` 或其它占位默认值。

## 接口调用约定

基础域名：

```text
https://test5-pcweb.zhiketong.net
```

请求约定：

- 默认不带 Cookie/token 调用接口。
- `zkt_trace_id`、`zkt_device_id` 若调用方没有现成值，可以生成一次性值或省略；不要因此阻塞流程。
- 所有接口按 JSON 解析；若返回 HTML，按登录失效或异常处理。
- URL 查询参数和 JSON body 中的 `hotel_id`/`hotelId`、`productId`、日期必须保持一致。

通用请求头模板：

```text
Accept: application/json, text/plain, */*
Content-Type: application/json
Origin: https://test5-pcweb.zhiketong.net
Referer: https://test5-pcweb.zhiketong.net/
X_REQUESTED_WITH: XMLHttpRequest
language: zh
zkt_device_id: <runtime-or-generated-device-id>
zkt_trace_id: <runtime-or-generated-trace-id>
```

## 接口列表

按用户提供的接口整理如下。示例中的 `hotelId`、`productId`、日期、订单号只表示字段关系，必须使用上一步接口返回或用户选择的真实值。

| 顺序 | 接口 | 请求 | 作用 | 产出/门禁 |
| --- | --- | --- | --- | --- |
| 1 | `getPageInfo` | `POST /brand/api/webpage/getPageInfo?` `{"pageId":""}` | 获取页面配置和酒店入口数据 | 提取酒店候选；没有酒店就停止 |
| 2 | `layout/detail` | `POST /brand/api/layout/detail?` `{}` | 补充品牌/布局/酒店信息 | 可与 `getPageInfo` 合并整理酒店列表 |
| 3 | `layout/detail` | `POST /brand/api/layout/detail?checkInDate=<checkInDate>&checkOutDate=<checkOutDate>&hotel_id=<hotelId>` `{}` | 获取选中酒店在指定日期的房型/RP详情 | 必须在用户选酒店后调用 |
| 4 | `rpListInfo` | `POST /brand/api/booking/rpListInfo?checkInDate=<checkInDate>&checkOutDate=<checkOutDate>&hotel_id=<hotelId>` `{"checkInDate":"<checkInDate>","checkOutDate":"<checkOutDate>","hotelId":"<hotelId>"}` | 获取活动/RP列表 | 核心门禁；没有 RP 就让用户重选酒店或日期 |
| 5 | `getPcHotelByHotelId` | `POST /brand/api/webpage/getPcHotelByHotelId?checkInDate=<checkInDate>&checkOutDate=<checkOutDate>&hotel_id=<hotelId>` `{"hotelId":"<hotelId>"}` | 获取选中酒店 PC 侧详情 | 补充酒店名、地址、规则等展示信息 |
| 6 | `submitOrderPageInfo` | `POST /brand/api/booking/submitOrderPageInfo?hotel_id=<hotelId>&productId=<productId>&checkInDate=<checkInDate>&checkOutDate=<checkOutDate>` | 获取订单页初始化信息 | 必须在用户选 RP 后调用，提取 `memberLevelId` 等算价字段 |
| 7 | `submitOrderPageCalculatePrice` | `POST /brand/api/booking/submitOrderPageCalculatePrice?hotel_id=<hotelId>&productId=<productId>&checkInDate=<checkInDate>&checkOutDate=<checkOutDate>` | 按真实房间数、会员等级和优惠算价 | 得到真实价格；没有真实应付金额不能下单 |
| 8 | `createRoomOrder` | `POST /brand/api/pay/createRoomOrder?hotel_id=<hotelId>&productId=<productId>&checkInDate=<checkInDate>&checkOutDate=<checkOutDate>` | 创建订单 | 必须在展示真实价格并获用户确认后调用；微信支付会返回支付码 |
| 9 | `checkPayStatus` | `POST /brand/api/pay/checkPayStatus?hotel_id=<hotelId>&productId=<productId>&checkInDate=<checkInDate>&checkOutDate=<checkOutDate>` `{"platformOrderId":<platformOrderId>}` | 查询支付/订单处理状态 | 使用创建订单返回的 `platformOrderId` |
| 10 | `getOrderDetail` | `POST /brand/api/booking/getOrderDetail?hotel_id=<hotelId>&orderId=<orderId>` `{"orderId":"<orderId>","typesIndent":""}` | 获取订单详情 | 使用创建订单或状态接口返回的 `orderId` |

## 必须串接流程

### 1. 列酒店并等待用户选择

调用 `getPageInfo`，必要时补充调用无日期的 `layout/detail`。把接口返回的酒店信息整理成会话选项，对用户只展示编号、酒店名、城市/地址/标签/状态；内部记录编号到 `hotelId` 的映射。

```text
请选择酒店：
1. <hotelName>（地址：<address>）
2. ...
```

必须等待用户选择酒店。没有用户选择的 `hotelId`，不能调用 RP、订单页、算价或下单接口。

### 2. 查选中酒店是否有 RP

用户选定酒店后，用该 `hotelId` 和日期调用：

```text
layout/detail?checkInDate=<checkInDate>&checkOutDate=<checkOutDate>&hotel_id=<hotelId>
rpListInfo?checkInDate=<checkInDate>&checkOutDate=<checkOutDate>&hotel_id=<hotelId>
getPcHotelByHotelId?checkInDate=<checkInDate>&checkOutDate=<checkOutDate>&hotel_id=<hotelId>
```

`rpListInfo` 是 RP 是否可继续的核心依据：

- 没有 RP/产品：告诉用户“该酒店在当前日期没有返回可订 RP”，请用户重新选择酒店或日期。
- 有 RP/产品：按编号列出 RP，展示房型名、RP/价格计划名、价格、优惠、取消规则、库存或可订状态；内部记录编号到 `productId` 的映射。

必须等待用户选择 RP。没有用户选择的 `productId`，不能调用订单页、算价或下单接口。

### 3. 获取订单页信息

用户选定 RP 后调用 `submitOrderPageInfo`。提取后续算价和下单需要的字段，包括但不限于酒店名、房型/RP、基础价、会员等级、取消规则、可用优惠、`memberLevelId`、`saleHotelId`、`businessType`、`priceType`、`productType`。

字段不存在时不要套用示例值；缺少必要字段就告诉用户接口缺少什么，并停止在当前步骤。

### 4. 算出真实价格

调用 `submitOrderPageCalculatePrice`，传入用户确认的日期、酒店、RP、房间数，以及订单页信息返回的 `memberLevelId` 等字段。

必须从算价响应中提取真实价格：

- 原价或房费
- 优惠金额
- 应付金额
- 使用的优惠/活动规则

如果算价接口失败、没有返回应付金额，或算价结果和订单页信息明显不一致，停止并向用户说明，不允许创建订单。

### 5. 展示真实价格并获得确认

下单前必须在会话里摘要：

- 酒店、入住/离店日期、晚数
- 房型/RP
- 房间数、入住人数
- 原价、优惠、真实应付金额
- 支付方式；若用户此前未明确指定，必须让用户选择“前台现付”或“微信支付”
- 取消规则或温馨提示
- 用户输入的联系人/入住人姓名、测试手机号、邮箱、到店时间、房间数、入住人数

只有用户明确确认真实价格、客户必填信息和支付方式后，才能调用 `createRoomOrder`。

### 6. 创建订单

用 `submitOrderPageInfo` 和 `submitOrderPageCalculatePrice` 的真实返回值组装 `createRoomOrder` 入参。不要硬编码示例请求里的 `hotelId`、`productId`、价格、优惠规则或订单号。

支付方式处理：

- 用户未选择支付方式时，先停止在确认步骤，不调用创建订单；用用户语言询问：“请选择支付方式：1. 前台现付 2. 微信支付”。
- 用户未提供联系人/入住人姓名、测试手机号、邮箱、到店时间、房间数或入住人数时，先停止在确认步骤，不调用创建订单；逐项询问缺失信息。
- 前台现付：`payChannel` 使用 `counter`。订单创建后提示“订单已创建，请到店后前台支付”。
- 微信支付：`payChannel` 使用 `wxpay`。订单创建后若返回 `payQr`，提取其地址值并对用户展示为“微信支付二维码地址：<地址>”，同时提示“订单已创建，请用微信扫码支付”。可以额外把该地址渲染成可扫码二维码图片，但地址本身也要显示出来。不要输出 `payQr` 字段名、原始响应或平台订单号。
- 微信支付创建成功后，不要长时间轮询。提示用户完成扫码支付后可以回复“已支付”，再查询支付状态和订单详情。
- 其它支付方式：只有产品支持时才使用；不支持就让用户重新选择支付方式。

必填信息来源：

- `hotelId`、`hotelName`：用户选择的酒店和接口返回的酒店信息
- `productId`：用户选择的 RP/产品
- `totalPrice`、`newTotalPrice`、`discountInfo`：算价接口真实结果
- `promotionRuleIdList`：算价或 RP 接口真实结果
- `contacts`：用户输入并确认的联系人/入住人姓名、测试手机号和邮箱
- `estimatedArrivalTime`：用户输入并确认的到店时间
- `saleHotelId`、`businessType`、`priceType`、`productType`：订单页接口真实结果

### 7. 查询状态和订单详情

创建订单成功后，先用返回的 `platformOrderId` 调 `checkPayStatus`，再用返回或可提取的 `orderId` 调 `getOrderDetail`。缺少 `platformOrderId` 或 `orderId` 时，不猜测订单号。

最终向用户输出：

- 订单状态
- 业务订单号
- 酒店、房型/RP、入离日期、房间数
- 入住人、到店时间、邮箱
- 支付方式、应付金额、优惠
- 微信支付场景下的扫码支付提示和支付二维码地址
- 业务提示或异常

## 异常处理

- 酒店列表为空：提示用户更换日期或提供可用页面信息。
- 选定酒店无 RP：明确说明“该酒店当前日期没有返回可订 RP”，让用户重新选择酒店或日期。
- RP 与用户要求不匹配：列出当前可选 RP，不自动替代。
- 算价金额与订单页金额不一致：停止，展示两边金额差异并请用户确认。
- 创建订单失败：展示业务错误文案、停留步骤和已使用的酒店/RP/日期，不重试创建订单，除非用户明确要求。
- 状态查询缺少必要订单标识：用用户语言说明“订单已提交，但暂时没有拿到可查询的订单号”，不要猜测订单号。
