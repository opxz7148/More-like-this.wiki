## Setup instruction

### Install requirement package
```pip install -r requirement.txt```

### Get API keys
Obtain Spotify API client ID and client secret from [This link](https://developer.spotify.com/dashboard) 
by follow instruction 1-3 in [This link](https://stevesie.com/docs/pages/spotify-client-id-secret-developer-api) 

### Set API keys

Create a file call .env by run `echo .env`

Paste this message into [.env](.env) file
```
SPOTIPY_CLIENT_ID="*Your client id*"
SPOTIPY_CLIENT_SECRET="*Youe client secret key*"
```

## Running program instruction
Run `python main.py`

## Application detail

### Start up page
![start page](https://github.com/opxz7148/More-like-this/blob/main/screenshot/artist_not_select.png)


You can search up any artist that available on spotify

### After click search button
![after search](https://github.com/opxz7148/More-like-this/blob/main/screenshot/after_search.png)


Program will show search result under search bar. 
You can click on artist name to select that artist then 
click on show detail button to show more detail and analyzing about them.

### After click on show detail button
![After selected](https://github.com/opxz7148/More-like-this/blob/main/screenshot/artist_selected.png)

After click on show detail button program will display selected artist information and their popularity statistics.
Also on relate artist will show selected artist's relate artists and able to click on them to show more detail about 
that selected relate artist.

### Founded issue

* Application randomly freeze need to move window a little to make it run properly again
