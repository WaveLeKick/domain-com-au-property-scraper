[Domain Com Au Property Scraper](https://apify.com/agenscrape/domain-com-au-property-scraper?fpr=data)

Fast and reliable scraper for extracting property listings from Domain.com.au. Get comprehensive Australian real estate data including prices, property features, agent information, images, and location details.

## Key Features

- ✅ **No Browser Required** - Lightning-fast extraction using direct requests
- ✅ **Complete Property Data** - Prices, bedrooms, bathrooms, parking, land size, and more
- ✅ **Agent Information** - Agency names and agent details
- ✅ **High-Quality Images** - All property photos included
- ✅ **Custom Filters** - Support for any Domain.com.au search criteria
- ✅ **Automatic Pagination** - Scrapes multiple pages seamlessly
- ✅ **Multiple Export Formats** - JSON, CSV, Excel, XML, and more

## How to Use

### Step 1: Get Your Search URL

1. Visit [Domain.com.au](https://www.domain.com.au)
2. Search for properties using any filters you want:

- Location (suburb, city, state)
- Property type (house, apartment, townhouse)
- Number of bedrooms
- Price range
- Other filters (land size, features, etc.)
3. Copy the URL from your browser's address bar

### Step 2: Configure the Actor

- **Search URL** (required): Paste your copied URL
- **Max Results** (optional): Number of properties to scrape (default: 100)

### Step 3: Run and Export

Click "Start" and wait for the scraper to collect your data. Once complete, download in your preferred format.

## Input Parameters

| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| **searchUrl** | String | Yes | Full Domain.com.au search URL with your desired filters | `https://www.domain.com.au/sale/?suburb=victoria-park-wa-6100&bedrooms=2-any` |
| **maxResults** | Integer | No | Maximum number of properties to scrape (default: 100, max: 10000) | `50` |

## Output Data Fields

Each property listing includes:

| Field | Type | Description |
| --- | --- | --- |
| `id` | String | Unique property identifier |
| `address` | String | Full property address |
| `price` | Number | Numeric price value (if available) |
| `priceText` | String | Price as displayed (e.g., "From $750,000") |
| `bedrooms` | Integer | Number of bedrooms |
| `bathrooms` | Integer | Number of bathrooms |
| `parking` | Integer | Number of parking spaces |
| `propertyType` | String | Type of property (House, Apartment, etc.) |
| `landSize` | String | Land area (e.g., "400 m²") |
| `propertySize` | String | Building size |
| `listedDate` | String | Date property was listed |
| `description` | String | Property description |
| `agency` | String | Real estate agency name |
| `agentName` | String | Listing agent name |
| `agentPhone` | String | Agent contact number |
| `images` | Array | Array of high-resolution image URLs |
| `url` | String | Direct link to property listing on Domain.com.au |
| `suburb` | String | Property suburb |
| `state` | String | Property state (NSW, VIC, QLD, etc.) |
| `postcode` | String | Property postcode |

## Example Output

```
{
  "id": "86-90-terrace-road-east-perth-wa-6004-2020415657",
  "address": "86/90 Terrace Road, EAST PERTH WA 6004",
  "price": 1579000,
  "priceText": "Offers From $1,579,000",
  "bedrooms": 3,
  "bathrooms": 2,
  "parking": 2,
  "propertyType": "Apartment",
  "landSize": null,
  "agency": "Ray White Perth",
  "agentName": "John Smith",
  "images": [
    "https://rimh2.domainstatic.com.au/...",
    "https://rimh2.domainstatic.com.au/..."
  ],
  "url": "https://www.domain.com.au/86-90-terrace-road-east-perth-wa-6004-2020415657",
  "suburb": "EAST PERTH",
  "state": "WA",
  "postcode": "6004"
}
```

## Common Use Cases

- **Real Estate Analysis** - Analyze market trends and pricing patterns
- **Investment Research** - Find investment opportunities across Australia
- **Market Comparison** - Compare property prices across different suburbs
- **Lead Generation** - Build contact lists for real estate services
- **Price Monitoring** - Track property prices over time
- **Competitive Intelligence** - Monitor competitor listings and strategies
- **Data Enrichment** - Enhance your existing property databases

## Export Formats

Download your scraped data in any format:

- **JSON** - For developers and APIs
- **CSV** - For Excel and spreadsheet applications
- **Excel (XLSX)** - Ready for analysis
- **HTML Table** - For web display
- **XML** - For enterprise systems
- **RSS** - For feed readers

## Performance & Reliability

- **Fast Execution** - Scrapes 50 properties in ~30 seconds
- **Smart Retry Logic** - 5 automatic retries on failures
- **Error Handling** - Continues scraping even if individual properties fail
- **Scalable** - Handle searches with thousands of results

## Tips for Best Results

1. **Start Small** - Test with 10-20 properties first to verify your search URL
2. **Use Specific Filters** - Narrow down your search for more relevant results
3. **Check Pagination** - Large searches automatically handle multiple pages
4. **Export Early** - Download data frequently for large scraping jobs

## Need More Data?

This scraper extracts data from property listing pages. Some fields (like detailed descriptions, inspection times, or historical data) may require additional processing or separate API calls.

## Questions or Issues?

If you encounter any problems or have suggestions for improvements, please reach out through the Apify platform.