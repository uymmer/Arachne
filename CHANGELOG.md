# Arachne 更新日志

蜘蛛女英雄 Arachne 的 Live2D 模型、看板娘挂件与相关配置的更新记录。
部署在 Alist（https://atlus.dpdns.org）上的当前版本见文末“当前线上版本”。
时间均为北京时间（HKT）。

## 2026-12-12

### 胸部修复 + Alist 恢复部署 + 7 套上线 + 默认半身 + 表情软化
- 基础战衣胸部修复：精修时战衣锐化把胸部蜘蛛徽章和银线弄出横向条带重影（半身放大后像两个图层），已按原图恢复 Body 图层胸部像素（y<560 全恢复、560–640 羽化过渡，alpha 与腰部重叠保留），spacing 25 重新生成 moc3，Cubism Core 6.0.1 校验 consistency=1、22/22 参数全驱动；徽章重影消失、银线恢复单边。
- Alist 恢复部署：站点以十月份备份恢复后看板娘代码丢失，已用本地最新备份整段恢复自定义头部/内容，waifuPath 指向 7 套配置提交 `6c42257`，签名所有保持开启；首页验证 7 套换装循环、半身切换、页脚均正常。
- 7 套上线：战衣、女仆、日常、旗袍、和服、晚礼服、运动装全部可在 Alist 首页换装循环（每套加载约 8–20 秒）。
- 默认半身：页面加载后自动切半身，换装后也自动切半身；手动点半身按钮切回全身后停留全身，直到下次换装。
- 表情软化：线上表情按钮的直接参数目标值调弱（seductive/shy 等峰值眼睛不再压到半闭、嘴形与头倾减小），避免表情峰值崩坏。

## 2026-12-11

### 22:38 — 7 套精修模型：最初的脸 + 新增 3 套衣服
- 基础战衣、女仆、日常、旗袍 4 套精修：嘴/下巴/脖子修复、腰部大重叠消除摆动直缝、脖子提亮、肩后补发、战衣纹样锐化、女仆腰带黑渍修复；半身版缩小（Layout width=5.0）。
- 新增和服、晚礼服、运动装 3 套（`model-kimono/`、`model-gown/`、`model-sport/`），共 7 套。
- 五官全部用回最初模型图的脸，逐套重新测量下颌轮廓重新分层（旧版下半脸被延展撑厚约一倍，已修正）。
- 7 套 spacing 25 重新生成 moc3，Cubism Core 6.0.1 校验 consistency=1、参数全驱动；每套含 model3+half、7 表情、11 动作、物理与贴图。
- 尚未部署到 Alist（站点 Tunnel 故障恢复后另行部署）。

### 23:55 — 看板娘配置更新为 7 套新版
- `waifu-tips.json`：模型列表由旧 4 套更新为 7 套精修版，全部指向 2026-12-11 新提交（战衣 99a4dcd、女仆 f21337a、日常 5ef67c6、旗袍 a7d7454、和服 b2711c3、晚礼服 0051af9、运动装 6bf58a7），换装可循环 7 套；1010 条台词保留。
- Alist 恢复后部署时需把自定义 head 的 waifuPath 指向本次配置提交。

## 2026-12-06

### 10:39 — 表情动作配置上线（`f28841e`）
- `waifu-tips.json`（`f28841e`）：模型地址改为 `@23fe743`，即带表情动作的新版模型。

### 10:38 — 表情动作：7 个表情做成 2 秒动作（`23fe743`）
- 新增 7 个表情动作文件 `motion_exp_*.motion3.json`（微笑、害羞、愤怒、生气、惊讶、委屈、诱惑），每个 2 秒：0.4 秒到位、保持到 1.6 秒、2.0 秒回到中性；头角度放大 1.5 倍（害羞低头 AngleY +15°、转开 AngleX −12°）。
- `Arachne.model3.json`（`23fe743`）：新增 `Motions` 分组 `Expression`，引用全部 7 个动作文件；TapBody 动作组、7 个表情、物理、贴图引用不变。
- 看板娘笑脸按钮改为调用 `startRandomMotion("Expression", 2)` 随机播一个表情动作（不再只调 `setRandomExpression()`，因表情系统在网页端渲染太微弱、且鼠标跟随会盖掉低头角度）。
- 说明：害羞的腮红未做开关曲线——腮红在模型里默认就是一直开着的（颜色淡），开关曲线反而会把它藏起来；想更红需要改贴图。

