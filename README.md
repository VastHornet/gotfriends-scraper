[Gotfriends Scraper](https://apify.com/swerve/gotfriends-scraper?fpr=data)

Scrape tech job listings from [GotFriends.co.il](https://www.gotfriends.co.il), Israel's leading tech recruitment platform.

## Why This Scraper?

GotFriends is Israel's top recruitment platform for **startups and high-tech companies**. Unlike general job boards, it focuses exclusively on tech roles - software engineers, data scientists, DevOps, cyber security, and more. Many positions are exclusive to GotFriends and won't appear on global platforms. If you're tracking the Israeli tech job market, this is the primary source.

## Features

- **10 job categories** - software, AI, QA, DevOps, data science, cyber security, and more
- **Full job details** - title, company, description, requirements, location
- **Hot jobs** - identifies trending/urgent positions
- **No proxy needed** - direct access, no anti-bot protection
- **Fast** - parallel page fetching with deduplication

## Use Cases

- **Israeli tech recruiters** sourcing exclusive startup openings in Tel Aviv, Herzliya, and Yoqneam that never surface on LinkedIn or global boards
- **Job boards and aggregators** mirroring GotFriends inventory to offer complete Israeli tech job coverage to their users
- **Compensation benchmarking platforms** analysing requirements and seniority signals across Israeli software, DevOps, and cyber roles
- **Sales teams at dev tools and B2B SaaS vendors** generating qualified leads by identifying Israeli startups hiring engineers (a growth signal)
- **Career coaches and bootcamps** tracking which skills, frameworks, and roles are in highest demand in the Israeli tech market
- **Data scientists and market researchers** studying Israeli tech hiring trends - AI vs. cyber vs. devops demand shifts over time

## Input

| Field | Type | Description |
| --- | --- | --- |
| `category` | string | Job category or `"all"` (default: `"all"`) |
| `maxItems` | integer | Max listings (default 500, max 5000) |
| `location` | string | Location filter, Hebrew or English (optional) |
| `searchQuery` | string | Free text search (optional) |

### Available Categories

| Value | Category |
| --- | --- |
| `all` | All Jobs |
| `software` | Software Development |
| `ai` | AI & Machine Learning |
| `security` / `cyber` | Cyber Security |
| `algorithm` / `data` | Algorithms & Data Science |
| `qa` | QA & Automation |
| `executive` | Executive Positions |
| `graduates` | 8200 / Mamram Graduates |
| `product` / `projects` | Product Management |
| `devops` / `system` | DevOps & System |
| `bi` / `bigdata` | BI & Big Data |

### Example Input

```
{
  "category": "software",
  "maxItems": 100,
  "location": "tel-aviv"
}
```

## Output

### Fields

| Field | Type | Description |
| --- | --- | --- |
| `jobId` | string | Unique job identifier |
| `url` | string | Direct link to the job listing |
| `jobTitle` | string | Job title (in Hebrew) |
| `company` | string | null | Company or employer description extracted from the title |
| `category` | string | Job category slug (e.g. `software`, `ai`) |
| `location` | string | null | Job location |
| `jobDescription` | string | null | Full job description |
| `requirements` | string | null | Job requirements |
| `isHot` | boolean | Whether the job is marked as a "hot" / urgent position |
| `scrapedAt` | string | ISO 8601 timestamp of when the job was scraped |

### Sample Output

```
{
  "jobId": "74821",
  "url": "https://www.gotfriends.co.il/jobslobby/software/74821/",
  "jobTitle": "Full Stack Developer בחברת סטארט-אפ בתחום ה-AI",
  "company": "סטארט-אפ בתחום ה-AI",
  "category": "software",
  "location": "תל אביב",
  "jobDescription": "פיתוח ותחזוקה של מערכת ווב מבוססת React ו-Node.js\nעבודה עם מסדי נתונים PostgreSQL ו-MongoDB\nאינטגרציה עם שירותי AI/ML\nעבודה בצוות אג'ילי בסביבה דינמית",
  "requirements": "3+ שנות ניסיון בפיתוח Full Stack\nניסיון עם React, TypeScript, Node.js\nניסיון עם מסדי נתונים רלציוניים ו-NoSQL\nאנגלית ברמה גבוהה\nיתרון - ניסיון עם AWS או GCP",
  "isHot": true,
  "scrapedAt": "2026-03-26T12:00:00.000Z"
}
```

## Supported Locations

The location filter accepts English slugs or Hebrew names. Examples:

`tel-aviv`, `herzliya`, `raanana`, `ramat-gan`, `petah-tikva`, `haifa`, `jerusalem`, `beer-sheva`, `netanya`, `rehovot`, `yoqneam`, `kfar-saba`, `hod-hasharon`, `modiin`, `airport-city`, `ramat-hachayal`

## Also Available

- **[Glassdoor Job Scraper](https://apify.com/store?search=glassdoor-scraper)** - Scrape job listings from Glassdoor.com with salary estimates, company ratings, and job details across 23 countries.

## Keywords

GotFriends scraper, Israeli tech jobs API, Israel startup jobs, Tel Aviv tech recruitment, Israeli software engineer jobs, Israel AI jobs, Israel cyber security jobs, Hebrew job listings, Israeli high-tech recruiting, gotfriends.co.il scraper, Israel tech market data, Israel DevOps jobs