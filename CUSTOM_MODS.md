# Custom Telegram Desktop Modifications

This fork contains custom UI modifications for improved user experience.

## Changes Made

### 1. Removed "All Topics" Tab
**File:** `Telegram/SourceFiles/history/view/history_view_subsection_tabs.cpp`

**Issue:** Users were accidentally clicking the "All Topics" tab in forums, causing messages to be sent to the wrong topic.

**Fix:** Commented out the code that adds the history (All Topics) tab to the topics sidebar when at the beginning of the topics list.

### 2. Enlarged Voice/Mic Recording Button (~30%)
**File:** `Telegram/SourceFiles/chat_helpers/chat_helpers.style`

**Issue:** The voice recording button was too small, making it difficult to activate.

**Fix:** Increased all blob radii by approximately 30%:
- Main blob: 23px→30px (min), 37px→48px (max)
- Minor blob: 40px→52px (min), 47px→61px (max)  
- Major blob: 43px→56px (min), 50px→65px (max)

### 3. Removed Emoji Reaction Button
**File:** `Telegram/SourceFiles/history/view/controls/history_view_compose_controls.cpp`

**Issue:** The emoji reaction button sits above the microphone button, causing accidental taps and UI clutter.

**Fix:** 
- Hidden the `_tabbedSelectorToggle` button
- Removed its width from field width calculations
- Removed its positioning in the `updateControlsGeometry()` method

## Building Instructions

### Prerequisites
```bash
brew install git automake cmake wget pkg-config gnu-tar ninja nasm meson
sudo xcode-select -s /Applications/Xcode.app/Contents/Developer
```

### Prepare Build Environment
1. This requires approximately **55 GB** of free disk space
2. Prepare libraries (takes 30-60 minutes):
   ```bash
   cd ~/Documents/tdesktop-fork
   ./Telegram/build/prepare/mac.sh
   ```

### Get API Credentials
You need `api_id` and `api_hash` from https://my.telegram.org/apps

### Configure
```bash
cd ~/Documents/tdesktop-fork/Telegram
./configure.sh -D TDESKTOP_API_ID=YOUR_API_ID -D TDESKTOP_API_HASH=YOUR_API_HASH
```

### Build
Open `~/Documents/tdesktop-fork/out/Telegram.xcodeproj` in Xcode and build for Debug or Release.

Alternatively, build from command line:
```bash
cd ~/Documents/tdesktop-fork
cmake -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DTDESKTOP_API_ID=YOUR_API_ID \
  -DTDESKTOP_API_HASH=YOUR_API_HASH
cmake --build build
```

## Testing Notes

The modifications are minimal and focused:
- No logic changes, only UI element visibility and sizing
- The emoji selector functionality is still accessible via other methods (right-click, etc.)
- All modifications are clearly commented in the source code

## Branch
All changes are on the `custom-mods` branch.
