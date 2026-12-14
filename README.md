# Smart Spender

You have a fixed amount of money and a list of things you want to buy. Smart Spender suggests what to buy, and how many of each, so you get the most of what matters to you without going over budget.

Under the hood this is a small knapsack problem, solved with a **genetic algorithm**.

> **Status:** coursework / practice project. Not deployed or used in production.

## How it works

1. **Item list:** add, edit and delete items (name and price), or import many at once from a CSV file.
2. **Budget:** enter how much money you have, pick the items you want, and give each one a priority (1 or higher, higher means more important).
3. **Recommendation:** the backend searches for the best combination and returns, for each item, the quantity to buy, the subtotal, the total cost and the money left over.

### The genetic algorithm

| Step | What happens |
|---|---|
| Filter | Items that cost more than the whole budget are dropped |
| Individual | One candidate shopping list: a quantity for every selected item |
| Fitness | Sum of `priority × quantity`, or 0 if the total cost goes over budget |
| Population | 50 random shopping lists |
| Selection | Keep the best 10 each generation, pick parents from the top 20 |
| Crossover | Single-point crossover between two parents |
| Mutation | 10% chance to re-roll the quantity of one item |
| Generations | 100, then the best list is returned |

The code is in `backend/items/views.py` (`recommendation`).

## API

All endpoints live under `/items/`.

| Method | Path | Purpose |
|---|---|---|
| GET / POST | `/items/` | List items / create an item (`name`, `price`) |
| GET / PUT / DELETE | `/items/<id>/` | Read, update or delete one item |
| POST | `/items/import_csv/` | Upload a CSV with `name` and `price` columns |
| POST | `/items/recommendation/` | Body: `{ "budget": 500000, "items": [{ "id": 1, "priority": 3 }] }` |

## Tech stack

- **Backend:** Python, Django 5.1, Django REST Framework, django-cors-headers, MySQL
- **Frontend:** Vue 3, Vue Router, Vue CLI (the dev server proxies `/items` to Django)

## Project structure

```
backend/
  config/            Django settings and root URLs
  items/             Item model, API views, genetic algorithm
frontend/
  src/views/         WelcomePage, ListItemsPage, BudgetPage, RecommendationPage
  vue.config.js      dev proxy to http://127.0.0.1:8000
```

## Run it

You need Python 3.10+, Node.js and a local MySQL server.

**1. Database**

Create a database named `smart_spender_db`, then set your MySQL user and password in `backend/config/settings.py` under `DATABASES`.

**2. Backend**

```bash
cd backend
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install django djangorestframework django-cors-headers mysqlclient
python manage.py migrate
python manage.py runserver       # http://127.0.0.1:8000
```

**3. Frontend** (in a second terminal)

```bash
cd frontend
npm install
npm run serve                    # open the URL it prints
```

**CSV format for import**

```csv
name,price
Rice 5kg,75000
Cooking oil 2L,38000
```

## Author

Kevin Sorensen · [kevinsorensen523.my.id](https://kevinsorensen523.my.id)
