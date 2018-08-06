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
* `/businesses`
   * `businessIndex`
        * `businessIndexItem`
* `/businesses/:business_id`
   * `businessComponent`
      * `businessReviews`
* `/businesses/:business_id/review`
   * `reviewForm`
* `/review/:review_id`
   * `editReviewForm`
* `/businesses/photos
   * `businessPhotosIndex`
      * `businessPhotoItem`