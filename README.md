# Smart Article Generator – WordPress Plugin

> **One-click Persian AI articles that are SEO-ready, beautifully formatted, and scheduled for publishing.**

Create **rich, long-form Persian content** directly inside WordPress—complete with featured images, semantic HTML, automatic tags, and optional future publishing.  
Powered by **GapGPT** (large language model) and **Unsplash** (royalty-free images).

---

## ✨ Highlights

| Feature | What it does |
|---|---|
| **AI Writing** | Generates **7 000+ tokens** of well-structured Persian text |
| **SEO-First** | Semantic HTML (`<h1>`–`<h3>`, `<strong>`, lists, tables) |
| **Featured Image** | Auto-fetches a relevant Unsplash photo |
| **Scheduled Publishing** | Draft, publish instantly, or pick a future date/time |
| **Zero Config** | Drop-in plugin—just add your GapGPT key and go |
| **RTL Ready** | Native right-to-left styling for the Persian language |

---

## 🚀 Quick Start

### 1. Install
1. Download the latest release `.zip`.
2. **Plugins → Add New → Upload** and activate.

### 2. Add Keys
Open `smart-article-generator.php` and replace:
```php
private const GAPGPT_API_KEY      = 'sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx';
private const UNSPLASH_ACCESS_KEY = 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx';
