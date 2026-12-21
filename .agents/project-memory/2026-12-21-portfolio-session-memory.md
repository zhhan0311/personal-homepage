# 项目记忆：张涵个人简历网站（personal-homepage）全栈升级与 SOP 项目沉淀

- **记录日期**：2026-12-21
- **仓库路径**：`c:\Users\Administrator\Desktop\求职\personal-homepage`
- **远程仓库**：`https://github.com/zhhan0311/personal-homepage`（分支 `master`）
- **在线站点**：
  - 个人简历网站：`https://zhhan0311.github.io/personal-homepage/`
  - A4 单页打印 / PDF 简历：`https://zhhan0311.github.io/personal-homepage/resume.html`

---

## 1. 网站架构与核心交互能力

- **`index.html`**：单文件响应式 Apple Bento × Kinetic 风格作品集与简历站，包含：
  - 顶部悬浮胶囊导航、亮色/暗色主题切换、顶部霓虹滚动进度条、极光背景光晕、光标聚光灯、3D 轻倾斜卡片、打字机求职定位标签、滚动 KPI 数字递增动画、真人照 / 二次元头像翻转。
  - **专属二次元互动小人**：透明抠图三态（`assets/chibi_idle.png` / `assets/chibi_wave.png` / `assets/chibi_think.png`），支持点击跳跃对话、粒子动效、跟随光标视差、拖拽移动、收起/展开以及按浏览板块自动触发上下文提示。
  - **可视化图文在线编辑器（快捷键 `E` 或顶部「✏️ 编辑」）**：
    - 文本块统一绑定 `data-editable` + 唯一 `data-edit-id`。
    - 图片位统一绑定 `editable-img-host` + 唯一 `data-img-id` + `.photo-caption`（支持本地上传自动压缩、URL/相对路径替换、隐藏/恢复原图）。
    - 本地存储键当前版本为 `zh-portfolio-cms-v4:`（大改版结构时递增版本号避免旧草稿覆盖新板块）；支持导出完整 `index.html` 覆盖仓库或导出/导入 JSON 配置。
- **`resume.html`**：严格单页 A4、ATS 友好的可打印/导出 PDF 简历页，与主站核心经历和荣誉保持同步。

---

## 2. 强制隐私脱敏红线（后续改版必须遵守）

1. **严禁出现以下敏感信息**：
   - 身份证号、企业工号、内部资产贴纸编号、内网域名 URL。
   - 智驾实习中的具体主机厂客户/车型代号（严禁出现 `JMC`、`DFLQ`、`FAW`、`Zhongqi`、`NAVECO`、`江铃`、`一汽`、`东风`、`重汽` 等字样）。
   - 华为杯数模封面上的参赛队号与队友姓名（公网展示仅保留赛事名称、赛题、方法与获奖等级）。
2. **图片脱敏约定**：
   - `assets/hikvision_ezviz.jpg`、`assets/fpi_badge.jpg`、`assets/ft_bench_can.jpg`、`assets/ft_workstation.jpg`、`assets/ft_ecu_closeup.jpg`、`assets/fpi_test_fixture.jpg`、`assets/fpi_smt_reels.jpg` 均已完成视觉核查级高斯模糊打码；替换新实拍图前须先脱敏再入库。

---

## 3. 内容撰写标准（宝洁八大问 / STAR SOP 规范）

1. **五段式结构**：所有核心项目统一采用 **01 背景 → 02 目标 → 03 方法（软硬件） → 04 过程（软硬件） → 05 结果（重点，高亮 KPI + 总结）** 呈现，每项配 **2–4 张** 最具代表性的成果图。
2. **严禁贴具体代码**：叙述面向硬件产品、系统工程、解决方案与售前视角，不出现代码片段、源码文件名、变量名或命令行参数。
3. **事实零虚构**：
   - 不编造未公布或未确认的奖项等级：例如全国大学生软件创新大赛《留一刻》仅标注赛道与参赛作品，并保留 `data-editable` 供后续获奖公布后在线补充。
   - 硬件未实测链路如实标注：例如 PocketMate 规划了 ESP32-S3 真机协议并先期以 1:1 虚拟硬件屏完成验证，真机联调诚实保留待实测口径。

---

## 4. 站点核心内容清单

### 三段一线实习
1. **福瑞泰克智能系统有限公司（Freetech）**｜系统工程师 / ADAS 系统需求工程（2026.10–2027.03）：3 主机厂有效工单口径重建（4175→2349 条）、11 车型底软收敛至 2 套 Base、CAN/DBC 37 条偏差定位与 6 条 ADAS 问题单闭环、245 项校验 0 失败。
2. **海康威视 · 萤石网络（EZVIZ）**｜测试工程师 · 硬件质量运营部（2026.08 短期实习，因硕研报到衔接）：智能摄像机（IPC）音视频/PTZ/夜视与端-云-App 联动、7×24 稳定性与弱网/冷启动验证、缺陷闭环与质量门禁。
3. **聚光科技（杭州）股份有限公司**｜硬件选型工程师 · 供应链中心 / PCBA 制造部（2025.12–2026.02）：1W–240W DC-DC 电源国产化四维评估并推入正式 BOM（单品类降本近千万），16 款单板实测（10 自动工装 + 6 手动）。

