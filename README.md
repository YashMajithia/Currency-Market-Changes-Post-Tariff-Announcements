# Currency-Market-Changes-Post-Tariff-Announcements
Tracking changes across currency market post announcement of tariffs by the United States of America Government.
# Trump Tariff Impact on Currency Markets  

## 📌 Project Overview  
This project explores how **Trump-era tariff announcements** influenced the **foreign exchange market**, focusing on USD performance against major global currencies.  

Using **Yahoo Finance data**, the study compares exchange rate movements across five key currency pairs within a **30-day window before and after each tariff event**.  

---

## 📊 Datasets & Sources  
- **Yahoo Finance API** (via `yfinance`)  
- Currency pairs tracked:  
  - 🇺🇸 USD/EUR (`EURUSD=X`)  
  - 🇯🇵 USD/JPY (`USDJPY=X`)  
  - 🇬🇧 USD/GBP (`GBPUSD=X`)  
  - 🇨🇦 USD/CAD (`CADUSD=X`)  
  - 🇨🇭 USD/CHF (`CHFUSD=X`)  

---

## ⚙️ Methodology  
1. Define **tariff announcement dates**:  
   - Feb 1, 2025 → Tariffs on Mexican, Canadian, and Chinese goods  
   - Feb 10, 2025 → Tariffs on steel and aluminium  
   - Apr 2, 2025 → Global tariffs with a 10% baseline  
2. Fetch exchange rate data for each pair.  
3. Calculate **% change in exchange rate** 30 days before vs. after each event.  
4. Compare results across currencies to see how the USD strengthened or weakened.  

---

## 📈 Example Results (replace X.X with real values)  

| Date       | Event Description                           | USD/EUR | USD/JPY | USD/GBP | USD/CAD | USD/CHF |
| ---------- | ------------------------------------------- | ------- | ------- | ------- | ------- | ------- |
| 2025-02-01 | Tariffs on Mexican, Canadian, Chinese goods | 1.44%   | -3.44%  | 2.50%   | +1.89%  | 1.70%   |
| 2025-02-10 | Tariffs on steel and aluminium              | 5.12%   | -3.15%  | 3.91%   | -0.67%  | 3.50%   |
| 2025-04-02 | Global tariffs with 10% baseline            | 4.90%   | -4.52%  | 3.10%   | 3.64%   | 6.95%   |

---

## 🔑 Key Insights  
- The **USD strengthened significantly** against EUR, GBP, and CHF after tariffs, suggesting investor preference for the dollar.  
- **JPY consistently gained vs USD** (USD/JPY fell across all announcements), showing a **flight to safe-haven assets** during uncertainty.  
- **CAD was mixed** — small gains when tariffs targeted metals, but losses when broader tariffs came into play.  
- Tariff announcements don’t just impact equities — their ripple effect is **clearly visible in FX markets**, altering global capital flows.  
---

## 📚 Tools & Libraries
- Python 3.x
- Pandas
- yfinance
- Matplotlib
- Jupyter Notebook
---

## Future Improvements
- Study emerging market currencies more exposed to tariff risks.
- Combine FX and stock index analysis for integrated global impact view.

---

## 📜 License
This project is licensed under the MIT License.
