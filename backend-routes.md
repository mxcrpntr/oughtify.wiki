## HTML

- `GET / StaticPagesController#frontend_index`


## Rails Routes Preview:

```ruby
namespace :api do
   resources :users, only: [:create,:show,:update,:destroy]
   resource :sessions, only: [:create,:show,:destroy]
   resources :artists, only: [:index,:show]
   resources :albums, only: [:index,:show]
   resources :songs, only: [:index,:show]
   resources :playlists, only: [:create,:index,:show,:update,:destroy]
   resources :likes, only: [:create,:index,:destroy]
   resources :follows, only: [:create,:index,:destroy]
   resource :libraries, only: [:show]
end
```


## HTML Routes
### ```users```
* ```GET /api/users``` - returns all users (to be filtered)
* ```GET /api/users/:id``` - returns one user's information
* ```POST /api/users``` - sign up
* ```PUT/PATCH /api/users/:id``` - updates user info
* ```DELETE /api/users/:id``` - remove user
### ```sessions```
* ```GET /api/session``` - returns session info
* ```POST /api/session``` - log in
* ```DELETE /api/session``` - log out
### ```artists```
* ```GET /api/artists``` - returns relevant artists (filtered by data/params)
* ```GET /api/artists/:id``` - returns artist
### ```albums```
* ```GET /api/albums``` - returns relevant albums (filtered by data/params)
* ```GET /api/albums/:id``` - returns album
### ```songs```
* ```GET /api/songs``` - returns relevant songs (filtered by data/params)
* ```GET /api/songs/:id``` - returns song
### ```playlists```
* ```GET /api/playlists``` - returns relevant playlists (filtered by data/params)
* ```GET /api/playlists/:id``` - returns playlist
* ```POST /api/playlists/``` - creates playlist
* ```PUT/PATCH /api/playlists/:id``` - updates playlist
* ```DELETE /api/playlists/:id``` - removes playlist
### ```likes```
* ```GET /api/likes``` - returns relevant likes (filtered by data/params)
* ```POST /api/likes/``` - creates likes
* ```DELETE /api/likes/:id``` - removes likes
### ```follows```
* ```GET /api/follows``` - returns relevant follows (filtered by data/params)
* ```POST /api/follows/``` - creates follow
* ```DELETE /api/follows/:id``` - removes follow

### ```libraries```
* ```GET /api/library``` - returns library (for current user)
