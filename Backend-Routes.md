## USER AUTHENTICATION/AUTHORIZATION

### Authenticate User

Checks if the current user is authenticated.

-   **Require Authentication**: false
-   **Request**
    -   **Method**: GET
    -   **URL**: `/api/auth/`
    -   **Body**: none
-   **Successful Response**
    -   **Status Code**: 200
    -   **Headers**:
        -   Content-Type: application/json
    -   **Body**:
        ```json
        {
            "id": 1,
            "first_name": "John",
            "last_name": "Doe",
            "email": "johndoe@example.com"
        }
        ```
-   **Error Response**
    -   **Status Code**: 401 Unauthorized
    -   **Body**:
        ```json
        {
            "errors": {
                "message": "Unauthorized"
            }
        }
        ```

---

### Login User

Logs a user into the system.

-   **Require Authentication**: false
-   **Request**
    -   **Method**: POST
    -   **URL**: `/api/auth/login`
    -   **Headers**:
        -   Content-Type: application/json
    -   **Body**:
        ```json
        {
            "email": "johndoe@example.com",
            "password": "password123"
        }
        ```
-   **Successful Response**
    -   **Status Code**: 200
    -   **Headers**:
        -   Content-Type: application/json
    -   **Body**:
        ```json
        {
            "id": 1,
            "first_name": "John",
            "last_name": "Doe",
            "email": "johndoe@example.com",
            "username": "johndoe"
        }
        ```
-   **Error Response**
    -   **Status Code**: 401 Unauthorized
    -   **Body**:
        ```json
        {
            "errors": {
                "email": "Invalid email or password"
            }
        }
        ```

---

### Logout User

Logs out the currently authenticated user.

-   **Require Authentication**: true
-   **Request**
    -   **Method**: GET
    -   **URL**: `/api/auth/logout`
    -   **Body**: none
-   **Successful Response**
    -   **Status Code**: 200
    -   **Headers**:
        -   Content-Type: application/json
    -   **Body**:
        ```json
        {
            "message": "User logged out"
        }
        ```

---

### Sign Up User

Creates a new user and logs them in.

-   **Require Authentication**: false
-   **Request**
    -   **Method**: POST
    -   **URL**: `/api/auth/signup`
    -   **Headers**:
        -   Content-Type: application/json
    -   **Body**:
        ```json
        {
            "first_name": "John",
            "last_name": "Doe",
            "username": "johndoe",
            "email": "johndoe@example.com",
            "password": "password123"
        }
        ```
-   **Successful Response**
    -   **Status Code**: 201
    -   **Headers**:
        -   Content-Type: application/json
    -   **Body**:
        ```json
        {
            "id": 1,
            "first_name": "John",
            "last_name": "Doe",
            "email": "johndoe@example.com",
            "username": "johndoe"
        }
        ```
-   **Error Response**
    -   **Status Code**: 401 Unauthorized
    -   **Body**:
        ```json
        {
            "errors": {
                "email": "Email already exists",
                "username": "Username already exists"
            }
        }
        ```

---

### Unauthorized Access

Returns an unauthorized JSON response when authentication fails.

-   **Require Authentication**: false
-   **Request**
    -   **Method**: GET
    -   **URL**: `/api/auth/unauthorized`
    -   **Body**: none
-   **Error Response**
    -   **Status Code**: 401 Unauthorized
    -   **Body**:
        ```json
        {
            "errors": {
                "message": "Unauthorized"
            }
        }
        ```

---

## BUSINESSES

### Get All Businesses

Fetches a list of all businesses in the platform.

-   **Require Authentication**: false
-   **Request**
    -   **Method**: GET
    -   **URL**: `/api/businesses`
    -   **Body**: none
