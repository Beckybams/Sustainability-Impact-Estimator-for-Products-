Sustainability-Impact-Estimator-for-Products
📌 Overview

The Sustainability Impact Estimator for Products is a machine learning–powered tool that estimates the environmental footprint of consumer and industrial products. It provides synthetic and real data analysis for evaluating carbon emissions, water usage, energy consumption, waste generation, and recyclability.

This project aims to support businesses, researchers, and policymakers in making informed sustainability decisions.

✨ Features

Generate synthetic sustainability datasets.

Estimate impacts across multiple dimensions (CO₂, water, energy, recyclability).

Calculate an overall Sustainability Score.

Export results to Excel (.xlsx) for easy reporting.

Modular scripts for future integration with real-world data.

⚙️ Installation

Clone the repository:

git clone https://github.com/Beckybams/Sustainability-Impact-Estimator-for-Products.git
cd Sustainability-Impact-Estimator-for-Products


Install dependencies:

pip install -r requirements.txt

🚀 Usage

Run the main estimator:

python sustainability_estimator.py


Export results to Excel:

python export_to_excel.py


Sample output includes:

Product-level environmental impact report.

Summary statistics for sustainability comparison.

📊 Example Output
Product	Carbon (kg CO₂)	Water (L)	Energy (kWh)	Recyclability (%)	Sustainability Score
Eco Bottle	2.1	15	3.2	80	85
Plastic Bag	5.5	30	1.0	10	35
📂 Project Structure
Sustainability-Impact-Estimator-for-Products/
│── data/                        # Datasets (synthetic/real)
│── notebooks/                   # Jupyter notebooks
│── scripts/                      # Helper scripts
│── sustainability_estimator.py   # Core estimation logic
│── export_to_excel.py            # Export utility
│── requirements.txt              # Dependencies
│── README.md                     # Documentation

🤝 Contributing
Becky Peremoboere Bamiekumo bbpere07@gmail.com
