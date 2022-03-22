```js
{
  entities: {
    users: {
      96: {
        id: 96,
        username: "frank",
      }
    },
    cartItems: {
      1: {
         productId: 2, 
         userId: 2,
         quantity: 4
      }
    },
    products: {
        1: {
           id: 1, 
           name: blue jeans,
           category: men pants,
           price: 3.50,
           description: fit just right,
           image
        },
        2: {
           id: 2, 
           name: green sweater,
           category: women sweaters,
           price: 3.99,
           description: best to wear all the time,
        }
    },
    reviews: {
      1: {
        id: 1,
        body: "bad sweater",
        rating: 2,
        authorId: 3,
        productId: 2,
      },
      2: {
        id: 2,
        body: "good sweater",
        rating: 5,
        authorId: 3,
        productId: 2,
      },
      3: {
        id: 3,
        body: "ok jeans",
        rating: 3,
        authorId: 1,
        productId: 1,
      }
    },
    likes: {
      1: {
        id: 5,
        userId: 2,
        reviewId: 3
      }
    },
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Review body cannot be blank/must have a rating"]
  },
  session: { currentUserId: 25 }
}
```