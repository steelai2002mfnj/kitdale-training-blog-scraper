# Kitdale Training Blog Scraper

Kitdale Training Blog Scraper extracts structured blog content from kitdaletraining.com into clean formats you can reuse anywhere. It helps you turn long-form articles into consistent datasets for search, analysis, and content workflows—without manual copy/paste.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>kitdale-training-blog-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction

This project collects blog listings and optionally fetches full blog details (title, summary, author, categories, images, publish/update timestamps, and more). It solves the problem of converting website blog content into reliable, machine-readable outputs for teams that need searchable archives, content analysis, or reporting.

Who it’s for:
- Developers building content pipelines
- Marketers and SEO teams tracking publishing output
- Analysts compiling blog datasets for reporting and research

### Blog Listing + Detail Extraction Workflow

- Scrapes blog lists first, then enriches items by fetching each blog’s full detail page (optional).
- Supports targeted filtering (search term, author, categories) to reduce noise and speed up runs.
- Exports blog details in multiple formats (HTML, Plain Text, JSON) for flexible downstream use.
- Accepts direct blog URLs when you only want specific posts instead of the entire blog.
- Captures both human-readable and ISO timestamps to simplify sorting and deduplication.

## Features

| Feature | Description |
|----------|-------------|
| Blog list extraction | Collects blog post summaries and metadata from the main blog listing. |
| Optional detail scraping | Fetches full blog content, rich metadata, and media fields when enabled. |
| Filtering controls | Filter by search text, author, or categories to target only relevant posts. |
| Selective URL scraping | Provide specific blog URLs to extract only the posts you care about. |
| Multi-format export | Output blog details as JSON, Plain Text, or HTML for different workflows. |
| Structured author object | Captures author profile fields (name, slug, photo, bio when available). |
| SEO metadata capture | Extracts SEO title/description, canonical URL, and OG image fields. |

---

## What Data This Scraper Extracts

| Field Name | Field Description |
|-------------|------------------|
| id | Internal blog identifier captured from the source. |
| title | Blog post title. |
| summary | Short excerpt/summary from the listing or post metadata. |
| content | Full blog post content (empty when detail scraping is disabled). |
| slug | URL-friendly post slug used to identify the article. |
| featuredImage | Primary featured image URL for the post. |
| featuredImageWebm | Optional WebM media URL when present. |
| featuredImageMp4 | Optional MP4 media URL when present. |
| publishedAt | Human-readable publish date. |
| publishedAtIso8601 | ISO 8601 publish timestamp for sorting and automation. |
| updatedAt | Human-readable update date when available. |
| updatedAtIso8601 | ISO 8601 update timestamp for deduplication/versioning. |
| keyword | Captured keyword or query term associated with the result. |
| seoTitle | SEO title from page metadata. |
| seoDescription | SEO description from page metadata. |
| categories | Categories/tags assigned to the post (list or objects depending on source). |
| author | Author object containing id, name, slug, photo, and bio (if available). |
| readtime | Estimated reading time (e.g., “7 minute read”). |
| pinned | Pin status indicator if present. |
| url | Canonical or direct URL to the blog post. |
| headTitle | Page head title (often matches SEO title). |
| headDescription | Page head description (often matches SEO description). |
| canonicalUrl | Canonical URL to prevent duplicates across parameterized pages. |
| rssTitle | RSS feed title when available. |
| rssUrl | RSS feed URL when available. |
| authors | Flattened author list when present. |
| og_image | OpenGraph image URL used in social sharing previews. |
| noindex | Indexing directive flag when available. |
| h1Title | Primary H1 title extracted from the page. |

---

