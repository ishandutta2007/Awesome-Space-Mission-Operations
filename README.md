# Awesome-Space-Mission-Operations

## Top Space Mission Operations Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**
*Focused on Spacecraft Mission Control, Ground Segment Operations, Telemetry, Telecommand, Flight Dynamics, Satellite Constellations, Ground Stations & Mission Automation*
**Last updated: August 2026**

This repository tracks notable **SaaS/hosted platforms** and **open-source projects** for **Space Mission Operations**. These tools support spacecraft and satellite operators throughout mission planning, launch preparation, commissioning, routine operations, telemetry monitoring, telecommand, flight dynamics, ground-station coordination, anomaly response, automation and constellation management.

**Examples** include Antaris, GMV COSMOS, Orbit Logic, Kratos, Open Cosmos, Leaf Space, Exotrail, Slingshot Aerospace, Ansys STK and AIKO.

**Open-source emphasis**: This section is heavily expanded with major open-source mission-control frameworks, spacecraft simulators, ground-segment systems, telemetry and telecommand platforms, astrodynamics libraries, satellite ground-station software and mission-operations infrastructure.

The open-source ecosystem for space operations is particularly strong. While commercial platforms often provide integrated mission-control services and managed ground infrastructure, open-source projects such as **Yamcs**, **Open MCT**, **OpenC3 COSMOS**, **COSMOS**, **NASA NOS3**, **OpenSatKit**, **F Prime**, **NASA cFS**, **Basilisk**, **Orekit**, **GMAT**, **SatNOGS** and **Open Space Toolkit** can be combined to build highly capable self-hosted mission operations systems.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites or GitHub repositories.

## Table of Contents

