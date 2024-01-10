``` javaScript
{
  "entities": {
    "users": {
      "1": {
        "id": 1,
        "name": "John Doe",
        "email": "john.doe@example.com",
        "password_digest": "hashed_password",
        "session_token": "unique_session_token",
        "created_at": "2024-01-10T12:00:00Z",
        "updated_at": "2024-01-10T12:00:00Z"
      }
    },
    "products": {
      "1": {
        "id": 1,
        "name": "Product A",
        "price": 29.99,
        "brand": "Brand X",
        "color": "Red",
        "category": "Electronics",
        "dimensions": "10x5x2 inches",
        "description": "A high-quality electronic product.",
        "created_at": "2024-01-10T12:00:00Z",
        "updated_at": "2024-01-10T12:00:00Z"
      }
    },
    "cart": {
      "1": {
        "id": 1,
        "quantity": 2,
        "user_id": 1,
        "product_id": 1,
        "created_at": "2024-01-10T12:00:00Z",
        "updated_at": "2024-01-10T12:00:00Z"
      }
    },
    "reviews": {
      "1": {
        "id": 1,
        "user_id": 1,
        "product_id": 1,
        "title": "Great Product!",
        "comment": "I love this product. It works perfectly.",
        "rating": 5,
        "created_at": "2024-01-10T12:00:00Z",
        "updated_at": "2024-01-10T12:00:00Z"
      }
    }
  },
  "ui": {
    "loading": false,
    "modal": false
  },
  "errors": {
    "login": [],
    "profile": []
  },
  "session": {
    "currentUserId": 1,
    "currentProfileId": null
  }
}

```