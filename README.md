> 📚 本文精简版与其他 AI 订阅付款教程见合集站 [AI 订阅海外付款教程](https://shiqi446-blip.github.io/)（本篇：[网页版](https://shiqi446-blip.github.io/cursor-grok-build-payment/)）

# Cursor 改名 Grok Build 后怎么付款、续费失败怎么办：新套餐在 grok.com，老 Pro 仍在 cursor.com 换卡（2026-12 复查）

> 核实日期：2026-12-21（北京时间）。价格、规则以 [grok.com/pricing](https://grok.com/pricing) 和 [Grok 帮助中心](https://grok.com/help/account-and-billing/billing) 为准，可能随时调整。

## 30 秒自查：你的账单在哪一页

改名之后最常见的卡点不是钱，而是**找错了账单页**。按下面三个问题对号入座：

1. **你是 2026-11-30 改名之前就订了 Pro / Pro+ / Ultra，而且一直没点过「切换到 The X Subscription」？**
   → 你是**老套餐**，价格不变，账单仍在 **cursor.com/dashboard/billing**，点 **Manage in Stripe** 换卡。
2. **你是改名之后新订的，或者自己切换过？**
   → 你是**新套餐**（Plus / Premium / Super / Ultra），账单在 **grok.com/dashboard/billing**，在 **Payment details** 里换卡。
3. **你是在 iPhone 或安卓 App 里订的？**
   → 订阅费由 Apple 或 Google 扣，换卡去 App Store / Google Play；但**按量计费仍然扣网页上另绑的那张卡**，两张卡要分别看。

不少旧教程（包括改名初期的一些整理）写的是「新老套餐都去 grok.com 换卡」，按 2026-12-21 的帮助中心，老套餐的换卡入口仍是 cursor.com。

## 新老套餐对照

| | 老套餐（改名前订的） | 新套餐 The X Subscription |
|---|---|---|
| 月价（不含税） | Pro $20、Pro+ $60、Ultra $200；Hobby 免费 | Plus $8、Premium $30、Super $100、Ultra $200 |
| 年付 | 按原订阅 | $80 / $300 / $1,000 / $2,000 |
| 用量 | 每月一份，随账单周期重置 | 每周一份，Grok 聊天和 Build 共用 |
| 超出用量 | 按量计费（on-demand），**每月事后**按 API 价单独出账单；个人套餐要自己在设置里打开 | 预付额度（top-up），**买的时候就扣卡**，可开自动充值，额度约 365 天过期 |
| 第三方模型（Claude、GPT 等） | 按老套餐规则 | Plus 不能用；Premium 以上从预付额度按 API 价扣 |
| 换卡 | cursor.com/dashboard/billing → Manage in Stripe | grok.com/dashboard/billing → Payment details |

<sub>来源：grok.com/pricing 与 Grok 帮助中心 Pricing and plans、Billing and payments、Usage-based charges、What is The X Subscription 几页，2026-12-21 北京时间查看。</sub>

官方把老 Pro 对应到新 Premium、老 Pro+ 对应到 Super。**切换是永久的**：切过去后老订阅取消并按比例退余款，客服也不能帮你切回。老 Pro $20 用得顺手的，没有必要因为改名去切。

## 从扣款记录看：续费失败多半不是月费，而是按量计费

我们发出去的卡上，2026 年 4 月到 12 月所有 Cursor / Grok Build 的扣款（只看商户名、金额、被拒原因，不看持卡人信息）有几个规律：

- **八成以上的扣款是按量计费账单**，卡上显示 `CURSOR USAGE MID NOV SAN FRANCISCO` 这类商户名，不是每月那笔订阅费。被拒的也有约八成出在这类账单上。
- **改名后商户名没变**：12 月的扣款仍以 `CURSOR` 开头（例如 `CURSOR USAGE MID DEC SAN FRANCISCO`）。对账时别因为找不到「GROK」就以为是陌生扣款。
- **被拒全部是卡这一侧的原因**，没有出现商户直接拒卡的情况。其中约四分之三是余额或可用额度不够这一笔，约一成是这张卡本月扣款笔数到上限，约一成是卡已停用，少量是超过单笔上限。
- 刨除余额不足、卡已停用这类用户自身原因后，扣款成功率 99% 以上。

换句话说：订阅费那一笔一般能算准，真正把卡掏空的是月中、月底冒出来的按量计费。老套餐的按量账单是**事后**出的，用的时候看不到扣款，等账单来了才发现卡里不够。

## 怎么避免被按量计费拖垮

1. **先确认开没开。** 老套餐个人版的按量计费要手动打开；不需要就关掉。新套餐的自动充值默认关闭，打开了才会自动扣。
2. **设上限。** 老套餐在 cursor.com/dashboard 的 Spending 里设月度上限；新套餐不开自动充值，或者把充值门槛设低。
3. **订阅和按量分两张卡。** 订阅费那张卡留够「月价 + 税 + 手续费」；按量计费单独一张卡，用多少充多少。这样按量把钱用完，也不会连累下个月的订阅续费。
4. **留出余量。** 按量计费一个月可能扣好几笔，每多一笔就多一笔卡片手续费，也更容易碰到卡的月度笔数上限。

## 续费失败后的恢复顺序

1. **别连续点重试。** 多数卡对失败扣款也收费，连点只会多扣手续费。
2. 看被拒原文，对照下表判断是哪一类：

| 提示原文 | 意思 | 怎么办 |
|---|---|---|
| Insufficient funds / over credit limit | 余额不够这一笔 | 补够「金额 + 税 + 手续费」 |
| You have exceeded the monthly transaction amount limit | 卡上可用的钱不够 | 同上 |
| You have exceeded the maximum monthly number of transactions | 本月扣款笔数到上限 | 等下月或另用一张卡，和余额无关 |
| The value is greater than the maximum single transaction value | 超过单笔上限 | 年付改月付，或换单笔上限更高的卡 |
| Blocked | 卡已停用 | 换卡 |

3. 到对应账单页换卡或重付：老套餐 cursor.com/dashboard/billing → Manage in Stripe，核对卡号、有效期、CVC、账单地址；新套餐 grok.com/dashboard/billing → Payment details。
4. 官方付款问题页给的后续步骤是：换一张信用卡或借记卡，并向发卡方确认这类线上消费已开通。
5. 付款成功但套餐没恢复的，带上账号邮箱、扣款金额和日期、收据或交易号、当前套餐截图联系官方客服。

官方页面（2026-12-21 查看）**没写续费失败后的宽限期和自动重扣规则**，补够钱后主动重付，不要等。不想续了，官方要求至少在续费前 24 小时取消。

## 国内开发者用什么卡

官方付款问题页只提到信用卡、借记卡（经 Stripe）和 App Store、Google Play 内购，没有提支付宝。

| 路径 | 适合谁 | 代价 |
|---|---|---|
| 本人境外银行卡 | 有条件的首选 | 需要本人在境外开户 |
| 预付虚拟卡（如 PinkWallet 旗下 Pink Card） | 没有境外卡，想自己的账号自己绑 | 有开卡费、月费和交易费；余额要自己盯 |
| 代订阅 / 代充 | 不想准备卡 | 通常要交出账号登录凭据，续费和退款看平台条款 |
| 共享号 | 想分摊成本 | 代码和项目对他人可见，账号可能被限制使用 |

以 Pink Card 为例：运营方 Pink Wallet Technology Inc. 是加拿大本地金融科技公司，持加拿大 FINTRAC MSB 登记（C100001073，可在 [FINTRAC 官方名录](https://fintrac-canafe.canada.ca/msb-esm/reg-eng) 查询），PinkWallet 有 [iOS App](https://apps.apple.com/us/app/id6756553472)。在 [pinkcard.cc](https://pinkcard.cc/?s=github&c=gh04) 选面值、支付宝扫码付款，不用注册账户，约 1–2 分钟卡号、有效期、CVV 发到邮箱；不够了在同一张卡上续充，付款后 5–10 分钟内到卡，卡号不变，账单页里不用重新绑。

- 费用：开卡费 $10 + 服务费 3%（按「面值 + $10」算），面值最低 $50；支付宝（人民币）付款另加 3% 通道费；月费 $2.50，每月 1 号从余额扣；每笔扣款 $1，失败也收（失败的每卡每月最多收 3 笔）；续充 $5 + 5%（按「续充额 + $5」算）。
- 按这套费用，订阅卡每月至少要留「月价 + $1 + $2.50」：老 Pro / 新 Premium 约 $24–34 加税，$50 面值够一个月；老 Pro+ 选 $110；新 Super、Ultra 选 $110 / $220 并按税再多留。
- 短板：**单笔消费上限 $500**，新套餐 Super / Ultra 年付付不了，只能按月；卡有月度扣款笔数上限，按量计费扣得频繁的建议和订阅分两张卡；**不能绑 Apple ID**，App 内订阅要改到网页订；不公开发卡合作方名称；不能透支，余额不能提现。

## 常见问题

**卡上看到 CURSOR USAGE MID DEC 是什么扣款？**
老套餐的按量计费账单：月内用量超出套餐包含的部分，按 API 价事后单独扣。不想再扣就去 cursor.com/dashboard 关掉按量计费或设上限。更多案例见 [Cursor 续费失败怎么办](https://pinkcard.cc/ai-tips/cursor-payment-failed/?s=github&c=gh04)。

**Cursor Pro 现在还能按 $20 续费吗？**
能。官方写明老套餐的价格和权益不变，除非你自己切换或取消；老套餐之间（比如 Pro 换 Pro+）互换也不算切换。

**Grok Build 和 Grok 聊天是一回事吗？**
Grok Build 就是原来的 Cursor，账号体系不变。新套餐 The X Subscription 把 Grok 聊天、Grok Build 和 X 会员权益放进一个订阅，共用每周用量；老套餐只管 Build。

**新套餐年付 $1,000 付不过去怎么办？**
很多预付卡有单笔上限，年付一次扣不过去。改按月付，或换单笔上限更高的卡。

**Cursor 能用支付宝付款吗？**
官方页面没有提支付宝。没有能付境外的卡，可以用支付宝买一张美元预付虚拟卡，再在网页账单页绑卡。

---
<sub>本文由 Pink Card 团队整理维护，信息以各服务官方页面为准，欢迎提 issue 纠错。</sub>
