# Backend Routes
## HTML
- `GET /` `StaticPagesController#root`

## API Endpoints
### `users`

- `GET /api/users` - returns username and user id
- `POST /api/users` - sign up

### `session`

- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `artists`
- `GET /api/artists` - returns relevant artists (selected based on page's context, e.g., renaissance artists)
- `GET /api/artists/:id` - returns individual artist
- `POST /api/artists` - adds an artist
- `PATCH /api/artists/:id` - edit an existing artist
- `DELETE /api/artists/:id` - an artist, requires that the current user added the artist
### [art-movement, school, genre, field, nationality, century, art-institution] for each x
- `GET /api/x` - returns x index
- `GET /api/artists/x/:x_Obj_id` - returns all artists associated with particular x_Obj
### [style, genre, media] for each x
- `GET /api/x` - returns x index
- `GET /api/artworks/:x_Obj_id` - returns all artists associated with particular x_Obj
### `artworks'
- `GET /api/artworks` - returns relevant artworks (selected based on page's context, e.g., renaissance artworks)
- `GET /api/artists/:artist_id/artworks` - returns the artworks of a particular artist
- `GET /api/artists/:artist_id/artworks/:artwork_id` - returns individual artwork
- `POST /api/artists/:artist_id/artworks` - adds an artwork to an existing artist
- `PATCH /api/artists/:artist_id/artworks` - edit an existing artwork
- `DELETE /api/artists/:artist_id/artworks` - remove an artwork

#### Notes:
- Users will not be able to add additional artwork styles, medias, genres, tags, or locations, or artist art-movements, schools, genres, fields, nationalities, centuries, or art-institutions these tables will have to be pre-seeded with adequate values
  - Speaking of which I will need to add a table for each of these items
