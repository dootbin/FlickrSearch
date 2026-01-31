# FlickrSearch

An iOS application built with Swift that allows users to search and browse photos from Flickr using their public API. The app displays search results in a responsive grid layout using UICollectionView.

## Features

- **Photo Search**: Search Flickr's vast photo library by entering keywords
- **Grid Display**: Photos displayed in a responsive 3-column grid layout
- **Multiple Searches**: Search history maintained with results organized by section
- **Activity Indicator**: Visual feedback during search operations
- **Responsive Layout**: Automatic grid adjustment based on screen size
- **Core Data Integration**: Persistent storage support for offline capabilities

## Tech Stack

- **Language**: Swift 5
- **Platform**: iOS
- **UI Framework**: UIKit
- **Layout**: UICollectionView with UICollectionViewFlowLayout
- **Data Persistence**: Core Data
- **API Integration**: Flickr API
- **IDE**: Xcode

## Requirements

- iOS 12.0+
- Xcode 10.0+
- Swift 5.0+
- Flickr API Key (for full functionality)

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/dootbin/FlickrSearch.git
   cd FlickrSearch
   ```

2. Open the project in Xcode:
   ```bash
   open flickerSearch_bmiles.xcodeproj
   ```

3. Configure your Flickr API key (if required by the Flickr class implementation)

4. Build and run on the iOS Simulator or a physical device

## Usage

1. Launch the app on your iOS device or simulator
2. Enter a search term in the text field at the top of the screen
3. Press Return/Enter to initiate the search
4. Browse through the photo results displayed in the grid
5. Perform additional searches - new results appear at the top

## Project Structure

```
FlickrSearch/
├── flickerSearch_bmiles/
│   ├── AppDelegate.swift              # Application lifecycle management
│   ├── FlickerPhotosViewController.swift  # Main collection view controller
│   ├── Assets.xcassets/               # Image assets
│   ├── Base.lproj/                    # Storyboards and UI resources
│   ├── Info.plist                     # App configuration
│   └── flickerSearch_bmiles.xcdatamodeld/ # Core Data model
├── flickerSearch_bmiles.xcodeproj/    # Xcode project file
├── flickerSearch_bmilesTests/         # Unit tests
├── flickerSearch_bmilesUITests/       # UI tests
└── README.md
```

## Architecture

The app follows the MVC (Model-View-Controller) pattern:

- **Model**: `FlickrSearchResults` and `FlickrPhoto` objects (via Flickr API wrapper)
- **View**: UICollectionView with custom cell layout
- **Controller**: `FlickerPhotosViewController` managing search and display logic

### Key Components

- **FlickerPhotosViewController**: Main view controller implementing:
  - `UICollectionViewController` for grid display
  - `UITextFieldDelegate` for search input handling
  - `UICollectionViewDelegateFlowLayout` for custom cell sizing

- **AppDelegate**: Manages Core Data stack for persistent storage

## Configuration

The collection view is configured with:
- 3 items per row
- 50pt top/bottom insets
- 20pt left/right insets
- Square cell aspect ratio

## License

This project is available for educational purposes.

## Author

Created by Benjamin Miles in 2019.
