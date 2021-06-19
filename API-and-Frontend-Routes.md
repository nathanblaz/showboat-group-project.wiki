## API Routes

### auth routes 

- GET
    - `api/auth/login`
    - `api/auth/logout`
    - `api/auth/signup`
    - `api/auth/unauthorized`

- POST
    - `api/auth/login`
    - `api/auth/logout`
    - `api/auth/signup`

### photos

- GET
    - `api/photos`

- POST
    - `api/photos`

- PUT
    - `api/photos/:id` 

- DELETE
    - `api/photos/:id`

### albums

- GET
    - `api/albums`

- POST
    - `api/albums`

- PUT
    - `api/albums/:id` 

- DELETE
    - `api/albums/:id`

### comments

- POST
    - `api/comments`

- PUT
    - `api/comments/:id` 

- DELETE
    - `api/comments/:id`

### tags

- GET
    - `api/tags`

- POST
    - `api/tags`

- PUT
    - `api/tags/:id` 

## Frontend Routes

### users

- `/login` Renders a login form
- `/signup` Renders a signup form
- `/users/:id` Renders a specific user page

### photos

- `/users/:id/photos/` Renders a users photos page
- `/users/:id/photos/:id` Renders a specific photos page. Comments and tags also render on this page.

### albums

- `/users/:id/albums/` Renders a users photos page
- `/users/:id/albums/:id` Renders a specific photos page