-   **Successful Response**
    -   **Status Code**: 200
    -   **Headers**:
        -   Content-Type: application/json
    -   **Body**:
        ```json
        {
            "Businesses": [
                {
                    "id": 1,
                    "owner_id": 2,
                    "name": "Lazy Gym",
                    "address": "123 Hello St",
                    "city": "San Mateo",
                    "state": "CA",
                    "country": "USA",
                    "postal_code": "94403",
                    "lat": 37.53,
                    "lng": -122.3,
                    "category": "Gyms",
                    "phone_number": "415-123-4567",
                    "website": "www.lazygym.com",
                    "description": "Welcome to Lazy Gym!",
                    "price": 3,
                    "created_at": "2023-09-10T00:00:00",
                    "updated_at": "2023-09-10T00:00:00",
                    "images": [
                        {
                            "id": 1,
                            "url": "https://example.com/image1.jpg"
                        }
                    ],
                    "reviews": [
                        {
                            "id": 1,
                            "user_id": 1,
                            "rating": 5,
                            "review_text": "Great gym!"
                        }
                    ],
                    "avgRating": 5.0,
                    "numReviews": 1,
                    "firstReviewText": "Great gym!"
                }
            ]
        }
        ```

---

### Get Business by ID

Fetches detailed information about a specific business.

-   **Require Authentication**: false
-   **Request**
    -   **Method**: GET
    -   **URL**: `/api/businesses/:business_id`
    -   **Body**: none
-   **Successful Response**
    -   **Status Code**: 200
    -   **Headers**:
        -   Content-Type: application/json
    -   **Body**:
        ```json
        {
            "id": 1,
            "owner_id": 2,
            "name": "Lazy Gym",
            "address": "123 Hello St",
            "city": "San Mateo",
            "state": "CA",
            "country": "USA",
            "postal_code": "94403",
            "lat": 37.53,
            "lng": -122.3,
            "category": "Gyms",
            "phone_number": "415-123-4567",
            "website": "www.lazygym.com",
            "description": "Welcome to Lazy Gym!",
            "price": 3,
            "created_at": "2023-09-10T00:00:00",
            "updated_at": "2023-09-10T00:00:00",
            "images": [
                {
                    "id": 1,
                    "url": "https://example.com/image1.jpg"
                }
            ],
            "reviews": [
                {
                    "id": 1,
                    "user_id": 1,
                    "rating": 5,
                    "review_text": "Great gym!"
                }
            ],
            "avgRating": 5.0,
            "numReviews": 1,
            "firstReviewText": "Great gym!"
        }
        ```
-   **Error Response**
    -   **Status Code**: 404 Not Found
    -   **Body**:
        ```json
        {
            "message": "Business not found"
        }
        ```

---

### Create Business

Creates a new business in the platform.

-   **Require Authentication**: true
-   **Request**
    -   **Method**: POST
    -   **URL**: `/api/businesses`
    -   **Headers**:
        -   Content-Type: application/json
    -   **Body**:
        ```json
        {
            "name": "Lazy Gym",
            "address": "123 Hello St",
            "city": "San Mateo",
            "state": "CA",
            "country": "USA",
            "postal_code": "94403",
            "lat": 37.53,
            "lng": -122.3,
            "category": "Gyms",
            "phone_number": "415-123-4567",
            "website": "www.lazygym.com",
            "description": "Welcome to Lazy Gym!",
            "price": 3
        }
        ```
-   **Successful Response**
    -   **Status Code**: 201
    -   **Headers**:
        -   Content-Type: application/json
    -   **Body**:
        ```json
        {
            "id": 1,
            "owner_id": 2,
            "name": "Lazy Gym",
            "address": "123 Hello St",
            "city": "San Mateo",
            "state": "CA",
            "country": "USA",
            "postal_code": "94403",
            "lat": 37.53,
            "lng": -122.3,
            "category": "Gyms",
            "phone_number": "415-123-4567",
            "website": "www.lazygym.com",
            "description": "Welcome to Lazy Gym!",
            "price": 3,
            "created_at": "2023-09-10T00:00:00",
            "updated_at": "2023-09-10T00:00:00",
            "images": [],
            "reviews": [],
            "avgRating": null,
            "numReviews": 0,
            "firstReviewText": null
        }
        ```
-   **Error Response**
    -   **Status Code**: 400 Bad Request
    -   **Body**:
        ```json
        {
            "errors": {
                "name": "Name is required",
                "address": "Address is required"
            }
        }
        ```

---

### Edit Business

Updates the details of an existing business.

