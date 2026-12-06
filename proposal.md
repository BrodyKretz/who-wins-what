# Who Wins What: Profiling Defense Contractors in DoD Contract Data

Brody Kretz · INFO 4617 Web Data Science · Final Project Proposal · Oct 25, 2026

## 1. Research question

Across Department of Defense contract awards from 2020 through 2026, how do the biggest defense contractors differ in what they get paid for, and how dependent is each one on a single category of work or a single branch of the military?

The answer is a profile for each company, not a yes or no. For every company I want the share of its DoD dollars by product and service category, by awarding branch, and by whether the work was competed or handed out sole source. That puts numbers on things people usually argue about with vibes. A company's strength is a category where it holds a big share of the dollars. Its weakness is a category where it barely shows up, or a heavy dependence on one branch.

The companies are the five biggest primes, Lockheed Martin, RTX, Boeing, General Dynamics, and Northrop Grumman, plus the newer defense tech companies that pitch themselves as the future: Palantir, Anduril, Shield AI, and Scale AI. That is nine companies, and I may add a few more primes if the names come through clean.

Who would care. Defense tech startups looking for open ground where the primes are thin. Investors and analysts who cover these companies. Reporters at outlets like Breaking Defense and Defense One who write about where DoD money goes. And people like me who are deciding which of these companies to apply to and want to know what each one actually builds, since I work on AI agent systems and the software side of this market is the part I care about.

What I expect to find. The primes will be concentrated in hardware, meaning aircraft, ships, and missiles, with a lot of cost reimbursement research work. The newer companies will be concentrated in software and services on fixed price deals, growing fast off a small base. It would surprise me if the primes hold more of the software and IT dollars than the new companies do, or if a company like Anduril turns out to be just as dependent on one branch as a prime is.

## 2. Data sources and method

Main source: the USAspending API, [api.usaspending.gov](https://api.usaspending.gov/). It is the official record of federal spending that the DATA Act requires the government to publish, and it needs no API key. I will use two kinds of endpoints:

* `POST /api/v2/search/spending_by_award/` for individual contract records, [documented here](https://api.usaspending.gov/docs/endpoints)
* `POST /api/v2/search/spending_by_category/psc/`, plus the `naics/`, `awarding_subagency/`, and `recipient/` versions, which return totals grouped by category instead of one row per award

Every call takes a JSON body of filters. The ones I need are `agencies` set to Department of Defense, `time_period` for 2020 through 2026, `award_type_codes` A through D for contracts, `recipient_search_text` or `recipient_id` for the company, and `extent_competed_type_codes` and `contract_pricing_type_codes` for the competed and pricing splits.

Second source: the daily contract announcements at [defense.gov/News/Contracts](https://www.defense.gov/News/Contracts/). Every weekday DoD posts a page listing each contract over about $7.5 million as a paragraph of text: the company, the dollar amount, what it is for, where the work gets done, and whether it was competed. I will scrape a sample of these as a check on the API numbers for the biggest awards, and as a fallback if the API keyword searches get noisy.

How I will get it. The API side is Chapter 11, Government Data APIs: `requests` with a `User-Agent` header that names me, JSON into pandas. The announcements are Chapter 6, Parsing Static Web Pages, the strategy where repeating cards have to become rows, with BeautifulSoup and regex pulling the company and dollar amount out of each paragraph. Chapter 2 covers the robots.txt check and the pause between requests. In Chapter 15 terms this is longitudinal tracking, since the question is how each company's mix changes over time, except the API hands me the whole history in one pull instead of me running a scraper for weeks.

Scope. DoD prime contract awards from January 1, 2020 through September 30, 2026, which is the end of fiscal 2026. For each company I will pull totals by category per fiscal year from the category endpoints, which comes to about 9 companies times 7 years times 4 groupings, a few hundred requests. For the record level work I will pull every award to those companies in that window, which I expect to be tens of thousands of rows. For the announcements, one page per weekday, about 250 pages a year, and I will likely sample one full year rather than all seven.

Analysis. A stacked bar per company showing its share of dollars by service category. A grid of companies by awarding branch, shaded by share. A concentration score for each company, meaning the share of its dollars in its single biggest category, plotted against its total dollars. A line chart of each company's DoD dollars by year. And a competed versus sole source share per company. Those five charts answer the question.

## 3. Ethics and feasibility

Terms of service and robots.txt. USAspending data is public by law under the DATA Act, and the API's code is released under CC0, so collection is allowed outright and no fair use argument is needed. The API needs no key and its documentation sets no rate limit. The site's [robots.txt](https://www.usaspending.gov/robots.txt) only disallows .php pages and URLs with query strings, which are the website's search pages, not the API. I will still send a `User-Agent` with my name and email, pause one second between requests, and cache every response to disk so I never pull the same thing twice. For defense.gov the pages are public government work with no login, but I have not yet confirmed that it accepts scripted requests. Before I rely on it I will read its robots.txt from my own machine, keep requests to one every two seconds, and drop the scrape if the site refuses me.

Personal information. The data is about companies and agencies, not people. USAspending does include individual recipients for some small awards, like sole proprietors, and I will not touch those. I am limiting every pull to a fixed list of large companies, so no person's name should land in my dataset. The announcement pages name companies and cities, not people, and I will keep it that way.

One record, retrieved. The request I ran, which pulls the single largest DoD contract award to Anduril since 2020:

```python
import requests
import json

url = "https://api.usaspending.gov/api/v2/search/spending_by_award/"
headers = {"User-Agent": "WebDataScience/1.0 (your-email@colorado.edu)"}
body = {
    "filters": {
        "agencies": [{"type": "awarding", "tier": "toptier", "name": "Department of Defense"}],
        "time_period": [{"start_date": "2020-01-01", "end_date": "2026-09-30"}],
        "award_type_codes": ["A", "B", "C", "D"],
        "recipient_search_text": ["Anduril"]
    },
    "fields": ["Award ID", "Recipient Name", "Award Amount", "Start Date", "End Date",
               "Awarding Sub Agency", "Description", "NAICS", "PSC",
               "Contract Award Type", "recipient_id"],
    "limit": 1,
    "page": 1,
    "sort": "Award Amount",
    "order": "desc"
}

response = requests.post(url, json=body, headers=headers, timeout=60)
print("Status code:", response.status_code)
record = response.json()["results"][0]
print(json.dumps(record, indent=2))
```

The fields I will use are Award ID, Recipient Name, Award Amount, Start Date, Awarding Sub Agency, Description, NAICS, PSC, Contract Award Type, and recipient_id. The recipient_id is the key that lets me pull the category totals for the same company.

Biggest risk and fallback. The biggest risk is company names. Lockheed Martin shows up under many legal entities, and `recipient_search_text` matches loosely, so a sloppy search either splits a company's dollars across names or pulls in companies I did not mean. The fallback is USAspending's parent `recipient_id`, which rolls subsidiaries up to the parent, and if that still looks wrong I cut the list to the companies whose names come through cleanest, even if that is only six. The second risk is that the product and service codes are coarse, so software work is spread across several codes. The fallback there is to group the codes into five or six buckets by hand. If time allows I will go further and classify the contract descriptions with an LLM, then check a random sample against my own coding, which is how Chapter 13 and Chapter 15 say to validate it.

## AI tools

I used Claude for three things. It helped me brainstorm topics and then turn my first idea, classifying companies' strengths and weaknesses, into a question with a measurable answer. It read the USAspending API documentation with me to confirm the filter and field names I use above. And it drafted this proposal from our conversation, which I then edited in my own words. I ran the request in part 3 myself on my own machine, and I can walk through the question, the source, and the method without it.
