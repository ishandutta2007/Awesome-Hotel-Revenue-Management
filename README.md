# Awesome-Hotel-Revenue-Management

## Top Hotel Revenue Management Platforms

A curated list of leading hotel revenue management systems (RMS) and dynamic pricing platforms for demand forecasting, rate optimization, open pricing, competitor analysis, and RevPAR maximization.  
**Primary focus: open-source software.**

Commercial / hosted platforms are listed separately for completeness. Open-source alternatives and community tools are emphasized throughout.

---

## SaaS / Hosted Platforms

| Platform | Description | Key Focus | Starting Pricing | Free Tier / Plan Limits |
|----------|-------------|-----------|------------------|-------------------------|
| **[IDeaS](https://ideas.com/)** (SAS) | Pioneering AI-powered RMS (G3) with advanced forecasting, pricing optimization, commercial intelligence, and tools that extend beyond pure pricing into marketing/sales alignment. Strong for chains and complex portfolios. | Enterprise commercial intelligence & forecasting | ~$15 - $20 / room / month (Quote-based; typically ~$500 - $1,000/mo minimum portfolio commitment) | No free tier or free trial (Live demos provided upon request) |
| **[Duetto](https://www.duettocloud.com/)** | Revenue & Profit Operating System with Open Pricing, real-time yield management across segments/channels, total profit optimization (rooms + ancillary), and group business tools. | Open pricing & total hotel profitability | ~$1,000 / month (Tiered per room / month enterprise pricing) | No free tier or free trial (Interactive custom demo available) |
| **[Atomize](https://atomize.com/)** | AI-driven RMS focused on automated real-time pricing, demand forecasting up to two years ahead, multi-property support, and transparent “why” explanations for price recommendations. | Full automation & AI pricing insights | ~€299 / month (or ~$500/mo flat depending on property scale) | No free tier or free trial (Demo scheduling available) |
| **[RoomPriceGenie](https://roompricegenie.com/)** | Intuitive, automated room pricing solution designed especially for independent and smaller hotels. Easy autopilot rate updates, strong integrations, and proven revenue uplifts. | Simple automation for independent hotels | $119 / month (Core tier starting price; annual option ~$99/mo) | 14-day free trial (Full feature access during trial, free setup) |
| **[BEONx](https://beonx.com/)** | Modern RMS with AI pricing recommendations, demand forecasting, automation, market visibility, and multi-property capabilities. Popular in Europe and growing globally. | Data-driven pricing & forecasting | ~$800 / month (Tiered by property size & room count) | No free tier or free trial (Guided demo available) |
| **[Pace Revenue](https://www.flyrhospitality.com/)** (now part of FLYR) | AI-powered micro-targeted pricing that evaluates price sensitivity in real time for each room, night, and lead time. Strong decision intelligence for hotels. | Real-time micro-targeted pricing | ~$350 - $500 / month (Custom quote-based per room/month) | No free tier or free trial (Tailored revenue projection demo) |
| **[RateGain Rev.AI](https://rev-ai.io/)** / RateGain | AI-powered revenue and distribution solutions including conversational revenue assistants, demand/pricing insights, and tools spanning hospitality and related travel verticals. | AI revenue assistant & distribution intelligence | $25 / month (Flex pay-as-you-go Rate Intelligence; Enterprise quote-based) | Free trial available for RateGain Navigator rate intelligence tool |
| **[Lybra Tech](https://lybra.tech/)** (Zucchetti) | RMS (Lybra Assistant) with demand-centric pricing, real-time automation, and proprietary AI (Zenit) trained on hospitality booking data. Strong presence in Italy and Europe. | Demand-centric RMS + AI | $400 / month (Lybra Assistant entry tier) | No free tier or free trial (Demo available upon request) |
| **[Revenue Analytics](https://www.revenueanalytics.com/)** (N2Pricing) | AI-powered RMS focused on RevPAR improvement, high-volume price recommendations, commercial reporting suites, and scalable deployment across large hotel portfolios. | High-scale AI pricing & commercial insights | ~$500 - $1,000 / month (Tiered per room / month pricing) | No free tier or free trial (Live platform demo available) |
| **[RMS Cloud](https://www.rmscloud.com/)** | Property management platform with built-in rate management, advanced rate tools, channel management, and revenue-related modules suitable for hotels, parks, and resorts. | PMS + rate management (broader operations) | $55 / month (Basic tier; +$500-$2,500 onboarding fee) | No free tier or free trial (Demo available) |

---

## Open-Source Softwares

Fully production-grade, enterprise-ready open-source hotel revenue management systems with advanced AI forecasting and multi-property open pricing are scarce. Most open options focus on PMS foundations with rate plans, basic dynamic pricing experiments, or academic/research prototypes that can be extended.

### Core Frameworks & Hotel / Pricing Platforms

| Project | Description | License | Notes |
|---------|-------------|---------|-------|
| **[HAIP — Hotel AI Platform](https://github.com/TelivityAI/haip)** | Open-source, self-hosted hotel PMS with reservations, rate plans (LOS/CTA), billing, channel distribution, direct booking engine, and built-in decision agents for revenue management, overbooking, and risk. | Apache 2.0 | One of the more complete open hotel platforms with RMS-style agents |
| **[QloApps](https://github.com/webkul/hotelcommerce)** | Open-source hotel booking and management system (PrestaShop-based) with room management, reservations, and rate handling. Actively used as a foundation for hotel operations. | OSL-3.0 | Popular open-source hotel commerce / PMS base |
| **[HotelDruid](https://www.hoteldruid.com/)** | Long-standing open-source hotel management software for reservations, rates, and basic operations. Lightweight and self-hostable. | AGPL-3.0 | Veteran open hotel management tool |
| **[FewohBee](https://github.com/)** (community PMS) | Open-source PMS oriented toward small hotels and pensions with reservation and rate capabilities. | GPL-3.0 | Suitable for smaller properties |
| **[Autumn Agentic Copilot](https://github.com/Moriyan1307/autumn-agentic-copilot)** | Experimental multi-agent hotel revenue management system with dynamic pricing algorithms, competitor analysis, AI co-pilot, and natural-language strategy configuration. | Open source | Research / prototype AI RMS |
| **[SmartStay](https://github.com/im-ukr77/SmartStay)** | Project demonstrating hotel guest/room/reservation management combined with dynamic pricing strategies and models. | Open source | Educational dynamic pricing example |

### Specialized Libraries & Related Tools

| Project | Description | Focus Area |
|---------|-------------|---------|
| **Odoo / ERPNext hotel & booking modules** | Community modules for hotel management, reservations, and rate plans that can be extended with custom pricing logic. | ERP-based hotel operations |
| **General open-source dynamic pricing libraries** | Python/R packages and academic implementations of yield management, price elasticity, and reinforcement-learning pricing models that can be adapted for hotels. | Custom pricing engines |
| **Competitor rate scrapers & monitoring** | Open tools and scripts for collecting public OTA rates (with legal/ethical caveats) to feed into custom pricing models. | Market intelligence |
| **Time-series forecasting libraries** | Prophet, statsmodels, NeuralProphet, or PyTorch/TensorFlow forecasting stacks commonly used to build custom demand models. | Demand forecasting foundations |
| **Channel manager open alternatives** | Limited open-source channel distribution tools that can pair with custom rate engines. | Distribution |

### Additional Notable Open-Source Tools

- **Self-hosted PMS foundations** — QloApps, HotelDruid, HAIP, and similar projects provide the operational backbone (inventory, restrictions, rate plans) on which custom RMS logic can be built.
- **Academic & research RMS prototypes** — University and independent projects exploring reinforcement learning, competitor-based pricing, and multi-agent systems for hotels.
- **Data & analytics stacks** — Open-source BI tools (Metabase, Apache Superset) + Python notebooks for building internal revenue dashboards and simple recommendation engines.
- **Integration layers** — REST APIs from open PMS projects allow connection to external forecasting or pricing microservices.
- **Custom builds** — Many independent hotels and tech teams implement simplified dynamic pricing rules (occupancy-based, pace-based, competitor-relative) on top of open PMS or spreadsheets + scripts.

**Note:** Advanced commercial RMS features — continuous AI forecasting, true open pricing across all segments/channels, large-scale portfolio optimization, and deep PMS/CRS integrations — remain predominantly proprietary. Open-source options are strongest as PMS foundations or experimental pricing engines that require significant customization and data science effort to approach commercial capability.

---

## Quick Start Recommendations

| Goal | Recommended Starting Point |
|------|---------------------------|
| Self-hosted open hotel platform with some RMS agents | **HAIP** |
| Open-source hotel booking + management base | **QloApps** or **HotelDruid** |
| Experimental AI / multi-agent pricing | **Autumn Agentic Copilot** or custom models |
| Enterprise AI forecasting & commercial intelligence | **IDeaS** |
| Open pricing & total profit optimization | **Duetto** |
| Strong automation for independents | **RoomPriceGenie** or **Atomize** |
| European / mid-market AI RMS | **BEONx** or **Lybra Tech** |
| High-scale portfolio pricing | **Revenue Analytics** |
| Micro-targeted real-time pricing | **Pace Revenue (FLYR)** |
| PMS with rate management included | **RMS Cloud** |

---

## Contributing

Contributions, corrections, and new open-source projects are welcome.  
Please open an issue or pull request.

---

**Last updated:** August 2026  
Emphasizing open-source tools while documenting the major commercial platforms for context. Production-grade open-source hotel RMS solutions remain limited; the strongest options are open PMS platforms (HAIP, QloApps, HotelDruid) that can serve as foundations for custom dynamic pricing logic.
