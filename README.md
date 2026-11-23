<div align="center">

# SchoolFree.org

**中国学校自由指数地图**

[![网站](https://img.shields.io/website?url=https%3A%2F%2Fschoolfree.org&label=schoolfree.org&up_message=%E5%9C%A8%E7%BA%BF&down_message=%E7%A6%BB%E7%BA%BF)](https://schoolfree.org)
[![Issues](https://img.shields.io/github/issues/SchoolFreeOrg/SchoolFree.org?label=issues)](https://github.com/SchoolFreeOrg/SchoolFree.org/issues)
[![Discussions](https://img.shields.io/github/discussions/SchoolFreeOrg/SchoolFree.org?label=discussions)](https://github.com/SchoolFreeOrg/SchoolFree.org/discussions)
[![匿名](https://img.shields.io/badge/%E8%AF%84%E5%88%86%E4%B8%8E%E8%AF%84%E8%AE%BA-%E5%8C%BF%E5%90%8D-6f42c1)](#隐私)
[![爬虫与 AI Agent](https://img.shields.io/badge/%E7%88%AC%E8%99%AB%E4%B8%8E%20AI%20Agent-%E6%AC%A2%E8%BF%8E-2ea44f)](#爬虫与-ai-agent)
[![PoW](https://img.shields.io/badge/%E5%86%99%E5%85%A5-%E5%90%83%20PoW-orange)](#防御)

</div>

---

## 这是什么

SchoolFree 把全国五万多所学校放在一张地图上，由在校生和毕业生匿名打分、评论，得出每所学校的「自由指数」：作息放假、校服发型、手机管控、言论自由、师生关系、乱收费……学校到底管得多严，让亲历者来说。

原站（schoolfree.cn）的源码已经丢失。现在的网站依据互联网档案库里的存档，把原站的界面和交互复原出来，再重新搭建了后端。

> 本仓库**不含网站源码**，只用来收集反馈和讨论。

## 网站上有什么

- **地图**：每所学校一个点，颜色代表自由指数；可以缩放、搜索，按自由档位高亮。
- **学校列表与排行**：按自由档位、省份筛选，按分数高低、评价数、名称排序；另有城市排行和省份排行（按已评价学校的平均自由指数）。
- **学校详情**：综合自由指数和四项分项分，每道题的平均答案和选项分布；最近评论，另有单独的评论页和问答页。
- **评分**：一份问卷，匿名提交（计分规则确定前暂未开放）。
- **评论与问答**：可以回复，可以举报。
- **提交学校**：地图上没有的学校可以补充，经审核后上线。
- **数据统计**：网站整体的公开统计。

## 隐私

- 评分、评论、反馈都是匿名的，不需要注册。
- 网站数据库不保存访客的 IP 地址、浏览器信息或设备指纹；防刷只在内存里做短期计数。
- 评论里出现电话、身份证号等个人信息会被拦下；发现泄露他人信息的内容，请点「举报」。

## 防御

原站曾受到攻击，所以新站有一套分级防御：

- 平时，每次评分、评论时，浏览器会在后台算一小道数学题（工作量证明，PoW），几秒钟就完成，正常使用感觉不到；批量刷票的成本则会高很多。
- 流量异常时，自动升级：打开页面前先过一次浏览器挑战；再严重时，写入还要通过人机验证。
- 风头过去后自动降级。

想看看 PoW 长什么样？网站上有个「我要吃 PoW」的体验页。

## 爬虫与 AI Agent

公开内容欢迎抓取和引用：

- 每所学校都有静态页面，不需要执行 JavaScript，任何防御级别下都不挑战。
- 提供 `sitemap.xml` 和 `robots.txt`。
- 防御升级时，各大搜索引擎和 AI 服务的官方爬虫会按其官方验证方式放行。

## 反馈

| 想要 | 去哪里 |
|---|---|
| 报告网站问题、纠正学校资料、提建议 | [Issues](https://github.com/SchoolFreeOrg/SchoolFree.org/issues/new/choose)（公开，需要 GitHub 账号） |
| 不想暴露身份 | 网站上的 [匿名反馈](https://schoolfree.org/feedback) |
| 闲聊、提问、分享 | [Discussions](https://github.com/SchoolFreeOrg/SchoolFree.org/discussions) |
| 举报评论、回复或问答 | 网站上对应内容旁边的「举报」 |
| 安全漏洞 | 见 [SECURITY.md](SECURITY.md)，请勿公开提交 |

**在这里发的一切都是公开的**：你的 GitHub 账号、文字和截图任何人都能看到。不要写自己或他人的真实姓名、联系方式、学号等个人信息，截图请打码。
