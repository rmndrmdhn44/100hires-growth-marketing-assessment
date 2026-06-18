# 100hires-growth-marketing-assessment
Tools Installed
The following tools and extensions have been successfully integrated into the workflow:
**Cursor :** Installed and configured as the primary development platform (Windows x64 User version).
**Claude Code Extension:** Added and authenticated within Cursor to leverage Anthropic's AI-assisted development capabilities.
**Codex Extension:** Installed and authenticated within Cursor to provide supplementary AI support.
**Git:** Installed on the system to enable version control and repository management within Cursor.

Steps Completed
1. **Software Installation:** Downloaded and installed Cursor matching my operating system architecture.
2. **Extensions Setup:** Navigated to the Cursor Extensions Marketplace, located the official extensions for "Claude Code for VS Code" and "Codex", and completed their installations.
3. **Repository Creation:** Created a public repository on GitHub named `100hires-growth-marketing-assessment`.
4. **Git Configuration:** Opened the Source Control panel in Cursor, downloaded, and installed Git to enable version control operations.
5. **Repository Integration:** Used the "Clone Repository" feature in Cursor by copy-pasting the HTTPS link from my GitHub repository.
6. **Project Initialization:** Successfully opened the cloned project locally inside Cursor , ready for documentation.

Issues Encountered and Solutions

**Issue: Unfamiliarity with Cursor and Opening GitHub Repositories**
*Description:* As this was my very first time using Cursor, I experienced a minor challenge understanding how to connect and open my remote GitHub repository inside the application.
*Solution:* Explored the interface, activated the Source Control panel, and followed the prompt to install Git. Once Git was configured, I utilized the "Clone Repository" option and pasted the HTTPS URL from GitHub, which successfully brought the project environment into Cursor.

---

Phase 2: B2B Growth Research Project
**Topic Chosen:** AI-Powered SEO Content Production (Topic #3)

Topic Justification & Why It Matters
Organic search is a primary distribution engine for B2B SaaS platforms. However, traditional generic AI content production faces heavy penalization from search engine algorithmic core updates. This research project focuses on identifying practitioners who bridge the gap between high-volume automation (programmatic systems) and high-quality editorial control (information gain, topical authority).

Expert Selection & Sourcing Criteria
To avoid surface-level Google results, 10 distinct industry practitioners were vetted against strict quality signals:
1. **Verifiable Proof of Work:** Sharing real traffic metrics, case studies, or operational architectures.
2. **Technical Velocity:** Leveraging custom programmatic infrastructure, APIs, and advanced semantic modeling rather than basic chat interfaces.
3. **Algorithmic Recency:** Actively publishing tactical strategies within the last 90 days.

Technical Automation & Data Collection Process
The research database was populated programmatically inside this workspace using a custom data pipeline via `collect_research.py`:
* **YouTube Transcript Automation:** Utilizing `youtube-transcript-api` to extract raw video scripts from prominent visual practitioners directly into text vectors under `/research/youtube-transcripts/`.
* **Structured LinkedIn Content Processing:** Sourcing high-signal framework text from active founders and agencies, organized by author within `/research/linkedin-posts/`.

*A complete granular analysis and expert matrix can be reviewed inside [`/research/sources.md`](./research/sources.md).*