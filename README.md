# Real Estate Data Cleaning and Analysis (Philippines)

This is my first data analytics project. I cleaned and analyzed 1,500 property listings from the Philippines using Python, Jupyter Notebook and Power BI.

Most of my time went into the data cleaning, so that's the main part of this project. The addresses were in all kinds of formats, and I standardized all 1,500 of them into barangay, municipality/city and province.

## Cleaning the addresses

The Location column was messy. Some addresses only had a barangay, some only a city, some had street or subdivision names, and some were written in Filipino, like "Kalakhang Maynila". I couldn't compare provinces or cities like that, so I split each address into three columns: barangay, municipality/city and province.

I tried a few libraries before settling on what worked best and was also the simplest:

1. I sent every address to the Google Geocoding API and took the barangay, city and province from the result. This covered most of the rows and took about 3 minutes.
2. About 398 rows still had something missing, so I sent those to GPT-4o-mini and asked it to return only the barangay, city and province. It only fills in empty fields, so it can't overwrite what Google already found.
3. I made the names consistent. "Lalawigan ng Laguna" became "Laguna", "Kalakhang Maynila" became "Metro Manila", and "Makati" became "Makati City".

For example, "Santo Domingo, Cainta" became Santo Domingo (barangay), Cainta (city) and Rizal (province).

Every listing now has a city and a province. 47 listings (about 3%) still have no barangay because the original address didn't give enough information. I only use barangay for side analysis, so it doesn't affect the main results.

Other cleaning I did:
- Dropped the Description, Latitude and Longitude columns
- Dropped 4 rows that had no location
- Filled missing prices with the median price of the same city and province
- Fixed the data types and converted prices to millions of pesos

I started with 1,500 rows and ended with 1,496.

## What I found

I used the clean data to answer a few questions.

**What does a typical listing look like?**
The median listing costs about ₱9.4 million and has 3 bedrooms, 3 bathrooms, about 142 sqm of floor area and about 121 sqm of land. The average price is ₱32.7 million, but a few very expensive properties pull it up, so the median is a better picture of a normal listing.

**Does size predict price?**
Yes. Floor area alone explains about 77% of the difference in prices. A 1% increase in floor area goes with about a 1.24% increase in price.

**Do bedrooms and bathrooms affect price?**
Yes. Listings that have both have a median price of about ₱9.8 million. Listings missing one or the other are a lot cheaper, around ₱3.7 to ₱4.0 million, and are probably mostly lots.

**Where are properties most and least expensive?**
Makati City has the highest prices among the top 5% of listings, followed by Muntinlupa and Quezon City. The cheapest per square meter are Pagadian City (Zamboanga del Sur) and Santa Ignacia (Tarlac), followed by a few towns in Laguna.

## Dashboard

I also made a Power BI dashboard to show these results.

![Dashboard](Dashboard/Dashboard.jpeg)

## The data

The data is from Kaggle: [Real Estate Price in the Philippines](https://www.kaggle.com/datasets/stanner0012/real-estate-price-in-the-philippines). The original uploader scraped it from [lamudi.com.ph](http://lamudi.com.ph). It has the price, bedrooms, bathrooms, floor area and land area of each listing.

## Files

- `main.ipynb`: data cleaning
- `module_cleaning.py`: the functions for the Google and LLM address parsing
- `Exploratory_Data_Analysis.ipynb`: exploratory data analysis
- `Dashboard/`: dashboard screenshot

## Running it

You need your own Google Maps and OpenRouter API keys. Put them in a `.env` file:

```
GOOGLE_MAPS_API_KEY=your_key_here
OPENROUTER_API_KEY=your_key_here
```

The notebooks load the data from file paths on my computer, so change them to wherever you saved the files.

## Tools

Python (pandas, matplotlib, seaborn, statsmodels), Google Geocoding API, OpenRouter, Jupyter Notebook, Power BI

## Next

My next projects will use SQL and web scraping.

## Author

John Wilson Tacio
[LinkedIn](https://www.linkedin.com/in/john-wilson-tacio-a12b593a3/)
