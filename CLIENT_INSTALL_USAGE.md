# pcweb-skill 客户端安装与测试说明

本文用于 `pcweb-skill` 发布后，指导其它 Codex 客户端下载安装到本地，并验证 skill 是否能通过会话和接口完成 PCWeb 酒店预订流程。

## 1. 适用对象

适用于需要在 Codex 中测试 PCWeb 酒店预订接口链路的客户端。

示例域名：

```text
https://test5-pcweb.zhiketong.net
```

skill 目标能力：

- 通过接口获取酒店信息，并在会话里列出酒店供用户选择。
- 用户选择酒店后查询 RP/价格计划。
- 若没有 RP，提示用户重新选择酒店或日期。
- 用户选择 RP 后获取订单页信息并算价。
- 有真实算价结果后，再让用户确认是否创建订单。
- 创建订单前必须让用户输入或确认联系人/入住人姓名、手机号、邮箱、到店时间、房间数和入住人数，不使用默认联系人资料。
- 用户未提前指定支付方式时，创建订单前必须让用户选择前台现付或微信支付。
- 用户选择微信支付时，创建订单后展示支付二维码地址并提示扫码支付。
- 创建订单后查询支付状态和订单详情。

## 2. 发布包内容

发布包建议保持如下目录结构：

```text
pcweb-skill/
  SKILL.md
  manifest.json
  README.md
  CLIENT_INSTALL_USAGE.md
  pcweb-skill-install-guide.png
  pcweb-skill-install-guide.svg
```

其中：

- `SKILL.md` 是 Codex 读取的核心 instruction skill。
- `manifest.json` 用于标识技能包名称与版本。
- `booking-list.png`、`submit-order.png`、`confirm-order.png` 只保留在源码目录供人工理解，不放进安装包。
- 发布包只包含运行和安装说明必需文件，避免客户端解压到无关素材。

## 3. 客户端安装方式

### 方式 A：从公网 zip 安装（推荐）

1. 下载发布包：

   ```bash
   curl -L -o /tmp/pcweb-skill.zip 'https://picssl.zhiketong.com/data/20260612/02c35bc91ec3b5dde6874693f6a82c30/20260612150131161_K4pLz.zip'
   ```

2. 解压到 Codex skills 目录：

   ```bash
   mkdir -p ~/.codex/skills
   unzip -q /tmp/pcweb-skill.zip -d /tmp
   rm -rf ~/.codex/skills/pcweb-skill
   mv /tmp/pcweb-skill ~/.codex/skills/pcweb-skill
   ```

3. 确认安装后的目录是：

   ```text
   ~/.codex/skills/pcweb-skill/SKILL.md
   ```

4. 重启 Codex 客户端。

### 方式 B：从源码目录安装

如果已拿到源码目录：

```bash
mkdir -p ~/.codex/skills
cp -R pcweb-skill ~/.codex/skills/pcweb-skill
```

如果目标目录已存在，先备份或删除旧版本后再复制，避免混合新旧文件。

## 4. 安装后检查

在客户端机器执行：

```bash
ls -la ~/.codex/skills/pcweb-skill
sed -n '1,80p' ~/.codex/skills/pcweb-skill/SKILL.md
cat ~/.codex/skills/pcweb-skill/manifest.json
```

应看到：

- `SKILL.md`
- `manifest.json`
- `name: pcweb-skill`
- `packageType: instruction-skill`
- `instructionOnly: true`
- `rpListInfo`
- `submitOrderPageCalculatePrice`
- `createRoomOrder`

## 5. 接口链路

必须按下面顺序推进，不能跳步：

1. `getPageInfo`：获取页面配置和酒店入口数据。
2. `layout/detail`：补充品牌/布局/酒店信息。
3. 用户在会话里选择酒店。
4. `layout/detail?checkInDate=...&hotel_id=...`：获取选中酒店房型/RP详情。
5. `rpListInfo`：检查选中酒店是否有 RP。
6. `getPcHotelByHotelId`：补充选中酒店 PC 侧信息。
7. 用户在会话里选择 RP。
8. `submitOrderPageInfo`：获取订单页初始化信息。
9. `submitOrderPageCalculatePrice`：算出真实价格。
10. 用户确认真实价格和联系人信息。
11. `createRoomOrder`：创建订单。
12. `checkPayStatus`：查询状态。
13. `getOrderDetail`：查询订单详情。

关键门禁：

- 没有酒店列表：停止。
- 用户未选择酒店：不能查 RP。
- 选中酒店没有 RP：提示用户重新选择酒店或日期。
- 用户未选择 RP：不能获取订单页、算价或下单。
- 没有真实算价结果：不能创建订单。
- 用户未明确确认真实价格和联系人信息：不能创建订单。

## 6. 自然触发方式

重启 Codex 后，用户不需要输入完整接口流程。下面这些自然表达都应该触发 `pcweb-skill`：

```text
帮我订个 PC 官网酒店
```

```text
帮我走一下 PCWeb 订房流程
```

```text
查一下 PC 官网今天有哪些酒店可以订
```

```text
我要测试 PCWeb 酒店下单
```

期望行为：

