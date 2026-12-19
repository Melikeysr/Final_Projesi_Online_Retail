# 📊 MIE Analytics — Müşteri Segmentasyonu ve Perakende Analitiği

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit_Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)

> **Miuul Veri Analisti Bootcamp Final Projesi**  
> **Ekip:** Melike Yaşar, İremnur İlhan, Ezgi Göğebakan  
> **Canlı Web Portalı:** [MIE Analytics İnteraktif Portalı](https://elegant-kangaroo-33b1b2.netlify.app/)

---

## 🎯 Proje Özeti ve Cevap Aranan İş Soruları
Bu uçtan uca veri analitiği ve iş zekası projesi, ham Online Retail işlem kayıtlarını doğrudan aksiyona dönüştürülebilir büyüme ve müşteri tutundurma stratejilerine çevirmek amacıyla geliştirildi. Sadece geçmiş satışları raporlamak yerine şu kritik iş sorularına yanıt aradık:

* Toplam cironun ve sipariş hacminin gerçek motoru hangi müşteri segmenti?
* Kayıp riski (churn) taşıyan yüksek değerli müşterileri nasıl erkenden tespit edip geri kazanabiliriz?
* Bireysel (perakende) ve toplu alım (toptan/B2B) yapan müşterilerin sepet ve alışveriş zamanlaması davranışları nasıl farklılaşıyor?
* Uluslararası pazarlarda büyüme potansiyeli nerede ve yıl sonu (Q4) sezonsallığına nasıl hazırlanılmalı?

---

## 🛠️ Kullanılan Teknolojiler ve Proje Akışı
1. **Veri Temizleme ve Özellik Mühendisliği (Python):** **4.285 tekil müşteri**, **18.966 sipariş**, **8,64M ciro** ve **5,51M adet ürün** satışını kapsayan veri setinde eksik değerler, iptaller ve aykırı değerler temizlendi.
2. **Müşteri Segmentasyonu (RFM & K-Means):** Recency, Frequency ve Monetary metrikleri hesaplandı; K-Means kümeleme algoritması ile müşteriler aksiyona uygun segmentlere ayrıldı (`VIP_Champions`, `Loyal_Medium`, `Potential Loyalists`, `At Risk / Recent_LowFreq`).
3. **İnteraktif Yönetim Kokpiti (Power BI):** Açılır filtre panelleri, kırılım ağacı (Decomposition Tree) analizi ve **37 uluslararası pazarı** kapsayan 6 sayfalık dinamik bir rapor tasarlandı.
4. **Canlı Web Portalı:** Temel içgörüler ve stratejik öneriler etkileşimli bir web arayüzüyle yayına alındı.

---

## 💡 Öne Çıkan İçgörüler
* **Pareto Ciro Yoğunlaşması:** **Champions / VIP** segmenti toplam cironun yaklaşık **%68'ini** sırtlıyor.
* **Q4 Sezonsallık Zirvesi:** Yılın ilk sekiz ayında yatay seyreden aylık ciro, **Eylül–Kasım** döneminde hızla yükselerek **Kasım ayında (1,1M+)** zirve yapıyor.
* **İç Pazar ve Uluslararası Dağılım:** Cironun yaklaşık **%85'i** Birleşik Krallık'tan gelirken, **37 uluslararası pazar** **1.469 sipariş** ile **1,32M** ciro üretiyor (Hollanda, İrlanda, Almanya ve Fransa liderliğinde).
* **B2B / Toptan Dinamikleri:** Sipariş başına ortalama **~290 adet** ürün düşmesi güçlü bir toptan alım hacmine işaret ediyor. Sipariş yoğunluğu **Perşembe** günleri zirve yapıyor.

---

## 🚀 Stratejik Öneriler ve Beklenen Etki
1. **VIP ve Toptan Müşteri Koruma Kalkanı:** **Champions** segmenti ve Avrupalı toptan alıcılara genel indirim kuponları yerine özel müşteri temsilcisi ve Q4 öncesi erken stok rezervasyonu tanımlanması → *Müşteri tutmada **%12–15** artış hedefi.*
2. **At Risk Grubu İçin Otomatik Geri Kazanım:** Son **75–90 gündür** işlem yapmayan yüksek değerli müşterilere geçmiş kategorilerine özel otomatik *"Sizi Özledik

----------------------------------
# Final_Projesi_Online_Retail # 📊 MIE Analytics — Customer Segmentation & Retail Analytics

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit_Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)

