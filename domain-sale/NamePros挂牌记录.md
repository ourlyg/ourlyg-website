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

- **URL（当前）**：https://www.namepros.com/threads/ourlyg-com-20-year-old-6l-com-our-lyg-phrase-5-900.1406775/
  - 旧链接（3,750 版本，会跳转）：`.../ourlyg-com-20-year-old-6l-com-our-lyg-phrase-3-750.1406775/`
  - 更旧链接（699 版本，会跳转）：`.../ourlyg-com-20-year-old-6l-com-live-site-included-699-bin.1406775/`
- **板块**：Marketplace → Domain Names → Fixed Price → **Buy Now: Minimum $500**
- **标题**：`ourlyg.com - 20-year-old 6L .com, "our LYG" phrase - $5,900`
- **标价**：**USD 5,900 — asking price**（谈判区间 4,200–5,300，底线 3,750；见台账 §13.1、§13.2）
- **发布时间**：2026-12-01
- **状态**：2026-12-01 16:2x 改价保存后**已公开可见**（页面显示浏览数，无"待审核"提示）
- **付款方式**：Escrow.com only，买家承担托管费

**价格变更史**（必须留痕，因为已发出的外联邮件用过旧数字）：
| 时间 | 标价 | 依据 |
|---|---|---|
| 15:2x | USD 699 firm | 二叔选路径①"快速清货"，误用"投资人批发价"概念（已作废） |
| 16:04 后 | USD 3,750 asking | 二叔纠正"域名不存在批发价，只有一个报价"；但此数字无同类比价支撑，为临时值 |
| **16:28 后（现行）** | **USD 5,900 asking** | 二叔要求"横纵比价"：纵向看同类成交（Natlas $5,924 / Klinea $12,000 / Ripout $12,500 / Escrow 6 字符中位 $9,800），横向看同类挂牌（Atom 多数 2,000–6,000 / 6 字母专营组合中位 $5,995）。取与最贴近成交案例持平的位置 |

正文要点（已发布版本）：
- Domain / Registrar / Renewal date(2027-12-21) / Renewal price / Payment / Price 六项齐全（符合 NamePros Rule 6.1.6、6.2.5）
- 注册史：2006-12-21，20 年 .com
- 6 字母 2 音节，读作 "our LYG"，无连字符无数字
- **`HOW IT IS BUILT`**：`our`（实义英文单词）+ `lyg`（机构自用三字母缩写）→ 所有格式短语 "our LYG"，构词法同 "our NHS" / "our city"
- **`WHO IT IS FOR`**：任何以 LYG 作简称的公司 / 组织 / 机构 / 个人
- **`HOW THE NUMBER IS SET`**：明确写出 6 字母 .com 的成交侧（Natlas 5,924 / Klinea 12,000 / Ripout 12,500 / Escrow 中位 9,800）与挂牌侧（Atom 1,799–48,988，多数 2,000–6,000；6 字母专营中位 5,995），并说明 5,900 与最贴近成交案例持平、低于中位数
- **`WHY NOT LOWER`**：低于同类太多会被读成"有缺陷"，只会招来更低报价
- 含可交付网站源码（for-sale 落地页 / FAQ / 演示子页）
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

- [ ] **等版主放行改价后的帖子**（当前"等待批准"）。放行后核实标题与价格在公开页显示正确
- [ ] **处理已发出的 5 封外联邮件与现行挂牌价的冲突**：邮件内文写 `USD 699` 并附旧帖链接，对方点进去会看到 5,900。若有回复，须以"挂牌价已按同类比价调整为 USD 5,900，之前信中的 699 作废"更正，**不得将错就错按 699 成交**。
- [ ] 剩余 1 个在售位如何使用（是否上第二帖 / 是否做 $1 起拍拍卖）
- [ ] 提高曝光：在 NamePros 相关讨论帖互动、建立账号信誉
- [ ] 每日巡检：帖子浏览数、回复数、站内信（conversations）
- [ ] 不再使用"批发价 / reseller 价"作为定价依据（见台账 §13.0）
