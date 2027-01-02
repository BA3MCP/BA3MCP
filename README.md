# DE BA3MCP VY 73!

> 业余无线电爱好者  河北张家口  Maidenhead 网格 ON61

在方块世界里搭电台，在真实世界里追卫星。

<p align="center">
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white">
  <img alt="CSS3" src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white">
  <br>
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white">
  <img alt="Redis" src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white">
  <img alt="Amateur Radio" src="https://img.shields.io/badge/Amateur%20Radio-FF6600?style=for-the-badge">
</p>

---

## 📻 Station

| 项目 | 内容 |
|---|---|
| 呼号 | **BA3MCP** |
| QTH | 河北省张家口市 |
| 网格 | ON61 |
| 主机 | 泉盛 UV-K6 |
| 天线 | U7V4 八木 / AN-771 / 2m·70cm V 型偶极 |

## 🛰️ 常守听

- 本地中继、**438.500 MHz**
- ISS 国际空间站转发器
- 主流业余卫星转发器
- 气象卫星：VHF / L 波段 / S 波段 / C 波段

经常做 **SSTV** 慢扫描电视通联测试。

## 🧱 在做的事

**HamRadio — 业余无线电：空中联络**

把真实的无线电传播搬进 Minecraft 的模组。I/Q 混频、天波吸收、雨衰、多径、APRS、SSTV、指针表……尽量按物理来。

- 平台：Minecraft 26.2 / Fabric Loader 0.20.1 / Java 25
- 许可证：Apache-2.0
- 最新发布：**3.6.9** —— 补齐 5 个方块的战利品表（信标发射机 / 广播站 / 射电望远镜 / 空间天气屏 / 天线塔基座），生存模式挖掘正常掉落；CI 排除 sources jar、新增手动发布工作流
- 还在推：与 SkyfieldRadio、Groundwave 的桥接互通；把空间传播与电离层模拟抽成独立前置库

→ [github.com/BA3MCP/HamRadio](https://github.com/BA3MCP/HamRadio)

**HamRadioPanel — 服务端管理面板**

开服用的本地面板。丢进服务端根目录就能用，启停、实时日志、发指令、玩家统计、Mod 开关、备份还原、定时任务全在浏览器里。

- 平台：Windows，Go 单文件，零配置，自动探测 Java
- 许可证：Apache-2.0
- 最新发布：**2.0.0**

→ [github.com/BA3MCP/HamRadioPanel](https://github.com/BA3MCP/HamRadioPanel)

**HamRadioServerSetup — 开服工具**

选 Minecraft 版本和加载器，自动取最新的 HamRadio 与 Fabric API，一键装出能直接跑的服务端，省得手动摆 mods 与启动参数。

- 平台：Windows，Go 单文件
- 许可证：Apache-2.0
- 最新发布：**2.0.0**

→ [github.com/BA3MCP/HamRadioServerSetup](https://github.com/BA3MCP/HamRadioServerSetup)

**HamRadio-wxsat — 气象卫星地面站**

HamRadio 的附属。架天线、串低噪放与带通、拉同轴、插 USB SDR，按真实链路预算判断过境时收不收得到，再把落地的扫描行解成地表图。

- 平台：Minecraft 26.2 / Fabric Loader 0.20.1 / Java 25，前置 HamRadio ≥3.4.0 <4（推荐 3.6.x）
- 许可证：Apache-2.0
- 最新发布：**1.5.3** —— 本地构建链修复（自动取最新父模组 jar，不再构建断裂），文档去版本号并修正前置描述；1.5.0 的 GEO 连帧动画、自动无人值守站、海温 SST / 植被 NDVI 产品、热带气旋事件与 42 颗卫星的真实波形级解调都还在
- 还在推：X 波段（AHRPT / HRPT）接收链；地面站链路与主模组共用的部分并进前置库

→ [github.com/BA3MCP/HamRadio-wxsat](https://github.com/BA3MCP/HamRadio-wxsat)

**EXPHam服务器**

- 26.2 Fabric 生存服
- 面向对无线电有兴趣的人，不要求呼号
- 服务器就用上面这套模组与地图站，地址只在群里给

**EXPHAMserver — 服务器地图站**（原 expham-web）

直接读服务端的 mca 存档现算瓦片，浏览器里就能拖动缩放看整张地图，三个维度都在。玩家带名字与朝向，电台设备单列一页，点一下就能听这台机器正在守的频率。瓦片走金字塔加三级缓存，启动时由粗到细全量预热，几百块瓦片几秒算完。

- 平台：Windows，Go 单文件，默认端口 25572
- 许可证：Apache-2.0
- 最新发布：**1.2.2** —— 修 NBT 解析崩溃（损坏/截断区块整体丢弃，一条坏 mca 不再带走整个进程）、WebSocket 跨站 Origin 校验、音频死连接立即摘除、`/api/audio` 超限回 413、缓存索引锁外序列化
- 配套：HamRadio 的 WebBridge 推位置和设备，网站不在线时游戏侧无影响

→ [github.com/BA3MCP/EXPHAMserver](https://github.com/BA3MCP/EXPHAMserver)

**EXPHAM — 群介绍页托管**（原 exphamz-site）

一个 exe 把群介绍页托管出去，页面嵌在二进制里，双击就开站，本机、局域网、公网地址一起打印。支持挂外部目录改页面不用重编，也支持访问口令。页面深色浅色两套冷色主题，选择记在浏览器里。

- 平台：Windows，Go 单文件，默认端口 25573
- 许可证：Apache-2.0
- 最新发布：**1.2.3** —— 修复从未生效的远程字体（改系统字体栈）、补 meta theme-color、`-dir` 模式禁目录列表、公告/友链拉取加超时与去重、`PORT` 判定修正

→ [github.com/BA3MCP/EXPHAM](https://github.com/BA3MCP/EXPHAM)

**EXPHAM-Updater — 模组自动更新器**

给玩家用的单文件更新器：自动定位 EXPHAMserver 实例的 mods 目录，确认 Minecraft 关闭后对比 GitHub Releases，下载新版并校验 SHA-256，安全替换 HamRadio 与 HamRadio-wxsat；只动自家 jar，不碰 Fabric API 与其它模组。

- 平台：Windows / Linux，Go 单文件，无运行依赖
- 许可证：Apache-2.0
- 最新发布：**1.2** —— 修复 `~` 路径展开、更新顺序改为先装新版后删旧版（失败保留可用旧版）、跨盘写入原子化

→ [github.com/BA3MCP/EXPHAM-Updater](https://github.com/BA3MCP/EXPHAM-Updater)

## ✉️ 联系

- 邮箱：37570168@qq.com
- 哔哩哔哩：Express_4444
- QRZ：[qrz.com/db/BA3MCP](https://qrz.com/db/BA3MCP)

## 📇 QSL

通过 QRZ.com 确认，通联后 **3 个节假日内**完成。
**NEVER QSL VIA BURO.**
纸质卡请先联系获取地址；未要求挂号信的，回寄一律平信。

---
