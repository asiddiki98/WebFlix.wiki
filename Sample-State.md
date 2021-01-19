```js
{
    entities: {
        videos: {
            1: {
                id: 1,
                title: "The Hateful Eight",
                description: "people die",
                videoUrl: "video_url",
                genre_id: 1
            },
            2: {
                id: 2,
                title: "That 70's Show",
                description: "people laugh",
                videoUrl: "video_url",
                genre_id: 2
            }

        },
        series: {
            1: {
                id: 1,
                video_id: 2
        },
        seasons: {
            1: {
                id: 1,
                series_id: 1,
                seasons: 8
        },
        users: {
            1: {
                id: 1,
                username: "lil poop"
                watchlist: [1, 2]
            }

        },
        genre: {
            1:{
                id: 1,
                genre: "Western"
            },
            2:{
                id: 2,
                genre: "Comedy"
            }
        },
        watchlist: {
            1: {
                id: 1,
                user_id: 1,
                movie_id: 1
            }
        }

    },
    ui: {
        loading: true/false
    },
    errors: {
        login: ["Incorrect email/password combination"]
    },
    session: { 
         currentUser: 1
    }
    
}

```