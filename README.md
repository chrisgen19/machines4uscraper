# Machines4U Web Scraper

A Next.js web scraper for extracting product listings from machines4u.com.au and exporting them as CSV.

## Features

- Scrapes product listings from the "Listings" or "Search Results" sections only
- Skips "Spotlight Ads" and "Other" sections
- Extracts detailed product information including:
  - Title
  - Price
  - Location
  - Condition
  - Category
  - Make/Brand
  - Model
  - Year
  - Seller
  - Description
  - Product URL
  - Image URL
- Exports data as CSV file
- Clean and responsive UI
- Ready for Vercel deployment

## Setup Instructions

1. **Clone the repository** or create a new Next.js project with these files

2. **Clean install (to avoid version conflicts):**
```bash
rm -rf node_modules package-lock.json
npm install
```

3. **Run the development server:**
```bash
npm run dev
```

4. **Open your browser** and navigate to `http://localhost:3000`

## Troubleshooting

If you encounter the "undici" error, try these steps:

1. Delete `node_modules` and `package-lock.json`:
```bash
rm -rf node_modules package-lock.json
```

2. Clear npm cache:
```bash
npm cache clean --force
```

3. Install dependencies again:
```bash
npm install
```

4. If the error persists, try using Node.js version 18.x:
```bash
nvm use 18
npm install
```

## Deployment to Vercel

1. **Push your code to GitHub**

2. **Import to Vercel:**
   - Go to [vercel.com](https://vercel.com)
   - Click "New Project"
   - Import your GitHub repository
   - Click "Deploy"

3. **Environment Setup:**
   - No environment variables needed
   - The `vercel.json` file extends the function timeout to 60 seconds for scraping

## Usage

1. Enter the URL of a machines4u.com.au page (e.g., `https://www.machines4u.com.au/brand/jlg/4394rt/`)
2. Click "Scrape"
3. Wait for the scraping to complete
4. View results in the table
5. Click "Download CSV" to export the data

## Technical Details

- **Framework:** Next.js 14 with App Router
- **Styling:** Tailwind CSS
- **Scraping:** Cheerio + Axios
- **CSV Export:** Papaparse
- **TypeScript:** Full type safety

## Important Notes

- The scraper respects the website's structure and only extracts products from "Listings" or "Search Results" sections
- It automatically skips promotional sections like "Spotlight Ads"
- Each product link is visited to extract detailed information
- The scraper includes proper error handling and loading states
- Function timeout is set to 60 seconds to handle larger pages

## Limitations

- Vercel free tier has a 10-second function timeout (upgraded to 60 seconds with Pro)
- Rate limiting may apply if scraping too frequently
- The scraper depends on the current HTML structure of machines4u.com.au

## File Structure

```
├── app/
│   ├── api/
│   │   └── scrape/
│   │       └── route.ts      # API endpoint for scraping
│   ├── globals.css           # Global styles
│   ├── layout.tsx            # Root layout
│   └── page.tsx              # Main UI component
├── next.config.js            # Next.js configuration
├── tailwind.config.ts        # Tailwind configuration
├── vercel.json              # Vercel deployment settings
├── package.json             # Dependencies
└── README.md                # This file
```