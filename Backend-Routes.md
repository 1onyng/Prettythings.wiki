# HTML
GET / - StaticPagesController#root
# API Endpoints
## users
* GET /api/users/:id - returns user's profile page
* POST /api/users - create user
## session
* POST /api/session - log in
* DELETE /api/session - log out 
## posts
* GET /api/posts - return posts from users
* GET /api/posts/:id - return specific post
* POST /api/posts/ - create new post
* PATCH /api/posts/:id - edit specific post
* DELETE /api/posts/:id - delete specific post
## comments
* POST /api/comments/:id - create comment
* DELETE /comments/:id - remove comment
## likes
* POST /api/likes/:id - like a post
* DELETE /api/likes/:id - remove like
## follows
* POST /api/follows/:id - follow user
* DELETE /api/follows/:id - unfollow user