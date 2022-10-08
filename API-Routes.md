## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

- Request: endpoints that require authentication
- Error Response: Require authentication

  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

- Request: endpoints that require proper authorization
- Error Response: Require proper authorization

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```

### Get the Current User

Returns the information about the current user that is logged in.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/session
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "email": "john.smith@gmail.com",
      "username": "JohnSmith"
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

- Require Authentication: false
- Request

  - Method: POST
  - URL: /api/session
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "credential": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "token": ""
    }
    ```

- Error Response: Invalid credentials

  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "credential": "Email or username is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

- Require Authentication: false
- Request

  - Method: POST
  - URL: /api/users
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "secret password"
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "token": ""
    }
    ```

- Error response: User already exists with the specified email

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

- Error response: User already exists with the specified username

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "username": "User with that username already exists"
      }
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
        "username": "Username is required"
      }
    }
    ```
## Decks

### Get all Decks of the Current User

Returns all the Decks created by the current user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/decks/current
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Decks": [
        {
          "id": 1,
          "userId": 1,
          "name": "Deck",
          "description": "This is a powerful deck!",
          "image_url": "preview image url",
          "card_ids": [1,2,3...]
        }
      ]
    }
    ```

### Get all Decks

Returns all the Decks.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/decks
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Decks": [
        {
          "id": 1,
          "userId": 1,
          "name": "Deck",
          "description": "This is a powerful deck!",
          "image_url": "preview image url",
          "card_ids": [1,2,3...]
        }
      ]
    }
    ```

### Get details of a Deck by id

Returns the details of a Deck specified by its id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/decks/:deckId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

   ```json
        {
        {
          "id": 1,
          "userId": 1,
          "name": "Deck",
          "description": "This is a powerful deck!",
          "image_url": "preview image url",
          "card_ids": [1,2,3...]
        }
    }
    ```
* Error response: Couldn't find a Deck with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Deck couldn't be found",
      "statusCode": 404
    }
    ```

### Create a Deck

Creates and returns a new deck.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/decks
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
        {
          "name": "Deck",
          "description": "This is a powerful deck!",
          "image_url": "preview image url",
          "card_ids": [1,2,3...]
        }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          "id": 1,
          "userId": 1,
          "name": "Deck",
          "description": "This is a powerful deck!",
          "image_url": "preview image url",
          "card_ids": [1,2,3...]
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
          "name": "Name is required",
          "description": "Description is required",
          "image_url": "Image url is required"
      }
    }
    ```

### Update a Deck by id

Updates and returns an existing business.

* Require Authentication: true
* Require proper authorization: Deck must belong to the current user
* Request
  * Method: PUT
  * URL: /api/decks/:deckId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          "id": 1,
          "userId": 1,
          "name": "Deck",
          "description": "This is a powerful deck!-edited",
          "image_url": "preview image url",
          "card_ids": [1,2,3...]
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
        {
          "id": 1,
          "userId": 1,
          "name": "Deck",
          "description": "This is a powerful deck!-edited",
          "image_url": "preview image url",
          "card_ids": [1,2,3...]
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "name": "Name is required",
          "description": "Description is required",
          "image_url": "Image url is required",
      }
    }
    ```

* Error response: Couldn't find a Deck with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Deck couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a Deck by id

Deletes an existing deck.

* Require Authentication: true
* Require proper authorization: Deck must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/decks/:deckId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a Deck with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Deck couldn't be found",
      "statusCode": 404
    }
    ```

## Comments

### Get all Comments of the Current User

Returns all the comments written by the current user.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/comments/current
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Comments": [
        {
          "id": 1,
          "user_id": 1,
          "deck_id": 1,
          "comment_body": "This deck looks amazing!",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "User": {
            "id": 1,
            "firstName": "John",
            "lastName": "Smith"
          },
      ]
    }
    ```

### Get all Comments by a Deck's id

Returns all the comments that belong to a deck specified by id.

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/decks/:deckId/comments
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
     {
      "Comments": [
        {
          "id": 1,
          "user_id": 1,
          "deck_id": 1,
          "comment_body": "This deck looks amazing!",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "User": {
            "id": 1,
            "firstName": "John",
            "lastName": "Smith"
          },
      ]
    }
    ```

- Error response: Couldn't find a Comment with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Comment couldn't be found",
      "statusCode": 404
    }
    ```

### Create a Comment for a Deck based on the Deck's id

Create and return a new comment for a deck specified by id.

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/decks/:deckId/comments
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "review": "This deck looks amazing!",
      "stars": 5
    }
    ```

- Successful Response

  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
          "id": 1,
          "user_id": 1,
          "deck_id": 1,
          "comment_body": "This deck looks amazing!",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "User": {
            "id": 1,
            "firstName": "John",
            "lastName": "Smith"
          },
    }
    ```

- Error Response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "comment": "Comment text is required",
      }
    }
    ```

### Edit a Comment

Update and return an existing comment.

- Require Authentication: true
- Require proper authorization: Comment must belong to the current user
- Request

  - Method: PUT
  - URL: /api/comments/:comment
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "review": "This was an awesome spot!",
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "user_id": 1,
      "deck_id": 1,
      "comment_body": "This is a powerful deck!",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-20 10:06:40"
    }
    ```

- Error Response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "comment_body": "Comment text is required",
      }
    }
    ```

### Delete a Comment

Delete an existing comment.

- Require Authentication: true
- Require proper authorization: Comment must belong to the current user
- Request

  - Method: DELETE
  - URL: /api/comments/:commentId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

- Error response: Couldn't find a Comment with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Comment couldn't be found",
      "statusCode": 404
    }
    ```