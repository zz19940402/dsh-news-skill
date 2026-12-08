# News skill for DSH

一个 DeepSeek Harness（DSH）技能包：按日期从公开 RSS 与快讯接口抓取四类新闻（国际经济、国内经济、国内科技、国际科技），每类默认 5 条，返回标题、来源、时间与原始链接。只采用脚本能验证的条目，不编造新闻。

![News 技能包：新闻资讯聚合头图](./assets/hero-banner.png)

## 目录结构

| 目录 | 用途 |
|---|---|
| `assets/` | README 与插件市场展示图（PNG，随仓库推送；`screenshots.json` 在此声明） |
| `00_素材/` | 不参与打包的原始素材（图标原稿、图片、音视频等）。运行时被包引用的资源仍在 `02_源码/` 内 |
| `01_设计稿/` | 说明文档、上架操作清单、提交元数据（`SUBMISSION.yml`、`PUSH-TO-GITHUB.md`、`docs/`） |
| `02_源码/` | npm / dsh bundle 包根：入口、包配置、技能定义、脚本、多语言与图标资源 |
| `03_上线产物/` | 打包 / 构建输出目录，暂为空，留作以后发布产物落地 |
| `04_留档/` | 历史版本归档。`2026-12-08_重构前/` 为本次目录重构前的完整快照 |

![新闻简报输出示意：四类分组与标题、来源、时间、链接](./assets/output-preview.png)

## 包与运行方式

实际可安装的包位于 `02_源码/`（`package.json` 所在目录）。手动跑抓取脚本时，先进入该目录再执行：

```powershell
cd .\02_源码
& './scripts/fetch_news.ps1' -Category all -Count 5
```

参数：

- `-Category`：`all` / `international` / `economy` / `tech` / `global_tech`
- `-Count`：1–20，默认 5
- `-Date yyyy-MM-dd`：目标日期，默认当天

包内用法、数据源与已知限制详见 [`02_源码/README.md`](./02_源码/README.md) 与 [`02_源码/skills/news/SKILL.md`](./02_源码/skills/news/SKILL.md)。

## 留档说明

`04_留档/2026-12-08_重构前/` 保存了重构前的源码、文档与配置快照（不含 `.git`、`.idea`）；`2026-12-08_市场配图前/` 为接入市场展示图之前的快照。两者仅用于回溯，不参与打包。
