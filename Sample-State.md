```js
{
  entities: {
    trails: {
      1: {
        id: 1,
        name: "Sykes Hot Springs via Pine Ridge Trail",
        difficulty: "hard",
        summary: "Sykes Hot Springs via Pine Ridge Trail is a 19.5 mile heavily 
                 trafficked out and back trail located near Big Sur, California 
                 that features hot springs and is rated as difficult. The trail 
                 offers a number of activity options and is accessible year- 
                 round. Dogs are also able to use this trail.",
        description: "Big Sur has many great destinations, but Sykes Hot 
                     Springs is definitely near the top of the list for anyone 
                     who has been there.  It is roughly 9-10 miles to the Skyes 
                     campground, and limited climbing after the first 2 hours 
                     (which can be steep at times, and tiring in the direct 
                     sun).  It is possible to treat it as a day hike, but it is 
                     recommended to take some time for the hike, as there are 
                     rolling green hills, several waterfalls, and wildflowers 
                     throughout the trail, none of which should be missed.

                     The hot springs is about 8 feet across and a couple of 
                     feet deep--about the size for 4 adults, and it stays 
                     around 100 degrees depending on rain.

                     Start by parking at the Ventana Wilderness area ranger 
                     station and heading towards the back parking lot. Parking 
                     is also available for $10.00 per calendar day Pine Ridge 
                     Trailhead Parking Lot.",
        length: 19.5,
        elevationGain: 5646,
        routeType: "Out & Back",
        usage: "heavily trafficked",
        parkId: 1,
        lat: -36.341476,
        lng: -121.811816
      },
    },
    parks: {
        1: {
            id: 1, 
            name: "Pfeiffer Big Sur State Park"
            summary: "Looking for a great trail in Pfeiffer Big Sur State Park, 
                     California? AllTrails has 10 great hiking trails, forest 
                     trails, river trails and more, with hand-curated trail 
                     maps and driving directions as well as detailed reviews 
                     and photos from hikers, campers, and nature lovers like 
                     you. Just looking to take a quick stroll? We've got 5 easy 
                     trails in Pfeiffer Big Sur State Park ranging from 0.8 to 
                     2.5 miles and from 216 to 616 feet above sea level. Start 
                     checking them out and you'll be out on the trail in no 
                     time!"
            description: "Three are many scenic trails in Pfeiffer Big Sur 
                         State Park. Enjoy the wildlife and many different 
                         trees in the park. "
            location: "Big Sur, CA",
            acreage: 1006,
            contact: "831-667-1112",
            website: "https://www.parks.ca.gov/?page_id=570",
            lat: 36.379839,
            lng: -121.756157
        }
    },
    reviews: {
        1: {
            id: 1,
            date: 
            rating: 5,
            review: "Sad to hear it is now closed. This is a fantastic 
                    overnight hike that takes you into the hills to view a 
                    great cross section of the flora and fauna Big Sur has to 
                    offer. A glass of wine, a dip in the water and conversation 
                    with others was a great cap the day.

                    I hope the restoration efforts are successful, and that the 
                    trail can reopen in a more sustainable manner."
            activity: "backpacking",
            date: "2020-09-13",
            trailId: 1,
            userId: 1
        }
    },
    photos: {
        1: {
            id: 1
            caption: "Hot springs at twilight. Relaxing."
            trailId: 1
            userId: 1
        }
    },
    tags: {
        1: {
            id: 1,
            name: "backpacking",
            tagType: "activity"
        },
        2: {
            id: 2,
            name: "hiking",
            tagType: "activity"
        },
        3: {
            id: 3,
            name: "camping",
            tagType: "activity"
        },
        4: {
            id: 4,
            name: "hot springs",
            tagType: "feature"
        },
        5: {
            id: 5,
            name: "river",
            tagType: "feature"
        },
        6: {
            id: 6,
            name: "redwoods",
            tagType: "feature"
        },
        7: {
            id: 7,
            name: "rocky",
            tagType: "obstacle"
        },
        8: {
            id: 8,
            name: "poison oak",
            tagType: "obstacle"
        },
    },
    taggable: {
        1: {
            id: 1,
            tagId: 4,
            taggableId: 1,
            taggableType: "Trail"
        },
        2: {
            id: 2,
            tagId: 4,
            taggableId: 1,
            taggableType: "Review"
        },
        3: {
            id: 3,
            tagId: 3,
            taggableId: 1,
            taggableType: "Trail"
        },
        4: {
            id: 4,
            tagId: 2,
            taggableId: 1,
            taggableType: "Trail"
        },
        5: {
            id: 5,
            tagId: 7,
            taggableId: 1,
            taggableType: "Trail"
        },
        6: {
            id: 6,
            tagId: 8,
            taggableId: 1,
            taggableType: "Trail"
        },
        7: {
            id: 7,
            tagId: 3,
            taggableId: 1,
            taggableType: "Park"
        },
    },
    users: {
      1: {
        id: 1,
        firstName: "Anoush"       
        lastName:  "Galayan"
        email: "AnoushGalayan22@gmail.com"
        aboutMe: 
        city: "Los Angeles",
        state: "CA"
        country: "USA"
        privacy: true,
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