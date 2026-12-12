<p align="center">
  <img src="./assets/banner.svg" alt="Awesome Cloud Manufacturing Execution (MES) Banner" width="100%" />
</p>

# Awesome-Cloud-Manufacturing-Execution

## Top Cloud Manufacturing Execution (MES) Tools Ecosystem



<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Cloud-Manufacturing-Execution?style=flat-square" alt="Stars"/>
  <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Cloud-Manufacturing-Execution?style=flat-square" alt="Forks"/>
  <img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Cloud-Manufacturing-Execution?style=flat-square" alt="Issues"/>
  <img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Cloud-Manufacturing-Execution?style=flat-square" alt="License"/>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>



---



# 🚀 Awesome Cloud Manufacturing Execution (MES)



> 🌟 A curated directory of leading Cloud Manufacturing Execution Systems (MES), Smart Factory & Frontline Operations platforms, and open-source MRP/MES (`Odoo`, `ERPNext`, `Metasfresh`, `LibreMES`), Industrial IoT & Unified Namespace (`Eclipse Sparkplug`, `Node-RED`, `ThingsBoard`, `EMQX`), SCADA/HMI (`FUXA`, `OpenPLC`), and inventory/BOM (`InvenTree`, `PartKeepr`) repositories.



---



## 📌 Overview



Modern **Cloud Manufacturing Execution Systems (MES)** bridge the gap between top-floor ERP planning and shop-floor industrial automation—delivering real-time **work-order dispatch & routing**, **Overall Equipment Effectiveness (OEE) telemetry**, **digital work instructions**, **lot/serial genealogy & traceability**, and **Statistical Process Control (SPC) quality management**.



This repository tracks the modern Cloud MES and Smart Manufacturing stack across two distinct layers:

- ☁️ **SaaS / Hosted Platforms**: Commercial enterprise and mid-market Cloud MES, frontline operations, and cloud MRP/MES platforms (e.g., Oracle Manufacturing Cloud, Siemens Opcenter, Dassault Systèmes DELMIAworks, Rockwell FactoryTalk & Plex Systems, Epicor MES, Tulip Interfaces, Fulcrum, Katana Cloud Inventory, MRPeasy).

- 🛠️ **Open-Source GitHub Projects**: Full-stack open-source ERP/MRP/MES suites (`Odoo`, `ERPNext`, `Metasfresh`, `iDempiere`, `Apache OFBiz`, `LibreMES`), Industrial IoT & MQTT Unified Namespace brokers (`EMQX`, `ThingsBoard`, `Node-RED`, `Eclipse Mosquitto`), open-source SCADA/PLC/OPC-UA tools (`FUXA`, `OpenPLC`, `open62541`), and BOM/inventory engines (`InvenTree`, `PartKeepr`).



---



## 📑 Table of Contents



- [💡 Core Cloud Manufacturing Execution Concepts](#-core-cloud-manufacturing-execution-concepts)

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)

- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)

- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)

  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)