-   **Require Authentication**: true
-   **Require Authorization**: Business must belong to the current user.
-   **Request**
    -   **Method**: PUT
    -   **URL**: `/api/businesses/:business_id`
    -   **Headers**:
        -   Content-Type: application/json
    -   **Body**:
        ```json
        {
            "name": "Updated Gym Name",
            "address": "456 Updated St",
            "city": "San Mateo",
            "state": "CA",
            "country": "USA",
            "postal_code": "94403",
            "lat": 37.53,
            "lng": -122.3,
            "category": "Gyms",
            "phone_number": "415-123-4567",
            "website": "www.updatedgym.com",
            "description": "Updated description",
            "price": 4
        }
        ```
-   **Successful Response**
    -   **Status Code**: 200
    -   **Body**:
        ```json
        {
            "id": 1,
            "owner_id": 2,
            "name": "Updated Gym Name",
            "address": "456 Updated St",
            "city": "San Mateo",
            "state": "CA",
            "country": "USA",
            "postal_code": "94403",
            "lat": 37.53,
            "lng": -122.3,
            "category": "Gyms",
            "phone_number": "415-123-4567",
            "website": "www.updatedgym.com",
            "description": "Updated description",
            "price": 4,
            "created_at": "2023-09-10T00:00:00",
            "updated_at": "2023-09-11T00:00:00",
            "images": [
                {
                    "id": 1,
                    "url": "https://example.com/image1.jpg"
                }
            ],
            "reviews": [
                {
                    "id": 1,
                    "user_id": 1,
                    "rating": 5,
                    "review_text": "Great gym!"
                }
            ],
            "avgRating": 5.0,
            "numReviews": 1,
            "firstReviewText": "Great gym!"
        }
        ```
-   **Error Response**
    -   **Status Code**: 404 Not Found
    -   **Body**:
        ```json
        {
            "message": "Business not found"
        }
        ```
    -   **Status Code**: 403 Forbidden
    -   **Body**:
        ```json
        {
            "message": "Forbidden"
        }
        ```

### Delete Business

Deletes a business from the platform.

-   **Require Authentication**: true
-   **Require Authorization**: Business must belong to the current user.
-   **Request**
    -   **Method**: DELETE
    -   **URL**: `/api/businesses/:business_id`
    -   **Body**: none
-   **Successful Response**
    -   **Status Code**: 200
    -   **Body**:
        ```json
        {
            "message": "Successfully deleted"
        }
        ```
-   **Error Response**
    -   **Status Code**: 404 Not Found
    -   **Body**:
        ```json
        {
            "message": "Business not found"
        }
        ```

---

### Search Businesses

Fetches businesses based on search parameters like name, category, and price.

-   **Require Authentication**: false
-   **Request**
    -   **Method**: GET
    -   **URL**: `/api/businesses/search`
    -   **Query Parameters**:
        -   `name` (optional): Search for businesses by name.
        -   `category` (optional): Filter businesses by category.
        -   `price` (optional): Filter businesses by price level.
-   **Successful Response**
    -   **Status Code**: 200
    -   **Body**:
        ```json
        [
            {
                "id": 1,
                "name": "Lazy Gym",
                "category": "Gyms",
                "price": 3
            },
            {
                "id": 2,
                "name": "Ramen Nag",
                "category": "Restaurants",
                "price": 2
            }
        ]
        ```

---

### Get Reviews for a Business

Fetches all reviews for a specific business by its ID.

-   **Require Authentication**: false
-   **Request**
    -   **Method**: GET
    -   **URL**: `/api/businesses/:business_id/reviews`
    -   **Body**: none
-   **Successful Response**
    -   **Status Code**: 200
    -   **Body**:
        ```json
        [
            {
                "id": 1,
                "user_id": 1,
                "rating": 5,
                "review_text": "Great gym!",
                "yelper_name": "John"
            },
            {
                "id": 2,
                "user_id": 2,
                "rating": 4,
                "review_text": "Nice equipment.",
                "yelper_name": "Jane"
            }
        ]
        ```

---

### Create Review for Business

Creates a new review for a specific business.

