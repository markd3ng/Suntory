# Firefly 主题包集成 PoC（补丁 + 复现入口）

研究证据，不是产品分支，也不是 Firefly 的分叉发布。本分支只有两个文件：一个针对固定上游 SHA 的二进制安全补丁，和这份复现说明。

| 项 | 值 |
| --- | --- |
| 上游 | `https://github.com/CuteLeaf/Firefly.git` @ `5de25c40cf3778451107dd2508e869536dac27ad` |
| 补丁 | `firefly-theme-track-b.patch`，78,718 B，SHA-256 `002d03f8a9defd69e0070a3538ad3ca24c5a18fb9aa60dc2d668cae3f81c99c8` |
| 变更规模 | 35 文件，+1025 / −563，`git diff --binary` 产物 |
| 应用后树 | `f17a49fb9282ddb04fb9753253a26aa9ba73ad15` |
| 不含 | 上游 `public/`、`.github/`、`src/content/` 的任何文件；任何 tarball；任何构建产物 |

补丁里的夹具媒体（`poc/site/content/**` 的 PNG/SVG）是为本次 PoC 制作的测试资源，在上游基线树中没有对应 blob。

## 复现

环境：Linux x64、Node `v24.22.3`、npm `11.19.1`、Chrome `158.0.8127.88`（Playwright 自带 Chromium 亦可）。

```bash
git clone https://github.com/CuteLeaf/Firefly.git firefly
cd firefly
git checkout 5de25c40cf3778451107dd2508e869536dac27ad

# 先验证补丁可应用、且应用结果与记录一致
git apply --check ../firefly-theme-track-b.patch
git apply --binary ../firefly-theme-track-b.patch
git add -A && git write-tree        # 期望 f17a49fb9282ddb04fb9753253a26aa9ba73ad15
git reset                             # 保留工作树，撤销索引

# 主题自身依赖（dev 与 astro check 需要；run.sh 的 npm pack 不需要）
npm install --legacy-peer-deps
npx playwright install chromium

# 运行目录必须不存在，且与 firefly/ 共享一个非根祖先（linked 模式限制）
bash poc/run.sh "$PWD/../track-b-run"
```

预期：14 个阶段（两种消费模式 × 安装/冷构建/热构建/预览断言/dev 断言，加升级与回滚）全部 `exit=0`，总墙钟约 7 分钟；每个 `*.log` 末行为 `elapsed=<秒> exit=0`；运行目录里留下两种模式的截图、产物清单与依赖树。

`poc/run.sh` 自己生成 `6.17.0-track-b.0` 与 `6.17.0-track-b.1` 两个 tarball（后者只改版本号），并断言 `rss.xml` 的 `templateThemeVersion` 随安装版本变化。

## 补丁做了什么

1. `firefly.config.mjs`（An Astro integration）：`firefly({ site, overrides })` 产出站点配置——用 `injectRoute` 挂载主题路由、把主题 `public/` 叠加进站点缓存、把站点 `site.json` 注入为 `__FIREFLY_SITE__`。
2. `src/firefly-collections.ts`：一个 `glob()` schema 工厂 `defineFireflyCollections(contentDir)`，替代主题自带 `src/content.config.ts` 对固定目录的绑定。
3. 两个覆盖槽：`MainGridLayout`、`Footer` 允许站点以别名覆盖，包装组件通过包子路径导入原组件。
4. 跨包解析修正（不修就无法在消费者一侧构建）：`SiteInfo.astro` 改静态导入 `package.json`、OG 字体目录与渲染器改为注入常量 + 动态导入、`main.css` 增加 `@source '../'`、`schema-image.ts` 的 glob 根修正。
5. `poc/`：夹具站点、`poc/run.sh`（两种模式的完整矩阵）、`poc/browser.mjs`（浏览器断言与截图）、`poc/inventory.mjs`（内容与主题清单）。

## 已知契约缺口（实测定性）

- **重复 slug**：两条内容条目得到同一 URL 时构建静默覆盖，无告警。集成层需要自己的构建期唯一性校验。
- **内容根相对封面**：`image: ./cover.png`（文件就在内容根内）不出封面，也不进结构化数据，只留 `[schema-image] 图片资源未找到` 与 `[ERROR] Image file not found: src/content/...`；失败不中断构建。可用写法只有站点 `public/` 绝对路径与远程 URL。`og:image` 始终是生成的 `/og/<id>.png`。
- **依赖形态**：主题 75 个运行时依赖全在 `dependencies`（含 `wrangler`、`workerd`、`cloudflare`），`peerDependencies` 为空；真实安装把部署工具链带进消费方（实测 1.2 GB / 1031 包）。linked 模式则借用主题工作树的 devDependencies。
- **linked 模式**：要求站点与主题共享非根祖先（Astro 7.4.13 跨根抛 `No cached compile metadata found`），并把主题 `src/content` 的演示图打进消费方产物（实测多 15 个 AVIF、约 1.14 MB）。
- **未验证**：真实 registry 发布与跨发布版本升级、pnpm/yarn/Windows 消费方、CSS 扫描边界、HMR、部署目标、可选集成关闭态、OG 像素级比对。

## 证据

运行证据索引（权威运行 `matrix-8`、失效运行、文件清单、局限）：
`https://github.com/markd3ng/Suntory/blob/a249eec1d69559051e88ea5fe649161795b7c668/docs/evidence/2026-11-28-firefly-theme/README.md`

架构决策记录：
`https://github.com/markd3ng/Suntory/blob/a249eec1d69559051e88ea5fe649161795b7c668/docs/analysis/2026-11-29-firefly-theme-architecture-decision.md`

## 授权说明

PoC 代码合成为补丁后发布；上游代码与资产不入库，由读者从公开的固定 SHA 自行取得。上游美术与媒体资产的授权范围尚未核实，因此本分支不发布 Firefly 的分支树、构建产物或部署工作流。
