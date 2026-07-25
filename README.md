# EcoNode AI

### Multi-Agent AI Concept for Data Center Energy Optimization

EcoNode AI is a prototype energy-management platform designed to connect data-center operations with the electricity grid and district-heating network.

## Live Demo

[Open the EcoNode AI Prototype](https://data-centre-energy-manager.vercel.app/)

## Demo Video

https://github.com/user-attachments/assets/fc89dcd8-c8fb-481a-a85b-6e063119d3e6

## Project Status

**Functional prototype / proof of concept**

This repository presents the project concept, architecture, and live demonstration. The source code is not included in this repository.

## Project Overview

EcoNode AI is an AI-driven energy management concept for data centers.

The proposed system connects three areas:

- Data center computing workloads
- The Finnish electricity grid
- Local district-heating networks

Its goal is to reduce energy costs, support grid flexibility, and recover waste heat for community heating.

The platform is designed around three intelligent layers:

1. Prediction
2. Optimization
3. Heat recovery

## The Problem

Data centers consume large amounts of electricity and generate substantial amounts of heat.

However:

* Waste heat is not always fully recovered or reused.
* Electricity-price volatility can increase operating costs.
* Data centers need to reduce their carbon footprint and meet increasingly strict sustainability requirements.
* Computing workloads, cooling systems, electricity markets, and district-heating networks are often managed separately.

EcoNode AI explores how these systems could be coordinated through one intelligent energy-management platform.

## The Solution

EcoNode AI proposes an intelligent coordination layer for data-center energy operations.

The system is designed to:

* Forecast electricity prices and energy demand.
* Identify flexible computing workloads that can be shifted.
* Coordinate cooling and thermal storage.
* Recover waste heat for district-heating networks.
* Support participation in electricity-grid flexibility markets.
* Maintain operational safety through fixed temperature and hardware constraints.

The long-term concept is to transform a data center from a passive electricity consumer into a grid-aware energy asset.

## Four-Agent Architecture

EcoNode AI is designed around four specialized AI agents:

### 1. Workload Agent

Analyzes incoming computing tasks and separates critical workloads from flexible workloads that may be delayed or reduced without violating service requirements.

### 2. Energy Agent

Monitors electricity prices and grid signals, predicts costly periods, and identifies opportunities for load shifting and grid-flexibility participation.

### 3. Thermal Agent

Coordinates cooling, thermal storage, and pre-cooling strategies. It uses the thermal inertia of cooling water and the building as a form of virtual energy storage.

### 4. Hardware Safety Agent

Monitors temperatures and equipment health and defines safety constraints that the other agents must follow to protect hardware and maintain service reliability.

The complete four-agent workflow represents the planned system architecture. The current demo illustrates the initial prototype and decision-making concept.

## Current Prototype

The current web-based prototype demonstrates how EcoNode AI could support data-center energy-management decisions through a unified dashboard.

The prototype illustrates:

* Monitoring of electricity generation and consumption.
* Electricity-price-aware load-shifting decisions.
* Waste-heat recovery for district-heating use.
* Grid-flexibility scenarios.
* Estimated operational, financial, and environmental impacts.

The demonstration uses energy-market and weather-data inputs to present example operating scenarios. It is an early proof of concept and is not currently connected to a live data-center control system.

## Data and System Inputs

EcoNode AI is designed to combine data from several sources:

* Electricity-market prices and grid-flexibility signals
* Weather and environmental data
* Data-center electricity consumption and workload information
* Cooling-system temperatures and thermal-storage conditions
* Equipment telemetry from existing facility sensors
* District-heating demand and heat-recovery opportunities

The current prototype uses example energy-market and weather inputs to demonstrate the concept. Future development would require secure real-time integrations with data-center systems, electricity-grid services, and local energy utilities.

## Potential Value

EcoNode AI is designed to create value in three main areas:

* **Energy Cost Optimization:** shifting flexible workloads and cooling demand away from expensive electricity periods.
* **Grid Flexibility:** enabling data centers to support the electricity grid by adjusting consumption when required.
* **Waste-Heat Utilization:** recovering server heat and supplying it to local district-heating networks.
* **Sustainability Support:** helping data-center operators reduce emissions and improve energy and carbon reporting.
* **Operational Visibility:** bringing workload, electricity, cooling, and heat-recovery information into one decision-support platform.

The financial and environmental figures shown in the prototype are illustrative estimates and would need to be validated through a real pilot project.

## My Contribution

My contribution to EcoNode AI focused on the energy-system concept and overall solution architecture.

I contributed to:

* Defining the data-center energy-optimization problem and proposed solution.
* Designing the integration between computing workloads, electricity markets, cooling systems, and district-heating networks.
* Developing the four-agent system concept.
* Defining the energy, thermal-recovery, and grid-flexibility use cases.
* Contributing to the prototype dashboard, business concept, and project presentation.
* Presenting the solution and explaining its technical and sustainability value.

## Key Technologies and Concepts

* Multi-Agent Reinforcement Learning - proposed system architecture
* AI-assisted predictive energy optimization
* Virtual Power Plant and demand-response concepts
* Electricity-price forecasting and workload flexibility
* Thermal inertia as virtual energy storage
* Data-center waste-heat recovery
* Fingrid electricity-market and grid-flexibility signals
* FMI weather data
* Modbus and BACnet facility telemetry — planned integration
* Web-based interactive prototype

## Future Development

The next development steps for EcoNode AI include:

* Connecting the platform to real-time data-center telemetry.
* Integrating live electricity-market and grid-flexibility data.
* Implementing and testing the complete four-agent workflow.
* Training predictive models with real operational data.
* Integrating with a local district-heating network.
* Validating energy savings, emissions reductions, and revenue estimates through a pilot project.
* Developing secure APIs and control interfaces for industrial deployment.

## Project Lead

**Zahra Sasannia**

Electrical Engineer specializing in energy systems, artificial intelligence, and data-center technologies.

Areas of focus:

* AI-driven energy optimization
* Data-center energy management
* Electricity and thermal-energy systems
* Predictive modeling and automation
* Sustainable digital infrastructure

## Disclaimer

EcoNode AI is an early-stage concept and proof of concept. The dashboard scenarios, financial estimates, environmental impacts, and performance indicators are illustrative and require validation using real data-center operational data and a pilot deployment.

The current prototype is intended for demonstration and decision-support purposes and does not directly control live data-center infrastructure.


