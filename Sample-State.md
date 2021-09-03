```
{
    entities: {
        user: {
            1: {
              id: 1,
              firstName: "Dustin",
              email: "email@email.email",     
            },
        product: {
            1: {
              id: 1,
              name: "Iron long sword",
              sellerId: 1,
              description: "Stick them with the pointy end.",
              price: 35.00
              reviews: [1],
            },
            2: {
              id: 2,
              name: "Witches hat",
              sellerId: 1,
              description: "Gives you witchy powers",
              price: 155.00
              reviews: [2],
            },
        },
        review: {
            1: {
              id: 1,
              product_id: 2,
              author_id: 1,
              body: "Stuck them with the pointy end. It worked.",
              rating: 5,
            },
            2: {
              id: 2,
              product_id: 2,
              author_id: 1,
              body: "I'm a Witch, this is a hat, when I wear it, it's a Witch's hat. Can't say the same for you.",
              rating: 2,
            },
        },
        cart: {
            1: {
              id: 1,
              productId: 2,
              userId: 1,
            },
            2: {
              id: 2,
              productId: 1,
              userId: 1,
            },
        },
        ui: {
          loading: true/false
        },
        errors: {
            login: ["Incorrect email and/or password! Please try again."],
            productForm: ["May not have filled in one of the fields correctly"],
        },
        session: { currentUserId: 1 }
    }
}
```