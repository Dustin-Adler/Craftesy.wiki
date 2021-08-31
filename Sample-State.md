```
{
    entities: {
        user: {
            1: {
              id: 1,
              name: "Dustin",
              email: "email@email.email",     
            },
        product: {
            1: {
              id: 1,
              productName: "Iron long sword",
              sellerId: 1,
              description: "Stick them with the pointy end.",
              reviews: [1, 3, 4],
              rating: 4.5,
            },
            2: {
              id: 2,
              productName: "Witches hat",
              sellerId: 1,
              description: "Gives you witchy powers",
              reviews: [5, 1, 2],
              rating: 5,
            },
        },
        review: {
            1: {
              id: 1,
              product_id: 2,
              reviewer_id: 1,
              comment: "Stuck them with the pointy end, it worked.",
              rating: 5,
            },
            2: {
              id: 2,
              product_id: 2,
              reviewer_id: 1,
              comment: "I'm a Witch, this is a hat, when I wear it, it's a Witch's hat. Can't say the same for you.",
              rating: 2,
            },
        },
        Cart: {
            1: {
              id: 1,
              productId: 2,
              userId: 1,
              quantity: 1,
            },
            2: {
              id: 2,
              productId: 1,
              userId: 1,
              quantity: 1,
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