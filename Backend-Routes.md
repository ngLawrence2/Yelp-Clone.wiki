## Backend Routes

## HTML

* `GET / StaticPagesController#root` 

## API Endpoints

### Users

* `POST /api/users` - sign up 

### Session 

* `POST /api/session` - log in
* `DELETE /api/session` - log out

### Business 

* `GET /api/businesses` -returns relevant businesses(filtered by data/params)
* `GET /api/businesses/:id` -return a business

### Reviews

* `POST /api/businesses/:business_id/reviews` - post a review for a business
* `DELETE /api/businesses/:business_id/reviews` - deletes a review for a business
* `PATCH /api/businesses/:business_id/reviews` - edits a review for a business

### Photos

* `POST /api/businesses/:business_id/photos` - posts a photo for a business
* `DELETE /api/businesses/:business_id/photos` - deletes a photo for a business


