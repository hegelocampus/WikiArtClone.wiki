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
  - Will accept selectors for the following: art-movement, school, genre, field, nationality, century, art-institution
- `GET /api/artists/:id` - returns individual artist
- `POST /api/artists` - adds an artist
- `PATCH /api/artists/:id` - edit an existing artist
- `DELETE /api/artists/:id` - an artist, requires that the current user added the artist

### [art-movement, school, genre, field, nationality, century, art-institution] for each item
- `GET /api/x` - returns item index

### [style, genre, media] for each item
- `GET /api/x` - returns item index

### `artworks'
- `GET /api/artworks` - returns relevant artworks (selected based on page's context, e.g., renaissance artworks)
  - Will accept selectors for the following: style, genre, media
- `GET /api/artists/:artist_id/artworks` - returns the artworks of a particular artist
- `GET /api/artists/:artist_id/artworks/:artwork_id` - returns individual artwork
- `POST /api/artists/:artist_id/artworks` - adds an artwork to an existing artist
- `PATCH /api/artists/:artist_id/artworks` - edit an existing artwork
- `DELETE /api/artists/:artist_id/artworks` - remove an artwork

#### Notes:
- Users will not be able to add additional artwork styles, medias, genres, tags, or locations, or artist art-movements, schools, genres, fields, nationalities, centuries, or art-institutions these tables will have to be pre-seeded with adequate values, this seems to be the same way WikiArt handles this
  - I'd like to implement moderator accounts that are able to add items to these categories if I somehow end up having extra time
  - Speaking of which I will need to add a table for each of these items

