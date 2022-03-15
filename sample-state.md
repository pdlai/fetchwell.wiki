```js
{
  entities: {
    users: {
      96: {
        id: 96,
        username: "frank",
      }
    },
    cart: {
      id: 52,
      user_id: 96,
      items: {
        1: {
           id: 2, 
           name: green sweater,
           category: women sweaters,
           price: 3.99,
           description: best to wear all the time,
        }
      }
    },
    products: {
        1: {
           id: 1, 
           name: blue jeans,
           category: men pants,
           price: 3.50,
           description: fit just right,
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
        product_id: 2,
      },
      2: {
        id: 2,
        body: "good sweater",
        rating: 5,
        authorId: 3,
        product_id: 2,
      },
      3: {
        id: 3,
        body: "ok jeans",
        rating: 3,
        authorId: 1,
        product_id: 1,
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Review body cannot be blank/must have a rating]
  },
  session: { currentUserId: 25 }
}
```