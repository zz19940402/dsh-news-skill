# News skill for DSH

一个 DeepSeek Harness（DSH）技能包：按日期从公开 RSS 与快讯接口抓取新闻简报。只采用脚本能验证的条目，不编造新闻；若某个源不可达，或目标日期没有可验证条目，技能会如实说明。

**分类**：技能 · 新闻简报　**关键词**：`news` `rss` `dsh-plugin`　**许可证**：MIT

> 📰 **足不出户，纵览天下风云。**
>
> <small>—— 化用《道德经》第四十七章「不出户，知天下」</small>

## 快速开始

安装并重启 DSH 后，在对话框输入即可：

```
/news 获取今天的新闻
```

![News 技能包：新闻资讯聚合头图](./assets/hero-banner.png)

## 功能概览

内置一个 `news` 技能，覆盖四类新闻，每类默认 5 条：

| 标识 | 类别 | 数据源 |
|---|---|---|
| `international` | 国际 / 全球经济 | 华尔街见闻 global-channel、WSJ World RSS |
| `domestic_economy` | 国内经济 | 华尔街见闻 A股 / 港股 / 外汇频道、经济文章、36氪（经济关键词过滤） |
| `domestic_tech` | 国内科技 | 36氪、少数派（SSPAI） |
| `global_tech` | 国际科技 | The Verge、Ars Technica、MIT Technology Review、Solidot |

每条返回标题、来源、发布时间与原始链接。

### 重大新闻兜底

固定源覆盖不到航天发射、重大时政、灾害、突发事件等盲区。生成简报时，会在脚本结果之外再用联网搜索补一次当天重大新闻：只采纳能给出明确来源链接且日期为当天的条目，单独列在「重大新闻（搜索补充）」一节；搜不到或工具不可用时如实说明，不补编新闻。

![新闻简报输出示意：四类分组、标题、来源、时间与链接](./assets/output-preview.png)

## 使用方式

### 第一次上手（分步）

1. **安装后重启 DSH**：bundle 类插件装完需要重启 DSH，技能才会被加载。
2. **打开对话窗口**：桌面客户端、浏览器里的 DSH Web 界面，或 IDE 里的 DSH 工具窗，任选其一。
3. **输入框敲一个 `/`**：会弹出「命令 + 技能」菜单，在技能列表里找到 `news`；条目后面那句小字就是它的功能介绍。
4. **选中 `news`**：点一下，或直接敲 `/news`，输入框里会带上 `/news`。
5. **空格后写你的需求**，回车发送。

> 菜单里每条技能后面那句小字介绍，写在技能配置 `SKILL.md` 的描述（`description`）里；想改介绍就改那里。

### 可以直接复制的说法

```
/news 获取今天的新闻
/news 昨天的国际科技新闻
/news 给我 5 条国内经济新闻
获取今天的新闻
```

前三条带 `/news`，显式点名技能；最后一条不敲斜杠，直接自然语言提问，Agent 也会自动加载本技能。

### 三种触发方式

- **斜杠命令**：`/news` 空格后接需求。
- **技能选择器**：点输入框旁的 ⚡ 按钮，在列表里选择 `news`。
- **自然语言**：直接提问，Agent 按描述自动加载。

### 手动调试（可选）

技能运行包内自带的抓取脚本：

```powershell
& './scripts/fetch_news.ps1' -Category all -Count 5
```

参数：

- `-Category`：`all` / `international` / `economy` / `tech` / `global_tech`
- `-Count`：1–20，默认 5
- `-Date yyyy-MM-dd`：目标日期，默认当天。历史日期依赖快讯源的分页回溯（每页约 3.5 小时，最多 30 页，约可回溯 4 天），更早的日期可能拿不满条数。

## 安装机制

这是一个 `dsh.bundle` 包。其 `cordis.patch.yml` 插入一个 `@deepseek-ai/dsh-skill-filesystem` 提供方，`bundledSkillDir` 通过 `createRequire(baseUrl)` 解析到本包的 `skills/` 目录，因此在本地目录安装后仍保持可移植；补丁中不含任何机器相关的绝对路径。

## 注意事项

- HTTP 抓取走捆绑的 CPython（`scripts/fetch_http.py`）。PowerShell 5.1 的 `Invoke-WebRequest` 在本机 Schannel 上对每个 HTTPS 请求都报 `SEC_E_NO_CREDENTIALS`，故未采用。
- Hacker News、TechCrunch 在当前网络被拦截，未纳入。
- 安装本插件会以你的权限运行本地脚本；若源码不是你本人所有，安装前请先审阅 `scripts/` 目录。

## 许可证

本项目基于 [MIT License](./LICENSE) 开源，保留版权声明即可自由使用、修改与分发。
