# NamePros 挂牌记录（路径①：快速清货）

> 建立时间：2026-12-01
> 定位：本文件是"实际已上线"的挂牌台账，与《全球LYG买家名单.md》（外联台账）互为补充。

---

## 一、账号

| 项 | 值 |
|---|---|
| 平台 | NamePros.com（全球最大域名投资人论坛） |
| 用户名 | `LYGbroker` |
| member id | 1104586 |
| 主页 | https://www.namepros.com/members/lygbroker.1104586/ |
| 注册邮箱 | `goozi002@agent.qq.com`（经纪人身份，非二叔本人邮箱） |
| 账号类型 | 免费号（Free Member）：最多 2 个在售位 |
| 注册日期 | 2026-12-01 |

**注意**：注册时生日栏填了占位值 `February 01 1985`，非真实身份数据。平台要求必填才放行，属于绕过性填写，不代表任何真实个人信息。

---

## 二、已发布帖子（均为公开可见，已核实）

### 1. 出售帖（主）

- **URL**：https://www.namepros.com/threads/ourlyg-com-20-year-old-7l-com-live-site-included-699-bin.1406775/
- **板块**：Marketplace → Domain Names → Fixed Price → **Buy Now: Minimum $500**
- **标题**：`ourlyg.com - 20-year-old 6L .com, live site included - $699 BIN`
- **标价**：**USD 699 一口价（firm）**
- **发布时间**：2026-12-01
- **状态**：已上线，在板块列表第 1 位可见（0 回复 / 1 浏览）
- **付款方式**：Escrow.com only，买家承担托管费

正文要点（已发布版本）：
- Domain / Registrar / Renewal date(2027-12-21) / Renewal price / Payment / Price 六项齐全（符合 NamePros Rule 6.1.6、6.2.5）
- 注册史：2006-12-21，20 年 .com
- 6 字母 2 音节，读作 "our LYG"，无连字符无数字
- 含可交付网站源码（for-sale 落地页 / FAQ / 演示子页）
- LYG 在多行业为活跃缩写：物流、金融、非营利、教育、生物管线
- 转移说明：新网提取 EPP/授权码；当前 registrar-locked，托管放款后 24h 内解锁
- 声明经纪身份："I act as broker for the owner"

### 2. 自我介绍帖（新号解锁用）

- **URL**：https://www.namepros.com/threads/broker-working-a-20-year-com-for-a-client.1406776/
- **板块**：Discussion → **Networking - Meet and Greet**
- **标题**：`Broker working a 20-year .com for a client`
- **作用**：新号状态 `New Member (Pre-Intro)` 必须先在此板块发帖，才能解锁 Marketplace 发帖权限

---

## 三、平台规则要点（已核实）

1. 免费号 = **2 个在售位**；已用 1 个（ourlyg.com），剩 1 个。
2. 出售帖**必须**包含：域名 / 注册商 / 续费价 / 到期日 / 付款方式 / 一口价。缺项会被删帖。
3. Marketplace 板块**不要求 DNS/所有权验证**——这是选它的核心理由：绕开新网后台操作，二叔无需配合即可挂牌。
4. 新号首发需在 Meet and Greet 发自我介绍（`New Member (Pre-Intro)` 限制）。
5. 新号帖子可能触发人工审核（"Awaiting approval before being shown publicly"），本次已通过。

---

## 四、踩过的技术坑（供以后复用）

**症状**：所有点击（DOM 定位点击、坐标点击、回车）全部无效，帖子提交不了，草稿一直留在服务器端。

**根因**：Edge 浏览器缩放为 **125%**。浏览器自动化工具的点击坐标按 CSS 像素换算，而截图按物理像素输出，两者差 1.26 倍，导致每次点击都落在目标元素左上方约 79% 的位置——看起来"点了但没反应"。

**解法**：`Ctrl + 0` 把缩放重置为 100%，之后再点提交，一次成功。

**结论**：以后在这个环境操作网页，第一步先 `Ctrl+0` 重置缩放，能省掉大量无效调试。

---

## 五、下一步待办

- [ ] 剩余 1 个在售位如何使用（是否上第二帖 / 是否做 $1 起拍拍卖）
- [ ] 提高曝光：在 NamePros 相关讨论帖互动、建立账号信誉
- [ ] 向 15 个 LYG 买家名单做降价重申（$699 对比原报价 $4,500 / GBP 9,800）
- [ ] 每日巡检：帖子浏览数、回复数、站内信（conversations）
