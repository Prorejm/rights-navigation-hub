# 互联网废人导航网站增强计划

## 概述

在现有维权举报导航网站(`/workspace/index.html`, 单文件HTML+CSS+JS)基础上，新增三大功能模块：参政议政板块、RSS新闻动态模块、整体网站结构完善。使网站从单一"维权举报"导航升级为"维权举报 + 参政议政"双支柱公民权利导航平台。

## 现状分析

当前文件约 1027 行，结构如下：
- **CSS** (10-328行): 深色主题、CSS变量、卡片网格、详情页、动画
- **HTML** (330-389行): header(logo+搜索+统计)、`#app`路由容器、disclaimer、footer
- **JS数据** (392-645行): `categories`(6类)、`channels`(约40个渠道)、`laws`(14条)、`feedback`(12条)
- **JS路由** (647-673行): 支持 `/`、`/channel/:id`、`/laws`、`/feedback`
- **JS渲染** (675-998行): renderHome、renderSections、renderDetail、renderLaws、renderFeedback

## 调研结论

### RSS 源状态

| 源 | URL | 状态 |
|----|-----|------|
| 中新网-时政 | `chinanews.com.cn/rss/china.xml` | 活跃 |
| 中新网-法治 | `chinanews.com.cn/rss/fz.xml` | 活跃 |
| 中新网-社会 | `chinanews.com.cn/rss/society.xml` | 活跃 |
| 中新网-要闻 | `chinanews.com.cn/rss/importnews.xml` | 活跃 |
| Plink-人民网 | `plink.anyfeeder.com/people` | 停滞(2022年) |
| Plink-新华社 | `plink.anyfeeder.com/newscn/whxw` | 停滞(2022年) |

**决策**: 中新网4个源为主源；Plink源保留但加7天新鲜度过滤+staleWarning标记。

### CORS 代理方案

- **主方案**: `api.rss2json.com/v1/api.json?rss_url=` — 返回JSON，无需XML解析，免费10000请求/天
- **降级方案**: `api.allorigins.win/raw?url=` + DOMParser解析XML — 无明确限制
- **缓存**: 10分钟内存缓存减少重复请求

### NPC 资源确认

- 国家法律法规数据库 `https://flk.npc.gov.cn/index` — 确认可用，含310部法律、607部行政法规
- 法律草案征求意见 `http://www.npc.gov.cn/flcaw/` — 确认可用，当前暂无进行中草案
- 审查建议在线提交 `http://www.npc.gov.cn/fgba/...method=gotoScjyIndex` — 确认可用

## 改动方案

所有改动集中在 `/workspace/index.html` 单文件中，预计新增约 540 行，总计约 1560-1600 行。

### 改动 1: CSS 新增

**1.1 新增CSS变量** (第38行 `--c-feedback` 之后):
- `--c-participation: #6366f1` (参政议政-靛蓝)
- `--c-news: #0ea5e9` (新闻动态-天蓝)

**1.2 主导航样式** — 替换现有 `.header-stats`，新增 `.main-nav` 横向导航栏(首页|维权举报|参政议政|政策法规|新闻动态)，含active高亮状态和移动端横向滚动。

**1.3 新闻滚动条样式** — `.news-ticker` 固定40px高度，左侧标签+右侧无缝滚动条目，hover暂停，60秒匀速滚动。

**1.4 新闻专区页面样式** — `.news-tabs` 分类切换栏 + `.news-grid` 卡片网格 + `.news-loading`/`.news-error` 状态样式。

**1.5 参政议政页面样式** — `.constitution-banner` 宪法横幅 + `.pillar-section` 子类区块。

**1.6 双支柱Hero区样式** — `.dual-pillars` 两列卡片网格，移动端单列。

### 改动 2: HTML 结构改动

**2.1 Header导航重构** — 将 `.header-stats` 替换为 `.main-nav`，含5个导航链接(首页/维权举报/参政议政/政策法规/新闻动态)。

**2.2 新闻滚动条** — 在 `</header>` 后插入 `.news-ticker` 容器，初始 `display:none`，首页和新闻页显示。

**2.3 Footer链接更新** — 新增参政议政和新闻动态链接，移除旧征求意见链接。

### 改动 3: JS 数据新增

**3.1 参政议政分类** — `participationCats` 数组，6个子类:
- 建言献策(advice): 人民网领导留言板、向总理说句话、两会建言专区、政府工作报告献一策、12345意见建议类
- 社情民意(public-opinion): 地方政协社情民意系统、12345社情民意类
- 法律征求意见(legislation): NPC flcaw法律草案征求意见、法规库、司法部/市场监管总局/网信办规章征求意见
- 代表委员联系(representative): 人大代表之家、代表联络站、政协委员工作室、电话微博邮箱
- 基层民主协商(grassroots): 民主恳谈会、社区议事会、业主代表大会
- 网络参政平台(online): 各级政府建言征集专栏、发改委/公安部/财政部意见征集、中国法律服务网

**3.2 RSS源配置** — `rssFeeds` 数组，6个源(4个中新网+2个Plink)，含active/staleWarning标记。

