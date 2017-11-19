# Routes# 

# HTML 
+ `GET / StaticPagesController#root`

# API Endpoints #

**users**
- `GET /api/users` - returns the user information for the user search feature
- `POST /api/users` - sign up

**session**
- `POST /api/session` -login
- `DELETE /api/session` -logout

**posts**
- `GET /api/posts` -returns relevant posts (filtered by data/params)
- `GET /api/posts/:id` - returns post
- `POST /api/posts` - creates a post
- `PATCH /api/posts/:id` -edit a post
- `DELETE /api/posts/:id` -remove a post

**likes**
- `POST /api/likes` - like a post
- `DELETE /api/likes` - unlike a post

**follows**
- `POST /api/likes` - follow a user
- `DELETE /api/likes` - unfollow a user

# Frontend Routes #
- `/login`
- `/signup`
- `/feed` - post feed, homepage
- `/users/:userID` -user profile
- `/posts/new` - create a new post
- `/posts/:postId` - show a post
- `/posts/:postId/edit` - edit a post