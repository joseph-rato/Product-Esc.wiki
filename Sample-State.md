```Javascript
{
  entities: {
    user: {
      1: {
        id: 1,
        email: "justdoit@gmail.com",
        username: 'justdoit',
        website: 'somethinstomgh.com',
        avatar: 'someurl.com',
      },
      2: {
        id: 2,
        email: "justsdfdoit@gmail.com",
        username: 'asjustdoit',
        website: 'somefsthinstomgh.com',
        avatar: 'someurlthad.com',
      },
      3: {
        id: 3,
        email: "justdoitnotnow@gmail.com",
        username: 'justdoitnotnow',
        website: 'sometsdhinstomgh.com',
        avatar: 'someurlthatsnew.com',
      }
    },
    productDiscussion: {
      1: {
        id: 1,
        userId: 1,
        productId: 1,
        commentId: undefined,
        comment: 'WOW SICK', 
      },
      2: {
        id: 2,
        userId: 1,
        productId: 2,
        commentId: 1,
        comment: 'not that sick', 
      },
    product: {
      1: {
        id: 1,
        userId: 1,
        productName: 'flying',
        website: 'flying.com',
        social: 'facebook.com', 'instagram.com', 'linkedin.com', 'angellist.com', 'crunchbase.com']
        photos: 'someurl.com',
        video: 'youtube.com/something',
        description: 'some fat body of text that means nothing',
        around the web: times.com, buzzfeed.com, linkedin.com 
      },
      2: {
        id: 2,
        userId: 3,
        productName: sleeping,
        website: sleeping.com,
        social: 'facebook.com', 'instagram.com', 'linkedin.com', 'angel list.com', 'crunchbase.com'
        photos: 'somothereurl.com',
        video: 'youtube.com/somethingcrazy',
        description: 'some fat body of text that means nothing',
        around the web: 'times.com', 'buzzfeed.com', 'linkedin.com'
  },
    reviews: {
      1: {
        id: 1,
        rating: 0,
        comment: 'wow this is a okay product',
        pro: 'feels legit',
        con: 'not actually flying',
        productId: 1,
        userId: 2,
        time_used: '4 months',
      },
      2: {
        id: 2,
        rating: -1,
        comment: 'wow this is a terrible product i thought i would die',
        pro: 'not actually dead',
        con: 'not actually sleeping or dead',
        productId: 2,
        userId: 3,
        time_used: '8 hours',
      },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    review: ["can't use a product for that long"],
  },
  session: { currentUserId: 25 }
}

```