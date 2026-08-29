# 🚀 Awesome-Space-Mission-Operations

<p align="center">
  <img src="assets/banner.svg" alt="Awesome Space Mission Operations Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Space-Mission-Operations/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Space-Mission-Operations?style=social&color=white" alt="GitHub Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Space-Mission-Operations/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Space-Mission-Operations?style=social&color=white" alt="GitHub Forks" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Space-Mission-Operations/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square" alt="License" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

---

## 🌌 Curated Ecosystem of Space Mission Operations, Satellite Ground Segments & Flight Software

A curated directory of **Commercial SaaS Platforms**, **Hosted Ground Infrastructure**, and **Open-Source GitHub Projects** for **Spacecraft Mission Control, Ground Station Networks (GSaaS), Telemetry & Telecommand (TM/TC), Flight Dynamics, Astrodynamics, Satellite Constellations, FlatSat Digital Twins & Mission Automation**.

> 💡 Whether deploying a CubeSat, operating a mega-constellation, conducting deep-space communications, or building a software-defined ground segment, this repository serves as the definitive reference guide.

---

## 📑 Table of Contents

* [🛰️ SaaS & Hosted Commercial Platforms](#-saas--hosted-commercial-platforms)
* [💻 Open-Source GitHub Projects](#-open-source-github-projects)
  * [🎮 Mission Control & Telemetry / Telecommand Platforms](#-mission-control--telemetry--telecommand-platforms)
  * [🚀 NASA Flight Software & Mission Infrastructure](#-nasa-flight-software--mission-infrastructure)
  * [🪐 Spacecraft Simulation & Digital Twin Platforms](#-spacecraft-simulation--digital-twin-platforms)
  * [🌍 Flight Dynamics & Astrodynamics Libraries](#-flight-dynamics--astrodynamics-libraries)
  * [📡 Ground Station Software, SDR & Communications](#-ground-station-software-sdr--communications)
  * [📦 CCSDS Protocols & Packet Processing](#-ccsds-protocols--packet-processing)
  * [📅 Mission Planning, Scheduling & Observation Tools](#-mission-planning-scheduling--observation-tools)
  * [🛰️ Space Situational Awareness & Orbit Propagation](#-space-situational-awareness--orbit-propagation)
  * [📊 Telemetry Visualization & Operational Dashboards](#-telemetry-visualization--operational-dashboards)
  * [⚙️ Workflow Automation & Event Orchestration](#-workflow-automation--event-orchestration)
  * [📬 High-Throughput Messaging & Telemetry Pipelines](#-high-throughput-messaging--telemetry-pipelines)
  * [🗄️ Time-Series Databases for Space Telemetry](#-time-series-databases-for-space-telemetry)
  * [🤖 AI & Autonomous Spacecraft Operations](#-ai--autonomous-spacecraft-operations)
  * [🔐 Security, IAM & Policy Infrastructure](#-security-iam--policy-infrastructure)
* [🏗️ Recommended Architecture & Stack](#-recommended-architecture--stack)
* [🗺️ Space Mission Operations Data Model](#-space-mission-operations-data-model)
* [🔄 Lifecycle & Mission Workflows](#-lifecycle--mission-workflows)
* [📈 Star History](#-star-history)
* [🤝 How to Contribute](#-how-to-contribute)
* [📜 Disclaimer](#-disclaimer)

---

## 🛰️ SaaS & Hosted Commercial Platforms

> 📊 **Sector Market Size & Structure**: The global Space Ground Segment & Mission Operations market is estimated at **~$4.8 Billion (2024–2026)** and projected to exceed **$9.2 Billion by 2032** (~8.4% CAGR). The sector is **moderately fragmented**, actively transitioning from custom defense/agency contracts toward multi-mission cloud GSaaS (Ground Station as a Service) providers and hyperscale cloud networks (AWS & Microsoft Azure), while flight dynamics, digital twins, and autonomous telemetry operations remain distributed across specialized aerospace software vendors.

*The table below is sorted descending by company scale (Valuation / Market Capitalization / Annual Revenue).*

| Platform | Overview | Company Scale (Valuation / Revenue) | Pricing (Starting Tier) | Free Tier Limits / Free Trial |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Azure Orbital](https://azure.microsoft.com/)** | Cloud-integrated satellite ground station as a service connecting spacecraft downlinks directly to Azure virtual networks and hyperscale cloud workloads. | **~$3.1 Trillion** (Market Cap) / ~$245B Annual Revenue | From **$3.00/minute** (~$18.00 per standard 6-minute pass for contact scheduling and SDR baseband processing). | **30-day Azure Free Trial** with **$200 in free credits** (usable across Azure Orbital contact minutes, compute, and blob storage). |
| **[AWS Ground Station](https://aws.amazon.com/ground-station/)** | Fully managed global satellite ground station network enabling direct downlink/uplink of satellite data to AWS cloud services with zero antenna hardware maintenance. | **~$2.1 Trillion** (Market Cap) / ~$620B Annual Revenue | From **$3.00/minute** (Narrowband On-Demand; Wideband On-Demand at **$10.00/minute**; reserved rates discounted to ~$1.50/min with 12-month commitment). | **30-day AWS Free Trial** ($200 credits on new accounts) + AWS Free Tier (100 free test API configuration/metadata requests per month; antenna tracking billed per minute). |
| **[Ansys STK](https://www.ansys.com/products/missions/ansys-stk)** | Industry-standard physics-based space mission analysis, orbit propagation, astrodynamics, RF link modeling, and multi-domain visualization platform. | **~$35 Billion** (Synopsys Acquisition Valuation) / ~$2.3B Revenue | From **$4,500/year** (commercial annual subscription per named user seat for STK Pro; perpetual licenses from ~$12,000). | **Free Forever plan** (STK Free basic tier with core 2D/3D orbit propagation and access calculations) + **14-day free trial** for STK Pro (full access to non-ITAR advanced modules). |
| **[Kratos Defense & Security Solutions](https://www.kratosdefense.com/)** | Virtualized satellite ground architectures, software-defined modems (OpenSpace Platform), space-domain awareness, and command/control systems (quantumCMD, EPOCH). | **~$3.2 Billion** (Market Cap - KTOS) / ~$1.1B Annual Revenue | From **$50,000/year** (entry-level quantumCMD software package and virtual modem/baseband processing license). | **30-day proof-of-concept trial** upon enterprise qualification (access limited to 1 simulated satellite RF link and virtual modem sandbox). |
| **[GMV COSMOS](https://www.gmv.com/)** | Aerospace ground segment and mission control software ecosystem (hifly®, FocusSuite®, Flexplan) supporting spacecraft telemetry monitoring, commanding, and flight dynamics. | **~$1.2 Billion** (Valuation) / ~$450M Annual Revenue | From **€40,000/year** (single-spacecraft ground segment & TT&C control station license). | **30-day evaluation trial** on request for qualified aerospace operators (full base module access for 1 simulated satellite configuration). |
| **[KSAT](https://www.ksat.no/)** | Global polar and mid-latitude ground station network (KSATlite) providing automated tracking, telemetry, telecommand, and data downlinks for smallsats and constellations. | **~$600 Million** (Valuation - Kongsberg/Space Norway JV) / ~$150M Revenue | From **$180 per 10-minute pass** (~$18/minute pay-as-you-go rate for KSATlite S/X-band smallsat contacts). | **14-day API test access** (includes mission pass scheduling simulations and 1 pre-launch RF compatibility test session). |
| **[SSC Space](https://sscspace.com/)** | Swedish Space Corporation global ground network services (SSC Infinity), spacecraft operations engineering, and polar launch/tracking infrastructure. | **~$500 Million** (Enterprise Valuation) / ~$160M Annual Revenue | From **$250 per satellite pass** (or ~$18/minute for standard S/X-band pass tracking on the global antenna network). | **14-day evaluation trial** on SSC Infinity portal/API (includes pass schedule simulation and 1 complimentary test calibration pass). |
| **[Slingshot Aerospace](https://slingshotaerospace.com/)** | Space domain awareness, orbital analytics, and satellite collision avoidance coordination network (Slingshot Beacon, Slingshot Vantage, Slingshot Orbit). | **~$220 Million** (Valuation) / ~$110M+ Total Funding | From **$0** (Slingshot Beacon basic coordination); enterprise SSA analytics (Slingshot Vantage) starting at **$25,000/year**. | **Free Forever plan** on Slingshot Beacon for verified satellite operators (unlimited conjunction notifications, bilateral operator messaging, and orbital data sharing for registered spacecraft). |
| **[Open Cosmos](https://open-cosmos.com/)** | End-to-end satellite mission services, Earth observation data marketplace (DataCosmos), and shared orbital mission management platform (OpenOrbit). | **~$180 Million** (Valuation) / ~$102M+ Total Funding | From **€250/month** per user seat for DataCosmos analytics access; OpenOrbit mission services from **£500,000** for end-to-end mission delivery/management. | **14-day free trial** on DataCosmos (up to 5 satellite data archive queries and preview-resolution sample downloads) + free initial mission feasibility assessment. |
| **[Exotrail](https://www.exotrail.com/)** | Space mobility software suite, mission design (ExoOPS™ - Mission), orbital propulsion simulation, and constellation operations software (ExoOPS™ - Operations). | **~$150 Million** (Valuation) / ~$70M+ Total Funding | From **€12,000/year** (~€1,000/month billed annually per user seat for ExoOPS™ Mission design module). | **14-day full-featured free trial** following technical demo (limited to 1 user seat and up to 2 orbital simulation projects). |
| **[RHEA Group](https://www.rheagroup.com/)** | Space systems engineering, operational procedure automation (MOIS), concurrent design (CDP4-COMET), and cybersecurity solutions for space missions. | **~$120 Million** (Valuation - CLS Group) / ~$75M Annual Revenue | From **€6,000/year** (CDP4-COMET small team server license; MOIS operational procedure software from **€40,000/year** per control center). | **30-day evaluation trial** on request (limited to 2 concurrent engineering user seats and 1 mission design workspace). |
| **[Leaf Space](https://leaf.space/)** | Ground Segment as a Service (GSaaS) provider operating a federated global antenna network (Leaf Line shared network and Leaf Key dedicated ground stations). | **~$110 Million** (Valuation) / ~$40M+ Total Funding | From **$3.00/minute** (pay-as-you-go antenna tracking time with no minimum monthly commitment on Leaf Line UHF/S/X-band). | **14-day sandbox trial** (includes full scheduling API testbed access and 1 complimentary test RF compatibility pass up to 15 minutes). |
| **[Infostellar](https://infostellar.net/)** | Cloud-based ground segment aggregation platform (StellarStation) providing flexible antenna network sharing and satellite communications services. | **~$100 Million** (Valuation - Acquired by Mitsubishi Electric) | From **$2.70/minute** (pay-as-you-go UHF TT&C; subscription plan at **$3,000/month** for 40 minutes daily contact time). | **14-day sandbox trial** (full access to StellarStation web UI/API with up to 3 simulated passes for telemetry pipeline testing). |
| **[Atlas Space Operations](https://atlasground.com/)** | Automated cloud-based satellite communications and ground management software (Freedom Platform) integrating global federated apertures. | **~$80 Million** (Valuation) / ~$40M+ Total Funding | From **$1,500/month** (Freedom Platform base subscription) plus **$220 per pass** for shared antenna network access. | **14-day Freedom Platform demonstration access** (includes access to scheduling dashboard/API with simulated pass execution and telemetry feed emulation). |
| **[RBC Signals](https://rbcsignals.com/)** | Global multi-frequency ground station network as a service (GSaaS) offering shared and dedicated apertures across VHF, UHF, S, C, X, Ku, and Ka bands. | **~$60 Million** (Valuation) / ~$25M+ Total Funding | From **$200 per 10-minute pass** (~$20/minute for UHF/S-band tracking; monthly multi-pass subscription bundles from **$1,500/month**). | **14-day API sandbox and portal access** (includes pass scheduling simulation and 1 complimentary RF compatibility testing pass). |
| **[Spacebel](https://www.spacebel.com/)** | Turnkey ground segment infrastructure, mission control software, and high-fidelity satellite simulation testbenches for Earth observation and science missions. | **~$50 Million** (Valuation) / ~$30M Annual Revenue | From **€30,000/year** (ground segment software modules and testbench simulator license per mission). | **30-day testbed evaluation license** upon partner qualification (limited to 1 simulated spacecraft interface and test telemetry pipeline). |
| **[Orbit Logic](https://www.orbitlogic.com/)** | Mission planning, contact scheduling software (STK Scheduler, Order Logic, Heimdall), and mobile satellite imagery tasking (SpyMeSat). | **~$50 Million** (Valuation - Auria Space) / ~$15M Annual Revenue | From **$9.99/image** for archived satellite imagery ($375/task for new tasking on SpyMeSat); STK Scheduler add-on from **$6,500/year** per seat. | **Free Forever plan** on SpyMeSat mobile app (free real-time satellite overflight tracking & pass notifications); **14-day evaluation trial** for STK Scheduler (1 full-feature evaluation seat). |
| **[Antaris](https://antaris.space/)** | Cloud-native software platform for software-defined satellite design, TrueTwin™ digital twin simulation, SatOS™ flight software, and mission lifecycle management. | **~$45 Million** (Valuation) / ~$10M+ Total Funding | From **$5,000/month** (entry-level digital twin simulation & mission ops package for single satellite mission). | **14-day free trial** upon demo approval (limited to 1 simulated satellite model, virtual hardware-in-the-loop testbed, and up to 2 team seats). |
| **[Kubos](https://www.kubos.com/)** | Cloud-native satellite mission operations platform (Major Tom) and open spacecraft ground/flight software infrastructure. | **~$40 Million** (Valuation - Xplore) | From **$2,500/month** (~$30,000/year per active spacecraft for Major Tom cloud mission operations). | **30-day sandbox trial** (full access to Major Tom web UI and API connected to 1 simulated satellite telemetry feed). |
| **[COMSAT](https://comsat.com/)** | Commercial satellite communications, specialized teleport facilities, high-resiliency RF ground infrastructure, and mission connectivity gateways. | **~$40 Million** (Valuation) / ~$25M Annual Revenue | From **$2,000/month** (standard teleport link connectivity and base gateway channel package). | **14-day technical link evaluation trial** (includes 1 customized mission link budget analysis and virtual teleport interface simulation). |
| **[AIKO](https://aikospace.com/)** | AI-driven autonomous space mission operations, telemetry anomaly detection, and onboard autonomy software (orbital_OLIVER, AI-eXpress). | **~$25 Million** (Valuation) / ~$6M+ Total Funding | From **€35,000/year** (AI-assisted ground telemetry processing and autonomous operations software package per satellite). | **30-day proof-of-concept trial** upon technical evaluation agreement (limited to 1 virtualized satellite telemetry stream and offline anomaly test datasets). |

---

## 💻 Open-Source GitHub Projects

*Each subsection below is sorted descending by GitHub Star count.*

### 🎮 Mission Control & Telemetry / Telecommand Platforms

* **[Open MCT](https://github.com/nasa/openmct)** [![GitHub stars](https://img.shields.io/github/stars/nasa/openmct?style=social&color=white)](https://github.com/nasa/openmct/stargazers)
  NASA-developed open-source web-based mission control framework for telemetry visualization, operational planning, data analysis, and multi-mission spacecraft operations.
* **[OpenC3 COSMOS](https://github.com/OpenC3/cosmos)** [![GitHub stars](https://img.shields.io/github/stars/OpenC3/cosmos?style=social&color=white)](https://github.com/OpenC3/cosmos/stargazers)
  Command, control, and communications (C3) system supporting real-time telemetry displays, command scripting, packet logging, automated procedure execution, and ground station interfacing.
* **[Yamcs](https://github.com/yamcs/yamcs)** [![GitHub stars](https://img.shields.io/github/stars/yamcs/yamcs?style=social&color=white)](https://github.com/yamcs/yamcs/stargazers)
  Industrial-grade open-source mission control backend providing high-throughput telemetry processing, commanding, archiving, CCSDS protocol decoders, and REST/WebSocket APIs.
* **[COSMOS (HSFL)](https://github.com/hsfl/cosmos)** [![GitHub stars](https://img.shields.io/github/stars/hsfl/cosmos?style=social&color=white)](https://github.com/hsfl/cosmos/stargazers)
  Hawaii Space Flight Laboratory open-source mission operations system designed for CubeSats, satellite constellations, embedded flight computers, and distributed ground stations.
* **[Yamcs QuickStart](https://github.com/yamcs/quickstart)** [![GitHub stars](https://img.shields.io/github/stars/yamcs/quickstart?style=social&color=white)](https://github.com/yamcs/quickstart/stargazers)
  Reference template and quickstart environment for deploying a complete Yamcs mission control server with simulated spacecraft telemetry in Docker.

---

### 🚀 NASA Flight Software & Mission Infrastructure

* **[NASA F Prime](https://github.com/nasa/fprime)** [![GitHub stars](https://img.shields.io/github/stars/nasa/fprime?style=social&color=white)](https://github.com/nasa/fprime/stargazers)
  Component-driven flight software framework developed at NASA JPL, tailored for smallsats, CubeSats, robotic instruments, and embedded spacecraft systems.
* **[NASA core Flight System (cFS)](https://github.com/nasa/cFS)** [![GitHub stars](https://img.shields.io/github/stars/nasa/cFS?style=social&color=white)](https://github.com/nasa/cFS/stargazers)
  NASA's flight-proven, reusable flight software architecture and application framework used on dozens of historic NASA missions.
* **[NASA NOS3](https://github.com/nasa/nos3)** [![GitHub stars](https://img.shields.io/github/stars/nasa/nos3?style=social&color=white)](https://github.com/nasa/nos3/stargazers)
  NASA Operational Simulator for Small Satellites providing an end-to-end virtualized spacecraft environment for software development, verification, FlatSat testing, and operator training.
* **[OpenSatKit](https://github.com/OpenSatKit/OpenSatKit)** [![GitHub stars](https://img.shields.io/github/stars/OpenSatKit/OpenSatKit?style=social&color=white)](https://github.com/OpenSatKit/OpenSatKit/stargazers)
  Integrated open-source spacecraft development and training suite combining NASA cFS, COSMOS ground control software, and NASA 42 dynamics simulator.

---

### 🪐 Spacecraft Simulation & Digital Twin Platforms

* **[Basilisk](https://github.com/AVSLab/basilisk)** [![GitHub stars](https://img.shields.io/github/stars/AVSLab/basilisk?style=social&color=white)](https://github.com/AVSLab/basilisk/stargazers)
  High-performance modular astrodynamics and spacecraft simulation framework in C/C++ and Python for complex Guidance, Navigation, and Control (GNC) design.
* **[NASA 42](https://github.com/ericstoneking/42)** [![GitHub stars](https://img.shields.io/github/stars/ericstoneking/42?style=social&color=white)](https://github.com/ericstoneking/42/stargazers)
  Comprehensive spacecraft attitude and orbital dynamics simulation tool capable of modeling multi-body spacecraft, constellation orbits, and sensory environments.
* **[NASA Trick](https://github.com/nasa/trick)** [![GitHub stars](https://img.shields.io/github/stars/nasa/trick?style=social&color=white)](https://github.com/nasa/trick/stargazers)
  Generic simulation environment developed at NASA Johnson Space Center for building high-fidelity physics models, hardware-in-the-loop (HIL) simulators, and vehicle testbeds.
* **[ESA Hermes](https://github.com/esa/hermes)** [![GitHub stars](https://img.shields.io/github/stars/esa/hermes?style=social&color=white)](https://github.com/esa/hermes/stargazers)
  European Space Agency open telemetry and telecommand simulation testbed for validating ground segment infrastructure against realistic spacecraft protocol streams.

---

### 🌍 Flight Dynamics & Astrodynamics Libraries

* **[Astropy](https://github.com/astropy/astropy)** [![GitHub stars](https://img.shields.io/github/stars/astropy/astropy?style=social&color=white)](https://github.com/astropy/astropy/stargazers)
  Foundational Python library providing celestial coordinates, high-precision time transformations, physical units, and astronomical algorithms used across space science software.
* **[poliastro](https://github.com/poliastro/poliastro)** [![GitHub stars](https://img.shields.io/github/stars/poliastro/poliastro?style=social&color=white)](https://github.com/poliastro/poliastro/stargazers)
  Pure Python library for interactive astrodynamics and orbital mechanics, supporting Keplerian orbits, interplanetary transfers, perturbation modeling, and 3D visualization.
* **[Orekit](https://github.com/CS-SI/Orekit)** [![GitHub stars](https://img.shields.io/github/stars/CS-SI/Orekit?style=social&color=white)](https://github.com/CS-SI/Orekit/stargazers)
  Comprehensive low-level space flight dynamics library written in Java, providing high-precision orbit determination, numerical propagation, maneuver planning, and attitude modeling.
* **[SpiceyPy](https://github.com/AndrewAnnex/SpiceyPy)** [![GitHub stars](https://img.shields.io/github/stars/AndrewAnnex/SpiceyPy?style=social&color=white)](https://github.com/AndrewAnnex/SpiceyPy/stargazers)
  Python wrapper for NASA NAIF SPICE Toolkit, enabling geometric, ephemeris, coordinate frame, and trajectory calculations for spacecraft and planetary bodies.
* **[GMAT](https://github.com/GMAT/GMAT)** [![GitHub stars](https://img.shields.io/github/stars/GMAT/GMAT?style=social&color=white)](https://github.com/GMAT/GMAT/stargazers)
  NASA's General Mission Analysis Tool, an enterprise-grade flight dynamics system for trajectory optimization, orbital propagation, station keeping, and deep space navigation.
* **[Open Space Toolkit](https://github.com/open-space-collective/open-space-toolkit)** [![GitHub stars](https://img.shields.io/github/stars/open-space-collective/open-space-toolkit?style=social&color=white)](https://github.com/open-space-collective/open-space-toolkit/stargazers)
  High-performance C++ and Python space engineering toolkit covering astrodynamics, satellite access computation, physics modeling, and coordinate conversions.
* **[Tudat / TudatPy](https://github.com/tudat-team/tudatpy)** [![GitHub stars](https://img.shields.io/github/stars/tudat-team/tudatpy?style=social&color=white)](https://github.com/tudat-team/tudatpy/stargazers)
  Astrodynamics and aerospace simulation toolbox in C++ and Python developed by TU Delft, optimized for trajectory propagation, state estimation, and mission analysis.
* **[Nyx Space](https://github.com/nyx-space/nyx)** [![GitHub stars](https://img.shields.io/github/stars/nyx-space/nyx?style=social&color=white)](https://github.com/nyx-space/nyx/stargazers)
  High-performance, memory-safe astrodynamics toolkit and orbit determination engine written in pure Rust.

---

### 📡 Ground Station Software, SDR & Communications

* **[GNU Radio](https://github.com/gnuradio/gnuradio)** [![GitHub stars](https://img.shields.io/github/stars/gnuradio/gnuradio?style=social&color=white)](https://github.com/gnuradio/gnuradio/stargazers)
  Standard software development toolkit providing signal processing blocks to implement software-defined radios for satellite communications and ground stations.
* **[GPredict](https://github.com/csete/gpredict)** [![GitHub stars](https://img.shields.io/github/stars/csete/gpredict?style=social&color=white)](https://github.com/csete/gpredict/stargazers)
  Real-time satellite tracking and orbit prediction application supporting Doppler correction, antenna rotator control, and live ground station footprints.
* **[gr-satellites](https://github.com/daniestevez/gr-satellites)** [![GitHub stars](https://img.shields.io/github/stars/daniestevez/gr-satellites?style=social&color=white)](https://github.com/daniestevez/gr-satellites/stargazers)
  GNU Radio telemetry decoder and demodulator package supporting dozens of amateur, scientific, CubeSat, and deep-space satellite telemetry protocols.
* **[Hamlib](https://github.com/Hamlib/Hamlib)** [![GitHub stars](https://img.shields.io/github/stars/Hamlib/Hamlib?style=social&color=white)](https://github.com/Hamlib/Hamlib/stargazers)
  Standard cross-platform library providing a unified API for controlling radio transceivers, antenna rotators, and ground station RF tracking hardware.
* **[Look4Sat](https://github.com/rt-bishop/Look4Sat)** [![GitHub stars](https://img.shields.io/github/stars/rt-bishop/Look4Sat?style=social&color=white)](https://github.com/rt-bishop/Look4Sat/stargazers)
  Lightweight satellite pass predictor and tracker application for mobile and embedded platforms.
* **[SatNOGS Client](https://github.com/satnogs/satnogs-client)** [![GitHub stars](https://img.shields.io/github/stars/satnogs/satnogs-client?style=social&color=white)](https://github.com/satnogs/satnogs-client/stargazers)
  Open-source client software powering autonomous ground stations within the global Libre Space Foundation SatNOGS network.
* **[SatNOGS Network](https://github.com/satnogs/satnogs-network)** [![GitHub stars](https://img.shields.io/github/stars/satnogs/satnogs-network?style=social&color=white)](https://github.com/satnogs/satnogs-network/stargazers)
  Distributed web platform for scheduling, observing, and coordinating crowd-sourced satellite ground station passes worldwide.
* **[SatNOGS DB](https://github.com/satnogs/satnogs-db)** [![GitHub stars](https://img.shields.io/github/stars/satnogs/satnogs-db?style=social&color=white)](https://github.com/satnogs/satnogs-db/stargazers)
  Crowdsourced, open-access database of satellite communication frequencies, transmitter information, and TLEs.

---

### 📦 CCSDS Protocols & Packet Processing

* **[OpenC3 COSMOS CFDP](https://github.com/OpenC3/openc3-cosmos-cfdp)** [![GitHub stars](https://img.shields.io/github/stars/OpenC3/openc3-cosmos-cfdp?style=social&color=white)](https://github.com/OpenC3/openc3-cosmos-cfdp/stargazers)
  CCSDS File Delivery Protocol (CFDP) implementation for reliable, store-and-forward space-to-ground and ground-to-space file transfers.
* **[gr-ccsds](https://gitlab.com/librespacefoundation/gr-ccsds)**
  Open-source GNU Radio out-of-tree module for CCSDS packetization, Reed-Solomon encoding/decoding, and channel synchronization.
* **[ESA DICE](https://github.com/esa/DICE)** [![GitHub stars](https://img.shields.io/github/stars/esa/DICE?style=social&color=white)](https://github.com/esa/DICE/stargazers)
  European Space Agency Disruption Tolerant Networking (DTN) and CCSDS packet evaluation environment for interplanetary networks.

---

### 📅 Mission Planning, Scheduling & Observation Tools

* **[pyorbital](https://github.com/pytroll/pyorbital)** [![GitHub stars](https://img.shields.io/github/stars/pytroll/pyorbital?style=social&color=white)](https://github.com/pytroll/pyorbital/stargazers)
  PyTroll Python library for computing satellite orbital parameters, pass overflight schedules, sensor view geometries, and ground station visibility angles.
* **[SatelliteTracker](https://github.com/aerospaceresearch/satellitetracker)** [![GitHub stars](https://img.shields.io/github/stars/aerospaceresearch/satellitetracker?style=social&color=white)](https://github.com/aerospaceresearch/satellitetracker/stargazers)
  Automated satellite contact tracking and dish steering tool for ground station operations.

---

### 🛰️ Space Situational Awareness & Orbit Propagation

* **[Skyfield](https://github.com/skyfielders/python-skyfield)** [![GitHub stars](https://img.shields.io/github/stars/skyfielders/python-skyfield?style=social&color=white)](https://github.com/skyfielders/python-skyfield/stargazers)
  Elegant astronomy and Earth-satellite position computation library in Python using high-precision JPL ephemerides and SGP4 propagation.
* **[python-sgp4](https://github.com/brandon-rhodes/python-sgp4)** [![GitHub stars](https://img.shields.io/github/stars/brandon-rhodes/python-sgp4?style=social&color=white)](https://github.com/brandon-rhodes/python-sgp4/stargazers)
  Standard, ultra-fast Python and C++ implementation of the simplified perturbations orbit propagator (SGP4/SDP4) for TLE tracking.
* **[CelesTrak GP Data](https://celestrak.org/)**
  Widely utilized public space-domain awareness portal providing real-time General Perturbations (GP) orbital data, space debris catalogs, and conjunction alerts.

---

### 📊 Telemetry Visualization & Operational Dashboards

* **[Grafana](https://github.com/grafana/grafana)** [![GitHub stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers)
  Multi-platform analytics and interactive observability dashboard framework widely used in mission operations centers for real-time telemetry charting.
* **[Apache Superset](https://github.com/apache/superset)** [![GitHub stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers)
  Enterprise-grade data exploration and visualization platform ideal for mission reporting, post-pass analytics, and satellite subsystem historical health trends.
* **[Metabase](https://github.com/metabase/metabase)** [![GitHub stars](https://img.shields.io/github/stars/metabase/metabase?style=social&color=white)](https://github.com/metabase/metabase/stargazers)
  Business intelligence and database exploration UI suitable for querying archived telemetry datasets and pass communication logs.
* **[OpenSearch Dashboards](https://github.com/opensearch-project/OpenSearch-Dashboards)** [![GitHub stars](https://img.shields.io/github/stars/opensearch-project/OpenSearch-Dashboards?style=social&color=white)](https://github.com/opensearch-project/OpenSearch-Dashboards/stargazers)
  Observability and log search interface for filtering high-volume spacecraft event logs, anomaly alerts, and command execution traces.
* **[PyTplot](https://github.com/MAVENSDC/pytplot)** [![GitHub stars](https://img.shields.io/github/stars/MAVENSDC/pytplot?style=social&color=white)](https://github.com/MAVENSDC/pytplot/stargazers)
  NASA MAVEN and space science mission time-series telemetry analysis and visualization library.

---

### ⚙️ Workflow Automation & Event Orchestration

* **[n8n](https://github.com/n8n-io/n8n)** [![GitHub stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)
  Fair-code workflow automation tool for wiring together ground station scheduling APIs, telemetry alert channels (Discord, Slack, SMS), and operational ticketing systems.
* **[Apache Airflow](https://github.com/apache/airflow)** [![GitHub stars](https://img.shields.io/github/stars/apache/airflow?style=social&color=white)](https://github.com/apache/airflow/stargazers)
  Programmatic workflow orchestration platform for scheduling batch payload data processing, orbit determination routines, and mission report generation.
* **[Node-RED](https://github.com/node-red/node-red)** [![GitHub stars](https://img.shields.io/github/stars/node-red/node-red?style=social&color=white)](https://github.com/node-red/node-red/stargazers)
  Low-code visual event-driven flow engine for connecting IoT hardware, antenna motor controllers, and ground station telemetry ingestion nodes.
* **[Temporal](https://github.com/temporalio/temporal)** [![GitHub stars](https://img.shields.io/github/stars/temporalio/temporal?style=social&color=white)](https://github.com/temporalio/temporal/stargazers)
  Durable, distributed execution engine for stateful, mission-critical operations workflows (e.g. multi-step spacecraft commissioning, LEOP sequences, safe-mode recoveries).
* **[Camunda](https://github.com/camunda/camunda)** [![GitHub stars](https://img.shields.io/github/stars/camunda/camunda?style=social&color=white)](https://github.com/camunda/camunda/stargazers)
  BPMN standard workflow orchestration platform for formalizing operator checklists, mission sign-offs, and critical commanding approvals.

---

### 📬 High-Throughput Messaging & Telemetry Pipelines

* **[Apache Kafka](https://github.com/apache/kafka)** [![GitHub stars](https://img.shields.io/github/stars/apache/kafka?style=social&color=white)](https://github.com/apache/kafka/stargazers)
  High-throughput distributed event streaming platform for ingesting raw downlinked telemetry packets and multiplexing streams across processing pipelines.
* **[NATS](https://github.com/nats-io/nats-server)** [![GitHub stars](https://img.shields.io/github/stars/nats-io/nats-server?style=social&color=white)](https://github.com/nats-io/nats-server/stargazers)
  Ultra-lightweight, high-performance messaging system ideal for distributed ground station networks, edge microservices, and live telemetry feeds.
* **[Apache Pulsar](https://github.com/apache/pulsar)** [![GitHub stars](https://img.shields.io/github/stars/apache/pulsar?style=social&color=white)](https://github.com/apache/pulsar/stargazers)
  Multi-tenant, distributed pub-sub messaging and streaming platform designed for geo-replicated mission control architectures.
* **[Eclipse Mosquitto](https://github.com/eclipse-mosquitto/mosquitto)** [![GitHub stars](https://img.shields.io/github/stars/eclipse-mosquitto/mosquitto?style=social&color=white)](https://github.com/eclipse-mosquitto/mosquitto/stargazers)
  Lightweight MQTT broker for IoT telemetry collection, simulation testbeds, and FlatSat sensor buses.

---

### 🗄️ Time-Series Databases for Space Telemetry

* **[PostgreSQL](https://github.com/postgres/postgres)** [![GitHub stars](https://img.shields.io/github/stars/postgres/postgres?style=social&color=white)](https://github.com/postgres/postgres/stargazers)
  Rock-solid relational database engine for mission metadata, command logs, operator audits, orbit elements, and pass records.
* **[ClickHouse](https://github.com/ClickHouse/ClickHouse)** [![GitHub stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)
  Ultra-fast columnar analytical database optimized for real-time querying across billions of historical spacecraft telemetry samples.
* **[InfluxDB](https://github.com/influxdata/influxdb)** [![GitHub stars](https://img.shields.io/github/stars/influxdata/influxdb?style=social&color=white)](https://github.com/influxdata/influxdb/stargazers)
  Dedicated time-series database engineered for high write loads, telemetry parameter monitoring, and sensor time series.
* **[TimescaleDB](https://github.com/timescale/timescaledb)** [![GitHub stars](https://img.shields.io/github/stars/timescale/timescaledb?style=social&color=white)](https://github.com/timescale/timescaledb/stargazers)
  PostgreSQL extension optimized for time-series telemetry data with native SQL support and automated data partitioning.
* **[OpenSearch](https://github.com/opensearch-project/OpenSearch)** [![GitHub stars](https://img.shields.io/github/stars/opensearch-project/OpenSearch?style=social&color=white)](https://github.com/opensearch-project/OpenSearch/stargazers)
  Distributed search engine for indexing spacecraft event logs, flight software stack traces, and ground station connection diagnostic messages.

---

### 🤖 AI & Autonomous Spacecraft Operations

* **[Ollama](https://github.com/ollama/ollama)** [![GitHub stars](https://img.shields.io/github/stars/ollama/ollama?style=social&color=white)](https://github.com/ollama/ollama/stargazers)
  Run large language models locally on mission control workstations to enable secure, air-gapped mission operations assistants.
* **[LangChain](https://github.com/langchain-ai/langchain)** [![GitHub stars](https://img.shields.io/github/stars/langchain-ai/langchain?style=social&color=white)](https://github.com/langchain-ai/langchain/stargazers)
  Framework for developing AI agents capable of querying telemetry databases, searching space system manuals, and drafting operational reports.
* **[Dify](https://github.com/langgenius/dify)** [![GitHub stars](https://img.shields.io/github/stars/langgenius/dify?style=social&color=white)](https://github.com/langgenius/dify/stargazers)
  Visual LLM application development platform for creating AI-powered mission documentation assistants and troubleshooting bots.
* **[LlamaIndex](https://github.com/run-llama/llama_index)** [![GitHub stars](https://img.shields.io/github/stars/run-llama/llama_index?style=social&color=white)](https://github.com/run-llama/llama_index/stargazers)
  Data framework for connecting private aerospace engineering documentation and telemetry logs with LLMs for RAG-based anomaly analysis.
* **[RAGFlow](https://github.com/infiniflow/ragflow)** [![GitHub stars](https://img.shields.io/github/stars/ragflow/ragflow?style=social&color=white)](https://github.com/ragflow/ragflow/stargazers)
  Deep document understanding RAG engine tailored for complex aerospace standards, user manuals, and contingency flight rules.

---

### 🔐 Security, IAM & Policy Infrastructure

* **[Keycloak](https://github.com/keycloak/keycloak)** [![GitHub stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers)
  Enterprise identity and access management solution providing SSO, multi-factor authentication (MFA), and RBAC for mission control centers.
* **[Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa)** [![GitHub stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers)
  Declarative policy engine for enforcing commanding permissions, dual-custody authorization, and ground network security rules.
* **[Authentik](https://github.com/goauthentik/authentik)** [![GitHub stars](https://img.shields.io/github/stars/goauthentik/authentik?style=social&color=white)](https://github.com/goauthentik/authentik/stargazers)
  Flexible open-source identity provider suitable for authenticating operators across ground station endpoints and internal dashboards.
* **[Authelia](https://github.com/authelia/authelia)** [![GitHub stars](https://img.shields.io/github/stars/authelia/authelia?style=social&color=white)](https://github.com/authelia/authelia/stargazers)
  Lightweight authentication and authorization server for securing mission control web interfaces and telemetry APIs behind reverse proxies.

---

## 🏗️ Recommended Architecture & Stack

A production-grade, fully self-hosted open-source Space Mission Operations Center can be constructed by integrating best-of-breed components:

```
                      ┌───────────────────────────────────────────────┐
                      │             OPERATOR INTERFACES               │
                      │       Open MCT  /  Grafana Dashboards        │
                      └───────────────────────▲───────────────────────┘
                                              │ (REST / WebSockets)
                      ┌───────────────────────┴───────────────────────┐
                      │          MISSION CONTROL BACKEND              │
                      │            Yamcs  /  OpenC3 COSMOS            │
                      └───────────▲───────────────────────▲───────────┘
                                  │                       │
         ┌────────────────────────┴─────────┐   ┌─────────┴────────────────────────┐
         │       FLIGHT DYNAMICS (FDS)      │   │    AUTOMATION & ORCHESTRATION    │
         │   Orekit / GMAT / OST / Tudat    │   │      n8n  /  Temporal Engine     │
         └──────────────────────────────────┘   └──────────────────────────────────┘
                                  │                       │
                      ┌───────────▼───────────────────────▼───────────┐
                      │          EVENT STREAMING & STORAGE            │
                      │  NATS / Kafka  │  TimescaleDB / ClickHouse    │
                      └───────────────────────▲───────────────────────┘
                                              │ (CCSDS Frames / Packets)
                      ┌───────────────────────┴───────────────────────┐
                      │       GROUND SEGMENT & SDR RECEIVERS          │
                      │    SatNOGS Network  /  GNU Radio  /  Hamlib   │
                      └───────────────────────▲───────────────────────┘
                                              │ (RF Space Link)
                      ┌───────────────────────┴───────────────────────┐
                      │          SPACECRAFT / DIGITAL TWIN            │
                      │  NASA cFS / F Prime  │  NOS3 / 42 / Basilisk  │
                      └───────────────────────────────────────────────┘
```

---

## 🗺️ Space Mission Operations Data Model

A comprehensive space mission operations software suite typically encompasses:

* **🚀 Spacecraft & Asset**: Spacecraft, Satellite Constellation, Bus Subsystems, Payloads, Instruments, Transponders.
* **📡 Ground Stations & Links**: Ground Station Locations, Antennas, Passes, Contact Windows, Uplink/Downlink Frequencies, Link Budgets.
* **📟 Telemetry & Commanding**: Telemetry Packets, Decommutated Parameters, Calibration Curves, Command Sequences, Telecommands, Alarms, Limit Checking.
* **🪐 Flight Dynamics**: Two-Line Element sets (TLEs), Orbit Propagation, Orbit Determination (OD), Delta-V Maneuvers, Conjunction Warnings, Solar/Lunar Access Windows.
* **📋 Operations & Procedures**: Flight Rules, Standard Operating Procedures (SOPs), Automated Checklists, Work Orders, Anomaly Reports, Operator Audit Logs.

---

## 🔄 Lifecycle & Mission Workflows

### 🛰️ Telemetry Flow
```mermaid
flowchart TD
    A[🛰️ Spacecraft Subsystems] --> B[💻 Onboard Flight Software cFS / F Prime]
    B --> C[📦 CCSDS Packet Generation]
    C --> D[📡 RF Downlink Transmission]
    D --> E[🌐 Ground Station Receiver SDR]
    E --> F[⚙️ Demodulator & Decoder GNU Radio / SatNOGS]
    F --> G[🚀 Mission Control Backend Yamcs / COSMOS]
    G --> H[🗄️ Time-Series Archive TimescaleDB / ClickHouse]
    G --> I[📊 Real-Time Operator UI Open MCT / Grafana]
    G --> J[🚨 Limit Monitor & Anomaly Alert]
```

### 🎮 Telecommand Flow
```mermaid
flowchart TD
    A[👨‍🚀 Mission Operator / Flight Director] --> B[🖥️ Mission Control Interface Open MCT]
    B --> C[🛡️ Command Validation & Dual-Auth Policy OPA]
    C --> D{Authorized?}
    D -->|❌ No| E[⛔ Reject & Log Incident]
    D -->|✅ Yes| F[📋 Encrypted Command Queue]
    F --> G[📡 Ground Station Uplink Window]
    G --> H[🛰️ Spacecraft Reception]
    H --> I[⚙️ Onboard Execution & Telemetry Acknowledgment]
```

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Space-Mission-Operations&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Space-Mission-Operations&type=date&legend=top-left)

---

## 🤝 How to Contribute

1. 🍴 **Fork the repository**.
2. 🌿 Create a new feature branch (`git checkout -b feature/new-mission-tool`).
3. 📝 Add your project to the appropriate section in alphabetical or categorized order.
4. ⭐ Include: name, repository link, star badge, and a concise 1–2 sentence description.
5. 💬 Submit a Pull Request describing your additions.

---

## 📜 Disclaimer

* This repository is a **community-curated list** provided for educational and engineering reference.
* Spacecraft command and control are mission-critical, high-consequence operations. All flight software, command sequences, and orbital mechanics calculations must undergo rigorous formal verification before production deployment.
* Commercial trademarks, logos, and product names referenced herein remain the property of their respective owners.

---

<p align="center">
  <b>Built for satellite operators, flight dynamics engineers, CubeSat builders &amp; mission controllers worldwide. 🛰️✨</b>
</p>
