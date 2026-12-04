# Real Estate Listings: Data Cleaning, EDA and Dashboard

My first data analytics project. I cleaned and analyzed 1,500 property listings in the Philippines using Python, Jupyter Notebook and Power BI.

**The main part of this project is the data cleaning.** I turned 1,500 messy addresses into clean Barangay, City and Province columns.

## Quick facts

| | |
|---|---|
| Listings | 1,500 |
| Addresses standardized | 1,500 |
| Rows after cleaning | 1,496 |
| Tools | Python, Google Geocoding API, GPT-4o-mini, Power BI |

---

## Data cleaning: fixing the addresses

### The problem
The `Location` column was a mess. Some addresses had only a barangay, some only a city, some had street or subdivision names, and some were in Filipino (like "Kalakhang Maynila").

You can't compare provinces or cities with data like that, so I split every address into three columns:

**Barangay → Municipality/City → Province**

### How I fixed it
I tried several libraries first. This two-step method worked best and was the simplest.

**Step 1: Google Geocoding API**
Sent every address to Google and pulled out the barangay, city and province.
This handled most rows and took about 3 minutes.

**Step 2: LLM for the leftovers**
398 rows still had missing fields, so I sent them to GPT-4o-mini with a strict prompt that returns only `Barangay, City, Province`. It only fills empty fields, so it never overwrites what Google found. This took about 8 minutes.

**Step 3: Standardize the names**
- "Lalawigan ng Laguna" became "Laguna"
- "Kalakhang Maynila" became "Metro Manila"
- "Makati" became "Makati City"

### Example

| Before | Barangay | City | Province |
|---|---|---|---|
| Santo Domingo, Cainta | Santo Domingo | Cainta | Rizal |

### Result
- City and Province are filled for **every** listing.
- 47 listings (3.14%) have no barangay because the original address didn't have enough information. This doesn't affect the main analysis.

### Other cleaning steps
- Dropped columns I didn't need (Description, Latitude, Longitude).
- Dropped 4 rows with no location.
- Filled missing prices using the median price of the same city and province.
- Fixed data types and changed prices to millions of pesos.

---

## Exploratory data analysis

I used the cleaned data to answer four questions.

### 1. What does a typical listing look like?
- Price: about **₱9.4 million** (median)
- Bedrooms: **3**
- Bathrooms: **3**
- Floor area: about **142 sqm**
- Land area: about **121 sqm**

The average price is ₱32.7 million, but a few very expensive properties pull it up. The median is the better number to use.

### 2. Does size predict price?
Yes. Floor area alone explains about **77%** of the variation in price (R² = 0.77). A 1% increase in floor area goes with roughly a 1.24% increase in price.

### 3. Do bedrooms and bathrooms affect price?
Yes. Listings with both have a median price of about **₱9.8 million**. Listings missing either one are much cheaper, around **₱3.7 to ₱4.0 million**, and are probably mostly lots or raw land.

### 4. Where is it most and least expensive?
- **Most expensive:** Makati City, followed by Muntinlupa and Quezon City
- **Cheapest per square meter:** Pagadian City (Zamboanga del Sur) and Santa Ignacia (Tarlac), followed by several towns in Laguna

---

## Dashboard

I built a Power BI dashboard to show these insights.

![Dashboard](Dashboard/Dashboard.jpeg)

---

## About the data

From Kaggle. The original uploader scraped it from [lamudi.com.ph](http://lamudi.com.ph). It includes price, bedrooms, bathrooms, floor area and land area.

Kaggle dataset: [Real Estate Price in the Philippines](https://www.kaggle.com/datasets/stanner0012/real-estate-price-in-the-philippines)

## Files

| File | What it does |
|---|---|
| `main.ipynb` | Data cleaning |
| `module_cleaning.py` | Google geocoding and LLM address functions |
| `Exploratory_Data_Analysis.ipynb` | EDA |
| `images/` | Dashboard screenshots |

## Run it yourself

1. Add your API keys to a `.env` file:
   ```
   GOOGLE_MAPS_API_KEY=your_key_here
   OPENROUTER_API_KEY=your_key_here
   ```
2. Change the file paths in the notebooks to where you saved the data.

## What's next
Future projects will include SQL and web scraping.

## Author
John Wilson Tacio · [LinkedIn](https://www.linkedin.com/in/john-wilson-tacio-a12b593a3/)
