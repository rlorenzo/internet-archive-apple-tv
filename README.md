# Internet Archive tvOS App

A native tvOS app for browsing and streaming video and audio from the [Internet Archive](https://archive.org). The same SwiftUI code also builds for iPhone, iPad, and visionOS, with tvOS as the primary platform.

This is a fork of [internetarchive/internet-archive-apple-tv](https://github.com/internetarchive/internet-archive-apple-tv). The fork rewrote the app in SwiftUI with Swift 6 and strict concurrency, replaced CocoaPods with Swift Package Manager, raised the tvOS deployment target from 11 to 18, and added tests, CI, and an App Store submission checklist ([APP_STORE_CHECKLIST.md](APP_STORE_CHECKLIST.md)). The original app is by the Internet Archive; see [Acknowledgments](#acknowledgments).

## Features

- Browse curated video and audio collections
- Search the Internet Archive catalog
- Stream movies, concerts, audiobooks, and more
- Save favorites for quick access
- Sign in with an Internet Archive account

## Requirements

- Xcode 26.4+
- tvOS 18.0+ (iOS and iPadOS 18.0+ for the other targets)
- Apple TV (4th generation or later)

## Quick start

1. **Clone the repository**
   ```bash
   git clone https://github.com/rlorenzo/internet-archive-apple-tv.git
   cd internet-archive-apple-tv
   ```

2. **Configure API credentials** (optional, required for login and favorites)
   ```bash
   cp Configuration.plist.template "Internet Archive/Configuration.plist"
   ```
   Edit `Configuration.plist` and add your Internet Archive S3 API keys from [archive.org/account/s3.php](https://archive.org/account/s3.php).

3. **Set up Git hooks**
   ```bash
   bash scripts/setup-hooks.sh
   ```
   This installs a pre-commit hook that runs SwiftLint on staged files.

4. **Open and run**
   ```bash
   open "Internet Archive.xcodeproj"
   ```
   SPM dependencies resolve automatically. Select the "Internet Archive" scheme and run on Apple TV Simulator or device.

See [DEVELOPMENT_SETUP.md](DEVELOPMENT_SETUP.md) for full setup details including SwiftLint configuration.

## Project structure

```
Internet Archive/
├── App/                        # SwiftUI app entry point (@main)
├── Features/                   # Feature modules (SwiftUI views)
├── Models/                     # Codable data models
├── Protocols/                  # Protocol definitions
├── UI/                         # UIKit components (image loading, music, subtitles)
├── Utilities/                  # API manager, helpers, error handling
├── ViewModels/                 # Observable view models for the SwiftUI features
└── ViewControllers/            # UIKit controllers (video, music, subtitles)
```

## Architecture

- **Swift 6.0** with strict concurrency checking
- **SwiftUI** (primary) with UIKit wrappers for video and audio playback
- **Async/await** networking with Alamofire
- **Swift Package Manager** for dependencies: Alamofire, Nuke, and SwiftSoup
- **Protocol-based dependency injection** for testability
- **Codable models** for type-safe API responses

## Testing

Run the test suite:
```bash
xcodebuild test \
  -project "Internet Archive.xcodeproj" \
  -scheme "Internet Archive" \
  -destination "platform=tvOS Simulator,name=Apple TV"
```

See [TESTING.md](TESTING.md) for detailed testing documentation.

## Contributing

Fork the repository, make your change on a branch, run `swiftlint`, and open a pull request. Report problems in [GitHub issues](https://github.com/rlorenzo/internet-archive-apple-tv/issues). Changes to the original app belong in the [upstream repository](https://github.com/internetarchive/internet-archive-apple-tv).

## License

MIT, Copyright (c) 2025 Internet Archive. See [LICENSE](LICENSE).

## Acknowledgments

- [Internet Archive](https://archive.org) for the original app and for free access to digital content
- [Alamofire](https://github.com/Alamofire/Alamofire) for networking
- [Nuke](https://github.com/kean/Nuke) for image loading and caching
- [SwiftSoup](https://github.com/scinfu/SwiftSoup) for HTML parsing