-   **Require Authentication**: true
-   **Request**
    -   **Method**: POST
    -   **URL**: `/api/businesses/:business_id/reviews`
    -   **Headers**:
        -   Content-Type: application/json
    -   **Body**:
        ```json
        {
            "rating": 5,
            "review_text": "Great gym!"
        }
        ```
-   **Successful Response**
    -   **Status Code**: 201
    -   **Body**:
        ```json
        {
            "id": 1,
            "user_id": 1,
            "business_id": 1,
            "rating": 5,
            "review_text": "Great gym!"
        }
        ```
-   **Error Response**
    -   **Status Code**: 400 Bad Request
    -   **Body**:
        ```json
        {
            "errors": {
                "rating": "Rating is required",
                "review_text": "Review text is required"
            }
        }
        ```

---

### Get Business Images

Fetches all images for a specific business.

-   **Require Authentication**: false
-   **Request**
    -   **Method**: GET
    -   **URL**: `/api/businesses/:business_id/images`
    -   **Body**: none
-   **Successful Response**
    -   **Status Code**: 200
    -   **Body**:
        ```json
        [
            {
                "id": 1,
                "url": "https://example.com/image1.jpg"
            },
            {
                "id": 2,
                "url": "https://example.com/image2.jpg"
            }
        ]
        ```

---

### Add Image to Business

Uploads an image for a specific business.

-   **Require Authentication**: true
-   **Request**
    -   **Method**: POST
    -   **URL**: `/api/businesses/:business_id/images`
    -   **Headers**:
        -   Content-Type: application/json
    -   **Body**:
        ```json
        {
            "url": "https://example.com/image.jpg"
        }
        ```
-   **Successful Response**
    -   **Status Code**: 201
    -   **Body**:
        ```json
        {
            "id": 1,
            "url": "https://example.com/image.jpg"
        }
        ```
-   **Error Response**
    -   **Status Code**: 400 Bad Request
    -   **Body**:
        ```json
        {
            "errors": {
                "url": "Image URL is required"
            }
        }
        ```

---

### Get Current User’s Businesses

Fetches all businesses owned by the currently authenticated user.

-   **Require Authentication**: true
-   **Request**
    -   **Method**: GET
    -   **URL**: `/api/businesses/user_businesses`
    -   **Body**: none
-   **Successful Response**
    -   **Status Code**: 200
    -   **Body**:
        ```json
        [
            {
                "id": 1,
                "name": "Lazy Gym",
                "address": "123 Hello St",
                "city": "San Mateo",
                "state": "CA",
                "category": "Gyms"
            }
        ]
        ```

---

### Upload Business Image to AWS (Optional)

Uploads an image to AWS S3 for a specific business.

-   **Require Authentication**: true
-   **Request**
    -   **Method**: POST
    -   **URL**: `/api/businesses/:business_id/images/upload`
    -   **Body**: FormData containing the image file.
-   **Successful Response**
    -   **Status Code**: 200
    -   **Body**:
        ```json
        {
            "message": "Image uploaded successfully",
            "url": "https://s3.amazonaws.com/yourbucket/image.jpg"
        }
        ```
-   **Error Response**
    -   **Status Code**: 400 Bad Request
    -   **Body**:
        ```json
        {
            "error": "Unexpected error occurred"
        }
        ```

---

## REVIEWS

### Get All Reviews

Fetches a list of all reviews in the platform.

-   **Require Authentication**: false
-   **Request**
    -   **Method**: GET
    -   **URL**: `/api/reviews`
    -   **Body**: none
-   **Successful Response**
    -   **Status Code**: 200
    -   **Headers**:
        -   Content-Type: application/json
    -   **Body**:
        ```json
        [
            {
                "id": 1,
                "user_id": 1,
                "business_id": 1,
                "rating": 5,
                "review_text": "Great place!",
                "created_at": "2023-09-10T00:00:00",
                "updated_at": "2023-09-10T00:00:00",
                "yelper_name": "John D.",
                "business": "Lazy Gym",
                "price": 3,
                "category": "Gyms"
            }
        ]
        ```

---

### Get Current User’s Reviews

Fetches all reviews written by the currently logged-in user.

-   **Require Authentication**: true
-   **Request**
    -   **Method**: GET
    -   **URL**: `/api/reviews/current`
    -   **Body**: none
