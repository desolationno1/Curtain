<p align="center">
  <img src="docs/screenshots/icon.png" width="120" alt="Curtain icon">
</p>

<h1 align="center">Curtain</h1>

A calm, good-looking home screen for Android TV and Google TV. Your apps sit on a beautiful photo
that changes every day, with gentle weather drifting over it. If you have a
[Jellyfin](https://jellyfin.org) server, Curtain puts what you're watching right on the home
screen, with a separate profile for each person in the house.

<p align="center">
  <img src="docs/screenshots/home.jpg" width="900" alt="Curtain home screen">
</p>

<p align="center"><sub>Screenshots use demo content: the people, films, shows, artwork and apps are all made up.</sub></p>

## Home screen

A greeting with a little sun or moon that follows the time of day, your apps in one tidy row, and the film or show you were last watching, with how
much is left. Underneath are your **Continue watching** and **Recently added movies** rows. The
pill at the top shows the time, the date and the real weather outside, with an icon for your
connection (Wi-Fi, Ethernet or offline).

<p align="center">
  <img src="docs/screenshots/featured.jpg" width="440" alt="A film's details">
  <img src="docs/screenshots/recently-added.jpg" width="440" alt="Recently added movies">
</p>
<p align="center"><sub>Move down to a film and its artwork fills the screen · Recently added movies</sub></p>

## Who's watching?

Everyone gets their own Continue watching and new movies. Curtain asks who's watching when the
TV wakes up after a while, and you can switch any time from your picture in the corner. Photos are
saved on the TV, so everyone shows up straight away, even when your Jellyfin server is off.

People can have a 4-number PIN. Mark someone as a **child** and changing people, Jellyfin and TV
settings needs a grown-up's PIN.

<p align="center">
  <img src="docs/screenshots/whos-watching.jpg" width="440" alt="Who's watching?">
  <img src="docs/screenshots/pin.jpg" width="440" alt="PIN pad">
</p>
<p align="center"><sub>Who's watching? · Entering a PIN</sub></p>

## Search

Search your whole Jellyfin library, across movies, shows and episodes, with the remote. The
search button even suggests titles to try. Without Jellyfin, it opens your TV's own search or
Google Assistant instead.

<p align="center">
  <img src="docs/screenshots/search.jpg" width="700" alt="Search results">
</p>

## Wallpapers and weather

Curtain comes with 45 landscape photos from [Unsplash](https://unsplash.com) and picks a new one
each day from the ones you've switched on. After sunset it can switch to dusk and night photos.

A subtle **weather effect** moves over the wallpaper. On **Auto** it follows the real weather and
the season: snow or rain when it's falling outside, otherwise blossom in spring, sunlight and
fireflies in summer, leaves in autumn and snow in winter. **Match wallpaper** gives each photo its own: snow on the peaks,
rain in misty forests, fireflies at dusk. Or pick one yourself: Snow, Rain, Sunlight dust,
Fireflies, Falling leaves, Blossom petals, or Off.

<p align="center">
  <img src="docs/screenshots/wallpapers.jpg" width="440" alt="Choosing wallpapers">
  <img src="docs/screenshots/weather-effect.jpg" width="440" alt="Choosing a weather effect">
</p>
<p align="center"><sub>Choose wallpapers · Choose a weather effect</sub></p>

<p align="center">
  <img src="docs/screenshots/snow.jpg" width="700" alt="Snow falling over the wallpaper">
</p>
<p align="center"><sub>Smooth, slow snow, made with real filmed snowflakes</sub></p>

## Photo frame and screensaver

Leave the remote alone for 30 seconds and the menus fade away, leaving the photo, a big clock,
the date and the weather. Press any button to come back. Curtain also adds a **Curtain photos**
screensaver that works the same way, which you can choose in your TV's screensaver settings.

<p align="center">
  <img src="docs/screenshots/photo-frame.jpg" width="700" alt="Photo frame">
</p>

## Your apps, your way

Hold **OK** on any app to move it along the row, hide it, or open its app info. Hidden apps come
back from the **+** at the end of the row.

<p align="center">
  <img src="docs/screenshots/app-menu.jpg" width="700" alt="App menu">
</p>

## Settings

Everything lives in a glass side panel: wallpapers, weather effect, night wallpapers, people,
Jellyfin, inputs and your TV's own settings.

<p align="center">
  <img src="docs/screenshots/settings.jpg" width="440" alt="Settings">
  <img src="docs/screenshots/people.jpg" width="440" alt="Someone's settings">
</p>
<p align="center"><sub>Settings · Someone's settings</sub></p>

To add someone, choose **Add people** next to the greeting on the home screen. They approve a code
from their own Jellyfin app with **Quick Connect**, so nobody types a password with the remote.

<p align="center">
  <img src="docs/screenshots/quick-connect.jpg" width="700" alt="Quick Connect code">
</p>

## All features

**Home**
- Your apps in one row, in the order you like; hold OK to move, hide or see app info
- Time, date, live weather and network status at the top
- Greeting that changes with the time of day ("Good morning", "Good afternoon", "Good evening"),
  with a moving sun or moon and a soft light that passes across your name
- Search button that suggests titles to try; without Jellyfin it opens your TV's own search
  or Google Assistant
- **Inputs** button to switch to an HDMI device plugged into the TV
- Quick link to your TV's settings

**Jellyfin**
- Finds Jellyfin servers on your network, or type the address yourself
- Sign in with Quick Connect: approve a code from your phone or computer
- Featured "Last watched" or "Recently added" film with backdrop, year, length, rating,
  summary and time left
- Continue watching (films and episodes, with progress bars) and Recently added movies
- Search across movies, shows and episodes
- Plays in [Wholphin](https://github.com/damontecres/Wholphin)
- Several people, even on different servers

**People**
- **Add people** button on the home screen, which needs a grown-up's PIN while a child is watching
- Profile photos saved on the TV, so they show at once
- "Who's watching?" picker, asked again when the TV wakes up after 20 minutes away (can be turned off)
- Optional 4-number PIN for each person
- Child profiles: people, Jellyfin and TV settings need a grown-up's PIN

**Looks**
- 45 photo wallpapers, nearly all in 4K, with a new one each day; choose which ones are on
- Night wallpapers: dusk and night photos after sunset
- Weather effects: Auto, Match wallpaper, Snow, Rain, Sunlight dust, Fireflies, Falling leaves,
  Blossom petals or Off
- Photo frame after 30 seconds without touching the remote
- "Curtain photos" screensaver
- Photo credit shown on the photo frame
- Clean [Outfit](https://github.com/Outfitio/Outfit-Fonts) font throughout

## Download

Get the latest version from the **[Releases](../../releases/latest)** page: `Curtain-vX.apk`.

1. Install it on your TV, for example with [ADB](https://developer.android.com/tools/adb)
   (`adb install Curtain-vX.apk`) or by sending the APK to a file manager app such as
   *Send Files to TV* and opening it there.
2. Press **Home** on your remote. When the TV asks which home app to use, pick **Curtain**
   and choose **Always**.
3. To see your films, choose **Add people** at the top left of Curtain and sign in with Jellyfin.
   To play them, also install [Wholphin](https://github.com/damontecres/Wholphin).

Some Google TV devices don't ask which home app to use, and always go back to Google's own home
screen. On those you can still open Curtain from your apps.

Only download Curtain from this page. Copies from anywhere else may have been tampered with.

Found a bug or have an idea? Open an [issue](../../issues).

## Requirements and known limits

- Android TV or Google TV, Android 7.0 or newer.
- The Jellyfin rows, search and profiles need a Jellyfin server. Without one, Curtain is still a
  home screen with apps, wallpapers and weather.
- Films and shows open in Wholphin, so you'll need that installed to play them.
- Weather and location come from the internet: your rough location is worked out from your
  internet address (no location permission needed).
- Designed and tested on a 4K Android TV emulator; let me know how it looks on your TV.

## Credits

- Wallpapers: photographers on [Unsplash](https://unsplash.com), used under the
  [Unsplash License](https://unsplash.com/license). Each photo's photographer is shown on the photo
  frame; the full list is in [WALLPAPER_CREDITS.md](WALLPAPER_CREDITS.md).
- Weather data by [Open-Meteo.com](https://open-meteo.com/) (CC BY 4.0).
- Snowflakes from a film by [Mixkit](https://mixkit.co) (Mixkit Stock Video Free License).
- Font: [Outfit](https://github.com/Outfitio/Outfit-Fonts) (SIL Open Font License 1.1).
- Jellyfin is a trademark of its owners; Curtain is an independent app and isn't made by the
  Jellyfin project.

## Built with AI

This launcher was designed and built with the help of AI: [Claude](https://claude.com/claude-code)
wrote the app, tested it on an Android TV emulator and took the screenshots, working from my
ideas, feedback and testing.
