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
- 最新发布：**3.6.8** —— 探空气球信标找回闭环（遥测带预计落点、落地后自动转 20 分钟 434.500 MHz 低功率信标），电台面板新增「探空」页（10 分钟高度曲线 + 水平轨迹小地图），新增 23 cm 螺旋天线补齐 L 波段卫星上行；3.6.7 修复八木阵列穿模与探空遥测收听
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
- 最新发布：**1.5.2** —— 自动无人值守站性能修正，过境查询改后台缓存回填、主线程零阻塞；1.5.0 的 GEO 连帧动画、自动无人值守站、海温 SST / 植被 NDVI 产品、热带气旋事件、PNG 标注导出与 42 颗现役/备用卫星的真实 APT / LRPT / HRIT / AHRPT 波形级解调都还在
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
- 最新发布：**1.2.1** —— 修好听音 2 分钟必断（WebSocket 保活 + 断线自动重连），负坐标预热与父级铺底修正，空瓦片不再落盘，瓦片按存档修改时间增量更新，推送加 token 鉴权
- 配套：HamRadio 的 WebBridge 推位置和设备，网站不在线时游戏侧无影响

→ [github.com/BA3MCP/EXPHAMserver](https://github.com/BA3MCP/EXPHAMserver)

**EXPHAM — 群介绍页托管**（原 exphamz-site）

一个 exe 把群介绍页托管出去，页面嵌在二进制里，双击就开站，本机、局域网、公网地址一起打印。支持挂外部目录改页面不用重编，也支持访问口令。页面深色浅色两套冷色主题，选择记在浏览器里。

- 平台：Windows，Go 单文件，默认端口 25573
- 许可证：Apache-2.0
- 最新发布：**1.2.2** —— `-auth` 口令改常量时间比较，README 修正，新增 GitHub Actions 构建检查

→ [github.com/BA3MCP/EXPHAM](https://github.com/BA3MCP/EXPHAM)

## ✉️ 联系

- 邮箱：37570168@qq.com
- 哔哩哔哩：Express_4444
- QRZ：[qrz.com/db/BA3MCP](https://qrz.com/db/BA3MCP)

## 📇 QSL

通过 QRZ.com 确认，通联后 **3 个节假日内**完成。
**NEVER QSL VIA BURO.**
纸质卡请先联系获取地址；未要求挂号信的，回寄一律平信。

---