### 10:06 — 调试点换到新配置（`89eee5f`）
- `test-widget-debug.html`（`89eee5f`）：waifuPath 由 `@88dcf13` 改为 `@4d658d5`。

### 08:57 — 表情停留延长版配置（`4d658d5`）
- `waifu-tips.json`（`4d658d5`）：模型地址改为 `@fb53e57`（淡出 2.0 秒版表情）。

### 08:54 — 表情淡出延长到 2.0 秒（`fb53e57`）
- 7 个 `.exp3.json` 的 `FadeOutTime` 由 0.3/0.4 秒统一延长到 2.0 秒，表情保持可见约 2.3 秒。
- 注意：10:05 首页实测点笑脸按钮仍无可见变化，说明问题不是淡出太短；后经调试页诊断，表情系统在网页端渲染极微弱（见 10:38 改为表情动作）。

### 08:50 / 08:46 — 调试点（`be0744a`、`2c602f3`）
- `test-widget-debug.html`：带 FETCH / MODEL / MOTION / PARAMS / EXPR 日志与表情探针的调试页，用于定位表情按钮无变化的原因。

### 08:35 — 细网格模型配置（`88dcf13`）
- `waifu-tips.json`（`88dcf13`）：模型地址改为 `@b5c94e6`（细网格版）。

### 08:33 — 细网格重建：网格间距 45 → 25（`b5c94e6`）
- 用带头身连接修复的 autorig 以间距 25 重建 `Arachne.moc3`：顶点 1273 → 2928（面部 23 → 54），文件 12.2 MB；Cubism Core 校验 consistency=1，22/22 参数驱动贴图，头身连接保持（BodyAngleZ=8 时约 0.7px），静止姿势与旧版像素一致，无新增裂纹。
- 坦白说明：正常大小下肉眼差别很小；30° 转头的下巴折痕是形变算法问题，不是网格密度，细网格修不好。

### 08:20 — 表情增强版配置（`55073c1`）
- `waifu-tips.json`（`55073c1`）：模型地址改为 `@011ada1`（增强表情版）。

### 08:19 — 表情增强：7 个表情放大 + 加头角度（`011ada1`）
- 7 个 `.exp3.json` 全部放大并加入头部角度（单个角度 ≤ ±12°），经 `validate_expressions.py` 与 Core 渲染校验。
- 害羞：EyeSmile 0.85、MouthForm −0.8、EyeOpen −0.35、EyeBallY −0.4、AngleY +10（低头）、AngleX −8（转开）、AngleZ +3、腮红 Blush_L/R 1.0。
- 微笑：EyeSmile 1.0、MouthForm −1.0、MouthOpenY 0.35、AngleY −3；愤怒/生气/惊讶/委屈/诱惑亦同法放大（眉、嘴、眼、头角度）。

### 08:09 — 头身真正连上：重绑模型 + 点按台词配置（`2c46094`、`6291f3f`）
- `Arachne.moc3`（`6291f3f`，6.17 MB）：修复 autorig 的 `_plan_deformation`，14 个头部网格也绑定 ParamBodyAngleX/Z，与躯干用同一 body_transform；BodyAngleZ=8 时面部与脖子只差约 0.7px（原约 12px 缺口），点按峰值约 0.5px，静止姿势像素一致。
- `waifu-tips.json`（`2c46094`）：模型地址改为 `@6291f3f`；点按台词池已含 1000 条 persona 台词。

### 08:04 — 手机样式 + 点按台词轮换（`5b5ad81`、`a574d1a`）
- `test-widget.html`（`5b5ad81`）：带手机端样式的测试页。
- `waifu-tips.json`（`a574d1a`）：1000 条 persona 台词并入点按池，tapBody 5 → 1005 条、click 3 → 1003 条（default 仍 1010 条）；点她会轮换普通 persona 台词，不再只有几句固定点按语。

## 2026-12-05

