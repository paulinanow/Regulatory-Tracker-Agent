# Regulatory-Tracker-Agent
The Regulatory Tracker Agent is designed to help companies and product managers efficiently track AI regulatory updates. It reads official sources (like the EU AI Act and FDA guidelines), summarises complex regulations in English, and categorises them by relevance (AI, Finance, Healthcare).
## ⚠️ Problem
Tracking regulatory changes is a time-consuming and often manual process.  
Missed or misunderstood updates can delay launches or cause compliance risks.  

As a Product Manager, I wanted to answer a simple question:  
> 💭 *What if an AI assistant could automatically surface the most relevant new regulations and explain them clearly for decision-makers?*
> 
> ## 💡 Solution
The **AI Regulatory Tracker Agent** automates this process through a modular workflow:

1. **AgentGPT** scrapes or receives regulatory updates from official sources.  
2. **GPT API** summarises long, complex legal text into short, plain-language insights.  
3. **Notion Database** stores updates with metadata (source, category, importance).  
4. *(Optional)* **Dashboard Prototype (Figma / Streamlit)** visualises updates and allows filtering.  
5. *(Optional)* **Zapier / Pipedream** sends Slack or email alerts for high-priority topics.

---

## 🚀 MVP Features
- Scrape 1–2 public regulatory sources (EU AI Act, FDA).  
- Summarise and categorise updates using GPT prompts.  
- Display results in a Notion database.  
- Simple dashboard mockup for end users.  

---

## 🔮 Future Enhancements
- Expand to additional regulatory sources and regions.  
- Add user profiles for personalised relevance.  
- Build real-time notifications (Slack, Email, Jira).  
- Score regulations by potential impact or urgency.  
- Integrate with compliance tools (Confluence, Notion workspaces).  

---

## 🧰 Technical & Product Stack
| Area | Tool / Platform | Purpose |
|------|----------------|----------|
| AI Logic | AgentGPT / GPT API | Scraping + summarization |
| Data Storage | Notion API | Private regulatory database |
| Dashboard | Figma / Streamlit | Visualization & interaction |
| Automation | Zapier / Pipedream | Alerts & updates |


---

## 🧩 Design Principles
- **User-Centred:** Focused on helping PMs and compliance teams, not data scientists.  
- **Transparency:** Every summary links back to its source.  
- **Simplicity First:** MVP works before advanced automation.  
- **Visibility:** Clear metrics and progress tracking (roadmap + dashboards).  
