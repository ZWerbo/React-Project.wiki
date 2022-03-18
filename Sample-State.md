    {
    entities: {

    Restaurants: {
      29: {
         restaurant_name: "Turquoise Bottom"
         address: "1234 Lane Street"
         reviews: [1,2,3]
         menu: "fish bucket"
      }
      34: {
         restaurant_name: "NonDescriptFoodPalace"
         address: "5656 Street Ave"
         reviews: [1,2,3]
         menu: "woudnt you like to know"
      }
    },

    users: {
      1: {
         id:11,
         username: "cool_food_fan",
         reviews: [1,2,3]

         }
    },

    Reviews: {
        1: {
           id: 1, 
           body: "It was pretty good, when when I went to the restaurant there was no menu, very odd"
           author_id: 1,
           restaurant_id: 34
        }
      }
    Favorites: {
         4: {
            id: 4,
            user_id: 1,
            restaurant_id: 6
           }
         5: {
            id: 7,
            user_id: 1,
            restaurant_id: 2
           }
      }
    reservations: {
         4: {
            id: 1,
            maker_id: 1,
            restaurant_id: 1,
            time: 'Feb 6, 2022 7:15"
           }
      }
    },
         ui: {
            modal: true/false
           },
          errors: {
            login: ["Incorrect username/password combination"],
            chirpForm: ["Chirp body cannot be blank"],
          },
          session: { currentUserId: 2 }
         }