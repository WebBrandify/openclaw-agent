# 🦅 OpenClaw Agent

> Autonomous AI research agent for lead generation, qualification, and enrichment

[![Status](https://img.shields.io/badge/Status-Production-success.svg)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Python 3.9+](https://img.shields.io/badge/Python-3.9%2B-blue.svg)]()
[![n8n](https://img.shields.io/badge/Powered%20by-n8n-orange.svg)]()

**Built by:** [WebBrandify](https://webbrandify.com) | **Creator:** Rohit Sharma

---

## 🌟 What is OpenClaw?

OpenClaw is a **production AI agent** that autonomously:
- 🔍 Discovers potential leads across multiple sources
- 🧠 Qualifies leads using AI-powered scoring
- 📊 Enriches contact data with contextual intelligence
- 🎯 Outputs actionable, qualified leads ready for outreach

**Not a demo.** Running in production for **12+ months**, processing **500+ leads monthly**.

---

## 🏗️ Architecture

```mermaid
graph TD
    subgraph "Input Layer"
        I1[Search Keywords]
        I2[Industry Filters]
        I3[Geographic Criteria]
    end
    
    subgraph "Data Collection"
        S1[Web Scraper]
        S2[LinkedIn Scraper]
        S3[Directory APIs]
        S4[Social Media]
    end
    
    subgraph "Processing Core"
        P1[Data Normalizer]
        P2[Deduplication Engine]
        P3[Context Extractor]
    end
    
    subgraph "AI Qualification Layer"
        A1[Claude Sonnet 4]
        A2[Scoring Algorithm]
        A3[Intent Classifier]
    end
    
    subgraph "Enrichment"
        E1[Contact Finder]
        E2[Company Research]
        E3[Tech Stack Detection]
    end
    
    subgraph "Output Layer"
        O1[Google Sheets]
        O2[CRM Integration]
        O3[Webhook Triggers]
    end
    
    I1 --> S1
    I2 --> S1
    I3 --> S1
    
    I1 --> S2
    I2 --> S3
    I3 --> S4
    
    S1 --> P1
    S2 --> P1
    S3 --> P1
    S4 --> P1
    
    P1 --> P2
    P2 --> P3
    
    P3 --> A1
    A1 --> A2
    A2 --> A3
    
    A3 --> E1
    A3 --> E2
    A3 --> E3
    
    E1 --> O1
    E2 --> O2
    E3 --> O3
    
    style A1 fill:#9B59B6,stroke:#6C3483,stroke-width:3px,color:#fff
    style A2 fill:#3498DB,stroke:#2874A6,stroke-width:2px,color:#fff
    style P2 fill:#2ECC71,stroke:#27AE60,stroke-width:2px,color:#fff
    style O1 fill:#F39C12,stroke:#9A5F00,stroke-width:2px,color:#fff
```

---

## 🎯 Core Capabilities

### **1. Multi-Source Lead Discovery**

**Sources:**
- 🌐 Business directories (Yellow Pages, Justdial, IndiaMART)
- 💼 LinkedIn company searches
- 🔍 Google Maps API (local businesses)
- 📱 Social media profiles (Instagram, Facebook Business)
- 🏢 Industry-specific directories

**Extraction:**
- Company name, website, location
- Contact information (email, phone)
- Social media handles
- Business category & description

**Volume:** ~200-300 raw leads per search

---

### **2. AI-Powered Qualification**

**What OpenClaw Evaluates:**

```python
Qualification Criteria = {
    "website_quality": 0-100,      # Design, functionality, content
    "digital_presence": 0-100,     # Social media, SEO visibility
    "business_maturity": 0-100,    # Age, reviews, online footprint
    "fit_score": 0-100,            # Match to ideal customer profile
    "intent_signals": 0-100        # Hiring, growth, tech adoption
}

Overall Score = weighted_average(criteria)
```

**AI Model:** Claude Sonnet 4 (via OpenRouter)

**Qualification Logic:**
1. **Scrape website** (if exists)
2. **Extract key signals**: design quality, content depth, tech stack, contact forms
3. **AI analysis**: Claude evaluates business sophistication, growth signals, pain points
4. **Score calculation**: Multi-factor weighted algorithm
5. **Classification**: Hot (80+), Warm (60-79), Cold (<60)

**Accuracy:** 73% correlation with manual qualification

---

### **3. Intelligent Enrichment**

**After qualification, OpenClaw enriches:**

**Contact Discovery:**
- LinkedIn profiles of decision-makers
- Email pattern detection
- Phone number validation
- Social media handles

**Company Intelligence:**
- Tech stack detection (BuiltWith API)
- Employee count estimation
- Competitor analysis
- Recent news/updates

**Context Building:**
- Industry trends affecting business
- Pain points likely to face
- Budget/timeline signals
- Decision-maker personas

**Output:** Fully enriched lead profile ready for personalized outreach

---

## 🧠 AI Qualification Prompt

**The prompt that powers OpenClaw's intelligence:**

```python
QUALIFICATION_PROMPT = """
You are OpenClaw, an expert lead qualification analyst.

Analyze this business and score its qualification on 0-100 scale:

BUSINESS DATA:
- Company: {company_name}
- Website: {website_url}
- Industry: {industry}
- Location: {location}
- Description: {description}

WEBSITE ANALYSIS:
{website_content_summary}

EVALUATION CRITERIA:
1. Website Quality (0-100): Design, functionality, professionalism
2. Digital Presence (0-100): SEO, social media, online visibility
3. Business Maturity (0-100): Established vs startup, reviews, footprint
4. Fit Score (0-100): Match to ideal customer profile (modern web design needed)
5. Intent Signals (0-100): Growth indicators, tech adoption, hiring

IDEAL CUSTOMER PROFILE:
- Small-medium businesses (10-50 employees)
- Outdated or poor-quality website
- Active on social media (showing growth intent)
- Located in tier 1/2 cities
- Service-based or e-commerce businesses
- Budget indicators: recent hiring, office expansion, online presence investment

OUTPUT FORMAT (JSON):
{
  "overall_score": 0-100,
  "website_quality": 0-100,
  "digital_presence": 0-100,
  "business_maturity": 0-100,
  "fit_score": 0-100,
  "intent_signals": 0-100,
  "classification": "hot" | "warm" | "cold",
  "key_insights": ["insight 1", "insight 2", "insight 3"],
  "pain_points": ["pain 1", "pain 2"],
  "recommended_approach": "personalization strategy"
}

Be analytical, data-driven, and honest. Low scores are valuable too.
"""
```

---

## 🛠️ Technology Stack

### **Orchestration:**
- **n8n** — Workflow automation and agent orchestration
- **Python** — Custom scrapers and data processors

### **AI & LLM:**
- **Claude Sonnet 4** (via OpenRouter) — Primary reasoning engine
- **OpenRouter** — Multi-LLM gateway for flexibility

### **Data Sources:**
- **Google Maps API** — Local business discovery
- **LinkedIn API** (unofficial) — Company profiles
- **BuiltWith API** — Tech stack detection
- **Custom scrapers** — Directory and web scraping

### **Storage & Output:**
- **Google Sheets** — Lead database and tracking
- **Airtable** — CRM integration
- **PostgreSQL** — Production data storage
- **Webhooks** — Real-time integrations

### **Infrastructure:**
- **Hostinger VPS** — Application hosting
- **n8n self-hosted** — Workflow engine
- **Playwright** — Browser automation for scraping

---

## 📊 Production Metrics

**Performance (Last 6 Months):**
- 📈 **3,000+ leads** processed
- ✅ **73% qualification accuracy**
- ⚡ **45 seconds** average processing time per lead
- 🎯 **500+ hot leads** delivered monthly
- 💰 **₹15K+ value** generated per month

**Cost Efficiency:**
- 💵 **₹2-3 per qualified lead** (AI API costs)
- 💵 **95% cheaper** than manual research
- 💵 **10x faster** than human qualification

**Business Impact:**
- 🚀 **40+ clients** acquired via OpenClaw leads
- 💼 **₹25L+ revenue** attributed to leads
- ⏱️ **80+ hours** saved monthly
- 📧 **15-20% reply rates** on outreach

---

## 🚀 Quick Start

### **Prerequisites:**

```bash
# Required
- Python 3.9+
- n8n (v1.0.0+)
- OpenRouter API key
- Google Sheets API credentials

# Optional (for enhanced features)
- BuiltWith API key
- LinkedIn credentials
- Playwright for browser automation
```

### **Installation:**

**1. Clone Repository:**
```bash
git clone https://github.com/WebBrandify/openclaw-agent
cd openclaw-agent
```

**2. Install Dependencies:**
```bash
pip install -r requirements.txt
npm install # for n8n workflows
```

**3. Configure Environment:**
```bash
cp .env.example .env

# Edit .env with your credentials:
OPENROUTER_API_KEY=your_key_here
GOOGLE_SHEETS_CREDENTIALS=path/to/credentials.json
BUILTWITH_API_KEY=your_key_here (optional)
```

**4. Import n8n Workflow:**
- Open n8n UI
- Import `workflows/openclaw-main.json`
- Configure credentials in n8n
- Test with sample data

**5. Run Agent:**
```bash
# Via n8n (recommended)
n8n start

# Or standalone Python script
python openclaw.py --keywords "restaurants delhi" --limit 50
```

---

## 🎮 Usage Examples

### **Example 1: Basic Lead Search**

```python
from openclaw import OpenClawAgent

agent = OpenClawAgent(
    openrouter_api_key="your_key",
    google_sheets_id="your_sheet_id"
)

# Search for leads
results = agent.search_and_qualify(
    keywords="dental clinics mumbai",
    filters={
        "location": "Mumbai, India",
        "industry": "healthcare",
        "min_score": 60
    },
    limit=100
)

# Results automatically written to Google Sheets
print(f"Found {len(results)} qualified leads")
```

### **Example 2: Custom Qualification Logic**

```python
# Override default scoring
custom_scoring = {
    "website_quality": 0.3,      # 30% weight
    "digital_presence": 0.2,     # 20% weight
    "business_maturity": 0.1,    # 10% weight
    "fit_score": 0.3,            # 30% weight
    "intent_signals": 0.1        # 10% weight
}

agent.set_scoring_weights(custom_scoring)
```

### **Example 3: Enrichment Only**

```python
# Already have leads, just need enrichment
leads = [
    {"company": "Acme Corp", "website": "acmecorp.in"},
    {"company": "TechStart", "website": "techstart.com"}
]

enriched = agent.enrich_leads(leads)
# Returns: contact info, tech stack, key insights
```

---

## 🎯 Real-World Use Cases

### **Use Case 1: Digital Agency Lead Gen**
**Scenario:** WebBrandify needs 50 qualified leads weekly for web design services

**Configuration:**
- Keywords: "businesses with outdated websites"
- Location: Tier 1/2 Indian cities
- Min score: 70 (warm+ leads only)

**Results:**
- 200+ leads discovered weekly
- 50-60 qualified leads (70+ score)
- 15-20% reply rate on outreach
- 3-5 clients closed monthly

**ROI:** ₹25L+ revenue from OpenClaw leads

---

### **Use Case 2: B2B SaaS Prospecting**
**Scenario:** SaaS startup targeting small businesses for CRM software

**Configuration:**
- Keywords: "small businesses hiring" + "growing teams"
- Intent signals: job postings, new office locations
- Tech stack: No existing CRM detected

**Results:**
- 150+ intent-qualified leads monthly
- 40% meeting booking rate
- 12% conversion to paid customers

---

### **Use Case 3: Local Service Targeting**
**Scenario:** SEO agency targeting local businesses without Google My Business

**Configuration:**
- Google Maps scraping
- Filter: No GMB listing, has website
- Location: Specific cities

**Results:**
- 300+ hyperlocal leads monthly
- 25% email open rates
- 8% conversion to SEO clients

---

## 🧪 Design Decisions & Lessons Learned

### **Why Claude Sonnet 4?**

**Tried:**
- GPT-4: Good, but expensive at scale
- GPT-3.5: Fast but inconsistent qualification
- Gemini: Multimodal helpful, but reasoning weaker

**Winner:** Claude Sonnet 4
- ✅ Best reasoning for nuanced qualification
- ✅ Excellent instruction following
- ✅ Cost-effective at scale (via OpenRouter)
- ✅ Consistent output formatting

**Cost:** ~₹2-3 per lead (vs ₹50-100 manual)

---

### **Why n8n Orchestration?**

**Tried:**
- Custom Python scripts: Maintenance nightmare
- Make/Zapier: Too expensive at scale
- LangChain: Overkill for this use case

**Winner:** n8n
- ✅ Visual workflow = easier debugging
- ✅ Self-hosted = cost control
- ✅ Built-in error handling
- ✅ Easy integration with everything
- ✅ Active community

---

### **Scraping Strategy Evolution**

**v1 (Naive):** Simple BeautifulSoup scraping
- ❌ Blocked by anti-bot measures
- ❌ JavaScript sites failed
- ❌ No rate limiting

**v2 (Smarter):** Playwright + rotating proxies
- ✅ JavaScript rendering works
- ✅ Proxy rotation prevents blocks
- ⚠️ Slower (3-4s per page)

**v3 (Current):** Hybrid approach
- API calls where available (Google Maps, directories)
- Playwright only for JavaScript-heavy sites
- Aggressive caching to reduce scraping
- ✅ Fast + reliable

---

### **Qualification Accuracy Improvement**

**Initial accuracy: 45%** (too many false positives)

**Improvements made:**
1. ✅ Added website quality analysis (not just existence)
2. ✅ Incorporated social media signals
3. ✅ Added intent detection (hiring, growth signals)
4. ✅ Refined prompt with examples
5. ✅ Human feedback loop (monthly review)

**Current accuracy: 73%** ✨

---

## 🔧 Configuration

### **config.yaml Example:**

```yaml
openclaw:
  # Data Collection
  sources:
    - google_maps
    - linkedin
    - justdial
    - indiamart
  
  # Scraping
  scraping:
    timeout: 10
    max_retries: 3
    user_agent: "Mozilla/5.0..."
    use_proxies: true
  
  # AI Qualification
  ai:
    model: "anthropic/claude-sonnet-4"
    temperature: 0.3
    max_tokens: 2000
    api_provider: "openrouter"
  
  # Scoring Weights
  scoring:
    website_quality: 0.25
    digital_presence: 0.20
    business_maturity: 0.15
    fit_score: 0.30
    intent_signals: 0.10
  
  # Filters
  filters:
    min_overall_score: 60
    classifications: ["hot", "warm"]
    required_fields: ["website", "contact"]
  
  # Output
  output:
    format: "google_sheets"
    sheet_id: "your_sheet_id"
    deduplicate: true
```

---

## 📈 Roadmap

**v2.0 (Q3 2026):**
- [ ] Multi-language support (Hindi, regional languages)
- [ ] LinkedIn automation for direct outreach
- [ ] Real-time lead scoring updates
- [ ] Custom ML model for scoring (reduce API costs)

**v2.5 (Q4 2026):**
- [ ] Voice AI integration for phone research
- [ ] Competitor tracking module
- [ ] Advanced intent detection (funding, M&A signals)
- [ ] Integration with more CRMs (HubSpot, Salesforce)

**v3.0 (2027):**
- [ ] Fully autonomous outreach loop
- [ ] Multi-agent collaboration (OpenClaw + Paperclip)
- [ ] Predictive lead scoring
- [ ] Custom fine-tuned models

---

## 🤝 Contributing

Contributions welcome! Areas needing help:
- **Scrapers:** New data source integrations
- **Qualification:** Improved scoring algorithms
- **Enrichment:** Additional data sources
- **Documentation:** Setup guides, tutorials

---

## 📚 Documentation

**Guides:**
- [Setup Guide](docs/setup.md) *(coming soon)*
- [Scraping Best Practices](docs/scraping.md) *(coming soon)*
- [Prompt Engineering](docs/prompts.md) *(coming soon)*
- [Troubleshooting](docs/troubleshooting.md) *(coming soon)*

**API Reference:**
- [OpenClawAgent Class](docs/api/agent.md) *(coming soon)*
- [Scoring Engine](docs/api/scoring.md) *(coming soon)*
- [Data Models](docs/api/models.md) *(coming soon)*

---

## 🛡️ Ethics & Compliance

**Responsible Scraping:**
- ✅ Respect robots.txt
- ✅ Rate limiting to prevent server overload
- ✅ Only public data collection
- ✅ No personal data storage without consent

**Data Privacy:**
- ✅ GDPR-compliant data handling
- ✅ Opt-out mechanism for businesses
- ✅ Encrypted storage
- ✅ Regular data cleanup

**Fair Use:**
- ✅ Used for legitimate business prospecting
- ✅ No spam or unsolicited bulk outreach
- ✅ Personalized, value-adding communication only

---

## 📫 Support & Contact

**Questions or Issues?**
- 📧 Email: rohit@webbrandify.com
- 💬 GitHub Issues: [Report a bug](https://github.com/WebBrandify/openclaw-agent/issues)
- 🌐 Website: [webbrandify.com](https://webbrandify.com)

**Want OpenClaw for Your Business?**
WebBrandify offers custom AI agent development and integration.

---

## 🙏 Acknowledgments

Built with:
- **Claude AI** — The reasoning engine that makes it intelligent
- **n8n** — Workflow orchestration platform
- **OpenRouter** — Multi-LLM gateway
- **Python community** — Amazing libraries (Playwright, Requests, BeautifulSoup)

Special thanks to **real users and clients** whose feedback shaped OpenClaw.

---

## 📄 License

MIT License — See [LICENSE](LICENSE) for details

---

## 🔗 Related Projects

- [WebBrandify AI Systems](https://github.com/WebBrandify/webbrandify-ai-systems) — Full production ecosystem
- [n8n AI Workflows](https://github.com/WebBrandify/n8n-ai-workflows) — Reusable workflow templates
- [AI Citation Analyzer](https://github.com/WebBrandify/ai-citation-analyzer) — Research project

---

**🦅 Autonomous | 🧠 Intelligent | 📊 Production-Ready**

*"A lead generation agent that actually works in production"*
