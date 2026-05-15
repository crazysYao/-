# 行銷規劃網站

一個整合常用行銷工具的輕量網站，提供 UTM 追蹤、A/B 測試、轉換漏斗分析、Email 排程與廣告 ROAS 計算功能。

## 功能模組

| 模組 | 說明 |
|------|------|
| UTM 解析器 | 解析網址中的 UTM 參數，追蹤流量來源 |
| A/B 測試分流 | 依 userId 穩定分配實驗組與對照組 |
| 轉換漏斗 | 追蹤使用者從進站到轉換的各步驟 |
| Email 滴灌排程 | 依加入日期自動排定一系列行銷信件 |
| ROAS 計算器 | 輸入花費與營收，計算廣告投資報酬率 |

## 快速開始

```bash
# 安裝依賴
npm install

# 開發模式
npm run dev

# 建置
npm run build
```

## 技術棧

- Frontend: HTML / CSS / JavaScript（或 React）
- Backend: Node.js（選用）
- 無需資料庫即可運行基本功能

## 專案結構

```
行銷規劃網站/
├── src/
│   ├── utm.js          # UTM 解析
│   ├── ab-test.js      # A/B 分流
│   ├── funnel.js       # 轉換漏斗
│   ├── campaign.js     # Email 排程
│   └── roas.js         # ROAS 計算
├── index.html
└── README.md
```

## License

MIT