-   **Successful Response**
    -   **Status Code**: 200
    -   **Body**:
        ```json
        [
            {
                "id": 1,
                "user_id": 1,
                "business_id": 1,
                "rating": 5,
                "review_text": "Great place!",
                "created_at": "2023-09-10T00:00:00",
                "updated_at": "2023-09-10T00:00:00",
                "yelper_name": "John D.",
                "business": {
                    "name": "Lazy Gym",
                    "category": "Gyms",
                    "address": "San Mateo, CA",
                    "url": "https://example.com/image1.jpg"
                }
            }
        ]
        ```

---

### Update Review

Updates an existing review written by the currently logged-in user.

-   **Require Authentication**: true
-   **Request**
    -   **Method**: PUT
    -   **URL**: `/api/reviews/:review_id`
    -   **Headers**:
        -   Content-Type: application/json
    -   **Body**:
        ```json
        {
            "rating": 4,
            "review_text": "Nice place!"
        }
        ```
-   **Successful Response**
    -   **Status Code**: 200
    -   **Body**:
        ```json
        {
            "id": 1,
            "user_id": 1,
            "business_id": 1,
            "rating": 4,
            "review_text": "Nice place!",
            "created_at": "2023-09-10T00:00:00",
            "updated_at": "2023-09-11T00:00:00",
            "yelper_name": "John D."
        }
        ```
-   **Error Response**
    -   **Status Code**: 400 Bad Request
    -   **Body**:
        ```json
        {
            "errors": {
                "rating": "Rating is required",
                "review_text": "Review text is required"
            }
        }
        ```
    -   **Status Code**: 404 Not Found
    -   **Body**:
        ```json
        {
            "message": "Review could not be found"
        }
        ```
    -   **Status Code**: 403 Unauthorized
    -   **Body**:
        ```json
        {
            "message": "Unauthorized"
        }
        ```

---

### Delete Review

Deletes an existing review written by the currently logged-in user.

-   **Require Authentication**: true
-   **Request**
    -   **Method**: DELETE
    -   **URL**: `/api/reviews/:review_id`
    -   **Body**: none
-   **Successful Response**
    -   **Status Code**: 200
    -   **Body**:
        ```json
        {
            "message": "Successfully deleted"
        }
        ```
-   **Error Response**
    -   **Status Code**: 404 Not Found
    -   **Body**:
        ```json
        {
            "message": "Review could not be found"
        }
        ```
    -   **Status Code**: 403 Unauthorized
    -   **Body**:
        ```json
        {
            "message": "Unauthorized"
        }
        ```

---

## IMAGES

### Get All Images by User

Fetches all images uploaded by a specific user.

-   **Require Authentication**: true
-   **Request**
    -   **Method**: GET
    -   **URL**: `/api/users/:userid/images`
    -   **Body**: none
-   **Successful Response**
    -   **Status Code**: 200
    -   **Headers**:
        -   Content-Type: application/json
    -   **Body**:
        ```json
        [
            {
                "id": 1,
                "user_id": 1,
                "business_id": 1,
                "business_name": "Lazy Gym",
                "url": "https://example.com/image1.jpg",
                "created_at": "2023-09-10T00:00:00",
                "updated_at": "2023-09-10T00:00:00"
            }
        ]
        ```
-   **Error Response**
    -   **Status Code**: 403 Unauthorized
    -   **Body**:
        ```json
        {
            "message": "Unauthorized"
        }
        ```

---

### Delete Business Image

Deletes an image that belongs to a specific business and is owned by the currently logged-in user.

-   **Require Authentication**: true
-   **Request**
    -   **Method**: DELETE
    -   **URL**: `/api/business-images/:image_id`
    -   **Body**: none
-   **Successful Response**
    -   **Status Code**: 200
    -   **Body**:
        ```json
        {
            "message": "Successfully deleted"
        }
        ```
-   **Error Response**
    -   **Status Code**: 404 Not Found
    -   **Body**:
        ```json
        {
            "message": "Image could not be found"
        }
        ```
    -   **Status Code**: 403 Unauthorized
    -   **Body**:
        ```json
        {
            "message": "Unauthorized"
        }
        ```
