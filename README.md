# YouTube Video Resumer

This project is a Python command-line tool that downloads audio from YouTube videos in a playlist and transcribes them into text files using AssemblyAI.

## Features

- Downloads audio from all videos in a YouTube playlist.
- Transcribes the downloaded audio files into text.
- Saves transcripts as `.txt` files.
- Creates `audios` and `transcripts` folders to store the files.

## Installation

This project uses [Poetry](https://python-poetry.org/) for dependency management.

1. **Clone the repository:**

   ```bash
   git clone https://github.com/your-username/youtube-video-resumer.git
   cd youtube-video-resumer
   ```

2. **Install dependencies using Poetry:**

   ```bash
   poetry install
   ```

## Configuration

This project requires an AssemblyAI API key to transcribe the audio.

1. **Get your AssemblyAI API key:**

   - Go to the [AssemblyAI website](https://www.assemblyai.com/) and create an account.
   - Find your API key in your account dashboard.

2. **Create a `.env` file:**

   - In the root of the project, create a file named `.env`.
   - Add your API key to the `.env` file like this:

     ```
     ASSEMBLYAI_API_KEY="your_api_key_here"
     ```

## Usage

To run the script, you need to use Poetry to execute the `resume` script defined in `pyproject.toml`.

```bash
poetry run resume
```

This will:

1. Create `audios` and `transcripts` directories if they don't exist.
2. Download the audio for each video in the hardcoded playlist URL in `youtube_video_resumer/main.py`.
3. Save the audio files in the `audios` directory.
4. Transcribe each audio file and save the transcriptions as `.txt` files in the `transcripts` directory.

**Note:** The YouTube playlist URL is currently hardcoded in the `resume` function in `youtube_video_resumer/main.py`. You can change it to any playlist you want.