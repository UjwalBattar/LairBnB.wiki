Sample State
````
{
  entities: {
    users: {
      id: 1 {
        id: 1
        name: SuperMan
        username: FlyBoi
      },
      id: 2 {
        id: 2
        name: BatMan
        username: KnightOfDarkness
      },
      id: 3 {
        id: 3
        name: TonyStark
        username: RedDevil
      },
      id: 4 {
        id: 4
        name: WonderWoman
        username: TruthAngel
      }
    }
    listings: {
      id: 1 {
        id: 1
        title: Fortress Of Solitude
        description: For those seeking peace and quiet. A place with plenty of sunshine and away from everything that drains you. You'll feel like you can fly after staying here!
        rules: No Kryptonite
        amenities:  All the Ice you could ever want
        location: [latitude, longitude]
        address: full_address(reverse_geocoded_by: latitude, longitude)
        host_id: 1
        category_id: 2
      },
      id: 2 {
        id: 2
        title: BatCave
        description: Explore the depths of your inner self while lodging in this cavernous structure hidden away from civilians in plain sight.
        rules: No practical jokers
        amenities:  High tech, awesome toys and a butler at your service.
        location: [latitude, longitude]
        address: full_address(reverse_geocoded_by: latitude, longitude)
        host_id: 2
      },
      id: 3 {
        id: 3
        title: text
        description: text
        rules: text
        amenities:  text
        location: [latitude, longitude]
        address: full_address(reverse_geocoded_by: latitude, longitude)
        host_id: int
      }
    }
    bookings: {
      id: 1{
        id: 1
        booked: true/false
        booker_id: 2
        requester_id: 3
      }
    }
    reviews: {
      id: 1 {
        id: 1
        listing_id: 2
        reviewer_id: 3
        title: "Will be back!"
        body: "Amazing place! Amazing review!"
        rating: 5
      }
    }
    images: {
      id: 1 {
        id: 1
        user_id: (null okay)
        listing_id: (null okay)
      }
    }
    ui: {
    loading: true/false
    },
    errors: {
      login: ["Incorrect username/password combination"],
      booking: ["Invalid dates"],
    },
    session: {
      // NOTE: This user is not stored in the users slice as well
      // If we do want to store it there, we only need an ID here
      // For example: `currentUserId: 57`
      currentUser: {
        id: 57,
        username: "spidey",
        imgUrl: "https://www.somepic.com"
      }
    }
  }
}
````