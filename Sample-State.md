```js
{
  entities: {
    trails: {
      1: {
        id: 1,
        name: 
        location: 
        description:
        length:
        difficulty:
        elevationGain:
        routeType:
        usage:
        parkID:
        latitude:
        longitude:  
      },
    },
    parks: {
        1: {
            id: 
            name: 
            description:
            state:
            country:
            longitude:
            latitude:
            trailID:
        }
    },
    reviews: {
        1: {
            id: 
            date: 
            rating:
            review:
            activity:
            activity_date:
            trailID:
        }
    },
    photos: {
        1: {
            id:
            caption: 
            trailID:
            userID:
        }
    },
    labels: {
        1: {
            id:
            name:
            trailID:
            reviewID:
        }
    }
    users: {
      1: {
        id: 1,
        firstName: "Nikol"       
        lastName:  "Pashinyan"
        email:
        aboutMe:
        city:
        state:
        country:
        privacy:
        photo: (?)
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Review body cannot be blank"],
  },
  session: { currentUserId: 1 }
}