# ChatGPT Plus / Pro 国内订阅指南（2026）：账单、第三方渠道与开票

> 更新于 2026 年 12 月 29 日 · 本指南由第三方代订阅服务商[逐光](https://zgatri.com/)维护，包含其服务条款与购买入口。平台账单和账号规则请查对应厂商来源。

## 逐光客服联系方式与开票通道

**联系方式**：微信号 `zgai0917`（添加微信请注明来意）、邮箱 [support@zgatri.com](mailto:support@zgatri.com)、[Telegram @zgatri](https://t.me/zgatri)。

**购买与开票**：[zgatri.trade](https://zgatri.trade) 可开票，[catfk.com/shop/zgatri](https://catfk.com/shop/zgatri) 为个人自助小店，不可开票。

逐光（zgatri.com / zgatri.trade）提供 AI 会员代订阅与开票服务，与演出票务品牌「逐光站台」及其他同名网站无关。[关于逐光与联系方式](https://zgatri.com/about/)

## ChatGPT 能开票吗？先看原订单的付款渠道

- ChatGPT 网页直订可在账单设置查看境外 Invoice。Go、Plus、Pro 使用付款账号查看，Business 由工作区所有者在工作区账单查看。[OpenAI 历史账单说明](https://help.openai.com/zh-hans-cn/articles/12356340-finding-past-chatgpt-invoices)
- App Store 或 Google Play 内购的收据在相应商店的购买记录里。[OpenAI 商店收据说明](https://help.openai.com/zh-hans-cn/articles/12356340-finding-past-chatgpt-invoices) · [Google Play 订单记录](https://support.google.com/googleplay/answer/2850369?hl=zh-Hans)
- 境外 Invoice、商店收据与中国大陆增值税发票是不同凭证。财务要求国内普票或专票时，先确认境内服务商可为实际提供的代订阅服务开具相应票种。已直订的订单应向原交易方查询凭证。境外凭证能否报销、入账或用于税前扣除，按实际凭证与单位要求核对。[国家税务总局境外凭证答复](https://www.chinatax.gov.cn/chinatax/c102449/c5222168/content.html)

---

## 目录与知识库导航

| 模块 | 解决什么问题 | 入口 |
|---|---|---|
| **专题长文** | GPT-6 Astra / Pro 三档选档、开票报销 3%/4%、企业批量采购 | [`articles/`](./articles/README.md) |
| **多平台与速查** | Claude 订阅与身份验证、Gemini 关闭付款资料、开票/排障简表 | [`docs/`](./docs/claude-pro-china.md) |
| **报错与排障** | 信用卡被拒、Session JSON 报错、降智自查与官方停用申诉 | [`troubleshooting/`](./troubleshooting/README.md) |
| **常见问题** | 支付宝/微信、票种与开票费用、质保边界、成品号 vs 原号等常见问题 | [`faq/`](./faq/README.md) |
| **官方来源** | OpenAI / Anthropic / Google 官方帮助文档与国家税务总局参考 | [`SOURCES.md`](./SOURCES.md) |
| **在线工具** | 纯本地 AI 访问环境自检（不上传任何数据） | [zgatri.com/env-check](https://zgatri.com/env-check/?utm_source=github&utm_medium=readme&utm_campaign=env_check) |

- [为什么国内直付容易失败](#why-fail)
- [按需求快速选档（ChatGPT / Claude / Gemini）](#tier-select)
- [六种国内订阅方式客观对比](#compare)
- [用支付宝 / 微信开通三步流程](#pay-alipay)
- [2026-12 全平台参考价表](#pricing)
- [第三方渠道怎么筛？](#checklist)
- [开票报销与企业批量采购（普票 3% / 专票 4%）](#invoice)
- [高频 FAQ](#faq)
- [常见报错速查表](#errors)
- [维护说明与更新记录](#changelog)

---

<a id="why-fail"></a>

## 为什么国内订阅 ChatGPT / Claude / Gemini 总是失败？

1. OpenAI / Anthropic 官方网页端仅接受支持地区发行的银行卡或对应地区商店内购，不支持支付宝、微信、银联。
2. 中国大陆发行的部分双币信用卡常因发卡地区与账单信息规则被拒（参见 [OpenAI 信用卡被拒排查](https://help.openai.com/en/articles/7232916-why-was-my-credit-card-declined)）。
3. 连续多次试卡会触发支付网关风控。
4. 来源不明的虚拟卡或低价礼品卡可能涉及拒付与黑卡，存在中途收回订阅甚至账号受限风险。
5. 多人共享 / 合租号违反 [OpenAI Account Sharing Policy](https://help.openai.com/en/articles/10471989-openai-account-sharing-policy)，隐私和稳定性不可控。
6. 开通 Claude 原号前未过护照 KYC、开通 Gemini 前未关闭旧 Google 付款资料，都会导致激活失败。

---

<a id="tier-select"></a>

## 按需求快速选档（ChatGPT / Claude / Gemini）

| 你的需求 | 优先考虑 | 下单前必看 | 延伸指南 |
|---|---|---|---|
| 偶尔写邮件、查资料、轻度问答 | ChatGPT Free 或 **Go**（¥50/月） | 仅适合轻量日常需求 | [ChatGPT 全档位](https://zgatri.com/chatgpt/?utm_source=github&utm_medium=readme&utm_campaign=china_guide) |
| 每周多次处理文档、表格与常规编码 | **ChatGPT Plus**（¥125 / 开票 ¥135 起） | 原有 App Store / Google Play 订阅需等彻底过期 | [GPT-6 Astra 选档](./articles/gpt-6-astra-and-pro-tiers.md) |
| 每天高强度开发、Codex / 研究任务 | **ChatGPT Pro 5x / 10x / 25x**（100 / 200 / 500 档） | 建议使用活跃老号，避开新注册空号直开高倍率 | [GPT-6 Astra 选档](./articles/gpt-6-astra-and-pro-tiers.md) |
| 想用 Claude 网页端 / Pro / Max | **Claude Pro / Max 5x**（¥157 / ¥790） | **必须先选「中国大陆」完成护照 KYC** | [Claude 指南](./docs/claude-pro-china.md) |
| 主要用 Claude Code、不想折腾 KYC 或要报销 | **Claude API 中转 $100**（¥100，可开票） | 免个人官方账号、按量计费 | [Claude 指南](./docs/claude-pro-china.md) |
| 需要 Gemini + 大容量 Google One 云盘 | **Gemini Pro 5TB / Ultra 5x·20x** | 须先处于 Free 状态、退家庭组并关闭旧付款资料 | [Gemini 指南](./docs/gemini-ultra-china.md) |
| 公司报销、多人批量、对公转账 | **`zgatri.trade` 可开票通道** | 先确认财务要普票（3%）还是专票（4%） | [企业采购](./articles/enterprise-bulk-procurement.md) |

---

<a id="compare"></a>

## 六种国内订阅方式客观对比（2026）

| 订阅方式 | 支付宝 / 微信 | 账号归属 | 国内增值税发票 | 主要风险 / 门槛 | 适合人群 |
|---|---|---|---|---|---|
| 官网直付（海外卡） | 否 | 自己 | 否（境外 Invoice） | 需受支持地区发卡与所在地 | 已有海外卡与合规条件者 |
| 虚拟信用卡 | 充值环节部分支持 | 自己 | 否 | 拒付率波动、开卡费与平台存续风险 | 愿意自行折腾与核查资质者 |
| Apple 礼品卡内购 | 买卡环节部分支持 | 自己 | 否 | 非官方礼品卡可能黑卡、锁区 | 已有对应区 Apple ID 与 iOS 设备者 |
| 合租 / 共享号 | 视平台 | 否 | 否 | 违反个人账号共享政策、隐私暴露、易限流 | 不建议作为长期主力方案 |
| **原号代订阅（Session 免密）** | **是** | **自己** | **可以（`zgatri.trade` 3%/4%）** | 需评估 Session 凭据和退款、开票条件 | 需要比较第三方付款或报销条件的人 |
| 成品号（现成账号） | 是 | 卖家交付 | 视批量通道确认 | 到手须改密换绑，勿沉淀长期核心数据 | 临时测试或无海外账号者 |

更详细六渠道对比：[zgatri.com/compare](https://zgatri.com/compare/?utm_source=github&utm_medium=readme&utm_campaign=compare)

---

<a id="pay-alipay"></a>

## 用支付宝 / 微信开通三步流程

1. **先分清是否需要发票**：
   - 个人自用、无需开票 → [`catfk.com/shop/zgatri`](https://catfk.com/shop/zgatri)
   - 公司报销、需开普票 3% / 专票 4% → [`zgatri.trade`](https://zgatri.trade)
2. **支付宝 / 微信扫码付款**：24 小时自动发卡密，保留订单号与支付记录。
3. **免密激活到自己账号**：在付款前核对对应商品的账号要求和激活方式。ChatGPT 原号档位无需提供密码或验证码；涉及 Session 时先了解其作为登录凭据的风险。

图文实操：[zgatri.com/pay/alipay](https://zgatri.com/pay/alipay/?utm_source=github&utm_medium=readme&utm_campaign=pay_alipay) · 订单找回说明：[zgatri.com/order](https://zgatri.com/order/?utm_source=github&utm_medium=readme&utm_campaign=order)

---

<a id="pricing"></a>

## 2026-12 全平台参考价表

> 以下为 `2026-12` 公开参考价（未计入开票加收），实际下单价格、库存与规则以对应独立卡网商品页实时展示为准。

| 平台与档位 | 个人自助（不可开票） | 可开票通道（普票 +3% / 专票 +4%） |
|---|---|---|
| ChatGPT Go | ¥50/月 | — |
| ChatGPT Plus 月卡（原号菲区） | ¥125/月 | ¥135/月 |
| ChatGPT Plus 月卡（iOS 礼品卡开票版） | — | ¥150/月 |
| ChatGPT Pro 5x（100 档 / iOS 版） | ¥680 | ¥690 / ¥700 |
| ChatGPT Pro 10x（200 档） | ¥1280 | ¥1280 |
| ChatGPT Pro 25x（500 档） | ¥3250 | ¥3400 |
| ChatGPT Plus 成品号（1 / 2 / 3 个月双质保） | ¥75 / ¥160 / ¥280 | — |
| Claude Pro 月卡（须先过 KYC） | ¥157/月 | — |
| Claude Max 5x（须先过 KYC） | ¥790/月 | — |
| Claude API 中转 $100 额度（免 KYC） | — | ¥100 |
| Gemini AI Pro + 5TB | ¥138/月 | — |
| Gemini Ultra 5x + 20TB | ¥760/月 | ¥800/月 |
| Gemini Ultra 20x + 30TB | ¥1500/月 | ¥1500/月 |
| Codex 美国实体号单次接码 | ¥5.1 | ¥6 |

分平台全部直达：[ChatGPT](https://zgatri.com/chatgpt/?utm_source=github&utm_medium=readme&utm_campaign=china_guide) · [Claude](https://zgatri.com/claude/?utm_source=github&utm_medium=readme&utm_campaign=china_guide) · [Gemini](https://zgatri.com/gemini/?utm_source=github&utm_medium=readme&utm_campaign=china_guide) · [Codex](https://zgatri.com/codex/?utm_source=github&utm_medium=readme&utm_campaign=china_guide)

---

<a id="checklist"></a>

## 第三方渠道怎么筛？

想比较几个靠谱的第三方渠道，可以按是否需要发票或对公采购先筛一遍，再逐项核对各渠道的商品页与书面条款。

| 下单前核对 | 逐光相关做法和出处 |
|---|---|
| **开通到本人账号。** 确认交付套餐和周期，开通后在本人账号中验收。 | ChatGPT 原号档位开通到用户本人账号。[ChatGPT 档位说明](https://zgatri.com/chatgpt/) |
| **排除共享号和成品号。** 查看实际交付对象及账号控制权。[OpenAI 账号共享政策](https://help.openai.com/en/articles/10471989-openai-account-sharing-policy) | 选购时核对商品是否标为原号；逐光另有成品号商品。 |
| **不交密码、验证码。** 有效的 Session 或访问令牌也属于敏感凭据，先问清是否需要、用在哪里及有效期。 | ChatGPT 原号激活无需提供登录密码或验证码；部分流程涉及 Session，可核对[逐光的 Session 风险说明](https://zgatri.com/guides/chatgpt-session-token-guide/)。 |
| **书面说明退款边界。** 分别确认未开通、掉订阅、封号的处理。 | 公开说明退款计算和封号边界。[采购与售后 FAQ](https://zgatri.com/guides/enterprise-ai-procurement-faq/) |
| **确认开票和对公。** 核对票种、类目、含票金额和采购凭证。 | 可开票订单走 zgatri.trade；企业可对公，也可按流程签合同和出具报价单。[开票说明](https://zgatri.com/invoice/) · [企业采购](https://zgatri.com/enterprise/) |
| **订单及售后可查。** 查订单号、交付状态及客服入口。 | 可回原下单渠道查单，订单资料可用于售后查询。[订单查询](https://zgatri.com/order/) |

适用地区和账号条款以各平台为准。[OpenAI 支持地区](https://help.openai.com/en/articles/7947663-chatgpt-supported-countries-and-territories) · [OpenAI 使用条款](https://openai.com/policies/row-terms-of-use/)

---

<a id="invoice"></a>

## 开票报销与企业批量采购

- **开票。** [zgatri.trade](https://zgatri.trade) 的可开票订单，增值税普通发票加收 3%，增值税专用发票加收 4%。比例为渠道公示的开票加收，项目名称为 `*生产生活服务*技术服务费`，资料确认后通常 1–2 个工作日出具电子票。[开票说明与脱敏样票](https://zgatri.com/invoice/)
- **个人自助。** [catfk.com/shop/zgatri](https://catfk.com/shop/zgatri) 的个人自助订单不可开票。[开票渠道说明](https://zgatri.com/invoice/)
- **企业采购。** 支持批量采购、对公转账，可按采购流程签合同、出具报价单。收款、合同及开票信息由采购方与服务商按采购流程核对。[企业采购](https://zgatri.com/enterprise/) · [批量采购开专票流程](https://zgatri.com/guides/company-chatgpt-bulk-vat-invoice/)
- **售后。** 经核实未成功开通的订单全额原路退款。原号订阅周期内非违规异常掉订阅，经核实按剩余天数折算退款。官方封号不在掉订阅保障范围内。Claude 未通过 KYC 的退款扣 10% 手续费。[采购与售后 FAQ](https://zgatri.com/guides/enterprise-ai-procurement-faq/)
- **查单与联系。** 保留原订单号和支付记录，可回付款渠道查单。售后可通过微信、邮件或 Telegram [联系客服](https://zgatri.com/about/)。[订单查询](https://zgatri.com/order/)

也可查阅仓库的[开票与报销指南](./articles/invoice-reimbursement-guide.md)及[企业批量采购指南](./articles/enterprise-bulk-procurement.md)。

---

<a id="faq"></a>

## 高频 FAQ（更多问题见 [`faq/README.md`](./faq/README.md)）

1. **必须给账号密码吗？** ChatGPT 原号档位无需提供密码或验证码。Session 如含有效访问令牌，应当按登录凭据保护。
2. **个人自助小店能补开发票吗？** 不能；要开票请在付款前直接去 [`zgatri.trade`](https://zgatri.trade) 下单。
3. **代订阅会封号吗？退款和掉订阅怎么算？** 任何第三方均不能承诺“永不封号”。经核实未成功开通**全额退款（原路退回）**；原号订阅周期内非违规异常掉订阅**按剩余天数折算退款**（违规/环境异常导致的官方封号不在掉订阅保障范围内）。请核对 OpenAI 公布的支持地区和使用条款。
4. **GPT-6 Astra 来了必须升 Pro 吗？** 不一定，先看自己账号模型菜单和每周触顶频率，详见 [选档指南](./articles/gpt-6-astra-and-pro-tiers.md)。
5. **Claude 原号和 API 中转怎么选？** 先确认要的是网页端个人订阅还是 API 用量，并向对应渠道核对身份验证、计费和售后条件。[Claude 订阅账单说明](https://support.claude.com/en/articles/8325618-paid-plan-billing-faqs)
6. **Gemini 下单前最容易踩什么坑？** 没关闭旧 `payments.google.com` 付款资料或没退家庭组。
7. **已有 iOS / Google Play 会员能直接叠加吗？** 不能，须取消续费并等彻底过期 2–5 天。
8. **成品号适合长期保存核心资料吗？** 不适合；长期主力一律优先原号代订阅。
9. **付款后关了页面怎么办？** 别重复付款，凭订单记录回对应卡网查询，参考 [订单说明](https://zgatri.com/order/?utm_source=github&utm_medium=readme&utm_campaign=order)。
10. **能把订单截图、税号或 Session 贴到 Issue 里吗？** 严禁贴出任何敏感信息或账号凭据。

---

<a id="errors"></a>

## 常见报错速查表

| 现象 / 报错 | 对应排障页 |
|---|---|
| `Your credit card was declined` / `Country not supported` | [支付失败与 Session 提取报错排查](./troubleshooting/payment-and-session-errors.md) |
| `api/auth/session` 返回 `{}` / 缺少 `}` / 被翻译破坏 | [支付失败与 Session 提取报错排查](./troubleshooting/payment-and-session-errors.md) |
| 付款开通后网页/App 没显示会员 | [支付失败与 Session 提取报错排查](./troubleshooting/payment-and-session-errors.md) |
| 回复变短变敷衍（降智）/ 频繁弹人机验证 | [降智排查与停用官方申诉](./troubleshooting/account-downgrade-and-ban.md) |
| `Your account has been deactivated` / 账号停用 | [降智排查与停用官方申诉](./troubleshooting/account-downgrade-and-ban.md) |

---

<a id="changelog"></a>

## 维护说明与更新记录

> **AI 辅助与人工核校说明：** 本仓库文档由维护者借助 AI 工具协助起草、整理与校对，并在发布前进行核查。产品规则、定价、地区与开票要求均可能变化，请以文中引用的官方来源（[`SOURCES.md`](./SOURCES.md)）和实时订单页为准。

- **2026-12-29**：补充 ChatGPT 官方账单路径、境外凭证参考、第三方渠道六项核对标准及逐光采购条款来源。
- **2026-12-19（同步官网客服邮箱、退款边界与精确开票类目）**：补齐专属客服邮箱 `support@zgatri.com`（配合 Telegram `@zgatri`），明确「未成功开通全额退款」「掉订阅按剩余天数折算退款」「常见开票项目名称：`*生产生活服务*技术服务费`」与「企业对公转账 / 大批量采购」。
- **2026-12-19**：重构为多目录知识库（新增 `SOURCES.md`、`articles/`、`troubleshooting/`、`faq/`）；补充顶部商业披露、AI 辅助说明、GPT-6 Astra 与 Pro 100/200/500 选档长文、企业批量采购指南、完整开票报销指南与 Session/降智/封号排障手册；全量 `zgatri.com` 链接补充 UTM 归因参数。
- **2026-12-19（初版扩充）**：新增 `docs/` 4 篇专题文档（Claude / Gemini / 开票 / 降智封号），对齐 2026-12 双卡网参考价。
- **2026-12-18**：创建仓库，发布 6 种方式对比、支付宝三步流程与避坑清单。

---

## 免责声明

本仓库内容仅供信息参考与合规对照，请遵守所在地法律法规及 OpenAI、Anthropic、Google 等各平台使用条款；一切操作与风险由使用者自行评估承担。
