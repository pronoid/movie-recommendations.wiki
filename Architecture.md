## The following diagram describes the basic architecture behind the site:
![Class diagram](https://github.com/pronoid/movie-recommendations/blob/master/public/project/wikiImages/class.png?raw=true)

The main class objects are:
- Movies
- Collection of Users or movies or reviews
- Genre
- Artists (crew and cast)
- Review

A user can be:
- Anonymous user, which can search the database for movies, see movies by genre,
see movies by artists, etc
- Viewer, which can login, follow a critic, message a critic (but not other user), like a movie, and will have a feed based on critics followed.
- Critic, which can review a movie and reply to messages from viewer
- Admin, which can do all the admin tasks.

Each movie can have:
- Many casts
- Many genres
- Many reviews

Each {cast, genre} can have:
- Many movies