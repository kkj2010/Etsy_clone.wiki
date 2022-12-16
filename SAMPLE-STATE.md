```js
{
  user: {
    current: {
      id: 1,
      email: "user@gmail.com",
      firstName: "user",
    },
  },
  products: {
    1: {
      id: 1,
      description:
        "Beautiful threader earrings with a minimalist vibe. Sleek, subtle and very cool.\n        Earrings are Gold plated over 925 sterling silver\n        Perfect for sensitive ears.\n        Size is around 2 3/4 inch long, when pulled all the way down. Size of the bar 1/2 inch\n        Those earrings are very easy to use, just pull thru ears and set at the desired length.",
      name: "Ear threader earrings, Gold ear threader, Sterling silver threader earrings, Chain earrings, Long chain ear threader",
      price: 3000,
      sellerId: 1,
      photos: [
        {
          url: "https://shoppy-s3-dev.s3.amazonaws.com/n3fycg01akt0a9ush9ob3h4fxr3s?response-content-disposition=attachment%3B%20filename%3D%22jewelry1-1.png%22%3B%20filename%2A%3DUTF-8%27%27jewelry1-1.png&response-content-type=image%2Fwebp&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIA37YE2IUIXYAA4OPX%2F20221216%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20221216T194626Z&X-Amz-Expires=300&X-Amz-SignedHeaders=host&X-Amz-Signature=1460d3b8c57fe4f6bc47b9354176028890c20360f02e1409ab3850e9fbcc360b",
        },
      ],
      seller: {
        id: 1,
        email: "user@gmail.com",
        firstName: "user",
        createdAt: "2022-12-15T21:55:05.193Z",
      },
      category: {
        id: 2,
        label: "Jewelry & Accessories",
        name: "jewelry",
      },
    },
    2: {
      id: 2,
      name: "18K GOLD FILLED Wrap Ring, Gold Stacking Rings, Dainty Ring, Rose Gold Ring, Stacking Ring, Wire Ring, Thin Ring, WATERPROOF/Sweatproof",
      price: 2449,
      description:
        "A thin dainty wire wrap ring is the perfect minimalistic beauty to enhance the elegance of your fingers. It can be worn as a statement piece or it can be stacked with our other beautiful pieces.\n\n    DETAILS:\n    \n    - 18K Gold filled\n    - Waterproof ☔️ - will not tarnish or fade\n    - Free gift box and pouch\n    \n    They can be worn solo or stacked!",
      photos: [
        {
          url: "https://shoppy-s3-dev.s3.amazonaws.com/cu1yackhk0ec28fj2hy1r9b2a3z6?response-content-disposition=inline%3B%20filename%3D%22jewelry7-1.png%22%3B%20filename%2A%3DUTF-8%27%27jewelry7-1.png&response-content-type=image%2Fpng&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIA37YE2IUIXYAA4OPX%2F20221216%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20221216T194627Z&X-Amz-Expires=300&X-Amz-SignedHeaders=host&X-Amz-Signature=7ba3b99e6bae51d61afcee7aa7b184bbdd160ec60a0c27d1aa806438eae4e499",
        },
      ],
      seller: {
        id: 1,
        email: "user@gmail.com",
        firstName: "user",
        createdAt: "2022-12-15T21:55:05.193Z",
      },
      category: {
        id: 2,
        name: "jewelry",
        label: "Jewelry & Accessories",
      },
      reviews: [
        {
          id: 22,
          createdAt: "2022-12-16T03:28:34.613Z",
          productId: 2,
          body: "It was all 👍 The article meets expectations",
          rating: 3,
          user: {
            id: 5,
            firstName: "Rachel",
          },
        },
        {
          id: 8,
          createdAt: "2022-12-15T21:55:17.041Z",
          productId: 2,
          body: "People are different. People choose different criteria. But if there is a better way among many alternatives, I want to encourage that way by making it comfortable. So that's what I've tried to do.",
          rating: 4,
          user: {
            id: 1,
            firstName: "user",
          },
        },
      ],
    },
    cart: {
      items: {},
      id: 1,
      quantity: 0,
    },
  },
};
```