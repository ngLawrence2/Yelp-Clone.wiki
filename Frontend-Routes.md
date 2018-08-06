## Components

* Root 
   * App
       * NavBar
       * Main Component
       * Footer 

### Routes 

* `/`
   * `Splash`
* `/login`
   * `SessionForm`
* `/users/:user_id/reviews` 
    * `userReviews`
       * `businessReveiws`
* `/businesses`
   * `businessIndex`
        * `businessIndexItem`
* `/businesses/:business_id`
   * `businessComponent`
      * `businessReviews`
          * `businessPhotoItem`
* `/businesses/:business_id/review`
   * `reviewForm`
* `/review/:review_id`
   * `editReviewForm`
* `/businesses/photos`
   * `businessPhotosIndex`
      * `businessPhotoItem`