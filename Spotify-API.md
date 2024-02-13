To make use the Spotify API I needed to create a server with Node.js. Bas helped me out with setting this up. I've done it before with block tech but that was a while ago so it was good for me to follow his workshop. We used express as framework and EJS as template engine.

In the workshop we used the Spotify API to login. I actually do not need this function, but was good for me to learn a little bit about. In the following part I will explain what we did.

## Login
First we needed to generate a client id and a client_secret and configure some settings to get started.

```js
const client_id = process.env.SPOTIFY_CLIENT_ID;
const client_secret = process.env.SPOTIFY_CLIENT_SECRET;
const redirect_uri = `http://localhost:${port}/callback`;
```

The following part of the code makes tells us what should happen when we go to the login page and the callback page (this is the page you are redirected to after you are logged in). In the try scope we use the Spotify api to let the user login with their site.

```js
// login
app.get("/login", function (req, res) {
  try{
    var scope = "user-read-private user-read-email";

    res.redirect(
      "https://accounts.spotify.com/authorize?" +
        querystring.stringify({
          response_type: "code",
          client_id: client_id,
          scope: scope,
          redirect_uri: redirect_uri,
        })
    );
  } catch (error) {
    console.error(error);
    res.status(500).send("Internal Server Error");
  }
});

// callback after login
app.get("/callback", async function (req, res) {
  try{
    return res.send("You are logged in");
  } catch (error) {
    console.error(error);
    res.status(500).send("Internal Server Error");
  }
});
```

When you are logged in Spotify will redirect you back to the callback page:

<img src="./docs/assets/callback.png" alt="you are logged in" height="100">

## Fetch Playlists

I didn't need a login page, but wanted to fetch my playlists. To do this I needed a Spotify token which is requested in the top of the getMyPlaylists function. When I have a token I am allowed to make requests. In this request I fetch all the public playlists of my account which is done with this url: "<https://api.spotify.com/v1/users/niels.aling/playlists>". After fetching I put the data I need in the variable "playlistItems" and return this so I can give this dat to the front-end.

```js
// spotify token
var authOptions = {
  url: "https://accounts.spotify.com/api/token",
  headers: {
    Authorization:
      "Basic " +
      new Buffer.from(client_id + ":" + client_secret).toString("base64"),
      "Content-type": "application/x-www-form-urlencoded",
  },
  form: {
    grant_type: "client_credentials",
  },
  json: true,
};

// using the token to get all playlists
const getMyPlaylists = async () => {
  const response = await fetch(authOptions.url, {
    method: "POST",
    body: querystring.stringify(authOptions.form),
    headers: authOptions.headers,
  });

  const token = await response.json();

  const playlists = await fetch(
    "https://api.spotify.com/v1/users/niels.aling/playlists",
    {
      headers: {
        Authorization: "Bearer " + token.access_token,
      },
    }
  );

  const playlistsJson = await playlists.json();
  const playlistItems = playlistsJson.items;
 
  return (playlistItems);
};
```

The problem with this was that in the data there was no album cover. This could only be done by fetching the individual playlists. This could be done by playlist ID. So I used the data from the previous function to do that.

```js
const getPlaylistInfo = async () => {
  const response = await fetch(authOptions.url, {
    method: "POST",
    body: querystring.stringify(authOptions.form),
    headers: authOptions.headers,
  });

  const token = await response.json();

  const playlistIds = await getPlaylistsIds();

  const playlists = [];

  for (let i = 0; i < playlistIds.length; i++) {
    const playlist = await fetch(
      `https://api.spotify.com/v1/playlists/${playlistIds[i]}`,
      {
        headers: {
          Authorization: "Bearer " + token.access_token,
        },
      }
    ).then(response => response.json());
    playlists.push(playlist);
    
    }

    // console.log(playlists);
    return playlists;
};
```

After a lot of struggling I managed to get all the playlist by their ID's. The weird thing was, when returning the data I was not able to see the images. In the console log it waS defined as Objects and if I would be more specific with the console log it said undefined. Since I was already spending a lot of time on this I decided to let it rest for a bit and came up with another solution.

## Music Players

Since I wanted to be able to play the music I was fetching, I decided to use the ID's and the names of the playlists I could fetch. I send this data to the home page in the server and with EJS I made a forEach loop, so for every playlist it could find it would make an article element with a title and an embedded iframe from Spotify. In the title I put the playlist name and in the iframe I use the fetched id to make sure it grabs the right iframe.

```js
// home
app.get("/", async function (req, res) {
    const playlists = await getMyPlaylists();
    console.log(playlists[0].id);

    res.render("pages/index", { playlists });
});
```

```html
<section class="playlistContainer">
    <% playlists.forEach(playlist => { %>
        <article>
          <h3><%= playlist.name %></h3>
          <iframe style="border-radius:12px" src="https://open.spotify.com/embed/playlist/<%= playlist.id %>?utm_source=generator" width="100%" height="152" frameBorder="0" allowfullscreen="" allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture" loading="lazy"></iframe>            
        </article>
    <% }); %>
</section>
```

after some styling it ended up like this:

<img src="./docs/assets/playlists.png" alt="image of fetched playlist" height="300">