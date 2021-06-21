## API Routes

### Auth routes 

- GET
    - `api/auth/login`
    - `api/auth/logout`
    - `api/auth/signup`
    - `api/auth/unauthorized`

- POST
    - `api/auth/login`
    - `api/auth/logout`
    - `api/auth/signup`

### Photos routes

- GET
    - `api/photos`

- POST
    - `api/photos`

- PUT
    - `api/photos/:id` 

- DELETE
    - `api/photos/:id`

### Albums routes

- GET
    - `api/albums`

- POST
    - `api/albums`

- PUT
    - `api/albums/:id` 

- DELETE
    - `api/albums/:id`

### Comments routes

- POST
    - `api/comments`

- PUT
    - `api/comments/:id` 

- DELETE
    - `api/comments/:id`

### Tags routes 

- GET
    - `api/tags`

- POST
    - `api/tags`

- PUT
    - `api/tags/:id` 

## Frontend Routes

### Users routes

- `/login` Renders a login form
- `/signup` Renders a signup form
- `/users/:id` Renders a specific user page

### Photos routes

- `/users/:id/upload/` Renders a photo upload page 
- `/users/:id/photos/` Renders an users photos page
- `/users/:id/photos/:id` Renders a specific photos page. Comments and tags also render on this page.

### Albums routes

- `/users/:id/albums/` Renders a users photos page
- `/users/:id/albums/:id` Renders a specific photos page

