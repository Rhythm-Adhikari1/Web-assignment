# Product CRUD API

A simple Django REST Framework API for managing products with full CRUD operations.

## Features

- ✅ Create new products
- ✅ List all products
- ✅ Retrieve single product
- ✅ Update existing products
- ✅ Delete products

## Tech Stack

- Python 3.x
- Django
- Django REST Framework
- SQLite

## Project Structure

```
api_project/
├── manage.py
├── requirements.txt
├── .gitignore
├── README.md
├── api_project/
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── demo/
│   ├── models.py
│   ├── serializers.py
│   ├── views.py
│   └── urls.py
└── static/
```

## Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd api_project
   ```

2. **Create virtual environment**
   ```bash
   python -m venv venv
   
   # Windows
   venv\Scripts\activate
   
   # Linux/Mac
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run migrations**
   ```bash
   python manage.py migrate
   ```

5. **Start server**
   ```bash
   python manage.py runserver
   ```

API available at: `http://127.0.0.1:8000/`

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/product/list/` | Get all products |
| POST | `/product/list/` | Create new product |
| GET | `/product/{id}/` | Get single product |
| PUT | `/product/{id}/` | Update product |
| DELETE | `/product/{id}/` | Delete product |

## Product Model

```json
{
    "id": 1,
    "name": "Product Name",
    "price": "99.99",
    "stock": 100
}
```

## API Usage Examples

### Create Product
```bash
curl -X POST http://127.0.0.1:8000/product/list/ \
  -H "Content-Type: application/json" \
  -d '{"name":"Laptop","price":"999.99","stock":50}'
```

### Get All Products
```bash
curl http://127.0.0.1:8000/product/list/
```

### Get Single Product
```bash
curl http://127.0.0.1:8000/product/1/
```

### Update Product
```bash
curl -X PUT http://127.0.0.1:8000/product/1/ \
  -H "Content-Type: application/json" \
  -d '{"name":"Gaming Laptop","price":"1299.99","stock":30}'
```

### Delete Product
```bash
curl -X DELETE http://127.0.0.1:8000/product/1/
```

## HTTP Status Codes

| Code | Description |
|------|-------------|
| 200 | Success |
| 201 | Created |
| 204 | Deleted |
| 400 | Bad Request |
| 404 | Not Found |

## License

Open source - free to use.
