# Sales Analytics Project

## Objective  
Analyze 6 months of transactional sales data to uncover top-performing products, revenue trends, customer value segments, and churn risks — with a focus on automation, SQL optimization, and dashboard storytelling.

## Dataset  
- File: `data/sales_data_sample.csv`  
- Rows: 50,000  
- Columns: Order_ID, Customer_ID, Customer_Name, Order_Date (DD-MM-YYYY), Product_ID, Product_Name, Category, Quantity, Unit_Price, Revenue, Region

## What I built  
- SQL queries: `scripts/sql_queries.sql`  
  - Optimized for Teradata-style syntax and performance  
  - Includes top products, monthly revenue trends, and churn detection logic  
- Python analysis: `scripts/sales_analytics.py`  
  - Automated insights extraction using pandas and matplotlib  
- Notebook: `notebooks/Sales_Analytics_Project.ipynb`  
  - Interactive exploration with visualizations and commentary
     <img width="1491" height="881" alt="image" src="https://github.com/user-attachments/assets/77c95fd9-386f-4ece-9df5-d699812fdd7a" />
 
- Dashboard: Tableau Public link: 
  - (or Power BI report: <paste link or .pbix>)  
  - Highlights revenue peaks, customer segmentation, and churn risk zones
    <img width="1151" height="645" alt="image" src="https://github.com/user-attachments/assets/5640eb2e-1093-47c4-aa21-851267fb4904" />

## Key Insights  
- 🏆 Top products (X, Y, Z) contribute ~30% of total revenue  
- 📈 Revenue spikes in March & October; July shows seasonal dip  
- 👥 Top customers (A & B) drive ~10% of revenue  
- ⚠️ Churn alert: 200 customers inactive for 60+ days — flagged for retention campaign

## How to run  
1. Create & activate virtual environment:  
   ```bash
   python -m venv venv  
   venv\Scripts\activate  
   pip install -r requirements.txt  
   ```

2. Run analysis:  
   ```bash
   python scripts/sales_analytics.py  
   ```

3. Open notebook for interactive exploration:  
   ```bash
   jupyter notebook notebooks/Sales_Analytics_Project.ipynb  
   ```

## Contact  
Suchit Gaikwad — suchit.gaikwad10@gmail.com  
[LinkedIn](https://www.linkedin.com/in/suchitgaikwad) | [GitHub](https://github.com/suchitgaikwad)
