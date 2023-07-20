```js
{
	entities: {
		users: {
		      1 : {
                            id: 1,
                            username: "Max",
                            email: "max@email.com",
                            birthDate: 2023-01-01,
	              }
                },
		artists: {
		      1 : {
                            id: 1,
                            name: "Neil Young",
                            bio: "blah blah blah"
                        }
                },
		albums: {
                      1 : {
                            id: 1,
                            title: "Harvest", 
                            artistId: 1,  
                            year: 1972,
                            date: 1972-02-01
                        }
                },
		songs: {
                      1 : {
                            id: 1,
                            title: "Out on the Weekend",
                            length: 4:35 (or 275 seconds),
                            albumId: 1,
                            plays: 666,
                            number: 1
                       }
                },
		playlists: {
                      1 : {
                            id: 1,
                            title: "Favorite Neil Young Songs",
                            userId: 1,
                            likes: 666,
                            songs: 20,
                            length: 55 (minutes),
                            public: true
                      }
               }
	},
	session: {
		currentUser: 1
	},
	ui: {
		modalOpen: true
	},
	errors: {
		userErrors: [],
		sessionErrors: []
	}
}
```      