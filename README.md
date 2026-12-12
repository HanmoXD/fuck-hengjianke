# fuck-hengjianke

一个极简的 Android **NFC / NDEF 写卡与模拟**小工具（单 Activity，无第三方依赖，APK 约 177 KB）。

- 应用名：`fuck衡健科`
- 包名：`com.nfc.sim`
- 版本：1.0（versionCode 1）
- 最低系统：Android 5.0（API 21）
- 权限：`NFC`、`INTERNET`、`VIBRATE`

## 功能

| 功能 | 说明 |
| --- | --- |
| 读卡 | 读取贴近的 NFC 标签，解析 NDEF 记录（URI 记录 + Android Application Record），显示包名与 URL |
| 写卡 | 把自定义的 URL（可指定目标包名）写成一条 NDEF URI 记录并写入空白 NFC 标签 |
| 模拟 | 通过前台调度 / ReaderMode 让手机表现为该标签内容，便于在没有实体卡时测试 |
| 配置 | 上次使用的包名、URL 存在本地 `nfc_cfg.json`（SharedPreferences + 外部私有目录） |
| 分享 | 把当前配置以文本形式分享到其它应用（含支付宝入口） |

## 安装

1. 到 [Releases](../../releases/latest) 下载 `fuck_hengjianke.apk`；
2. 手机上允许「安装未知来源应用」后安装；
3. 打开应用，授予 NFC 权限，把标签贴到手机 NFC 感应区。

## 校验

```text
SHA256  fuck_hengjianke.apk
0C9F3FDA1762CE92DC8237E2AEED88B5EC89D9178CC7A2FCDCBEEDA147A0A497
```

## 说明

- 本工具只操作 **NDEF 文本/URI 层**，不涉及安全芯片、MIFARE 扇区或任何加密卡片的破解；能否被读头识别取决于读头本身是否接受 NDEF。
- 手机需支持 NFC 且系统未禁用 Host Card Emulation。
- 作者：HanmoXD · Telegram [@HJKwcnm](https://t.me/HJKwcnm) · QQ 251867469

## 免责声明

仅供自有设备、自有标签与自有系统的学习与测试使用。请勿用于任何未授权的门禁、考勤或支付场景；由此产生的一切后果由使用者自行承担。
