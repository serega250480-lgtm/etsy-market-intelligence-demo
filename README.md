# Etsy Market Intelligence · Portfolio demo

[Відкрити демо / Open live demo](https://serega250480-lgtm.github.io/etsy-market-intelligence-demo/)

## Українською

Інтерактивне демо оцінює прибуток з одиниці: зміни витрати на матеріали, роботу, пакування або доставку й одразу побачиш прибуток і маржу. Можна імпортувати CSV, експортувати топ-10 або надрукувати звіт / зберегти PDF через браузер.

**Спробуй:** у прикладі з трьома вигаданими чашками зміни доставку з $4 на $8. Для Alpine Lines прибуток зміниться з $9,92 на $5,92, а Emerald Pattern стане збитковою.

## English

Compare estimated per-item profit and margin as you change material, labor, packaging, and shipping costs. Import a CSV, export the top 10, or print/save the report as a PDF through the browser.

**Try it:** change shipping from $4 to $8. The fictional Alpine Lines mug goes from $9.92 to $5.92 in estimated profit, and Emerald Pattern turns unprofitable.

## Run locally

Download [index.html](./index.html) and open it in your browser. Example CSV (USD prices):

```csv
title,price
Alpine Lines,29
Bavarian Ornament,24
Emerald Pattern,19
```

This standalone HTML/CSS/JavaScript demo represents the costing workflow of a separate FastAPI/Next.js prototype. CSV processing stays in the browser. No Etsy connection, AI calls, account data, or backend is included. The simplified fee formula is a demo assumption, not current Etsy pricing; taxes, payment processing, and ads are not included.
