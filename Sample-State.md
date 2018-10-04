```Javascript
{
  entities: {
    user: {
      1: {
        id: 1,
        email: "justdoit@gmail.com",
        username: justdoit,
        website: somethinstomgh.com,
        avatar/picture: someurl.com,
        session_token: justda;dssadfasdoit,
        created_at: 5:55,
        updated_at: 5:56
      },
      2: {
        id: 2,
        email: "justsdfdoit@gmail.com",
        username: asjustdoit,
        website: somefsthinstomgh.com,
        avatar/picture: someurlthad.com,
        session_token: justda;dsssdadfasdoit,
        created_at: 4:55,
        updated_at: 5:56
      },
      3: {
        id: 3,
        email: "justdoitnotnow@gmail.com",
        username: justdoitnotnow,
        website: sometsdhinstomgh.com,
        avatar/picture: someurlthatsnew.com,
        session_token: justda;adssadfasdasdoit,
        created_at: 7:55,
        updated_at: 8:56
      }
    },
    product discussion: {
      1: {
        id: 1,
        user_id: 1,
        product_id: 1,
        comment_id: undefined,
        comment: WOW SICK, 
      },
      2: {
        id: 2,
        user_id: 1,
        product_id: 2,
        comment_id: 1,
        comment: not that sick, 
      },
    product: {
      1: {
        id: 1,
        maker: 1,
        productname: flying,
        website: flying.com,
        social: [facebook.com, instagram.com, linkedin.com, angel list.com, crunchbase]
        photos: someurl.com,
        video: youtube.com/something,
        description: 'some fat body of text that means nothing',
        around the web: times.com, buzzfeed.com, linkedin.com 
      },
      2: {
        id: 2,
        maker: 3,
        productname: sleeping,
        website: sleeping.com,
        social: [facebook.com, instagram.com, linkedin.com, angel list.com, crunchbase.com]
        photos: somothereurl.com,
        video: youtube.com/somethingcrazy,
        description: 'some fat body of text that means nothing',
        around the web: times.com, buzzfeed.com, linkedin.com
  },
    Reviews: {
      1: {
        id: 1,
        rating: 0,
        comment: wow this is a okay product,
        pro: feels legit,
        con: not actually flying,
        product_id: 1,
        user_id: 2,
        time_used: '4 months',
      },
      2: {
        id: 2,
        rating: -1,
        comment: 'wow this is a terrible product i thought i would die',
        pro: not actually dead,
        con: not actually sleeping or dead,
        product_id: 2,
        user_id: 3,
        time_used: '8 hours',
      },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reivew: ["can't use a product for that long"],
  },
  session: { currentUserId: 25 }
}

```