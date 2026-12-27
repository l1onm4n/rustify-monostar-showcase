<h1 align="center">Rustify Monostar</h1>

<p align="center"><b>A music player with a night sky and a cat on the progress bar.</b></p>

<p align="center"><img src="images/home.jpg" alt="Playlist with lyrics beside it, dark cards in front of a night sky"></p>

A design project: I reworked the interface of a music player in Rust and added features of my own.

This repository only shows what the project looks like. It contains no program, no code and no download. All songs and names in the pictures are invented.

## Look 1: Monostar

| Library | Lyrics beside the page |
|:---:|:---:|
| <img src="images/library.jpg" width="420" alt="Library with tiles for albums, artists and playlists"> | <img src="images/lyrics.jpg" width="420" alt="Playlist with pinned lyrics beside it"> |
| **Color themes and weather** | **Colors from the cover** |
| <img src="images/themes.jpg" width="420" alt="Two color themes, rain and northern lights"> | <img src="images/colors.jpg" width="420" alt="Purple accents that match the cover"> |
| **Statistics** | **Your own background picture** |
| <img src="images/statistics.jpg" width="420" alt="Most played songs of the last 7 days"> | <img src="images/background.jpg" width="420" alt="Settings in front of a custom background picture"> |

Edit several songs at once:

<img src="images/selection.jpg" alt="Two marked songs and a bar with actions">

A rabbit, a dog or a fox can take the cat's place. They sit, run and sleep:

<img src="images/animals.jpg" alt="Rabbit, dog and fox on the progress bar">

## Look 2: in the style of Apple Music

<img src="images/apple-home.jpg" alt="Home page with large cards, recently played albums and a floating player">

| Album in the color of its cover | Light, with lyrics |
|:---:|:---:|
| <img src="images/apple-album.jpg" width="420" alt="Album page, all in purple like the cover"> | <img src="images/apple-light.jpg" width="420" alt="Albums on a light background with lyrics on the right"> |
| **Artist page** | **Large player** |
| <img src="images/apple-artist.jpg" width="420" alt="Artist page with a large picture and top songs"> | <img src="images/apple-player.jpg" width="420" alt="Full-window player with cover and lyrics"> |

Sliders set widths, heights and corners:

<img src="images/apple-layout.jpg" alt="Settings with zoom and sliders for the sidebar, the cover and the player">

## What I added

**Look**
- Night sky with twinkling and shooting stars that reacts to the music
- Weather in the sky: snow, rain, fog or northern lights, with a slider for the strength
- Accents and sky in the color of the current cover, with adjustable strength
- Six color themes: Midnight, Forest, Sunset, Lavender, Cherry and Ocean
- Your own color theme made of four colors, which can be saved as a file
- Your own background picture, with sliders for blur and transparency
- Flat dark cards, smaller corners and text that is easier to read
- A cat on the progress bar that hops to the beat and runs to your click, or a rabbit, a dog or a fox

**Look in the style of Apple Music**
- Weather and animals in this look too
- Sliders for the sidebar, the player, the songs and the covers
- Your own order in the sidebar
- Covers that softly dissolve below the bar at the top

**Player and playback**
- Songs fade into each other over 2 to 12 seconds
- Quiet and loud songs play equally loud
- Repeat a part of a song with the key `A`
- A plus button that adds the song to a playlist
- Album and source of the song in the player, both clickable
- Drag the player to change its height
- Lyrics that stay open beside the page
- Adjustable delay for "Listen Along" in Discord

**Playlists and library**
- Mark several songs and queue, move or remove them together
- Search every playlist by title, artist and album
- Find duplicate songs
- See which playlists already have a song
- Stars and a short note for every song
- Different versions of mixes, for example by genre
- 30 suggestions based on what you play most

**Statistics**
- Most played songs and artists of the last 7 days, 30 days or all time
- Listening time and favorites in your profile
- Import of your own listening history from a file

**Controls**
- Overlay with song, cover or lyrics on top of other windows, from 75 to 200 % in size
- Hotkeys for like and for the overlay
- Sidebar entries you can sort and hide
- Settings in nine tabs
- Game mode (Windows): effects rest while a game fills the screen
- The window remembers its size

## Built with

Rust, with CSS for colors and shapes.

## Credits

- **Rustify** by Davidonchik and contributors: the player this project builds on (MIT license). The foundation is not my work, and the look in the style of Apple Music comes from there too. I extended it.
- **Monostar** by Tobko: inspiration for design and colors
- **[oneko.js](https://github.com/adryd325/oneko.js)** by adryd: the cat (MIT license)

This is an unofficial hobby project. It is not affiliated with Apple, any music service or any of the projects named above.
