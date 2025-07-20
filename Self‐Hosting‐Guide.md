# Self-Hosting Guide (DIY Setup 🛠️)

So you want to run your very own Playify? That's wonderful! This guide will walk you through the process. Let's get you set up! (ﾉ◕ヮ◕)ﾉ*:･ﾟ✧

### **Prerequisites (Things you'll need! (o･ω･)ﾉ)**

1.  **Python 3.8 or newer**: The bot is written in Python. You can download it from [python.org](https://www.python.org/downloads/).
2.  **Git**: Needed to download the bot's code from GitHub. You can get it from [git-scm.com](https://git-scm.com/downloads).
3.  **FFmpeg**: This is **CRITICAL**. Discord bots need FFmpeg to play audio. Add it to your system's PATH.
    *   **Windows**: Download from [gyan.dev](https://www.gyan.dev/ffmpeg/builds/) and follow a guide to add it to your PATH.
    *   **Linux (Ubuntu/Debian)**: `sudo apt-get install ffmpeg`
    *   **macOS**: `brew install ffmpeg`
4.  **API Keys & Tokens**: You'll need to create a Discord application and get tokens for some services.

    *   **Discord Token (Required)**: Go to the [Discord Developer Portal](https://discord.com/developers/applications), create a new application, go to the "Bot" tab, and copy the token. You also need to enable the `Server Members Intent` and `Message Content Intent` under the "Bot" tab.
    *   **Spotify API Keys (Highly Recommended)**: Go to the [Spotify for Developers Dashboard](https://developer.spotify.com/dashboard/). Create an app to get your `Client ID` and `Client Secret`. This makes Spotify link processing fast and reliable.
    *   **Genius API Token (Optional)**: Go to the [Genius API page](https://genius.com/api-clients). Create a new API client to get your token. This is required for the `/lyrics` command to work.

### **Setup Steps (Let's build! ୧(•̀ᗝ•́)૭)**

1.  **Clone the Repository**
    Open a terminal or command prompt and run this command to download the code:
    ```bash
    git clone https://github.com/alan7383/playify.git
    cd playify
    ```

2.  **Install Dependencies**
    The project uses a list of Python libraries. Install them all with pip:
    ```bash
    pip install -r requirements.txt
    ```
    *(Note: On some systems, you might need to use `python -m pip` or `pip3` instead of `pip`.)*

3.  **Create the `.env` File**
    This file stores your secret tokens. Create a file named `.env` in the main `playify` folder. Copy the contents of `.env.example` into your new file and fill in your own keys.

    Your `.env` file should look like this:
    ```env
    # --- REQUIRED ---
    DISCORD_TOKEN="YOUR_DISCORD_BOT_TOKEN_HERE"

    # --- RECOMMENDED ---
    SPOTIFY_CLIENT_ID="YOUR_SPOTIFY_CLIENT_ID_HERE"
    SPOTIFY_CLIENT_SECRET="YOUR_SPOTIFY_CLIENT_SECRET_HERE"

    # --- OPTIONAL (for /lyrics) ---
    GENIUS_TOKEN="YOUR_GENIUS_TOKEN_HERE"
    ```
    **Never share this file or your tokens with anyone! ( `皿´)ง**

4.  **Run the Bot!**
    You're ready! Start the bot with this command:
    ```bash
    python playify.py
    ```

If everything is configured correctly, you'll see a message in your terminal saying the bot is online. You can now invite it to your server and start using it! (≧▽≦)