# 排障清单目录（troubleshooting）

> **商业披露** · 本仓库由[逐光 zgatri.com 团队](https://zgatri.com/)维护，含自有代订阅渠道介绍，不代表 OpenAI 背书。报销与入账以贵司财务及税务规定为准。

> 最近更新 · 2027-01-02

遇到付款被拒、Session JSON 提取报错、开通后未显示权益或回答质量下降时，按对应场景逐项排查：

- [Apple 礼品卡付款失败排查](apple-gift-card-payment-failed.md)
- [支付失败与 Session 提取报错排查](./payment-and-session-errors.md)
  - `Your credit card was declined` / 信用卡被拒
  - `Country not supported` / 地区不支持
  - Stripe 结账页无限转圈 / 3D Secure 验证失败
  - `chatgpt.com/api/auth/session` 返回 `{}`、被翻译插件改坏或缺少末尾闭合括号
  - 付款开通后网页/App 未显示 Plus / Pro 权益
- [回答质量下降（降智）与账号停用官方申诉](./account-downgrade-and-ban.md)
  - 回答变短 / 漏条件 vs 订阅本身异常的区分方法
  - 5 个常见诱因排查（出口质量、跨区切换、共享合租、黑卡退款、空号直开高倍率）
  - OpenAI 账号停用官方申诉步骤与所需材料
- [简化版降智与封号自查速查表](../docs/ban-and-downgrade-check.md)

## 在线辅助工具（纯本地，不上传任何数据）

- [逐光 · AI 访问环境自检](https://zgatri.com/env-check/?utm_source=github&utm_medium=troubleshooting_index&utm_campaign=env_check)：检测浏览器时区、语言、字体与会话存储状态，全程本地执行。
- [官方服务状态检查（OpenAI / Anthropic）](../SOURCES.md)

## 官网专题与采购资料

- [Pro 与企业专票独立指南](https://github.com/Ti08X/chatgpt-pro-enterprise-invoice-guide)
- [Pro 20x 含票成本与对公流程 · 逐光官网](https://zgatri.com/guides/chatgpt-pro-20x-enterprise-invoice-2026/)
- [Apple 礼品卡付款失败排查 · 逐光官网](https://zgatri.com/guides/apple-gift-card-chatgpt-payment-failed/)
- [Team 转 Pro 与续费注意事项 · 逐光官网](https://zgatri.com/guides/chatgpt-team-to-pro-migration/)
- [企业采购](https://zgatri.com/enterprise/) · [开票与样张](https://zgatri.com/invoice/) · [售后](https://zgatri.com/guarantee/) · [账号安全](https://zgatri.com/security/) · [关于逐光](https://zgatri.com/about/)