### 七大 STAR/SOP 项目与精选配图（`assets/proj_*`）
| 序号 | 项目名称 | 类别 | 核心量化成果（重点） | 代表图片（`assets/`） |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 讨肯（PocketMate）掌上 AI Agent 硬件终端 V1.5.1 | AI 硬件与产品 | 13/13 越权全拦截；100 次重复投递幂等执行 1 次；20 次断线 0 漏单；本机 P95 14.8 ms | `proj_pm_id.jpg`, `proj_pm_variants.jpg`, `proj_pm_decision.png`, `proj_pm_lcd.png` |
| 2 | 留一刻（Save a Moment）· 全国大学生软件创新大赛 | AI 硬件与产品 | 3D 显存 425→32 MiB（↓13×）；53/53 单测全通过；手表心率 108→80 bpm；4 场景双端盲审通过 | `proj_lyk_overview.png`, `proj_lyk_home.png`, `proj_lyk_dialogue.png`, `proj_lyk_watch.png` |
| 3 | 端云协同离线机械臂视觉分拣系统（PiPER 六轴） | 具身与算法 | 视觉 mAP50=0.985；抓取 100%（5/5）；均值 3.11 s；64.8 ppm 隐蔽坏果检出；断网 145→0 零丢补传 | `proj_iot_grasp.png`, `proj_iot_vision.png`, `proj_iot_ethanol.png`, `proj_iot_dashboard.jpg` |
| 4 | OpenVLA 单卡部署与 LIBERO-Spatial 复现 | 具身与算法 | 16GB 单卡 0%→80.0%（80/100，0 异常）；95% CI [72.2%, 87.8%] 覆盖 84.7% 基线；三档衰减 100%→80%→50% | `proj_vla_arch.png`, `proj_vla_libero.png`, `proj_vla_tasks.png`, `proj_vla_groups.png` |
| 5 | 山区洪涝无人机运输与通信协同优化（华为杯 D 题） | 具身与算法 | Q1 18 架次/59.239 kWh；Q2 逾期 ↓24.5%；Q3 24 运+4 中继、237 区间 0 失联、逾期再 ↓15.6%；Q4 二分缺口 4 件且 2 万次扰动 100% 胜出 | `proj_uav_routes.png`, `proj_uav_resources.png`, `proj_uav_relay.png`, `proj_uav_partition.png` |
| 6 | 基于单片机的宿舍电器智能安全控制系统 | 嵌入式与专利 | STM32 + 4 类传感器 + OLED + ESP8266 机智云，100% 独立完成选型/焊板/联调实物闭环 | `graduation_project.png` |
| 7 | 一种用于农业机械的起拔装置（实用新型专利） | 嵌入式与专利 | 专利号 `ZL 2024 2 2632739.6`（2025.09 正式授权，第三发明人），一键脱附与缓冲零留痕 | `doc_img_2.png`, `patent_certificate_full.png` |

### 荣誉与奖项同步（`index.html` & `resume.html`）
- **“华为杯”第二十三届中国研究生数学建模竞赛**（国家级三等奖 · D 题《山区洪涝灾害下无人机运输与通信协同优化》）
- **全国大学生软件创新大赛（AI＋健康赛道）**（参赛作品《留一刻 Save a Moment》，奖项等级支持在线补充）
- 国家实用新型专利（第三发明人，`ZL 2024 2 2632739.6`）、全国大学生数学竞赛省级三等奖、跆拳道国家二级运动员、河南大学单项奖学金、优秀班干部与优秀团员。

---

## 5. 开发与运维环境备忘

- **本地代理**：Git 已配置 `socks5h://127.0.0.1:7897`；使用 `curl.exe` 探测外网时需加 `-x socks5h://127.0.0.1:7897`。
- **汉化版 GitHub Desktop 4.0.1**：
  - 安装路径：`C:\Users\Administrator\AppData\Local\GitHubDesktop\app-4.0.1\GitHubDesktop.exe`
  - 若客户端自动升级后恢复英文，运行 `C:\Users\Administrator\AppData\Local\GitHubDesktop\zh-localization\一键汉化.bat` 即可重新应用动态中文补丁。
- **HTML 校验要点**：每次修改 `index.html` 后，应校验：本地资源路径全存在、HTML 标签平衡、`data-edit-id` 与 `data-img-id` 仅在 `<script>` 之前扫描唯一性、`<script>` 通过 `node --check` 语法检查、全文零隐私敏感词泄漏。