- Codex 应进入 PCWeb 酒店预订接口测试语境。
- Codex 不应要求用户打开网页或点击页面。
- Codex 不应索要 Cookie/token 作为前置条件。
- Codex 不应向用户展示接口名、HTTP 状态码、请求参数、原始响应、`hotelId`、`productId`、`platformOrderId` 等内部信息。
- Codex 应先列酒店并等待用户选择。
- Codex 应在用户选酒店后检查 RP。
- Codex 应在有 RP 后列 RP 并等待用户选择。
- Codex 应在算出真实价格后再摘要给用户确认。
- Codex 应在创建订单前收集用户输入的联系人/入住人姓名、手机号、邮箱、到店时间、房间数和入住人数。
- Codex 应在用户未提前指定支付方式时，让用户选择前台现付或微信支付。
- Codex 应识别“微信支付/扫码支付/在线支付”为微信支付，并在创建订单后展示支付二维码地址、提示用户扫码支付。
- Codex 不应在未授权时调用 `createRoomOrder`。

长提示词只用于验收边界，不是普通用户必须输入的内容：

```text
使用 pcweb-skill，通过接口测试 PCWeb 酒店预订流程。先获取并列出酒店让我选择；我选酒店后再查 RP；如果没有 RP 就让我重新选酒店。选中 RP 后只做到真实价格算价和提交前确认，不要创建订单。
```

## 7. Dry-run 验收清单

建议先做不创建订单的 dry-run：

1. 调用 `getPageInfo` 和必要的 `layout/detail`。
2. 在会话里列出酒店编号、酒店名和可区分信息；不展示 `hotelId`。
3. 等用户选择酒店。
4. 用所选酒店和日期调用 `rpListInfo`。
5. 如果没有 RP，提示用户重新选择酒店或日期，并停止当前酒店流程。
6. 如果有 RP，列出 RP/价格计划、价格、优惠、取消规则；不展示 `productId`。
7. 等用户选择 RP。
8. 调用 `submitOrderPageInfo`。
9. 调用 `submitOrderPageCalculatePrice` 得到真实价格。
10. 摘要酒店、日期、RP、房间数、优惠、真实应付金额和联系人缺失项。
11. 到此停止，不调用 `createRoomOrder`。

通过标准：

- 没有打开网页或要求用户点击页面。
- 没有向用户展示接口名、HTTP 状态码、请求参数、`hotelId`、`productId`、`platformOrderId` 或原始响应。
- 没有把示例酒店、产品或价格写死。
- 没有索要 Cookie/token。
- 没有跳过酒店选择、RP 选择、真实算价。
- 没有创建订单。

## 8. 完整下单测试提示词

只有确认可以创建测试订单时，才使用完整测试提示词：

```text
帮我创建一笔 PCWeb 测试酒店订单
```

完整测试通过标准：

- 用户先选择酒店。
- 选中酒店有 RP，且用户选择了具体 RP。
- `submitOrderPageCalculatePrice` 返回真实应付金额。
- 提交前 Codex 摘要酒店、RP、日期、联系人、邮箱、到店时间、房间数、入住人数、优惠、支付方式和真实应付金额；如果用户还没有提供客户必填信息或支付方式，必须先让用户补充。
- 用户确认后才调用 `createRoomOrder`。
- 如用户选择微信支付，创建订单后展示支付二维码地址，并提示用户扫码后可继续查询支付状态；不展示底层字段名或原始响应。
- 创建订单后调用 `checkPayStatus` 和 `getOrderDetail`。
- 输出订单状态、业务订单号、应付金额、入住信息和业务提示。
- 不输出平台订单号、接口名、HTTP 状态码、请求参数或原始响应，除非用户明确要求排查。

## 9. 当前版本本机验证结果

版本：`0.1.0`

已完成：

- `SKILL.md` 与 `manifest.json` 存在。
- frontmatter 包含 `name: pcweb-skill`、`packageType: instruction-skill`、`instructionOnly: true`。
- 关键接口词可检索：`getPageInfo`、`rpListInfo`、`submitOrderPageInfo`、`submitOrderPageCalculatePrice`、`createRoomOrder`、`checkPayStatus`、`getOrderDetail`。
- 公网 zip 地址已验证返回 `Content-Type: application/zip`，顶层目录为 `pcweb-skill/`。

未完成：

- 未在本机创建测试订单。
- 未重新上传包含最新接口流程文档的 zip 包。

## 10. 常见问题

### 安装后没有触发 skill

处理步骤：

1. 确认目录为 `~/.codex/skills/pcweb-skill/SKILL.md`，不要多套一层目录。
2. 确认已重启 Codex。
3. 提示词中包含 `PC 官网酒店`、`PCWeb 订房`、`酒店预订`、`订酒店`、`查酒店`、`rpListInfo` 或 `createRoomOrder` 等触发信息。

### 选中酒店没有 RP

停止当前酒店流程，告诉用户该酒店当前日期没有返回可订 RP，让用户重新选择酒店或日期。

### 算价没有返回真实应付金额

停止，不允许创建订单。报告算价接口返回的业务文案或缺失字段。

### 创建订单缺少手机号

不要编造手机号。先询问用户提供测试手机号。

## 11. 发布打包建议

在 `pcweb-skill` 的上级目录执行：

```bash
git archive --format=zip --output=/tmp/pcweb-skill-0.1.0.zip --prefix=pcweb-skill/ HEAD SKILL.md manifest.json README.md CLIENT_INSTALL_USAGE.md pcweb-skill-install-guide.png pcweb-skill-install-guide.svg
```

发布后的 zip 下载地址：

```text
https://picssl.zhiketong.com/data/20260612/02c35bc91ec3b5dde6874693f6a82c30/20260612150131161_K4pLz.zip
```
