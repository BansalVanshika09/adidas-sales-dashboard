# 👟 Adidas Interactive Sales Dashboard

An **interactive sales dashboard** built with **Python, Streamlit, Pandas, and Plotly** to analyze Adidas sales performance across retailers, states, and regions.  

This project is my **first Data Analytics project** and demonstrates how data can be transformed into meaningful insights with interactive visualizations.

---

## 🚀 Features
- **Sales by Retailer** → Compare performance of Foot Locker, Walmart, Amazon, and others.
- **Monthly Sales Trends** → Line chart showing sales growth and fluctuations over time.
- **State-Level Analysis** → Total sales and units sold across U.S. states.
- **City & Region TreeMap** → Explore city-wise contribution to Adidas sales.
- **Downloadable Reports** → Export data in CSV format directly from the app.

---

## 📊 Dashboard Previews
Here are some screenshots of the dashboard:

### Retailer & Monthly Sales Overview
![Screenshot1](Dashboard/Screenshot1.png)

### Sales by State
![Screenshot2](Dashboard/Screenshot2.png
)

### Regional and City Sales (Treemap)
![Screenshot3](Dashboard/Screenshot3.png)

---

## 📂 Project Structure
adidas-sales-dashboard/
│── adidas_app.py # Main Streamlit application
│── Adidas.xlsx # Dataset (Adidas sales data)
│── adidas-logo.jpg # Logo used in dashboard
│── requirements.txt # Project dependencies
│── README.md # Project documentation
│── screenshots/ # Dashboard screenshots
├── dashboard1.png
├── dashboard2.png
├── dashboard3.png

# ⚡ Installation & Usage
Follow these steps to run the project locally:

### 1. Clone the repository
```bash
git clone https://github.com/BansalVanshika09/adidas-sales-dashboard.git
cd adidas-sales-dashboard

2. Install dependencies

Make sure you have Python 3.9+ installed. Then run:

pip install -r requirements.txt

3. Run the Streamlit app
streamlit run adidas_app.py


Your dashboard will open in the browser at:

http://localhost:8501

🛠️ Tech Stack

Python (Data manipulation & analysis)

Pandas & NumPy (Data wrangling)

Streamlit (Interactive dashboard framework)

Plotly (Charts & visualizations)

Pillow (Image handling)

OpenPyXL (Excel file support)

📂 Dataset

The dataset (Adidas.xlsx) contains sales transaction records of Adidas across:

Retailers (Amazon, Walmart, Foot Locker, etc.)

U.S. States

Regions & Cities

Sales, Units Sold, Invoice Dates

🌐 Deployment

This Streamlit app can be deployed on:

Streamlit Cloud
 (Free & easy)

Render

Heroku

To deploy on Streamlit Cloud:

Push this repo to GitHub.

Go to Streamlit Cloud
.

Connect your GitHub repo.

Select adidas_app.py as the entry point.

Deploy 🚀

🎯 Future Improvements

Add predictive analytics (forecasting sales trends).

Enhance dashboard filters (by product, category, or time range).

Add authentication for secure access.

Integrate live data APIs instead of static Excel.

👤 Author

Vanshika
💡 Passionate about Data Analytics, Visualization, and Python.

🔗 Connect with me on:

GitHub

LinkedIn

📜 License

This project is licensed under the MIT License - feel free to use and modify it.

✨ Made with Python & Streamlit — My first step into Data Analytics projects!


---

Would you like me to also **add a `.gitignore` file template** (so your local cache, `__pycache__`, `.DS_Store`, etc. don’t clutter GitHub) along with this README?

