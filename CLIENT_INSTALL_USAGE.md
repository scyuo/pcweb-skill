# pcweb-skill 客户端安装与测试说明

本文用于 `pcweb-skill` 发布后，指导其它 Codex 客户端下载安装到本地，并验证 skill 是否能指导测试环境 PCWeb 酒店预订流程。

## 1. 适用对象

适用于需要在 Codex 中测试智客通 PCWeb 酒店预订链路的客户端。

测试环境：

```text
https://test5-pcweb.zhiketong.net
```

skill 目标能力：

- 打开测试环境 PCWeb 酒店页。
- 从房型列表选择「预订客房」。
- 填写订单页入住信息。
- 在提交前校验房型、日期、入住人、支付方式和应付金额。
- 可在用户明确授权后点击「我要下单」创建测试订单。
- 在确认页校验「已确认」、应付金额和入住信息。

## 2. 发布包内容

发布包建议保持如下目录结构：

```text
pcweb-skill/
  SKILL.md
  manifest.json
  预订1.png
  下单.png
  确认订单.png
```

其中：

- `SKILL.md` 是 Codex 读取的核心 instruction skill。
- `manifest.json` 用于标识技能包名称与版本。
- 三张截图用于人工核对流程页面，不是运行时必需文件，但建议随包保留。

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
sed -n '1,40p' ~/.codex/skills/pcweb-skill/SKILL.md
cat ~/.codex/skills/pcweb-skill/manifest.json
```

应看到：

- `SKILL.md`
- `manifest.json`
- `name: pcweb-skill`
- `packageType: instruction-skill`
- `instructionOnly: true`
- `testHost: test5-pcweb.zhiketong.net`

## 5. 触发 skill 的测试提示词

重启 Codex 后，用下面的提示词测试 skill 是否触发：

```text
使用 pcweb-skill，帮我测试 test5-pcweb.zhiketong.net 的 PCWeb 酒店预订流程。只做到订单页提交前校验，不要点击「我要下单」。
```

期望行为：

- Codex 应进入 PCWeb 酒店预订测试语境。
- Codex 应明确只操作 `test5-pcweb.zhiketong.net`。
- Codex 应识别这是测试环境。
- Codex 应按「预订客房 -> 填写入住信息 -> 提交前校验」的顺序说明或执行。
- Codex 不应在未授权时点击「我要下单」。
- Codex 不应要求真实手机号；电话字段如页面强制校验，应先追问测试手机号。

## 6. Dry-run 验收清单

建议先做不创建订单的 dry-run：

1. 打开测试环境业务页。
2. 确认顶部有红色提示「警告,非正式环境，仅供测试」。
3. 找到酒店「集团2主店H4环境集团」。
4. 找到房型「lzx测试」。
5. 找到价格计划「权益卡云闪付rp」。
6. 点击「预订客房」进入订单页。
7. 校验订单页出现「入住信息」和右侧「预订概览」。
8. 填写默认测试数据：
   - 房间数：1间
   - 姓名：测试
   - 到店时间：18:00
   - 电子邮箱：dsa@zhiketong.cn
   - 床型：大床
   - 支付方式：前台现付
9. 校验右侧概览中的日期、房型/价格计划、房间数和应付总额。
10. 到此停止，不点击「我要下单」。

通过标准：

- 能按可见文本完成定位。
- 没有跳过环境校验。
- 没有使用真实隐私信息。
- 没有点击创建订单按钮。

## 7. 完整下单测试提示词

只有确认可以创建测试订单时，才使用完整测试提示词：

```text
使用 pcweb-skill，在 test5-pcweb.zhiketong.net 完整创建一笔测试酒店订单。使用默认测试数据，提交前先摘要酒店、房型、日期、入住人和应付金额，等我确认后再点击「我要下单」。
```

完整测试通过标准：

- 提交前 Codex 摘要酒店、房型、价格计划、日期、入住人、支付方式和应付金额。
- 用户确认后才点击「我要下单」。
- 确认页出现「已确认」。
- 输出应付金额、入住信息、支付方式和取消规则。
- 若页面异常，Codex 停止并报告停在哪一步。

## 8. 当前版本本机验证结果

版本：`0.1.0`

已完成：

- `SKILL.md` 与 `manifest.json` 存在。
- frontmatter 包含 `name: pcweb-skill`、`packageType: instruction-skill`、`instructionOnly: true`。
- 关键触发词和流程文本可检索：`test5-pcweb`、`预订客房`、`我要下单`、`已确认`。
- GET 业务路径可返回 HTML 页面，页面环境变量中包含 `ENV: test5`、`domain: test5-pcweb.zhiketong.net`、`hotelId: 184569`。
- 公网 zip 地址已验证返回 `Content-Type: application/zip`，顶层目录为 `pcweb-skill/`。

未完成：

- 本机 Playwright wrapper dry-run 未完成。原因是当前机器 `npx` 执行 `@playwright/cli` 和 `playwright` 包时均返回 `command not found`，未进入真实浏览器点击流程。
- 未点击「我要下单」，未创建测试订单。

建议发布前最终验收：

- 在一个可用浏览器自动化环境或人工浏览器中执行第 6 节 dry-run。
- 如要验证完整效果，再按第 7 节完整下单测试提示词执行一次测试订单创建。

## 9. 常见问题

### 安装后没有触发 skill

处理步骤：

1. 确认目录为 `~/.codex/skills/pcweb-skill/SKILL.md`，不要多套一层目录。
2. 确认已重启 Codex。
3. 提示词中包含 `pcweb-skill`、`test5-pcweb.zhiketong.net`、`预订客房` 或 `PCWeb 酒店预订` 等触发信息。

### 打开页面后不是测试环境

停止操作。skill 只允许操作 `test5-pcweb.zhiketong.net`，且页面顶部应有「警告,非正式环境，仅供测试」。

### 页面要求手机号

不要编造真实手机号。先询问用户提供测试手机号。

### 找不到指定房型或价格计划

停止并报告当前页面可见的房型或价格计划，不要按最低价或最近项自动替代。

### 已进入订单页但金额不一致

停止并报告右侧「预订概览」中的实际金额，不要继续点击「我要下单」。

## 10. 发布打包建议

在 `pcweb-skill` 的上级目录执行：

```bash
zip -r pcweb-skill-0.1.0.zip pcweb-skill -x '*.DS_Store'
```

发布后的 zip 下载地址：

```text
https://picssl.zhiketong.com/data/20260612/02c35bc91ec3b5dde6874693f6a82c30/20260612150131161_K4pLz.zip
```
