```js
{
	entities: {
		users: {
		1 : {
                      id: 1,
                      username: ,
                      email: ,
                      name: ,
                      password_digest: ,
                      session_token: ,
                      birth_date: ,
                      country: ,
                      plan_type: ,
                      image_url: 
}
},
		artists: {
		1 : {
                      id: 1,
                      name: , 
                      image_url: ,  
                      verified: ,
                      monthly_listeners: ,
                      on_tour | boolean: ,
                      banner_image_url: ,
                      bio:
}
},
		albums: {
                1 : {
                      id: 1,
                      title: , 
                      artist_id: ,  
                      year: ,
                      date: ,
                      extra_artists: ,
                      image_url: ,
                      color: ,
                      is_lp: ,
                      is_compilation:
}
},
		songs: {
                1 : {
                      id: 1,
                      title: ,
                      length: ,
                      artist_id: ,
                      album_id: ,
                      extra_artists: ,
                      plays: ,
                      number: 
}
},
		playlists: {
                1 : {
                      id: 1,
                      title: ,
                      user_id: ,
                      likes: ,
                      songs: ,
                      length: ,
                      public: ,
                      image_url: ,
                      color:
}
},
		likes: {
                1 : {
                      id: 1,
                      liker_id: ,
                      album_id: ,
                      playlist_id: ,
                      song_id:
}
},
		follows: {
                1 : {
                      id: 1,
                      follower_id: ,
                      artist_id: ,
                      user_id:
}
},
		libraries: {
                1 : {
                      id: 1,
                      user_id: 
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