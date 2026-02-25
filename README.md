# UAE EV Adoption & Carbon Emission Dynamics
**A System Dynamics model simulating the transition to Electric Vehicles in the United Arab Emirates.**

## 📌 Project Overview
This repository contains a Vensim model that evaluates the policy levers and market drivers influencing the adoption of Electric Vehicles (EVs) in the UAE. The model simulates the competition between Internal Combustion Engine (ICE) vehicles and EVs from 2020 to 2050.

## 📈 Key Model Features
The simulation focuses on several interconnected feedback loops:
* **Carbon Feedback:** When `CO2 Emissions` cross the `Threshold emissions` (300,000 Metric Tons), a policy shift triggers `Government Subsidies/Rebates`.
* **Adoption Drivers:** Impact of `Innovation Rate`, `Charging Station Availability`, and `Public Environmental Awareness`.
* **Infrastructure:** Tracks the growth of `Charging Stations` relative to `Electricity Demand`.



## 🧬 Model Structure
The model tracks four main stocks:
1. **Number of EVs in UAE**: Driven by adoption rates and stakeholder investment.
2. **Number of ICE Vehicles**: Influenced by attrition and public awareness.
3. **CO2 Emissions**: Accumulated from ICE usage minus natural environmental cleaning.
4. **Investment in EV by stakeholders**: A financial stock driving the transition.

### Visualization
![Model Structure](./UAE_EV_Model.png)

![ASEAN Model Structure](https://github.com/karungokihara/UAE-EV-Adoption-Dynamics-Model/blob/main/Image.png)


## 📂 Repository Contents
* `UAE_EV_Transition.mdl`: The Vensim source file.
* `UAE_EV_Model.png`: (Optional) Screenshot of the model diagram.

## 🚀 How to Run
1. Open the `.mdl` file in **Vensim**.
2. Click **SyntheSim** to interact with variables like `Innovation Rate` or `Government Subsidies`.
3. Observe the shift in vehicle populations and the resulting impact on the 2050 carbon targets.

---

## 📊 Data Sources
This model is calibrated using data from:
* **Statista:** Charging station counts and EV registration numbers.
* **IEA:** UAE carbon emission baselines.
* **EPA:** Average ICE vehicle emission standards.

---

## 📩 Contact
**Email:** [karungokihara@gmail.com](mailto:karungokihara@gmail.com)

## ☕ Support
If you find this sustainable transport research helpful:
[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-ffdd00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://www.buymeacoffee.com/erastuskihara)