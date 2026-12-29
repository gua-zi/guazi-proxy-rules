# 瓜子定制分流规则

Muse 封号这事，很多人第一反应是账号问题，其实出口 IP 乱跳才是大头，今天美国明天香港，系统不盯你盯谁。

这是我自己在用的分流规则，整理了一份分享版，FlClash 和小火箭（Shadowrocket）都有。

## 核心分流

- **Muse 全套域名固定走新加坡**：不是只加个主域名糊弄，附件、语音、登录那些子域名都收齐了，一共 25 条，我自己实测连接记录全走新加坡，一个没漏
- **X 全套走香港**：26 条域名加关键词和 IP 段，短链接 t.co、图片 twimg 都在里面
- **OpenAI 走美国**，国内直连不绕路

## 其他主流平台

YouTube、Netflix、Disney+、Spotify、Telegram、TikTok、Facebook、GitHub、Google、Apple、微软、PayPal、Amazon 全都分好了，各自走各自的组，想换出口在客户端里点一下就行。

## 文件说明

| 文件 | 适用客户端 |
| --- | --- |
| `FlClash.js` | FlClash / Mihomo 系，脚本导入后重新应用配置 |
| `Shadowrocket.conf` | iOS 小火箭，导入后启用配置，模式选「配置」 |


## 说明

- 地区组按节点名自动匹配（香港/新加坡/美国等），你的订阅里要有对应地区节点
- Muse 组默认新加坡、X 组默认香港，都可以在客户端里手动切换
- 实时语音目前可能只对部分地区开放，走新加坡打不开语音的话，把 Muse 组切到美国试试

作者：gua-zi（瓜子）

X：[@Guazi6668](https://x.com/Guazi6668)

## 使用方法

长期链接（直接复制，更新不换链接）：

- FlClash：https://raw.githubusercontent.com/gua-zi/guazi-proxy-rules/main/FlClash.js
- 小火箭：https://raw.githubusercontent.com/gua-zi/guazi-proxy-rules/main/Shadowrocket.conf

### FlClash

1. 下载 `FlClash.js`
2. 打开 FlClash，进「配置」→「脚本」，新建脚本，把文件内容粘贴进去保存
3. 回到配置页，点当前订阅的「编辑」或长按，选择刚建的脚本并应用
4. 模式选「规则」，开启系统代理（电脑端虚拟网卡不用开）
5. 订阅里要有香港、新加坡、美国节点，地区组会自动匹配节点名

### 小火箭（Shadowrocket）

1. 下载 `Shadowrocket.conf`，用小火箭打开导入，或在「配置」页点右上角 + 号粘贴文件链接导入
2. 选中这份配置，点「使用配置」
3. 首页模式选「配置」，打开连接开关
4. 订阅里要有香港、新加坡、美国节点

### 切换出口

- Muse 组默认新加坡、X 组默认香港，在客户端的策略组里点一下就能换
- 某个平台打不开，先看它在哪个组，换个地区节点试试
- 实时语音走新加坡打不开的话，把 Muse 组切到美国