### 23:56 — 1000 条 persona 台词（`3b1886b`）
- `waifu-tips.json`（`3b1886b`）：1000 条独特简体中文台词（10–18 字、14 类）并入 `message.default`（旧 10 条保留，共 1010 条）；挂件空闲时每 20 秒随机换一句。

### 23:23 — 看板娘脚本（`667081e`）
- `waifu-tips.js`（`667081e`）：自托管的 live2d-widget 分叉版脚本（见 21:27）。

### 21:27 — 看板娘分叉版：解决全新加载失败 + 拖动与表情按钮（`6f15051`）
- `waifu-tips.js`（`6f15051`）与配套 `waifu-tips.json`：live2d-widget 分叉版。
- 修好全新加载失败：分叉 chunk 静态引用 `../waifu-tips.js`，放仓库根目录时 404 导致整个动态导入失败；改为 `./waifu-tips.js`。
- 头部跟随阻尼：拖动目标 ×0.4 并限幅 ±0.4，最大转头约 12°（后收紧到 ×0.25 / ±0.25，约 5–10°，防脖子缺口）。
- 新增表情按钮（笑脸，工具列底部，共 6 个按钮），调用 `setRandomExpression()`；模型 HitAreas 为空，点她不能换表情，按钮是唯一途径。
- 拖动修复：Alist CSS 用 `#waifu.waifu-active`（left 不加 !important），拖动代码的 inline left 生效。
- `waifu-tips.json` 丰富：10 条蜘蛛主题默认台词、表情按钮的悬停/点击台词、万圣节台词。

### 20:18 — 换成 live2d-widget（带对话与按钮）（`1d0636c`）
- `waifu-tips.json`（`1d0636c`）：改用 stevenjoezhang/live2d-widget 加载器（waifu.css + waifu-tips.js，蜘蛛主题自定义配置，工具 hitokoto/asteroids/photo/info/quit，拖动开启）。
- 画布黑屏仍是 moc 画布 bug，重建 moc（md5 41766fcb…）+ jsDelivr 清缓存解决；CDN 缓存约 10 分钟滞后，改用 commit 固定地址。

### 19:48 — 画布修正版模型（`338cd95`）
- `Arachne.model3.json`（`338cd95`）：修正 moc 的 canvas 信息（画布 1536×1664、原点 768,832、PPU 1000；autorig 的 build.py 曾把 canvas 除以 PPU 存错）；pixi 加载参数 scale 0.2917、x=160、y=244，全身居中。

### 18:06 — 首版模型与看板娘文件（`8da6086` 起）
- 首版 Arachne Live2D 模型：由 `character.psd`（36 MB、22 图层）经 live2d-autorig-claude 构建，`Arachne.model3.json` + `Arachne.moc3`（763 KB、22 网格、22 参数），Cubism Core 6.0.1 校验 consistency=1，22/22 参数驱动贴图。
- 含 7 个表情文件（微笑、害羞、愤怒、生气、惊讶、委屈、诱惑）、物理文件、2048 贴图、看板娘加载脚本与测试页。
- 说明：VTube Studio 内加载尚未验证（只能在用户电脑上确认）；模型无 `.cmo3` 工程文件（该格式写不出），细化请用分层 PSD。

---

## 当前线上版本（Alist，2026-12-06 10:39）

- `waifu-tips.js`：`@667081e`
- `waifu-tips.json`：`@f28841e` → 模型 `@23fe743`（细网格 12.2 MB、表情动作 Expression 组 7 个、FadeOut 2.0 秒表情）
- 点按台词：tapBody 1005 条、click 1003 条、default 1010 条
- Alist 自定义头部：美化 v4 样式块在最前，看板娘样式/脚本块在其后；笑脸按钮播随机表情动作（2 秒）；签名所有开启

## 说明

- 本仓库是公开仓库（https://github.com/uymmer/Arachne），模型与挂件文件以 jsDelivr commit 固定地址引用；改动模型或配置后要同步更新引用处的 commit 号，jsDelivr 与 GitHub Pages 在提交后有数分钟缓存滞后，验证前请用新 `?v=` 串确认拿到的是新版。
- 测试页：`test-widget.html`（看板娘测试）、`test-widget-debug.html`（带日志与表情探针的调试页）。
