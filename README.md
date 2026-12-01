# Inventory Management System

A Flask web app for tracking products across many warehouses. You create locations, add products, and set stock levels per location. The home dashboard shows totals at a glance.

**Stack:** Python · Flask · Flask-SQLAlchemy · SQLite · Jinja2 templates

<img width="1792" alt="Home dashboard" src="https://user-images.githubusercontent.com/70780442/169716944-d1f4769c-ed6a-4985-8f7c-4ae08c5b7eed.png">

## Features

- Full CRUD for products and warehouses
- Stock levels tracked per product, per location (a product can live in many warehouses)
- Dashboard with product count, location count, and quick actions
- Relational schema: `product`, `locations`, and an `inventory` join table holding quantities

## Run it locally

```bash
git clone https://github.com/ratantejmadan/Inventory-Management-System.git
cd Inventory-Management-System
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python main.py
```

Open http://127.0.0.1:5000. The SQLite database is created on first run.

Set a `SECRET_KEY` environment variable for anything beyond local use.

## Project layout

```
main.py         Flask routes and SQLAlchemy models
product.py      Product class (in-memory view of a product and its stock)
warehouse.py    Warehouse class (in-memory view of a location and its stock)
templates/      Jinja2 pages
static/         CSS
```

## Walkthrough

### Create a product

Use **Create Product** from the home page or the nav bar. You pick one starting location here. Add stock at other locations later from **Edit**. At least one location must exist first.

<img width="1792" alt="Create product" src="https://user-images.githubusercontent.com/70780442/169717023-78664e90-edec-428b-a0fb-3fd5eb28a269.png">

### Create a location

Use **Add Warehouse** and give it a name and an address.

<img width="1792" alt="Create warehouse" src="https://user-images.githubusercontent.com/70780442/169717106-6cdd1760-d812-4423-800d-7ee538b80720.png">

### View and edit products

**View and Manage Products** lists everything. **Edit** lets you change a product and add stock at other locations.

<img width="1792" alt="Product list" src="https://user-images.githubusercontent.com/70780442/169717207-80709821-39c1-4512-83bd-e961fd69670a.png">

<img width="1792" alt="Edit product" src="https://user-images.githubusercontent.com/70780442/169717254-fc5d7acd-3892-4a81-8f6a-e5ee50d60d29.png">

### View and edit locations

**View and Manage Locations** lists every warehouse. **Edit** changes the name, the address, and the quantity of each product stored there.

<img width="1792" alt="Location list" src="https://user-images.githubusercontent.com/70780442/169717414-e8e97112-7e45-4d49-821c-6efe2867ad68.png">

<img width="1792" alt="Edit warehouse" src="https://user-images.githubusercontent.com/70780442/169717635-89ea47ce-162a-4640-9ec4-c34b61786d0f.png">
