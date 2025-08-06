# MusicPlayerApp

A SwiftUI-based Music Player demonstrating core design patterns, MVVM architecture, and Combine for reactive state management.

## 📱 Features

- ✅ **Multiple Music Sources**
  - Local File Playback
  - Mock Spotify Streaming (API simulated)
- ✅ **Playback Controls**
  - Play, Pause, Skip, Previous
  - Maintains current playback state
  - Playlist queue management (add/remove/reorder)
- ✅ **State Notifications**
  - Real-time UI updates on playback changes
  - Progress updates (current time, duration)
- ✅ **Singleton Player Instance**
  - Single player instance managing audio session
- ✅ **Architecture**
  - MVVM + Combine
  - Fully modular and extensible
  - Easily add new music sources

## 🔧 Technologies Used

- SwiftUI
- Combine
- AVFoundation
- Mock APIs: [TheAudioDB](https://www.theaudiodb.com/), [Discogs](https://www.discogs.com/developers)

## 📂 Project Structure Highlights

- `Core/Models/`: Song, PlaybackState, etc.
- `Sources/`: Local and MockSpotify sources
- `Services/`: MusicPlayer (singleton), QueueManager
- `ViewModels/`: MusicPlayerViewModel
- `Views/`: NowPlayingView, PlayerControlsView, QueueView

## 📸 Screenshots

- 🎶 Playback UI with controls
- 📃 Playlist Queue
- ⏯️ State Updates

## 🚀 Run Instructions

1. Open in Xcode 16+
2. Run on iOS Simulator
3. Preloaded with mock songs from Local and Spotify sources

## 📜 License

MIT
