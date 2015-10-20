# Features

- [ ] **Privacy first**
- [ ] **Webtorrent**
- [ ] **Sync**
  - [ ] Encrypt content symmetrically, then swarm-share between own instances or friends. (Is there a better way to handle group encryption?!)
- [ ] **Friends/rights management**
  - [ ] Album/individual track friend access selection.
  - [ ] Group friends in groups.
- [ ] **Main Website**
  - [ ] Send desktop notifications.
  - [ ] Allocate extra disk space.
- [ ] **"Remote" website**
  - [ ] Small website that serves as remote.
  - [ ] Authenicate itself with a short code/barcode.
- [ ] **"Leeching" website**
  - [ ] Show progress/mobile ready.
- [ ] **Android client**
  - [ ] Play music with screen off.
  - [ ] Have menu item in action bar.
- [ ] **Music collection management**
  - [ ] Automatic playlists for initial genre/artist selection.
- [ ] **Audio recognition**
  - [ ] What it the correct title of the song?!
- [ ] **Web scraping**
  - [ ] Pack information in reasonable torrent packages to make information persistent.
- [ ] **Bridge to torrent**
  - [ ] Chromeextension that connects to the regular network.
  - [ ] Add to own swarm as bridge.
- [ ] **"Party" website**
  - [ ] Frontend optimized for playback (no administration).
  - [ ] Authentication with app generated one-time secret.
  - [ ] The more one-time secrets of friends the more music.
  - [ ] Let people add wishes.
- [ ] **"Party" flat client**
  - [ ] See selection but no playlist influence rights.
  - [ ] Place wishes.
  - [ ] Auto-discovery on same network.
- [ ] **Embedable webplayer**
  - [ ] Small webplayer like in the last.fm days.
  - [ ] Flat webtorrent client.
- [ ] **Scrobbling**
  - [ ] Scroble to last.fm
  - [ ] **Backup usage data**
    - [ ] RemoteStorage?!


# User stories

I want to use a **webbrowser** and a **Android app** as possible devices.  
I want to use a **webrtc torrent** system while syncing.  
I want to **add music** to my collection as files and as **magnet links**.  
(Optional: I want to use a browserextension to interact with the regular torrent network.)  
I want to **sync** my music between all my devices **privately**.  
I want to **sync** my music privately with my **friends**.  
I want to **sync** music with the **whole world**.  
I want to let the software **automatically generate playlists**.  

I want to **scrobble** what I listen to in a sensible way (good title names etc).  
I want to **remotely control** music playback on my devices.  
I want to **sync playback** over my devices.  
I want to generate **one-time leech URLs** to send someone files.  
I want to access my account **read-only** with **one-time-only credentials**.  
I want to influence my playlist with **music wishes**.  
I want to play music on my **Chromecast**.  
I want to use a **Chromium extension** to connect to the **regular Torrent network**.  
I want to **seed to webplayers** people can use on their website.  

## Optional

I want **likes to flow** through through the friends-of-friends network. and influence what they listen to.  
I want **comments to flow** through the friends-of-friends network.  
I want to **comment on timestamps**.  


# Tech

- [ ] **WebTorrent**
  Efficient syncing.
- [ ] **Crypto**
  Enable privacy.
- [ ] **JS Streams**
  Memory efficient data handing.
- [ ] **WebSockets**
  Signaling.
- [ ] **Hybrid Apps**
  A android client that runs in the background.
- [ ] **Web scraping**
- [ ] **Gossiping**
  Gossip comments and stars around.


# Ressources

- [ ] https://github.com/zesty-io/app-skeleton
- [ ] https://sourcemaking.com/antipatterns/software-project-management-antipatterns
- [ ] VirtualDom
  https://github.com/trueadm/t7


# Various

- [ ] https://hacks.mozilla.org/2015/09/subresource-integrity-in-firefox-43/