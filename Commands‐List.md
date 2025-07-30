### **Music & Playback (♫♬)**

*   `/play <query>`
    *   **Description**: Play a link or search for a song.
    *   **Usage**: `/play query:https://www.youtube.com/watch?v=dQw4w9WgXcQ` or `/play query:Never Gonna Give You Up`
    *   **Explanation**: This is the main command! You can give it a URL from a supported platform (Spotify, YouTube, etc.) or just type the name of a song to search for it.

*   `/search <query>`
    *   **Description**: Searches for a song and lets you choose from the top results.
    *   **Usage**: `/search query:Bohemian Rhapsody`
    *   **Explanation**: Instead of playing the first result automatically, this command lets you pick the exact song you want from a dropdown menu of the top 5 search results.

*   `/play-files <file1> [file2...]`
    *   **Description**: Plays one or more uploaded audio or video files.
    *   **Usage**: `/play-files file1:[YourAudio.mp3]`
    *   **Explanation**: Allows you to directly upload and play local music or video files from your computer. You can upload up to 10 files at once!

*   `/playnext <query_or_file>`
    *   **Description**: Add a song or a local file to play next.
    *   **Usage**: `/playnext query:Party Rock Anthem` or `/playnext file:[YourFile.mp3]`
    *   **Explanation**: Adds a song (from a link/search) or a local file to the very top of the queue. It will play right after the current song finishes.

*   `/pause`
    *   **Description**: Pause the current playback.
    *   **Explanation**: Puts the music on hold. (´･_･`)

*   `/resume`
    *   **Description**: Resume the playback.
    *   **Explanation**: Continues playing a paused song. ☆*:.｡.o(≧▽≦)o.｡.:*☆

*   `/skip`
    *   **Description**: Skip to the next song.
    *   **Explanation**: Skips the current track. If loop is enabled for the song, it will replay the song from the beginning instead of skipping.

*   `/seek`
    *   **Description**: Opens an interactive menu to seek, fast-forward, or rewind.
    *   **Usage**: `/seek`
    *   **Explanation**: Displays a control panel for the current song with a real-time progress bar. You can use the buttons to rewind ⏪, fast-forward ⏩, or jump to a specific time ✏️ (e.g., `1:23`).

*   `/nowplaying`
    *   **Description**: Show the current song playing.
    *   **Explanation**: Displays information about the track that is currently playing.

*   `/stop`
    *   **Description**: Stop playback and disconnect the bot.
    *   **Explanation**: Clears the queue, stops the music, and makes the bot leave the voice channel.

---

### **Queue Management (≡^∇^≡)**

*   `/queue`
    *   **Description**: Show the current song queue and status with pages.
    *   **Explanation**: Displays a paginated list of all the songs waiting to be played, along with the bot's current status (Loop, 24/7, etc.).

*   `/shuffle`
    *   **Description**: Shuffle the current queue.
    *   **Explanation**: Randomizes the order of all the songs in the queue.

*   `/remove`
    *   **Description**: Opens an interactive menu to remove songs from the queue.
    *   **Explanation**: Shows a handy dropdown menu where you can select one or multiple songs to easily remove them from the queue.

*   `/clearqueue`
    *   **Description**: Clear the current queue.
    *   **Explanation**: Removes all songs from the queue.

---

### **Special Features (✨)**

*   `/lyrics`
    *   **Description**: Get song lyrics from Genius.
    *   **Explanation**: Fetches the lyrics for the currently playing song and displays them in a neat, paginated embed.

*   `/karaoke`
    *   **Description**: Start a synced karaoke-style lyrics display.
    *   **Explanation**: Displays lyrics that highlight in real-time as the song plays! 🎤

*   `/filter`
    *   **Description**: Applies or removes audio filters in real time.
    *   **Explanation**: Opens a menu of buttons to apply cool audio effects like `nightcore`, `bassboost`, `reverb`, and more to the music.

*   `/autoplay`
    *   **Description**: Enable/disable autoplay of similar songs.
    *   **Explanation**: When the queue ends, the bot will automatically find and add songs related to what you were just listening to.

*   `/loop`
    *   **Description**: Enable/disable looping.
    *   **Explanation**: Toggles looping for the current song. When enabled, the song will repeat forever until you disable it.

*   `/24_7 <mode>`
    *   **Description**: Enable or disable 24/7 mode.
    *   **Usage**: `/24_7 mode:auto`, `/24_7 mode:normal`, or `/24_7 mode:off`.
    *   **Explanation**:
        *   `normal`: The bot will stay in the channel and loop the current queue indefinitely.
        *   `auto`: The bot will stay and use Autoplay to add new songs when the queue runs out.
        *   `off`: Disables 24/7 mode. The bot will leave when the channel is empty.

---

### **Bot & Server (🤖)**

*   `/reconnect`
    *   **Description**: Refreshes the voice connection to reduce lag without losing the queue.
    *   **Explanation**: If the music sounds choppy or laggy, use this command. The bot will quickly rejoin the channel and resume playing from the exact same spot.

*   `/kaomoji`
    *   **Description**: Enable/disable kawaii mode.
    *   **Explanation**: Toggles the bot's personality! In kawaii mode, all messages are extra cute. (◕‿◕✿)

*   `/status`
    *   **Description**: Displays the bot's full performance and diagnostic stats.
    *   **Explanation**: Shows technical information like latency, server count, memory usage, and more. For the curious!

*   `/discord`
    *   **Description**: Get an invite to the official community and support server.
    *   **Explanation**: Provides a button to join our Discord server for help and fun.