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
使用 pcweb-skill，通过接口测试 PCWeb 酒店预订流程。先获取并列出酒店让我选择；我选酒店后再查 RP；如果没有 RP 就让我重新选酒店。选中 RP 后只做到真实价格算价和提交前确认，不要创建订单。
```

## 文件说明

- `SKILL.md`：skill 主说明。
- `manifest.json`：skill 包元信息。
- `CLIENT_INSTALL_USAGE.md`：面向其它客户端的安装与测试说明。
- `pcweb-skill-install-guide.png`：安装方式宣传图。
- `预订1.png`、`下单.png`、`确认订单.png`：流程参考截图。

## 注意事项

- 不要求用户打开网页或点击页面。
- 默认不需要 Cookie/token，也不索要 Cookie/token 验证用户信息。
- 必须先选酒店，再查 RP；必须先选 RP，再算价；有真实价格并经用户确认后，才能创建订单。
- 不使用真实用户隐私信息；创建订单需要手机号时，先询问测试手机号。
