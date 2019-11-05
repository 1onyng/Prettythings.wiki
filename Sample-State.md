{
 entities: {
   users: {
     1: { 
      id: 1,
      username: "Joe",
      email: "joe@gmail.com"
      postIds: [1],
      followerIds: [2]     
     },
     2: {
      id: 2,
      username: "Geoff",
      email: "geoff@gmail.com" 
      postIds: [2, 3],
      followerIds: [1, 3]     
     }
   },
   posts: {
     1: { 
      id: 1,
      user_id: 2,
      image_url: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg",
      likeIds: [6, 3],
      commentIds: [2, 3]       
     },
     2: {
      id: 2,
      user_id: 1,
      image_url: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg",
      likeIds: [2, 8],
      commentIds: [5, 3]        
     }
   },
   likes: {
     1: {
       id: 1,
       user_id: 3,
       post_id: 5,
     },
     2: {
       id: 2,
       user_id: 2,
       post_id: 1,
     }
   }
 },
   comments: {
     1: {
       id: 1,
       user_id: 4,
       post_id: 6,
       body: "Awesome photo!"
     },
     2: {
       id: 2,
       user_id: 7,
       post_id: 2,
       body: "Cute dog!"
     }
   }
   follows: {
     1: {
       id: 1,
       follower_id: 4,
       followed_id: 6
     },
     2: {
       id: 2,
       follower_id: 7,
       followed_id: 9
     }
   }
 },
 ui: {
   loading: true/false
 },
 errors: {
   login: ["Incorrect username/password combination"],
   postForm: [“Photo was not uploaded“],
 },
 session: { currentUserId: 1 }