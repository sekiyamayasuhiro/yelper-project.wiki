## User-Facing Routes

### `/`
#### Home Page
- **Description**: Displays recent user reviews and popular business categories.

### `/login`
#### Login Modal
- **Description**: Displays a login form and an option to log in as a demo user.

### `/signup`
#### Signup Modal
- **Description**: Displays a form to create a new account.

### `/businesses`
#### View Businesses
- **Description**: Displays a list of all businesses in the platform's database. The list can be filtered by name, category, and/or price.

### `/businesses/:businessId`
#### View Business Details Page
- **Description**: Displays detailed information about a specific business, including user reviews. Logged-in users can add photos and write reviews. Users can also view all images associated with the business.

### `/businesses/new`
#### Create Business Page
- **Description**: Displays a form to submit details for creating a new business.

### `/businesses/:businessId/images`
#### Images Modal
- **Description**: Displays all images associated with a specific business.

### `/businesses/:businessId/addPhoto`
#### Add Image Modal
- **Description**: Allows logged-in users to upload and add a photo to the specific business.

### `/writeareview`
#### Choose Business to Write a Review
- **Description**: Displays a list of all businesses. The list can be filtered by name, category, and/or price to choose a business to write a review for.

### `/writeareview/biz/:businessId`
#### Create Review Page
- **Description**: Displays a form to write and submit a review for a specific business.

### `/user_details`
#### User Details Page
- **Description**: Displays the logged-in user’s profile. Users can access their reviews and uploaded photos from this page.

### `/user_details_reviews_self`
#### User Reviews Page
- **Description**: Displays all the reviews written by the logged-in user.

### `/user_local_photos`
#### User Photos Page
- **Description**: Displays all the photos uploaded by the logged-in user.