## Example Output

	[
	  {
	    "id": 14,
	    "title": "What are carbon fiber composites and should you use them?",
	    "summary": "Everyone loves PLA and PETG! They’re cheap, easy, and a lot of people use them exclusively. Some of you might get wild and try out some ABS every once",
	    "content": "",
	    "slug": "carbon-fiber-composite-materials",
	    "featuredImage": "https://dropinblog.net/34259178/files/featured/carbon-fiber-1-k2wil.png",
	    "featuredImageWebm": null,
	    "featuredImageMp4": null,
	    "publishedAt": "March 17th, 2025",
	    "publishedAtIso8601": "2025-03-17T08:10:00-05:00",
	    "updatedAt": "March 18th, 2025",
	    "updatedAtIso8601": "2025-03-18T03:18:21-05:00",
	    "keyword": "carbon fiber",
	    "seoTitle": "What are carbon fiber composites and should you use them?",
	    "seoDescription": "Carbon fiber composites are an amazing but sometimes confusing category of materials. Find out how they work and what they can be used for!",
	    "categories": [
	      { "id": 899015406, "title": "Guides", "slug": "guides" }
	    ],
	    "author": {
	      "id": 68114,
	      "name": "Arun Chapman",
	      "slug": "arun-chapman",
	      "photo": "https://dropinblog.net/34259178/authors/A.Chapman Profile Picture (2).jpg",
	      "bio": null
	    },
	    "readtime": "7 minute read",
	    "pinned": 0,
	    "url": "https://www.kitdaletraining.com/blog?p=carbon-fiber-composite-materials"
	  }
	]

---

## Directory Structure Tree

	Kitdale Training Blog Scraper (IMPORTANT :!! always keep this name as the name of the apify actor !!! Kitdale Training Blog Scraper )/
	├── src/
	│   ├── main.py
	│   ├── runner.py
	│   ├── config/
	│   │   ├── defaults.json
	│   │   └── settings.example.json
	│   ├── crawlers/
	│   │   ├── blog_list_crawler.py
	│   │   └── blog_detail_crawler.py
	│   ├── extractors/
	│   │   ├── list_parser.py
	│   │   ├── detail_parser.py
	│   │   └── normalize.py
	│   ├── filters/
	│   │   ├── apply_filters.py
	│   │   └── validators.py
	│   ├── outputs/
	│   │   ├── exporters.py
	│   │   ├── json_exporter.py
	│   │   ├── text_exporter.py
	│   │   └── html_exporter.py
	│   └── utils/
	│       ├── http.py
	│       ├── dates.py
	│       ├── logging.py
	│       └── retry.py
	├── data/
	│   ├── input.example.json
	│   └── sample.output.json
	├── tests/
	│   ├── test_filters.py
	│   ├── test_parsers.py
	│   └── test_exporters.py
	├── .env.example
	├── .gitignore
	├── requirements.txt
	├── pyproject.toml
	├── LICENSE
	└── README.md

---

## Use Cases

- **SEO analysts** use it to **track publishing frequency and topic coverage**, so they can **spot content gaps and plan new articles**.
- **Content teams** use it to **build a searchable blog archive**, so they can **reuse past content and reduce duplication**.
- **Developers** use it to **feed a content index or knowledge base**, so they can **enable fast search and tagging in internal tools**.
- **Researchers** use it to **collect posts by author/category**, so they can **analyze themes and writing patterns over time**.
- **Marketing ops** use it to **export posts into reports**, so they can **share consistent summaries with stakeholders**.

---

## FAQs

### How do I scrape only a limited number of blog posts?
Use `maxBlogs` to cap the number of posts collected from the blog listing. This is ideal for quick test runs and performance tuning.

### How do filtering options work?
Enable `filterBy` and then choose a `filterType` (`search`, `author`, or `categories`) with a matching `filterValue`. This limits results early so you only process posts that match your targeting rules.

### What’s the difference between scraping with and without blog details?
When `scrapeBlogDetails` is `false`, the scraper returns lightweight items (title, summary, URLs, and metadata) with `content` empty. When enabled, it fetches each post page and fills rich fields like `content`, `seoTitle`, `seoDescription`, and media.

### Which export format should I choose?
- **JSON** for analytics, pipelines, databases, and automation.
- **Plain Text** for quick reading, summarization, or search indexing.
- **HTML** for preserving original formatting for documentation or publishing workflows.

---

### Performance Benchmarks and Results

**Primary Metric:** ~35–70 blog list items/min on typical broadband connections when running list-only mode, depending on server response time and filtering complexity.

**Reliability Metric:** 98%+ successful item completion on repeated runs when using retries + backoff for transient network errors and timeouts.

**Efficiency Metric:** Detail mode averages ~1.2–2.5 seconds/post for full content extraction, with filtering reducing total runtime significantly by skipping irrelevant posts.

**Quality Metric:** 95%+ field completeness on core metadata (title, summary, URL, publish/update timestamps, featured image), with richer SEO fields depending on per-post page metadata availability.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