- [📈 Star History](#-star-history)

- [💖 Support](#-support)

- [🤝 How to Contribute](#-how-to-contribute)

- [⚖️ Disclaimer](#️-disclaimer)



---



## 💡 Core Cloud Manufacturing Execution Concepts



| Concept / Layer | Full Form / Mechanism | Primary Focus |

|:---|:---|:---|

| **ISA-95 & Shop-Floor Execution** | Level 3 MES Bridging Level 4 ERP & Level 2 PLC/SCADA | 🏭 Dispatching production work orders, tracking WIP routing, and enforcing electronic batch/device history records (`eBR`/`eDHR`). |

| **OEE & Unified Namespace (UNS)** | Overall Equipment Effectiveness (`Availability × Performance × Quality`) + `MQTT / OPC-UA` | 📡 Streaming real-time machine spindle states, downtime reasons, and sensor telemetry from shop-floor PLCs to cloud analytics. |

| **Multi-Level BOM, MRP & Traceability** | Bills of Materials, Material Requirements Planning & Lot/Serial Genealogy | 📦 Synchronizing raw-material consumption, sub-assembly backflushing, quality holds, and full forward/backward recall tracking. |



---



## 📊 Sector Overview & Market Dynamics



> The global Cloud Manufacturing Execution System (MES) and Smart Factory software market exceeds **$18 billion+** in 2026 and is projected to surpass **$42 billion by 2033** (**12.8%+ CAGR**), driven by composable cloud MES platforms, no-code frontline operator apps, and AI-driven predictive quality/OEE analytics. The sector is **moderately fragmented** rather than winner-take-all: industrial automation and enterprise leaders (**Siemens Opcenter**, **Oracle Manufacturing Cloud**, **Dassault DELMIAworks**, **Rockwell FactoryTalk & Plex**, **Epicor MES**) anchor large multi-plant deployments, while modern cloud-native innovators (**Tulip**, **Fulcrum**, **Katana**, **MRPeasy**) and open-source platforms (**Odoo**, **ERPNext**, **Metasfresh**, **InvenTree**, **ThingsBoard**, **FUXA**, **Node-RED**) capture mid-market, job-shop, and vendor-neutral smart factory adoption.



---



## ☁️ SaaS / Hosted Platforms



Below is a detailed comparison of commercial Cloud Manufacturing Execution Systems (MES), Frontline Operations, and Cloud MRP/MES platforms. Platforms are **sorted by size (market cap/valuation/parent scale, descending)**:



| Product | Company Size (Valuation / Funding / Scale) | Focus & Core Features | Target Industries & Shop-Floor Capabilities | Pricing & Starting Tiers | Free Tier & Free Trial Limits |

|:---|:---|:---|:---|:---|:---|

| **[Oracle Manufacturing Cloud](https://oracle.com)** | **~$400B+ Parent Market Cap** (NYSE: ORCL) | 🏛️ Cloud-native mixed-mode manufacturing and MES execution built into Oracle Fusion Cloud SCM with IoT Production Monitoring. | Discrete, process, and contract manufacturing; Work execution, IoT machine telemetry, quality, costing | **Quote-based** (Enterprise subscription starting ~$150–$250+/user/month + SCM minimums) | **No permanent free tier**; tailored enterprise architecture briefing & solution tour |

| **[Siemens Opcenter (Execution)](https://siemens.com)** | **~$165B+ Parent Market Cap** (ETR: SIE) | 🔷 Enterprise Manufacturing Operations Management (MOM) and Cloud MES uniting production execution, APS scheduling, and QMS. | Automotive, aerospace, electronics, medical devices, CPG; eDHR/eBR, APS, SPC quality, PLM sync | **Quote-based** (Enterprise modular subscription scaled by plants, lines, and concurrent users) | **No permanent free tier**; custom digital-twin & Opcenter cloud demo via Siemens specialists |

| **[Dassault Systèmes DELMIAworks](https://3ds.com)** | **~$50B+ Parent Market Cap** (EPA: DSY; formerly IQMS) | 🌐 End-to-end cloud ERP & real-time MES engineered specifically for mid-market discrete and repetitive manufacturers. | Plastics/injection molding, automotive, medical, packaging; Real-time machine PLC monitoring, WMS, QMS | **Quote-based** (Named/concurrent user subscription + plant machine-interface licensing) | **No permanent free tier**; tailored plant-floor demonstration and ROI assessment |

| **[Rockwell FactoryTalk (Plex & Optix)](https://rockwellautomation.com)** | **~$30B+ Parent Market Cap** (NYSE: ROK; $2.2B Plex acquisition) | ⚙️ Cloud-native smart manufacturing platform uniting **FactoryTalk® Plex** MES/QMS/ERP with **FactoryTalk® Optix** cloud HMI/edge. | Automotive, precision metalforming, food & beverage, electronics; MES, QMS, SPC, machine connectivity | **Quote-based** (Enterprise cloud subscription scaled by plant facilities, revenue & modules) | **No permanent free tier**; **Free FactoryTalk Optix Studio** design tier + guided Plex demo |

| **[Epicor MES (Advanced MES / Mattec)](https://epicor.com)** | **~$10B+ Est. Valuation** (CD&R / Francisco Partners backed) | 🏭 Real-time shop-floor MES and machine monitoring capturing OEE, cycle times, scrap, and operator scheduling directly from PLCs. | Plastics, rubber, metals, discrete manufacturing; Machine OEE, energy monitoring, SPC, Epicor Kinetic sync | **Quote-based** (Metered by connected machines/workcenters and operator terminal seats) | **No permanent free tier**; personalized shop-floor OEE demo via Epicor specialists |

| **[Tulip Interfaces](https://tulip.co)** | **$500M+ Est. Valuation** ($150M+ raised, Series C; NEA & Insight) | 📱 No-code Frontline Operations & Composable Cloud MES platform empowering engineers to build operator apps, vision QC, and eDHRs. | Pharma/life sciences (GxP), medical devices, aerospace, electronics; Digital work instructions, IoT/vision | **Quote-based** (Starts around **~$100–$150+/station/month** billed annually across Essentials & Enterprise) | **No permanent free tier**; **30-day free trial** with Tulip App Library & sandbox environment |

| **[Fulcrum](https://fulcrumpro.com)** | **~$100M+ Est. Valuation** ($30M+ raised, Series A/B; Bessemer) | ⚡ Modern, cloud-native ERP & MES built from the ground up for small-to-midsize custom and discrete manufacturers with live scheduling. | Job shops, metal fabrication, machinery, electronics; Live AI scheduling, shop-floor tablets, BOM/MRP | **Quote-based** (Starts around **~$1,500–$2,500+/month** all-inclusive by company size & users) | **No permanent free tier**; interactive live walkthrough and custom shop-floor assessment |

---

## 🛠️ Open-Source GitHub Projects

### ⭐ Top Open-Source Repositories (Ranked by Stars)

Below is a curated list of the top open-source **Cloud MES**, **ERP/MRP**, **Industrial IoT / Unified Namespace (UNS)**, **SCADA/HMI**, and **BOM/Inventory** repositories on GitHub, **sorted by GitHub Stars_Count (descending)**. Click any Stars_Badge to view its stargazers.

| Repository | GitHub_Stars | Category | Core Capabilities & Stack |
|:---|:---|:---|:---|
| **[odoo/odoo](https://github.com/odoo/odoo)** | [![GitHub_Stars](https://img.shields.io/github/stars/odoo/odoo?style=social&color=white)](https://github.com/odoo/odoo/stargazers) | 🏭 **Open-Source ERP / MRP / MES** | Full-suite modular ERP with Manufacturing (MRP), Work Centers, Shop Floor tablet UI, Quality, Maintenance, and PLM (`Python`, `PostgreSQL`). |
| **[frappe/erpnext](https://github.com/frappe/erpnext)** | [![GitHub_Stars](https://img.shields.io/github/stars/frappe/erpnext?style=social&color=white)](https://github.com/frappe/erpnext/stargazers) | 🏭 **Open-Source ERP / MRP / MES** | 100% open-source ERPNext with multi-level BOMs, Work Orders, Job Cards, Shop-Floor Operations, Quality Inspection, and Subcontracting (`Python`, `MariaDB`). |
| **[node-red/node-red](https://github.com/node-red/node-red)** | [![GitHub_Stars](https://img.shields.io/github/stars/node-red/node-red?style=social&color=white)](https://github.com/node-red/node-red/stargazers) | 🔌 **IIoT & Edge Flow Automation** | Low-code visual programming for wiring shop-floor PLCs, OPC-UA, Modbus, and MQTT Unified Namespace (UNS) pipelines to cloud MES (`Node.js`). |
| **[thingsboard/thingsboard](https://github.com/thingsboard/thingsboard)** | [![GitHub_Stars](https://img.shields.io/github/stars/thingsboard/thingsboard?style=social&color=white)](https://github.com/thingsboard/thingsboard/stargazers) | 📡 **Industrial IoT Platform** | Open-source IoT platform for device management, real-time OEE telemetry, rule-engine alerts, and factory dashboards (`Java`, `PostgreSQL`/`Cassandra`). |
| **[emqx/emqx](https://github.com/emqx/emqx)** | [![GitHub_Stars](https://img.shields.io/github/stars/emqx/emqx?style=social&color=white)](https://github.com/emqx/emqx/stargazers) | 🌐 **MQTT / UNS Broker** | Cloud-native distributed MQTT 5.0 broker powering high-throughput Unified Namespace (UNS) factory telemetry and Sparkplug B (`Erlang`). |
| **[eclipse-mosquitto/mosquitto](https://github.com/eclipse-mosquitto/mosquitto)** | [![GitHub_Stars](https://img.shields.io/github/stars/eclipse-mosquitto/mosquitto?style=social&color=white)](https://github.com/eclipse-mosquitto/mosquitto/stargazers) | 🌐 **Lightweight MQTT Broker** | Lightweight Eclipse Foundation MQTT broker widely used at the factory edge for machine-to-cloud messaging (`C`). |
| **[inventree/InvenTree](https://github.com/inventree/InvenTree)** | [![GitHub_Stars](https://img.shields.io/github/stars/inventree/InvenTree?style=social&color=white)](https://github.com/inventree/InvenTree/stargazers) | 📦 **BOM & Inventory Control** | Open-source inventory management, multi-level BOMs, build orders, supplier parts, and barcode/label workflows (`Python`, `Django`). |
| **[frangoteam/FUXA](https://github.com/frangoteam/FUXA)** | [![GitHub_Stars](https://img.shields.io/github/stars/frangoteam/FUXA?style=social&color=white)](https://github.com/frangoteam/FUXA/stargazers) | 🖥️ **Web-Based SCADA / HMI** | Modern web-based SCADA/HMI and process visualization supporting OPC-UA, Modbus, Siemens S7, and MQTT (`Node.js`, `Angular`). |
| **[open62541/open62541](https://github.com/open62541/open62541)** | [![GitHub_Stars](https://img.shields.io/github/stars/open62541/open62541?style=social&color=white)](https://github.com/open62541/open62541/stargazers) | 🔗 **OPC-UA SDK & Stack** | Open-source C implementation of OPC-UA (IEC 62541) for industrial machine connectivity and PLC/MES integration (`C`). |
| **[metasfresh/metasfresh](https://github.com/metasfresh/metasfresh)** | [![GitHub_Stars](https://img.shields.io/github/stars/metasfresh/metasfresh?style=social&color=white)](https://github.com/metasfresh/metasfresh/stargazers) | 🏭 **Open-Source ERP / Manufacturing** | Responsive open-source ERP with production planning, handling units, warehouse management, and batch traceability (`Java`, `React`). |
| **[thiagoralves/OpenPLC_v3](https://github.com/thiagoralves/OpenPLC_v3)** | [![GitHub_Stars](https://img.shields.io/github/stars/thiagoralves/OpenPLC_v3?style=social&color=white)](https://github.com/thiagoralves/OpenPLC_v3/stargazers) | ⚙️ **Open-Source PLC Runtime** | IEC 61131-3 compliant open-source Programmable Logic Controller runtime for industrial automation and shop-floor prototyping (`C++`, `Python`). |
| **[partkeepr/PartKeepr](https://github.com/partkeepr/PartKeepr)** | [![GitHub_Stars](https://img.shields.io/github/stars/partkeepr/PartKeepr?style=social&color=white)](https://github.com/partkeepr/PartKeepr/stargazers) | 🧩 **Electronic Parts & BOM Inventory** | Open-source electronic component inventory management with storage locations, datasheets, and project BOM tracking (`PHP`, `ExtJS`). |

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Cloud-Manufacturing-Execution&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Cloud-Manufacturing-Execution&type=date&legend=top-left)

---

## 💖 Support

Thank you for visiting **Awesome Cloud Manufacturing Execution (MES)**! 🙏 If you find this curated directory helpful, please consider:
- ⭐ **Starring** this repository to help others discover it
- 🍴 **Forking** it to customize for your own smart-factory or IIoT stack
- 📢 **Sharing** it with manufacturing engineers, IIoT architects, and operations teams
- ☕ **Buying me a coffee** via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

---

## 🤝 How to Contribute

Contributions are welcome! Please feel free to submit a Pull Request to add new Cloud MES platforms, open-source IIoT/SCADA/ERP projects, or update pricing and Stars_Counts.

---

## ⚖️ Disclaimer

All product names, logos, and brands are property of their respective owners. Pricing, valuations, and Stars_Counts are provided for informational purposes and may change over time.
