# Awesome-Employee-Directory

## Top Employee Directory Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Org Chart Visualization, People Search & Self-Hosted Directory Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Employee Directory**. These tools help organizations map reporting lines, search for colleagues by skill or role, and visualize team structure—covering everything from polished SaaS org chart platforms with AI-powered insights to open-source generators that turn spreadsheets into interactive directories without per-seat fees.

**Examples** include BambooHR, Rippling, Workday, Deel, ChartHop, Pingboard, Organimi, Sift, TheOrg, and Slack Directory (the category leaders).

**Open-source emphasis**: This section highlights every major active project for self-hosted employee directories, open-source org chart generators, and community-driven people search—ideal for organizations seeking data sovereignty, avoiding per-employee SaaS fees that compound across headcount, and maintaining full control over employee data. The open-source landscape is genuinely functional: **OrgChart** converts Excel spreadsheets into interactive D3.js org charts with zero configuration , **org-chart-generator** produces enterprise-grade multi-page PDF reports with company branding , and **Team Manager Unified** brings org charts and staff directories directly into WordPress .

Contributions welcome! Open an PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-products)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

| Product | Description | Pricing | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| --- | --- | --- | --- | --- |
| **[Workday](https://www.workday.com/)** | Enterprise HCM standard with comprehensive employee directory and deep configurability for 1,000+ employees. | $12–$18/worker/month (1,000–5,000 workers) down to $6–$10/worker/month (50,000+ workers) | No public self-serve free trial for core HCM (30-day free trial for Adaptive Planning; guided demos for core) | ~$9.55B annual revenue (FY26); ~$38B–$45B market cap |
| **[Deel](https://www.deel.com/)** | Global-first HRIS with employee directory, org chart, and global compliance for distributed workforces. | Deel HR Core: $5/employee/month; Advanced: $19/employee/month; Elite: $29/employee/month | Free Deel HR tier for up to 200 employees; no free trial for paid EOR/Payroll plans | $17.3B valuation; ~$1.4B–$1.5B ARR |
| **[Rippling](https://www.rippling.com/)** | Unified HR, IT, and Finance platform with employee directory integrated with device and app provisioning. | Starting at $8/user/month | No standard self-serve free trial; eligible VC-backed startups can get up to 6 months free via startup program | $16.8B valuation; $1B+ ARR |
| **[BambooHR](https://www.bamboohr.com/)** | SMB standard for HR data with built-in employee directory, time-off tracking, and custom reporting. | Core: $10/employee/month ($250/month flat for ≤25 employees); Pro: $17; Elite: $25 | 7-day free trial with self-serve access to core HR workflows (no credit card required) | ~$1.9B valuation; ~$274M–$358M est. ARR |
| **[ChartHop](https://www.charthop.com/)** | People analytics platform with live org charts joined to headcount planning and dashboards. | Core: $5/employee/month (annual); Everything bundle: $27/employee/month | 14-day free trial on Basic tier (advanced modules require a demo) | ~$260M–$335M valuation; ~$10M–$27M est. ARR |
| **[Pingboard (Workleap)](https://www.pingboard.com/)** | Org chart and people directory inside the wider Workleap performance and engagement suite. | Workleap Standard: $4,999/year + $32/manager/month; Pro: $11,999/year + $32/manager/month | No self-serve free trial or free tier; gated demos and custom trials via sales | $7.5M pre-acquisition funding (Pingboard); acquired by Workleap (private) |
| **[Organimi](https://www.organimi.com/)** | Dedicated org chart tool with flat pricing, CSV/Excel import, and Organimi AI answers. | Basic: $13/month (annual); Premium: $25/month (annual, up to 150 people charted) | Free forever for up to 25 employees (1 admin, 1 org chart); 14-day Premium trial (no card required) | ~$870K est. annual revenue (private, seed-funded) |

## Open-Source GitHub Projects

- **[OrgChart](https://pypi.org/project/orgchart/)**  
  **The most developer-friendly open-source org chart generator with zero configuration.** **Python CLI tool** that converts Excel spreadsheets into **interactive, searchable D3.js org charts** . **Excel-driven data management**—edit in Excel, Google Sheets, or LibreOffice; no database or complex configuration . **Features**: smart search and highlighting by name, role, location, company, or department; **real-time hot reload** via Server-Sent Events when Excel changes; **multiple export formats** (SVG, PDF, JSON, CSV, Excel); **CLI data export**; **data format check** command; **zero-config startup** via `pip install orgchart` then `orgchart serve company.xlsx` . **Best for teams wanting a lightweight, Excel-driven org chart** with no database or complex setup—ideal for small organizations and quick visualization.

- **[org-chart-generator (BhavikGohil)](https://github.com/BhavikGohil/org-chart-generator)**  
  **The most complete open-source enterprise org chart generator with multi-page PDF export.** **MIT licensed**, React Flow for interactive visualization . **Guided workflow**: company branding (logo upload, company name) → Excel import (`.xlsx`, `.xls` with No, Name, Reporting Name, Designation columns) → data validation → interactive chart → PDF preview → **high-resolution multi-page A4 landscape PDF export** . **Features**: **company branding throughout PDF**, **employee photos**, **automatic pagination**, **generation timestamp**, **manager-wise pages**, and **live chart updates** . **Best for organizations needing printable, branded org chart reports**—particularly for HR documentation, board presentations, or compliance reporting.

- **[Team Manager Unified](https://wordpress.org/plugins/team-manager-unified/)**  
  **The most complete open-source org chart and staff directory for WordPress.** **WordPress 6.3+, PHP 7.4+** . **Organizational management**: unlimited office branches, nested departments with designated leads, multi-role positions, social channels, direct manager links, and WordPress user account binding . **Interactive org charts** via `[team_manager_unified_org_chart]` shortcode with **Structural mode** (Branch → Department → Staff) or **Manager Reporting mode** (CEO → Managers → Direct Reports), live search, branch filters, collapsible branches, and **client-side SVG/PNG export** . **11 built-in display templates** with 4-level resolution cascade; **3 native Gutenberg blocks**, **3 Elementor widgets**, and **Schema.org JSON-LD** for structured data . **Best for organizations already on WordPress** wanting an integrated org chart and staff directory without a separate platform.

- **[whoare](https://pkg.go.dev/github.com/patricksferraz/whoare)**  
  **Modern open-source employee management system with search and skill tracking.** **Go, Fiber framework** . **Features**: employee search and discovery, profile management, **skill tracking**, secure authentication, responsive web interface, **Docker and Kubernetes support** . **Best for developers wanting a lightweight, Go-based employee directory** with skill tracking—not an org chart tool, but a searchable people directory foundation.

- **[Employee Directory (johnprince21)](https://github.com/johnprince21/Employee-Directory)**  
  **Simple, client-side employee directory web application.** **HTML5, CSS3, JavaScript (ES6+), FreeMarker templates** . **Features**: add/edit/delete employees via modal form, **search** by first name, last name, or email, **filter** by department and role, **sort** by name or department, **pagination** with page size selector, **localStorage persistence**, and **responsive design** . **Best as a lightweight reference implementation** for a simple employee directory—not production-grade, but useful for learning CRUD patterns and localStorage persistence.

### Additional Strong Open-Source Options

- **OrgChartIQ Pro** — **AI-powered org chart tool** at **$228/year** for 10 people (annual), the cheapest AI tier in the category . **Organimi Premium at $300/year** for up to 150 people charted . **Best for small businesses** wanting AI org chart features at a low flat price.
- **Employee Directory (localStorage)** — **Client-side-only employee directory** with search, filter, sort, and pagination—no backend required . **Best for prototyping** or small teams needing a simple browser-based directory.

**Frameworks for building custom systems**: Choose **OrgChart** for Excel-driven interactive charts with zero configuration , **org-chart-generator** for branded multi-page PDF reports , or **Team Manager Unified** for a WordPress-integrated org chart and staff directory . For a lightweight searchable directory with skill tracking, **whoare** provides a Go-based foundation .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Employee directory platforms handle sensitive employee PII including names, roles, contact details, and reporting relationships; enforce access controls and compliance with applicable data protection regulations.
- **Pricing models in this category have hidden traps.** **ChartHop's $5 entry price is real but misleading**—a 300-employee org with Core+HRIS pays $32,400/year, and everything bundle is $97,200/year . **Pingboard's $4,999 floor before manager fees** makes it steep for a chart alone—it suits companies buying the whole Workleap suite . **Workday implementation costs often equal or exceed first-year subscription** . **Organimi's flat pricing makes per-employee pricing look silly**—at 800 people, ChartHop Core costs $48,000/year while Organimi Premium is $300/year . **Open-source options are genuinely functional**: OrgChart converts Excel to interactive charts with zero configuration , org-chart-generator produces branded multi-page PDF reports , and Team Manager Unified brings org charts to WordPress . **Validate whether you need a dedicated chart (Organimi, OrgChart), a full HRIS with directory (BambooHR, Rippling), or a people analytics platform (ChartHop)** before committing.

---

**Made for HR administrators, people operations teams, and developers building employee data infrastructure.**  
Let's make employee directories more open, searchable, and employee-centric.
