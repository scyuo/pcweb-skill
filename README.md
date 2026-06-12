# pcweb-skill

智客通 PCWeb 酒店预订测试 instruction skill，用于指导 Codex 或其它支持 skills 的客户端在测试环境执行酒店预订链路。

测试环境：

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
使用 pcweb-skill，帮我测试 test5-pcweb.zhiketong.net 的 PCWeb 酒店预订流程。只做到订单页提交前校验，不要点击「我要下单」。
```

## 文件说明

- `SKILL.md`：skill 主说明。
- `manifest.json`：skill 包元信息。
- `CLIENT_INSTALL_USAGE.md`：面向其它客户端的安装与测试说明。
- `pcweb-skill-install-guide.png`：安装方式宣传图。
- `预订1.png`、`下单.png`、`确认订单.png`：流程参考截图。

## 注意事项

- 只操作 `test5-pcweb.zhiketong.net` 测试环境。
- 未经用户确认，不点击「我要下单」。
- 不使用真实用户隐私信息；电话字段如页面强制要求，先询问测试手机号。
