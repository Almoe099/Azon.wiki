``` javaScript
{
  entities: {
    users: {
      1: {
        id: 1,
        name: "John Doe",
        email: "john.doe@example.com",
      }
    },
    products: {
      1: {
        id: 1,
        name: "Product A",
        price: 29.99,
        brand: "Brand X",
        color: "Red",
        category: "Electronics",
        dimensions: "10x5x2 inches",
        description: "A high-quality electronic product.",
      }
    },
    cart: {
      1: {
        id: 1,
        quantity: 2,
        user_id: 1,
        product_id: 1,
      }
    },
    reviews: {
      1: {
        id: 1,
        user_id: 1,
        product_id: 1,
        title: "Great Product!",
        comment: "I love this product. It works perfectly.",
        rating: 5,
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: [],
    profile: []
  },
  session: {
    currentUserId: 1,
    currentProfileId: null
  }
}

```