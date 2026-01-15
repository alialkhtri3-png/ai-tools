# ai-tools
AI Tools + CoinGecko Mock API: Local Node.js API for cryptocurrency price tickers, testing, and learning purposes. Ready for SaaS expansion.

# AI Tools + CoinGecko Mock API

![Node.js](https://img.shields.io/badge/Node.js-25.3.0-green)
![Express](https://img.shields.io/badge/Express-4.x-yellow)

مشروع Node.js يقدم API محلي لمحاكاة بيانات أسعار العملات الرقمية (BTC, ETH, SOL)، للتطوير، الاختبار، والتعلم، مع إمكانية التوسع لمشروع SaaS مدفوع.

---

## 🚀 المميزات
- API محلي على **localhost** يعرض بيانات وهمية للعملات الرقمية.
- دعم لعدة أزواج عملات: BTC_USDT, ETH_USDT, SOL_USDT.
- حساب **Target Volume** تلقائيًا بناءً على Last Price وBase Volume.
- هيكل بيانات مشابه لواجهة CoinGecko.
- إمكانية دمج مع مشاريع Web3 أو بوتات تداول.
- قابل للتطوير إلى API SaaS مدفوع مع **API Keys وRate Limits**.

---

## ⚡ المتطلبات
- Node.js v25+
- npm
- مكتبات:
  ```bash
  npm install express cors axios
