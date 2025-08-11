# music

### Overview
The Music script is a C program that interfaces with MPRIS-compatible media players via D-Bus to display currently playing track information and handle media control commands. It's designed for use with status bars like dwmblocks-async, providing both status display and click-based media controls.

The program automatically detects active media players, prioritizing those currently playing over paused ones, and formats the output for status bar display.

### Behavior
The program operates in two modes based on environment variables:

**Display Mode** (default):
- Shows currently playing track information
- Displays artist and title, handling cases where title already contains artist information
- Shows blank line for paused players
- Outputs nothing if no players are active

**Control Mode** (triggered by `BLOCK_BUTTON` environment variable):
- Executes media control commands based on button clicks
- Continues to display updated track information after command execution

### Media Controls
The program responds to the following button inputs via the `BLOCK_BUTTON` environment variable:

- **Button 1** (Left click): Toggle play/pause
- **Button 3** (Right click): Stop playback
- **Button 4** (Scroll up): Previous track  
- **Button 5** (Scroll down): Next track

### Player Detection
The program scans all D-Bus services for MPRIS-compatible media players:
- Prioritizes players in "Playing" state over "Paused" players
- Supports any application implementing the MPRIS D-Bus interface
- Compatible players: Most browsers, MPV, MPD, etc.

### Output Format
The program formats output based on available metadata:
- **Full info**: `Artist - Title`
- **Title contains artist**: `Title` (avoids duplication)
- **Artist only**: `Artist`
- **Title only**: `Title`  
- **Paused**: A pause character from nerd fonts
- **No player or stopped**: No output

### Examples

**Basic status display:**
```bash
music
# Output: "Led Zeppelin - Stairway to Heaven"
```

**dwmblocks-async configuration:**
```c
#define BLOCKS(X) \
	X(" ", "music", 2, 10) \
	// other blocks...
```

**Manual control:**
```bash
# Toggle play/pause
BLOCK_BUTTON=1 music

# Skip to next track  
BLOCK_BUTTON=5 music
```

### Behavior Notes
- **Player Priority**: Playing media players take precedence over paused ones
- **Metadata Handling**: Handles missing or incomplete track information
- **Format Detection**: Avoids displaying redundant artist information when already present in title
- **Status Bar Integration**: Designed for integration with dwmblocks-async and similar status bar applications
- **MPRIS Compatibility**: Works with any media player that implements the MPRIS D-Bus specification