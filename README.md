# Web-Scraping
# 📱 Flipkart Mobile Data Scraper

This project is a **two-stage Flipkart web scraping tool** for extracting mobile product data and detailed product information.  
It uses **Requests**, **BeautifulSoup**, and **Selenium** to gather data and store it in structured CSV files.

---


---

## ⚙️ Workflow

### **Stage 1 — `web_scraping_1.py`**
1. Sends requests to Flipkart's **mobile search results** pages.  
2. Extracts:
   - Product Name
   - Product URL
   - Price
   - Rating
   - Number of Reviews
3. Stores the results into `Products_1.csv`.

---

### **Stage 2 — `web_scraping_2.py`**
1. Reads `Products_1.csv`.
2. For each product URL:
   - Opens the product page with **Selenium (headless Chrome)**.
   - Clicks "Read More" to reveal hidden descriptions.
   - Opens the **Manufacturing, Packaging and Import Info** section.
   - Extracts:
     - Short Description
     - Detailed Product Description
     - FSN (Flipkart Serial Number from URL)
     - Manufacturer Name
3. Saves enriched data to `Products_2.csv`.

---