### 改动 4: JS RSS 模块新增

新增函数:
- `fetchRSS(feedUrl, feedId)` — 双策略获取(rss2json优先→allorigins降级)，10分钟缓存，Plink源7天新鲜度过滤
- `fetchAllTickerNews()` — 并行获取所有源头条，按时间排序
- `renderNewsTicker()` — 渲染首页滚动条(双份条目实现无缝衔接)
- `renderNewsPage(app)` — 渲染新闻专区页面(分类Tab+卡片网格)
- `loadNewsForTab(feedId)` — 按分类加载新闻列表
- `formatDate(dateStr)` — 相对时间格式化(刚刚/X分钟前/X小时前)

### 改动 5: 路由更新

修改 `render()` 函数:
- 新增 `/participation` → `renderParticipation(app)`
- 新增 `/news` → `renderNewsPage(app)`
- `/feedback` 重定向到 `/participation` (兼容旧链接)
- 新增 `updateNavActive(hash)` 高亮当前导航项
- 新闻滚动条仅在首页和新闻页显示

### 改动 6: renderParticipation 函数

新增参政议政页面渲染:
- 顶部宪法第四十一条横幅(突出公民批评建议、申诉控告检举权利)
- 6个子类section，复用 `.law-grid`/`.law-card` 样式
- phoneOnly渠道(12345)显示电话号码
- **无稳定链接的渠道(代表之家、联络站、委员工作室、恳谈会、议事会、业主大会等)只做纯介绍卡片，不提供链接**，卡片显示"线下参与"标签和参与方式说明，底部不显示链接按钮
- 有稳定URL的渠道正常显示外链跳转按钮

### 改动 7: 首页Hero区双支柱改造

修改 `renderHome` 函数:
- Hero标题扩展为 "维权有道 · 参政有方"
- 新增 `.dual-pillars` 双支柱卡片(左:维权举报→首页, 右:参政议政→#/participation)
- hero-quick链接更新(新增新闻动态，移除旧征求意见)

### 改动 8: 初始化代码

- 移除 `totalChannels` 从header(已移到首页pillar-card-tags中动态计算)
- 统计数字在renderHome的HTML模板中用模板字符串动态计算

## 假设与决策

1. **参政议政独立页面**: 作为 `#/participation` 独立路由，与首页维权举报并列，而非合并到首页。原因: 概念上是不同维度，独立页面避免首页过长。
2. **旧feedback页面合并**: `#/feedback` 重定向到 `#/participation`，feedback数据重新分类归入参政议政6个子类。
3. **Plink源保留但标记**: Plink源数据停滞但服务可用，保留并加新鲜度过滤+提示标记，给用户知情权。
4. **RSS双策略**: rss2json为主(JSON易解析)，allorigins为降级(XML需DOMParser)，双保障可靠性。
5. **单文件方案**: 不拆分多文件，保持现有单文件架构。预计1600行仍在可维护范围。
6. **宪法第四十一条**: 作为参政议政页面顶部横幅，突出公民权利的宪法基础，呼应用户引用。
7. **新闻滚动条非阻塞**: RSS异步加载，不阻塞页面渲染；加载失败时隐藏滚动条不影响主功能。
8. **无稳定链接渠道纯介绍**: 代表之家、代表联络站、政协委员工作室、民主恳谈会、社区议事会、业主代表大会等线下渠道无稳定官方网站，只做纯文字介绍卡片(含参与方式说明)，不提供链接按钮，避免误导用户。

## 验证步骤

1. **路由验证**: 访问 `#/`、`#/participation`、`#/laws`、`#/news`、`#/channel/12388`、`#/feedback`(应重定向)，确认各页面正常渲染。
2. **导航高亮**: 在不同路由下确认对应导航项正确高亮。
3. **RSS加载**: 首页新闻滚动条异步加载并滚动；新闻专区页面各Tab切换正常；验证rss2json和allorigins双策略。
4. **Plink新鲜度**: 确认Plink源条目显示"可能未更新"标记。
5. **参政议政页面**: 确认宪法横幅显示、6个子类section渲染、各渠道卡片信息正确、phoneOnly渠道显示电话。
6. **双支柱Hero**: 确认首页双支柱卡片显示且可点击跳转。
7. **移动端**: 确认导航横向滚动、双支柱单列、新闻网格单列。
8. **搜索功能**: 确认首页搜索仍正常工作。
9. **详情页**: 确认渠道详情页(#/channel/:id)不受影响。
10. **旧链接兼容**: 确认 `#/feedback` 正确重定向到 `#/participation`。

## 实施顺序

1. CSS新增(不影响现有功能)
2. 数据层(参政议政分类+渠道+RSS配置)
3. RSS模块函数(fetchRSS/渲染函数)
4. 参政议政页面渲染函数
5. 路由更新+导航高亮
6. HTML结构改动(header导航/新闻滚动条/footer)
7. 首页Hero区改造
8. 兼容处理(#/feedback重定向)
9. 全面验证测试
