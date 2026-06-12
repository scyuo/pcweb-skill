# pcweb-skill

PCWeb 酒店预订 instruction skill，用于指导 Codex 或其它支持 skills 的客户端在会话里通过接口执行酒店预订链路。

示例地址：

```text
https://test5-pcweb.zhiketong.net
```

![PCWeb Skill 安装方式](./pcweb-skill-install-guide.png)

## 下载地址

```text
https://picssl.zhiketong.com/data/20260612/02c35bc91ec3b5dde6874693f6a82c30/20260612150131161_K4pLz.zip
```

## Codex 安装

```bash
curl -L -o /tmp/pcweb-skill.zip 'https://picssl.zhiketong.com/data/20260612/02c35bc91ec3b5dde6874693f6a82c30/20260612150131161_K4pLz.zip'
mkdir -p ~/.codex/skills
unzip -q /tmp/pcweb-skill.zip -d /tmp
rm -rf ~/.codex/skills/pcweb-skill
mv /tmp/pcweb-skill ~/.codex/skills/pcweb-skill
```

重启 Codex 后使用：

```text
帮我订个 PC 官网酒店
```

也可以自然表达为：

```text
帮我走一下 PCWeb 订房流程
查一下 PC 官网今天有哪些酒店可以订
我要测试 PCWeb 酒店下单
```

不需要把接口步骤写进提示词；skill 会自动按“列酒店 -> 选酒店 -> 查 RP -> 选 RP -> 算价 -> 确认 -> 下单/查订单”的流程推进。

## 文件说明

- `SKILL.md`：skill 主说明。
- `manifest.json`：skill 包元信息。
- `CLIENT_INSTALL_USAGE.md`：面向其它客户端的安装与测试说明。
- `pcweb-skill-install-guide.png`：安装方式宣传图。
- `booking-list.png`、`submit-order.png`、`confirm-order.png`：源码内流程参考截图，只用于人工理解，不放进安装包。

## 注意事项

- 不要求用户打开网页或点击页面。
- 默认不需要 Cookie/token，也不索要 Cookie/token 验证用户信息。
- 必须先选酒店，再查 RP；必须先选 RP，再算价；有真实价格并经用户确认后，才能创建订单。
- 创建订单前必须让用户输入或确认联系人/入住人姓名、手机号、邮箱、到店时间、房间数和入住人数；不要使用默认联系人资料。
- 用户未提前指定支付方式时，算价后、创建订单前必须让用户选择前台现付或微信支付。
- 面向用户只展示酒店、房型、价格、订单状态等业务信息，不展示接口名、HTTP 状态码、请求参数或内部 ID。
- 用户选择微信支付时，订单创建后应展示支付二维码地址并提示扫码支付，而不是展示底层字段名或原始响应。
- 不使用真实用户隐私信息；创建订单需要客户信息时，先询问用户输入。
