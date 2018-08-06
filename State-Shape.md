```js
  entities : {
    users: {
      1: {
        id:1,
        fname: 'John',
        lname: 'Bob',
        email: 'JohnB@gmail.com',
        zipCode: 99999,
        Review_id: [2],
        Photo_id: [1]
      }
    },
    businesses: {
      3: {
        id:3,
        latitude: -123.232,
        longitude: 23.219
        city: 'San Francisco',
        zipCode: 98765,
        name: 'Broadway Pizza',
        price: '$$',
        hours: '12:00pm - 9:00pm',
        phone: '(111) 111-1111',
        review_id: [2],
        category_id: [1]
      }
    },
    reviews: {
      2: {
        id:2,
        business_id: 3,
        user_id:1,
        body:'This place is the best!',
        rating: 5
      }
    },
    photos: {
      1: {
        id:1,
        user_id:1,
        business_id:3
      }
    },
    keywords: {
       1: {
        id:1,
        name: 'fast food'
       }
    },
     category: {
       1: {
         id: 1,
         business_id: 3,
         keyword_id: 1
       }
    }
  }


```