> **Miuul Data Analyst Bootcamp Final Project**  
> **Team:** Melike Yaşar, İremnur İlhan, Ezgi Göğebakan  
> **Live Web Portal:** [MIE Analytics Interactive Portal](https://elegant-kangaroo-33b1b2.netlify.app/)

---

## 🎯 Project Overview & Business Questions
This end-to-end data analytics and business intelligence project transforms raw Online Retail transaction records into actionable growth and retention strategies. Instead of merely reporting historical sales, we focused on answering critical business questions:

* Which customer segments drive the majority of total revenue and order volume?
* How can we detect high-value customers at risk of churning before they leave?
* How do purchasing habits and basket sizes differ between B2C (Retail) and B2B (Wholesale) buyers?
* Where are the strongest international growth opportunities, and how should inventory/campaigns adapt to Q4 seasonality?

---

## 🛠️ Tech Stack & Workflow
1. **Data Cleaning & Feature Engineering (Python):** Handled missing values, cancellations, and outliers across **4,285 unique customers** and **18,966 orders** totaling **8.64M** in revenue (**5.51M** units sold).
2. **Customer Segmentation (RFM & K-Means):** Calculated Recency, Frequency, and Monetary scores and applied K-Means clustering to group customers into actionable segments (`VIP_Champions`, `Loyal_Medium`, `Potential Loyalists`, `At Risk / Recent_LowFreq`).
3. **Interactive Dashboard (Power BI):** Built a 6-page executive dashboard featuring dynamic slide-out filter panels, Decomposition Tree analysis, and regional drill-downs across **37 international markets**.
4. **Web Portal Deployment:** Published key insights and interactive retention strategies via a live web portal.

---

## 💡 Key Insights
* **Pareto Revenue Concentration:** The **Champions / VIP** segment generates approximately **68%** of total revenue.
* **Q4 Seasonality Peak:** Monthly revenue remains steady during the first eight months, then surges sharply between **September and November**, peaking in **November (1.1M+)**.
* **Domestic vs. International Markets:** Around **85%** of revenue originates from the United Kingdom, while **37 international markets** contribute **1.32M** across **1,469 orders** (led by the Netherlands, EIRE, Germany, and France).
* **B2B/Wholesale Dynamics:** An average basket size of **~290 units per order** indicates strong wholesale activity alongside retail buyers. Order volume peaks on **Thursdays**.

---

## 🚀 Strategic Recommendations & Expected Impact
1. **VIP & Wholesale Protection:** Offer dedicated account management and early Q4 stock reservation instead of generic discounts to **Champions** and European wholesale buyers → *Targeted **12–15%** retention uplift.*
2. **Automated Win-Back for At Risk:** Trigger personalized *"We Miss You"* campaigns based on past product categories for high-value customers inactive for **75–90 days** → *Estimated **18%** reduction in churn risk.*
3. **2nd-Order Incentive:** Send a **15%** welcome coupon 14 days post-delivery to first-time buyers → *Targeted **22%** increase in second-order conversion.*

---

## 📂 Dashboard Pages
1. **Cover:** Project overview, branding, and team introduction.
2. **Executive Overview:** Core KPIs (Revenue, Orders, Active Customers, Units Sold), monthly revenue trend, and top markets.
3. **RFM Segmentation:** Behavioral clusters, recency/frequency distribution, and revenue share.
4. **Product & Behavior:** Top-performing products, basket size behavior, and cross-sell opportunities.
5. **Geographic & Drivers:** Global revenue map, 37 active countries, Thursday peak, and interactive Decomposition Tree.
6. **Interactive App:** QR code and direct access to the live web strategy portal.

---

## 🙏 Acknowledgments
Special thanks to **Miuul**, our instructors, and mentors for their guidance and support throughout the Data Analyst Bootcamp.

---