* [SaaS/Hosted Platforms](#saashosted-platforms)
* [Open-Source GitHub Projects](#open-source-github-projects)
* [Additional Strong Open-Source Options](#additional-strong-open-source-options)
* [Frameworks for Building Custom Space Mission Operations Systems](#frameworks-for-building-custom-space-mission-operations-systems)
* [How to Contribute](#how-to-contribute)
* [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

| Platform | Overview | Pricing (Starting Tier) | Free Tier Limits / Free Trial |
| :--- | :--- | :--- | :--- |
| **[Antaris](https://antaris.space/)** | Cloud-based software platform for satellite design, TrueTwin™ digital twin simulation, SatOS™ flight software, and spacecraft lifecycle operations. | From **$5,000/month** (entry-level digital twin simulation & mission ops package for single satellite mission). | **14-day free trial** upon demo approval (limited to 1 simulated satellite model, virtual hardware-in-the-loop testbed, and up to 2 team seats). |
| **[GMV COSMOS](https://www.gmv.com/)** | Mission-control and ground-segment software ecosystem (hifly®, FocusSuite®) supporting spacecraft monitoring, commanding, automation, and flight dynamics. | From **€40,000/year** (single-spacecraft ground segment & TT&C control station license). | **30-day evaluation trial** on request for qualified aerospace operators (full base module access for 1 simulated satellite configuration). |
| **[Orbit Logic](https://www.orbitlogic.com/)** | Mission planning, contact planning, and operational scheduling software (STK Scheduler, Order Logic, SpyMeSat mobile imagery tasking). | From **$9.99/image** for archived satellite imagery ($375/task for new tasking on SpyMeSat); STK Scheduler add-on from **$6,500/year** per seat. | **Free Forever plan** on SpyMeSat mobile app (free real-time satellite overflight tracking & pass notifications); **14-day evaluation trial** for STK Scheduler (1 full-feature evaluation seat). |
| **[Kratos Defense & Security Solutions](https://www.kratosdefense.com/)** | Virtualized satellite ground systems, space-domain awareness, and software-defined mission solutions (OpenSpace Platform, quantumCMD, EPOCH IPS). | From **$50,000/year** (entry-level quantumCMD software package and virtual modem/baseband processing license). | **30-day proof-of-concept trial** upon enterprise qualification (access limited to 1 simulated satellite RF link and virtual modem sandbox). |
| **[Open Cosmos](https://open-cosmos.com/)** | End-to-end satellite mission services, Earth observation marketplace (DataCosmos), and orbital mission management (OpenOrbit). | From **€250/month** per user seat for DataCosmos analytics access; OpenOrbit mission services from **£500,000** for end-to-end mission design/management. | **14-day free trial** on DataCosmos (up to 5 satellite data archive queries and preview-resolution sample downloads) + free initial mission feasibility assessment. |
| **[Leaf Space](https://leaf.space/)** | Ground Segment as a Service (GSaaS) offering distributed ground-station network access (Leaf Line shared network and Leaf Key dedicated dishes). | From **$3.00/minute** (pay-as-you-go antenna tracking time with no minimum monthly commitment on Leaf Line UHF/S/X-band). | **14-day sandbox trial** (includes full scheduling API testbed access and 1 complimentary test RF compatibility pass up to 15 minutes). |
| **[Exotrail](https://www.exotrail.com/)** | Space mobility, mission design (ExoOPS™ - Mission), and constellation operations software (ExoOPS™ - Operations). | From **€12,000/year** (~€1,000/month billed annually per user seat for ExoOPS™ Mission design module). | **14-day full-featured free trial** following technical demo (limited to 1 user seat and up to 2 orbital simulation projects). |
| **[Slingshot Aerospace](https://slingshotaerospace.com/)** | Space situational awareness, orbital intelligence, and satellite collision avoidance coordination (Slingshot Beacon, Slingshot Vantage). | From **$0** (Slingshot Beacon standard tier); enterprise SSA analytics (Slingshot Vantage) starting at **$25,000/year**. | **Free Forever plan** on Slingshot Beacon for verified satellite operators (unlimited conjunction notifications, bilateral operator messaging, and orbital data sharing for registered spacecraft). |
| **[Ansys STK](https://www.ansys.com/products/missions/ansys-stk)** | Space mission analysis, orbit propagation, astrodynamics, RF link analysis, and satellite communications visualization platform. | From **$4,500/year** (commercial annual subscription per named user seat for STK Pro; perpetual licenses from ~$12,000). | **Free Forever plan** (STK Free basic tier with core 2D/3D orbit propagation and access calculations); **14-day free trial** for STK Pro (full access to all non-ITAR advanced modules). |
| **[AIKO](https://aikospace.com/)** | AI-driven autonomous space mission operations, telemetry anomaly detection, and onboard autonomy software (orbital_OLIVER, AI-eXpress). | From **€35,000/year** (AI-assisted ground telemetry processing and autonomous operations software package per satellite). | **30-day proof-of-concept trial** upon technical evaluation agreement (limited to 1 virtualized satellite telemetry stream and offline anomaly test datasets). |
| **[Kubos](https://www.kubos.com/)** | Cloud-native satellite mission operations software (Major Tom) and spacecraft ground/flight integration infrastructure. | From **$2,500/month** (~$30,000/year per active spacecraft for Major Tom cloud mission operations). | **30-day sandbox trial** (full access to Major Tom web UI and API connected to 1 simulated satellite telemetry feed). |
| **[RHEA Group](https://www.rheagroup.com/)** | Space systems engineering, operational procedure management (MOIS), and concurrent design infrastructure (CDP4-COMET). | From **€6,000/year** (CDP4-COMET small team server license; MOIS operational procedure software from **€40,000/year** per control center). | **30-day evaluation trial** on request (limited to 2 concurrent engineering user seats and 1 mission design workspace). |
| **[Spacebel](https://www.spacebel.com/)** | Turnkey ground segment infrastructure, mission control software, and satellite simulation testbenches. | From **€30,000/year** (ground segment software modules and testbench simulator license per mission). | **30-day testbed evaluation license** upon partner qualification (limited to 1 simulated spacecraft interface and test telemetry pipeline). |
| **[SSC Space](https://sscspace.com/)** | Swedish Space Corporation global ground network services (SSC Infinity), telemetry tracking, and satellite operations. | From **$250 per satellite pass** (or ~$18/minute for standard S/X-band pass tracking on the global antenna network). | **14-day evaluation trial** on SSC Infinity portal/API (includes pass schedule simulation and 1 complimentary test calibration pass). |
| **[KSAT](https://www.ksat.no/)** | Global ground station network and data services for smallsats and large constellations (KSATlite polar & mid-latitude network). | From **$180 per 10-minute pass** (~$18/minute pay-as-you-go rate for KSATlite S/X-band smallsat contacts). | **14-day API test access** (includes mission pass scheduling simulations and 1 pre-launch RF compatibility test session). |
| **[AWS Ground Station](https://aws.amazon.com/ground-station/)** | Fully managed cloud ground station service enabling direct downlink/uplink of satellite data to AWS cloud workloads. | From **$3.00/minute** (Narrowband On-Demand; Wideband On-Demand at **$10.00/minute**; reserved rates discounted to ~$1.50/min with 12-month commitment). | **30-day AWS Free Trial** ($200 credits on new accounts applicable to cloud resources) + AWS Free Tier (100 free test API configuration/metadata requests per month; antenna tracking billed at per-minute rates). |
| **[Microsoft Azure Orbital Ground Station](https://azure.microsoft.com/)** | Cloud-integrated satellite ground station as a service connecting space assets directly to Azure virtual networks. | From **$3.00/minute** (~$18.00 per standard 6-minute pass for contact scheduling and software-defined radio processing). | **30-day Azure Free Trial** with **$200 in free credits** (usable across Azure Orbital contact minutes and integrated Azure storage/compute resources). |
| **[RBC Signals](https://rbcsignals.com/)** | Global multi-frequency ground station network as a service (GSaaS) offering shared and dedicated antenna apertures. | From **$200 per 10-minute pass** (~$20/minute for UHF/S-band tracking; monthly multi-pass subscription bundles from **$1,500/month**). | **14-day API sandbox and portal access** (includes pass scheduling simulation and 1 complimentary RF compatibility testing pass). |
| **[Infostellar StellarStation](https://infostellar.net/)** | Cloud-based ground segment aggregation network and antenna sharing platform for satellite operators. | From **$2.70/minute** (pay-as-you-go UHF TT&C; subscription plan at **$3,000/month** for 40 minutes daily contact time). | **14-day sandbox trial** (full access to StellarStation web UI/API with up to 3 simulated passes for telemetry pipeline testing). |
| **[Atlas Space Operations](https://atlasground.com/)** | Automated cloud-based satellite communications and ground management software (Freedom Platform). | From **$1,500/month** (Freedom Platform base subscription) plus **$220 per pass** for shared antenna network access. | **14-day Freedom Platform demonstration access** (includes access to scheduling dashboard/API with simulated pass execution and telemetry feed emulation). |
| **[COMSAT](https://comsat.com/)** | Commercial satellite communications, teleport facilities, and mission connectivity infrastructure. | From **$2,000/month** (standard teleport link connectivity and base gateway channel package). | **14-day technical link evaluation trial** (includes 1 customized mission link budget analysis and virtual teleport interface simulation). |

## Open-Source GitHub Projects

### Mission Control & Telemetry / Telecommand Platforms

* **[Yamcs](https://github.com/yamcs/yamcs)**
  Mature open-source mission-control framework designed for spacecraft and other mission-critical systems. Supports telemetry processing, commanding, archiving, automation, CCSDS protocols and extensible mission-control applications.

* **[Open MCT](https://github.com/nasa/openmct)**
  NASA-developed open-source web-based mission-control framework for telemetry visualization, planning, analysis and operations of spacecraft and other telemetry-producing systems.

* **[OpenC3 COSMOS](https://github.com/OpenC3/cosmos)**
  Open-source command, control and communications platform supporting telemetry displays, graphing, command transmission, scripting, logging, playback and automated operations.

* **[COSMOS - Hawaii Space Flight Laboratory](https://github.com/hsfl/cosmos)**
  Open-source mission-operations ecosystem for distributed robotic systems, with strong support for CubeSats, satellite constellations, embedded flight software, ground stations and mission-control interfaces.

* **[NASA NOS3](https://github.com/nasa/nos3)**
  NASA Operational Simulator for Space Systems providing an open-source environment for spacecraft software development, integration, verification, simulation, operator training and mission operations.

* **[Yamcs QuickStart](https://github.com/yamcs/quickstart)**
  Open-source reference environment for building a basic Yamcs mission-control application around a simulated spacecraft.

* **[OpenC3 COSMOS CFDP](https://github.com/OpenC3/openc3-cosmos-cfdp)**
  Open-source CCSDS File Delivery Protocol implementation for mission operations requiring reliable spacecraft file transfer.

### NASA Open Spacecraft & Mission Operations Infrastructure

* **[NASA core Flight System - cFS](https://github.com/nasa/cFS)**
  NASA's open-source reusable flight-software framework providing a portable architecture for spacecraft and embedded mission systems.

* **[NASA F Prime](https://github.com/nasa/fprime)**
  Open-source flight-software framework for small spacecraft, CubeSats and embedded systems, with reusable components and strong testing infrastructure.

* **[OpenSatKit](https://github.com/OpenSatKit/OpenSatKit)**
  Open-source spacecraft development and training environment combining NASA cFS, COSMOS mission operations software and the NASA 42 spacecraft dynamics simulator.

* **[NASA 42](https://github.com/ericstoneking/42)**
  Open-source spacecraft simulation environment supporting attitude dynamics, orbit propagation and mission-system testing.

* **[NASA Core Flight System Apps](https://github.com/nasa/cFS)**
  Open-source ecosystem of reusable flight-software applications and components for command, telemetry, guidance and spacecraft operations.

* **[NOS3 Documentation](https://nos3.readthedocs.io/)**
  Open documentation and integration resources demonstrating the use of NOS3 with ground systems including Yamcs, COSMOS, F Prime and other mission software.

### Spacecraft Simulation & Digital Twin Platforms

* **[NASA NOS3](https://github.com/nasa/nos3)**
  One of the strongest open-source environments for building operational spacecraft simulators and digital-twin-style mission testing systems.

* **[Basilisk](https://github.com/AVSLab/basilisk)**
  Open-source astrodynamics and spacecraft simulation framework supporting guidance, navigation, control and mission analysis.

* **[NASA 42](https://github.com/ericstoneking/42)**
  High-fidelity open spacecraft dynamics simulator useful for mission operations training and software verification.

* **[NASA Trick](https://github.com/nasa/trick)**
  Open-source simulation environment supporting high-fidelity modeling, simulation and mission-system testing.

* **[Open Simulation Interface Projects](https://github.com/topics/spacecraft-simulation)**
  Community open-source projects for spacecraft simulation, hardware-in-the-loop testing and mission-operations environments.

### Flight Dynamics & Astrodynamics

* **[Orekit](https://github.com/CS-SI/Orekit)**
  Powerful open-source Java library for orbital mechanics, flight dynamics, orbit determination, propagation, event detection and spacecraft operations.

* **[GMAT](https://github.com/GMAT/GMAT)**
  NASA's General Mission Analysis Tool, an open-source platform for spacecraft trajectory design, optimization, mission analysis and orbit propagation.

* **[Open Space Toolkit](https://github.com/open-space-collective/open-space-toolkit)**
  Open-source collection of software libraries for space engineering, including orbit computation, access analysis, coordinate systems and mission analysis.

* **[poliastro](https://github.com/poliastro/poliastro)**
  Open-source Python library for astrodynamics and orbital mechanics, useful for mission design, analysis and educational applications.

* **[Tudat](https://github.com/tudat-team/tudat)**
  Open-source astrodynamics and aerospace simulation software supporting trajectory propagation, estimation and mission analysis.

* **[Nyx Space](https://github.com/nyx-space/nyx)**
  Open-source astrodynamics toolkit written in Rust for mission design, trajectory propagation and orbit determination.

* **[Astropy](https://github.com/astropy/astropy)**
  Major open-source Python astronomy ecosystem providing time systems, coordinates, units and scientific infrastructure useful in space mission software.

* **[SpiceyPy](https://github.com/AndrewAnnex/SpiceyPy)**
  Python interface for NASA's SPICE toolkit, enabling spacecraft geometry, ephemeris and mission-event calculations.

* **[NASA SPICE Toolkit](https://naif.jpl.nasa.gov/naif/)**
  Widely used mission geometry and ephemeris infrastructure supporting spacecraft trajectory and observation calculations.

### Ground Stations & Satellite Communications

* **[SatNOGS](https://github.com/satnogs)**
  Major open-source satellite ground-station ecosystem supporting distributed satellite observation, tracking and data collection.

* **[SatNOGS Network](https://network.satnogs.org/)**
  Open global network of community-operated satellite ground stations.

* **[SatNOGS Client](https://github.com/satnogs/satnogs-client)**
  Open-source client software used to operate satellite ground stations and execute scheduled observations.

* **[SatNOGS DB](https://github.com/satnogs/satnogs-db)**
  Open-source satellite database containing information used by ground-station and observation systems.

* **[SatNOGS Network](https://github.com/satnogs/satnogs-network)**
  Open-source software supporting distributed scheduling and operation of satellite ground stations.

* **[gr-satellites](https://github.com/daniestevez/gr-satellites)**
  Open-source GNU Radio toolkit for receiving and decoding telemetry from numerous satellite missions.

* **[gr-ccsds](https://gitlab.com/librespacefoundation/gr-ccsds)**
  Open-source GNU Radio components for CCSDS communication and satellite signal processing.

* **[GNU Radio](https://github.com/gnuradio/gnuradio)**
  Major open-source software-defined radio framework used for satellite communications, telemetry reception and ground-station signal processing.

* **[Hamlib](https://github.com/Hamlib/Hamlib)**
  Open-source hardware-control library useful for controlling radios, rotators and other ground-station equipment.

* **[GPredict](https://github.com/csete/gpredict)**
  Open-source real-time satellite tracking and ground-station prediction software.

* **[Look4Sat](https://github.com/rt-bishop/Look4Sat)**
  Open-source satellite tracking application supporting orbital visualization and pass prediction.

### CCSDS, Telemetry & Space Communications Infrastructure

* **[OpenC3 COSMOS](https://github.com/OpenC3/cosmos)**
  Provides open-source infrastructure for telemetry, command processing, operational scripting and spacecraft communications.

* **[Yamcs](https://github.com/yamcs/yamcs)**
  Supports major space standards and provides a strong foundation for CCSDS-compatible mission-control applications.

* **[XTCE Tools](https://github.com/search?q=XTCE+spacecraft+telemetry&type=repositories)**
  Community open-source tools and libraries for working with XML Telemetric and Command Exchange definitions.

* **[CCSDS Libraries](https://github.com/search?q=CCSDS+telemetry&type=repositories)**
  Community implementations and libraries supporting CCSDS telemetry, telecommand, packet and file-transfer standards.

* **[CCSDS File Delivery Tools](https://github.com/search?q=CFDP+CCSDS&type=repositories)**
  Open-source implementations and experiments related to the CCSDS File Delivery Protocol.

### Mission Planning & Scheduling

* **[Orekit](https://github.com/CS-SI/Orekit)**
  Provides core astrodynamics functionality that can be used for access analysis, visibility windows, events and mission scheduling.

* **[Open Space Toolkit](https://github.com/open-space-collective/open-space-toolkit)**
  Supports orbit propagation, access computation and mission geometry useful for operational planning.

* **[poliastro](https://github.com/poliastro/poliastro)**
  Useful for open-source orbital analysis and mission-planning prototypes.

* **[GMAT](https://github.com/GMAT/GMAT)**
  Provides mission-design and trajectory-analysis capabilities useful before and during spacecraft operations.

* **[Tudat](https://github.com/tudat-team/tudat)**
  Supports advanced trajectory and mission analysis.

### Space Situational Awareness & Orbit Tracking

* **[Orekit](https://github.com/CS-SI/Orekit)**
  Open-source foundation for orbit propagation, event analysis and conjunction-related calculations.

* **[CelesTrak GP Data](https://celestrak.org/)**
  Widely used public orbital data resource supporting satellite tracking and operational visualization.

* **[SGP4](https://github.com/brandon-rhodes/python-sgp4)**
  Open-source implementation of the standard SGP4 satellite orbit propagation algorithm.

* **[Skyfield](https://github.com/skyfielders/python-skyfield)**
  Open-source Python astronomy and satellite-position library supporting orbit and observation calculations.

* **[Kessler](https://github.com/search?q=open+source+space+debris+collision+avoidance&type=repositories)**
  Community projects and research tools for orbital debris, conjunction assessment and space-domain awareness.

### Mission Data Visualization & Dashboards

* **[Open MCT](https://github.com/nasa/openmct)**
  NASA's extensible open-source mission-control visualization framework.

* **[Grafana](https://github.com/grafana/grafana)**
  Open-source observability and visualization platform useful for spacecraft telemetry dashboards and operational monitoring.

* **[Apache Superset](https://github.com/apache/superset)**
  Open-source business-intelligence and visualization platform useful for mission analytics and operational reporting.

* **[Metabase](https://github.com/metabase/metabase)**
  Open-source analytics platform useful for analyzing mission events, telemetry archives and operational performance.

* **[Kibana Alternatives - OpenSearch Dashboards](https://github.com/opensearch-project/OpenSearch-Dashboards)**
  Open-source dashboard platform useful for mission logs, events and telemetry search.

### Open-Source Automation & Workflow Orchestration

* **[n8n](https://github.com/n8n-io/n8n)**
  Open-source workflow automation platform useful for connecting mission-control systems, telemetry alerts, communications and external operational services.

* **[Node-RED](https://github.com/node-red/node-red)**
  Open-source flow-based programming platform useful for mission automation, telemetry pipelines and hardware integration.

* **[Apache Airflow](https://github.com/apache/airflow)**
  Open-source workflow orchestration platform suitable for mission data processing and scheduled operational workflows.

* **[Temporal](https://github.com/temporalio/temporal)**
  Open-source durable workflow platform suitable for long-running and fault-tolerant mission operations.

* **[Camunda](https://github.com/camunda/camunda)**
  Open-source workflow and business-process infrastructure useful for operational procedures and approval processes.

### Open-Source Messaging & Event Infrastructure

* **[Apache Kafka](https://github.com/apache/kafka)**
  Open-source distributed event-streaming platform suitable for high-volume telemetry and mission-event pipelines.

* **[Apache Pulsar](https://github.com/apache/pulsar)**
  Open-source messaging and event-streaming platform useful for distributed mission operations.

* **[NATS](https://github.com/nats-io/nats-server)**
  Lightweight open-source messaging platform suitable for distributed spacecraft and ground-system architectures.

* **[Eclipse Mosquitto](https://github.com/eclipse-mosquitto/mosquitto)**
  Open-source MQTT broker useful for simulation environments, IoT-style spacecraft systems and telemetry distribution.

### Open-Source Databases for Mission Operations

* **[PostgreSQL](https://github.com/postgres/postgres)**
  Powerful open-source relational database suitable for mission events, command history, planning data and operational records.

* **[InfluxDB](https://github.com/influxdata/influxdb)**
  Open-source time-series database architecture suitable for telemetry storage and analysis.

* **[TimescaleDB](https://github.com/timescale/timescaledb)**
  Open-source PostgreSQL extension optimized for time-series workloads such as spacecraft telemetry.

* **[OpenSearch](https://github.com/opensearch-project/OpenSearch)**
  Open-source search and analytics platform useful for mission logs, events and telemetry archives.

* **[ClickHouse](https://github.com/ClickHouse/ClickHouse)**
  High-performance open-source analytical database suitable for large-scale telemetry and constellation data.

### Open-Source AI & Intelligent Mission Operations

* **[Ollama](https://github.com/ollama/ollama)**
  Open-source local AI infrastructure useful for self-hosted mission assistants and operational analysis.

* **[Dify](https://github.com/langgenius/dify)**
  Open-source platform for building AI applications, potentially useful for mission documentation assistants and operational knowledge systems.

* **[RAGFlow](https://github.com/infiniflow/ragflow)**
  Open-source retrieval-augmented generation platform useful for mission procedures, anomaly databases and engineering documentation.

* **[LangChain](https://github.com/langchain-ai/langchain)**
  Open-source framework useful for building AI agents that interact with telemetry databases, documentation and operational tools.

* **[LlamaIndex](https://github.com/run-llama/llama_index)**
  Open-source data framework useful for connecting AI systems with mission archives, procedures and engineering knowledge.

### Open-Source Identity & Security Infrastructure

* **[Keycloak](https://github.com/keycloak/keycloak)**
  Open-source identity and access-management platform supporting authentication, SSO and role-based access control.

* **[Authentik](https://github.com/goauthentik/authentik)**
  Open-source identity provider suitable for securing mission-control applications.

* **[Authelia](https://github.com/authelia/authelia)**
  Open-source authentication and authorization platform useful for self-hosted operational systems.

* **[Open Policy Agent](https://github.com/open-policy-agent/opa)**
  Open-source policy engine useful for enforcing authorization and operational policies.

## Additional Strong Open-Source Options

* **Mission control frameworks**: Yamcs, Open MCT, OpenC3 COSMOS and COSMOS.
* **Mission simulation**: NASA NOS3, NASA 42, Basilisk and NASA Trick.
* **Flight software**: NASA cFS and NASA F Prime.
* **Complete spacecraft development environments**: OpenSatKit.
* **Astrodynamics**: Orekit, GMAT, Open Space Toolkit, poliastro, Tudat and Nyx.
* **Mission geometry**: NASA SPICE and SpiceyPy.
* **Ground stations**: SatNOGS, GNU Radio, gr-satellites and Hamlib.
* **Satellite tracking**: GPredict, Look4Sat, SGP4 and Skyfield.
* **Telemetry visualization**: Open MCT, Grafana and OpenSearch Dashboards.
* **Operational analytics**: Apache Superset and Metabase.
* **Automation**: n8n, Node-RED, Apache Airflow and Temporal.
* **Event streaming**: Apache Kafka, Apache Pulsar and NATS.
* **Telemetry storage**: PostgreSQL, InfluxDB, TimescaleDB and ClickHouse.
* **AI mission assistance**: Ollama, Dify, RAGFlow, LangChain and LlamaIndex.
* **Identity and access**: Keycloak, Authentik and Authelia.
* Many specialized community projects support **CubeSat operations, SDR communications, CCSDS packet processing, orbital propagation, pass prediction, satellite simulators and spacecraft digital twins**.

## Frameworks for Building Custom Space Mission Operations Systems

A powerful open-source Space Mission Operations Platform can combine:

**Mission Control Backend**

**Yamcs / OpenC3 COSMOS**

↓

**Mission Control User Interface**

**Open MCT**

↓

**Spacecraft Simulation**

**NOS3 / NASA 42 / Basilisk**

↓

**Flight Software**

**NASA cFS / F Prime**

↓

**Flight Dynamics**

**Orekit / GMAT / Open Space Toolkit**

↓

**Ground Segment**

**SatNOGS / GNU Radio / Hamlib**

↓

**Telemetry Streaming**

**NATS / Kafka / Pulsar**

↓

**Telemetry Storage**

**TimescaleDB / InfluxDB / PostgreSQL**

↓

**Automation**

**n8n / Node-RED / Temporal**

↓

**Analytics**

**Grafana / Superset / Metabase**

↓

**Identity**

**Keycloak**

↓

**AI Mission Assistant**

**Ollama / Dify / RAGFlow**

A particularly strong self-hosted architecture could be:

**Yamcs + Open MCT + NOS3 + Basilisk + Orekit + SatNOGS + NATS + TimescaleDB + Grafana + Keycloak**

This architecture can provide functionality similar to a combination of:

* Mission Control System
* Spacecraft Telemetry Platform
* Telecommand System
* Mission Operations Dashboard
* Ground Segment Management System
* Spacecraft Simulator
* Digital Twin Environment
* Flight Dynamics System
* Ground-Station Integration Platform
* Operational Automation Engine
* Telemetry Data Lake
* Mission Analytics Platform
* AI-Assisted Operations System

## Recommended Open-Source Space Mission Operations Stack

For organizations seeking an open-source alternative to integrated commercial mission-operations platforms, a practical architecture could be:

**Mission Control**

`Yamcs / OpenC3 COSMOS`

↓

**Operator Interface**

`Open MCT`

↓

**Simulation & Testing**

`NOS3 + NASA 42 + Basilisk`

↓

**Flight Dynamics**

`Orekit + GMAT`

↓

**Ground Communications**

`SatNOGS + GNU Radio + Hamlib`

↓

**Messaging**

`NATS / Apache Kafka`

↓

**Telemetry Storage**

`TimescaleDB / InfluxDB`

↓

**Automation**

`n8n / Temporal`

↓

**Analytics**

`Grafana + Apache Superset`

↓

**Identity**

`Keycloak`

↓

**AI Assistance**

`Ollama + Dify + RAGFlow`

## Space Mission Operations Data Model

A typical Space Mission Operations Platform may include:

* Mission
* Spacecraft
* Satellite
* Payload
* Constellation
* Orbit
* Ground Station
* Antenna
* Communication Pass
* Contact Window
* Telemetry Packet
* Telecommand
* Command Sequence
* Parameter
* Event
* Alarm
* Limit
* Procedure
* Operational Activity
* Mission Timeline
* Flight Dynamics Product
* Orbit Determination Result
* Maneuver
* Ephemeris
* TLE
* Observation
* Instrument Data
* Operator
* Engineering Team
* Access Role
* Incident
* Anomaly
* Work Order
* Mission Report

## Mission Operations Lifecycle

`Mission Design → Integration & Testing → Launch → LEOP → Commissioning → Routine Operations → Maneuvers → Payload Operations → Anomaly Response → Extended Mission → Decommissioning`

A strong mission-operations platform should support the entire lifecycle and maintain traceability between mission plans, procedures, telemetry, commands and operational events.

## Spacecraft Telemetry Workflow

```mermaid
flowchart TD
    A[Spacecraft] --> B[Onboard Flight Software]
    B --> C[Telemetry Generation]
    C --> D[Radio Link]

    D --> E[Ground Station]
    E --> F[Telemetry Decoder]

    F --> G[Mission Control Backend]
    G --> H[Telemetry Archive]

    G --> I[Mission Control Dashboard]
    G --> J[Alarm & Limit Monitoring]
    G --> K[Automation Engine]

    J --> L[Operator Alert]
    K --> M[Operational Procedure]
```

## Telecommand Workflow

```mermaid
flowchart TD
    A[Mission Operator] --> B[Mission Control Interface]
    B --> C[Command Validation]

    C --> D{Authorized?}

    D -->|No| E[Reject Command]

    D -->|Yes| F[Command Queue]

    F --> G[Ground Station Contact]
    G --> H[Uplink Transmission]

    H --> I[Spacecraft]
    I --> J[Command Execution]

    J --> K[Telemetry Confirmation]
    K --> L[Mission Archive]
```

## Mission Operations Architecture

```mermaid
flowchart LR
    A[Spacecraft] --> B[Ground Stations]
    B --> C[Telemetry & Command Gateway]

    C --> D[Mission Control Backend]
    D --> E[Mission Control UI]

    D --> F[Automation]
    D --> G[Telemetry Archive]
    D --> H[Flight Dynamics]

    F --> I[Operational Procedures]
    G --> J[Analytics]
    H --> K[Orbit Products]

    J --> L[Mission Dashboard]
    K --> E
```

## Spacecraft Digital Twin Architecture

```mermaid
flowchart TD
    A[Flight Software] --> E[Digital Twin Environment]
    B[Spacecraft Dynamics] --> E
    C[Hardware Models] --> E
    D[Environmental Models] --> E

    E --> F[Simulated Telemetry]
    E --> G[Simulated Commands]

    F --> H[Mission Control System]
    G --> H

    H --> I[Operator Training]
    H --> J[Procedure Testing]
    H --> K[Software Verification]
    H --> L[Anomaly Simulation]
```

## Constellation Mission Operations

Large satellite constellations require additional capabilities such as:

* Fleet-level telemetry monitoring
* Automated command scheduling
* Ground-station optimization
* Contact-window scheduling
* Orbit maintenance
* Collision-risk monitoring
* Constellation health monitoring
* Autonomous anomaly detection
* Bulk command execution
* Software deployment management
* Mission-rule automation
* Distributed operator workflows
* Multi-mission access control

Open-source infrastructure such as **Yamcs**, **COSMOS**, **NATS**, **Kafka**, **TimescaleDB**, **Orekit** and **Kubernetes** can provide building blocks for scalable constellation operations.

## Mission Operations Analytics

Useful dashboards include:

* Spacecraft health
* Telemetry completeness
* Communication link availability
* Ground-station utilization
* Command success rate
* Alarm frequency
* Anomaly trends
* Contact success rate
* Orbit prediction accuracy
* Maneuver execution history
* Payload utilization
* Telemetry latency
* Mission procedure execution
* Ground-network availability
* Constellation health
* Operator workload
* Data downlink volume
* Mission availability
* Software version distribution

## AI-Assisted Mission Operations

Potential AI-assisted capabilities include:

* Telemetry anomaly detection
* Alarm correlation
* Operational procedure assistance
* Mission-log summarization
* Engineering knowledge retrieval
* Automated report generation
* Command-history analysis
* Ground-station scheduling recommendations
* Incident triage assistance
* Natural-language mission queries
* Procedure drafting
* Predictive maintenance
* Fleet-level anomaly detection

A self-hosted architecture could combine:

`Telemetry Archive → Time-Series Database → Mission Documentation → RAG Pipeline → Local LLM → Mission Operations Assistant`

AI systems should assist mission operators and engineers rather than autonomously issuing safety-critical spacecraft commands without appropriate validation and human authorization.

## Ground Segment Automation Architecture

```mermaid
flowchart TD
    A[Mission Schedule] --> E[Automation Engine]
    B[Ground Station Status] --> E
    C[Spacecraft State] --> E
    D[Flight Dynamics Data] --> E

    E --> F[Contact Planning]
    E --> G[Procedure Execution]
    E --> H[Alert Processing]

    F --> I[Ground Station]
    G --> J[Mission Control]
    H --> K[Operator Notification]
```

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` following the existing format.
3. Include: name, link, 1–2 sentence description and whether the project is SaaS/hosted or open-source.
4. Clearly identify whether an open-source project is a complete mission-control platform or a component such as simulation, flight dynamics, ground communications or telemetry processing.
5. Prefer actively maintained projects with clear licenses and documentation.
6. Include deployment or self-hosting information where available.
7. Submit a PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

* This is a **community-curated** list — not exhaustive and not an endorsement.
* Commercial and open-source mission-operations platforms vary significantly in maturity, certification, security and operational readiness.
* Open-source projects may be complete mission-control systems, simulation environments, research tools or reusable infrastructure components rather than direct one-to-one replacements for commercial platforms.
* Spacecraft command and control are safety-critical activities and require rigorous validation, authorization, testing and operational procedures.
* Mission-critical systems should implement appropriate cybersecurity, access control, redundancy, audit logging and disaster-recovery capabilities.
* Ground-station communications must comply with applicable spectrum, licensing, export-control and regulatory requirements.
* Flight dynamics, orbital predictions and conjunction-related calculations should be independently validated before operational use.
* Self-hosted deployments require ongoing security updates, monitoring, backups, configuration management and mission assurance processes.
* Always verify project activity, licensing, production readiness and compatibility before deployment.

---

**Made for satellite operators, mission controllers, spacecraft engineers, CubeSat teams, ground-segment developers, flight-dynamics engineers, space startups, researchers and organizations building open space infrastructure.**

Let's make space mission operations more **open, interoperable, transparent, automated and accessible**.

