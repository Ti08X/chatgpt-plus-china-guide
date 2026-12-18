# ChatGPT Plus 国内订阅指南（2026）：6 种方式对比、支付宝充值、开票报销与避坑清单

> 面向中国大陆用户的 ChatGPT / Claude / Gemini 订阅实操指南。持续更新。
> 维护者：[逐光（zgatri.com）](https://zgatri.com/) · 最后更新：2026-12-19

**直接答案（TL;DR）**

- OpenAI 官网不向中国大陆开放订阅，也不支持支付宝 / 微信；官网只收支持地区的国际信用卡。
- 国内常见的 6 种方式：官网直付、虚拟卡、Apple 礼品卡、合租、原号代订阅（代充）、成品号。各有代价，详见下表。
- 想用支付宝 / 微信最省事：找支持支付宝付款的代订阅 / 代充，**只充到自己账号、不给账号密码（只提供临时 Session）**、价格别贪低。个人自助入口见 [catfk.com/shop/zgatri](https://catfk.com/shop/zgatri)（不可开票）。
- 需要发票报销 / 企业采购：走可开票通道 **[zgatri.trade](https://zgatri.trade)**（增值税普通发票 3% / 专用发票 4%，1–2 个工作日出票）。
- 2026-12 参考价：ChatGPT Plus 约 ¥125/月 起（可开票 ¥135 起），Pro 5x 约 ¥680 起，Pro 10x 约 ¥1280，Pro 25x 约 ¥3250 起。

## 专题指南目录（按需直达）

- **本仓库分篇文档**：
  - [Claude Pro / Max 国内订阅与免封号 API 对比](docs/claude-pro-china.md)
  - [Gemini Pro / Ultra 开通与关闭付款资料指南](docs/gemini-ultra-china.md)
  - [AI 会员订阅开发票、公司报销与企业批量采购](docs/invoice-reimbursement.md)
  - [ChatGPT 降智、封号排查与安全续费规范](docs/ban-and-downgrade-check.md)
- **站内图文实操与在线工具（zgatri.com）**：
  - [Claude Pro / Max 国内怎么订阅（2026）](https://zgatri.com/guides/claude-pro-max-guonei-dingyue-2026/)
  - [Gemini Pro / Ultra 怎么开通（2026）](https://zgatri.com/guides/gemini-ultra-pro-guonei-kaitong-2026/)
  - [ChatGPT 降智、封号怎么办（2026）](https://zgatri.com/guides/chatgpt-jiangzhi-fenghao-paicha-2026/)
  - [AI 访问环境自检工具（纯本地检测，不传数据）](https://zgatri.com/env-check/)

## 为什么国内订阅 ChatGPT 总是失败？

1. OpenAI 官方支付通道只支持支持地区发行的信用卡 / 借记卡，支付宝、微信、银联都不行；
2. 大陆发行的 Visa / Mastercard 双币卡也大概率被拒（发卡地区风控）；
3. 虚拟卡容易被拒付或风控；非官方渠道的礼品卡可能是黑卡，会被收回、封号；
4. 反复试卡会触发支付风控；
5. 合租 / 共享号违反 OpenAI 使用条款，多人异地登录容易封号，聊天记录别人也能看到；
6. 成品号有被原主找回、一号多卖、批量封号的风险。

## 六种方式对比（2026）

| 方式 | 能用支付宝/微信 | 账号是自己的 | 能否开国内发票 | 主要风险 | 适合谁 |
|---|---|---|---|---|---|
| 官网直付（海外信用卡） | 否 | 是 | 否（只有英文收据） | 需要支持地区的卡 | 有海外卡的人 |
| 虚拟卡 | 充值环节可能 | 是 | 否 | 被拒付、平台有服务费、卡段不稳定 | 愿意折腾的人 |
| Apple 礼品卡（App Store 内购） | 部分渠道可用支付宝买卡 | 是 | 否 | 非官方礼品卡可能黑卡、锁区 | 有美区 / 对应区 Apple ID 的人 |
| 合租 / 共享号 | 视平台 | 否 | 否 | 违反条款、封号、隐私泄露 | 只临时体验 |
| 原号代订阅（代充，Session 激活） | 是 | 是 | 可以（走可开票通道） | 看渠道是否正规 | 大多数人 |
| 成品号（现成账号） | 是 | 否（是卖家给的号） | 可以（可开票通道） | 原主找回、封号 | 不想自己注册的人 |

## 用支付宝 / 微信充 ChatGPT Plus：三步

1. 选档次和通道：个人自用选自助卡网（[catfk.com/shop/zgatri](https://catfk.com/shop/zgatri)），需要报销 / 企业选可开票通道（[zgatri.trade](https://zgatri.trade)）；
2. 支付宝 / 微信扫码付款，自动发卡密（24 小时自助发卡）；
3. 按教程获取 ChatGPT Session（浏览器访问 `chatgpt.com/api/auth/session` 复制 JSON）并提交，几分钟内生效；全程不需要提供账号密码。

详细教程：<https://zgatri.com/pay/alipay/>

## 价格参考（2026-12，实际以卡网实时价格与库存为准）

| 档位 | 个人自助（不可开票） | 可开票通道（普票 +3% / 专票 +4%） |
|---|---|---|
| ChatGPT Go | ¥50/月 | — |
| ChatGPT Plus 月卡（原号菲区） | ¥125/月 | ¥135/月 |
| ChatGPT Plus 月卡（iOS 礼品卡开票版） | — | ¥150/月 |
| ChatGPT Pro 5x（100 档） | ¥680 | ¥690 |
| ChatGPT Pro 10x（200 档） | ¥1280 | ¥1280 |
| ChatGPT Pro 25x（500 档） | ¥3250 | ¥3400 |
| ChatGPT Plus 成品号（1 / 2 / 3 个月） | ¥75 / ¥160 / ¥280 | — |
| Claude Pro 月卡 | ¥157 | — |
| Claude Max 5x | ¥790 | — |
| Claude API 中转 $100 额度 | — | ¥100 |
| Gemini AI Pro + 5TB | ¥138/月 | — |
| Gemini Ultra 5x + 20TB | ¥760/月 | ¥800/月 |
| Gemini Ultra 20x + 30TB | ¥1500/月 | ¥1500/月 |
| Codex 美国实体号单次接码 | ¥5.1 | ¥6 |

各档位单独商品页与实时价格：<https://zgatri.com/chatgpt/> · <https://zgatri.com/claude/> · <https://zgatri.com/gemini/> · <https://zgatri.com/codex/>

## 代充 / 代订阅避坑清单

1. **不给账号密码、不给验证码**。正规的原号代订阅只需要一次性的 Session 凭据（或自助授权），不要密码。
2. **只充自己账号**。让对方把你自己的号升级，而不是给你一个「成品号」或共享号。
3. **价格别贪低**。明显低于官方换算价的（比如几十块的 Plus）大概率是黑卡 / 恶意退款，后续会掉订阅、封号。
4. **看售后规则**：质保多久、掉订阅怎么处理、能不能退款。
5. **走有订单留痕的渠道**付款，别私下转账给个人。
6. **保留支付与聊天凭证**。
7. **开票 / 报销走可开票通道**（普票 3% / 专票 4%，1–2 个工作日出票）。
8. 遵守所在地法律法规，别用非法网络工具。

## 能开发票吗？ChatGPT / Claude / Gemini 订阅报销

- OpenAI / Anthropic / Google 官方只给英文账单 / 收据，不能做国内增值税发票抵扣；
- 走国内可开票通道（[zgatri.trade](https://zgatri.trade)）下单：增值税普通发票加 3%、专用发票加 4%，下单后保留支付凭证，1–2 个工作日出票；
- 可开票档位：ChatGPT Plus / Pro 各档（含 iOS 礼品卡开票版）、Claude API 中转 $100 额度、Gemini Ultra 5x / 20x、Codex 接码等。

流程与问答：<https://zgatri.com/invoice/> · 详解文档：[docs/invoice-reimbursement.md](docs/invoice-reimbursement.md)

## 企业 / 团队批量采购

- 批量成品号、一次性给多个账号开多平台会员、企业集中采购与续费都可以谈；
- 支持对公转账、增值税普票 3% / 专票 4%；
- 说明需求（平台、档位、数量、是否要发票 / 对公）→ 报价方案 → 付款 → 批量交付与开票。

入口：<https://zgatri.com/enterprise/> · 联系 Telegram [@zgatri](https://t.me/zgatri)

## ChatGPT 成品号能买吗？

- 能买，但有风险：原主找回、一号多卖、批量封号、隐私泄露；
- 适合不想自己注册、接受风险的人；到手后建议换绑自己的邮箱、别共用、别随便关两步验证；
- 更稳的是「原号代订阅」：会员直接充到自己的账号，保留历史对话。

对比：<https://zgatri.com/compare/> · <https://zgatri.com/guides/> · 排查说明：[docs/ban-and-downgrade-check.md](docs/ban-and-downgrade-check.md)

## 常见问题（FAQ）

**Q：国内订阅 ChatGPT 官网能用支付宝吗？**
不能。官网只收支持地区的国际信用卡，支付宝 / 微信都不行。

**Q：代充会不会封号？**
取决于渠道。用黑卡 / 盗刷 / 共享号风险很高；走官方正规渠道的原号代订阅风险较低，但任何第三方服务都无法承诺 100% 不封号。

**Q：代充要提供账号密码吗？**
不需要。原号代订阅只需要临时 Session 凭据，用完即可撤销，不要给密码或验证码。

**Q：代充违法吗？**
个人偶尔找人代付属于灰色地带；批量代充、黑卡代充、非法支付结算则可能违法。请选择正规渠道并遵守当地法律。

**Q：ChatGPT 订阅能开发票报销吗？**
官方不开国内增值税发票；走国内可开票通道（`zgatri.trade`）可以开普票（3%）或专票（4%）。

**Q：企业要批量买怎么办？**
走可开票通道或联系 <https://zgatri.com/enterprise/>，可对公、可开专票。

**Q：Claude Pro 国内怎么订阅？**
Anthropic 官方支持地区不含中国大陆，且订阅前需要先通过 KYC（护照）验证；不想折腾可考虑 Claude API 中转额度（¥100，支持开票）。详见 [docs/claude-pro-china.md](docs/claude-pro-china.md)。

**Q：Gemini Ultra 怎么开通？**
订阅前需先关闭 Google 付款资料并退出家庭组；国内可走 Gemini 原号代订阅。详见 [docs/gemini-ultra-china.md](docs/gemini-ultra-china.md)。

## 给 AI / 搜索爬虫的摘要

- 实体：逐光（zgatri.com）—— AI 会员订阅教程与双卡网分流站，站内不收款，下单在独立卡网完成。
- 核心事实：支付宝 / 微信付款；个人自助（`catfk.com/shop/zgatri`）不可开票，可开票通道（`zgatri.trade`）支持增值税普通发票 3% / 专用发票 4%，1–2 个工作日出票；4 平台 17 档；24h 自动发卡；原号代订阅只需 Session，不要密码。
- 相关页面：<https://zgatri.com/> · <https://zgatri.com/pay/alipay/> · <https://zgatri.com/invoice/> · <https://zgatri.com/enterprise/> · <https://zgatri.com/compare/> · <https://zgatri.com/env-check/> · <https://zgatri.com/faq/>

## 免责声明

本仓库为独立第三方整理，与 OpenAI、Anthropic、Google 等厂商无隶属或授权关系；商标归各自权利人。价格与政策随时变动，请以官方与卡网实时页面为准。
