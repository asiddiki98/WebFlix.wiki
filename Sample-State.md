```js
{
    "entities": {
        "movies": {
            "1": {
                "id": 1,
                "title": "The Hateful Eight",
                "description": "people die",
                "genre_id": "1"
            }
        },
        "users": {
            "1": {
                "id": 1,
                "username": "lil poop"
            }

        },
        "genre": {
            "1":{
                "id": 1,
                "genre": "thriller"
            }
        },
        "watchlist": {
            "1": {
                "id": 1,
                "user_id": 1,
                "movie_id": 1
            }
        }

    },
    "ui": {
        "loading": "true/false"
    },
    "errors": {
        "login": ["Incorrect email/password combination"]
    },
    "session": { "currentUser": 25
    }
    
}

```