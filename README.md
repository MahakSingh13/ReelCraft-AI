# ReelCraft AI

## Project Overview

ReelCraft AI is an AI-powered web application that transforms images and text into engaging video reels using AI-generated voiceovers and automated video processing.

## Features

- Image uploading and processing
- AI-powered text-to-speech conversion
- Automated video reel generation
- ElevenLabs API integration
- Gallery for viewing generated reels
- Secure API key management using environment variables

## Tech Stack

- **Backend:** Python, Flask
- **Frontend:** HTML, CSS, JavaScript
- **AI Integration:** ElevenLabs API
- **Video Processing:** FFmpeg
- **Environment Management:** python-dotenv

## Project Workflow

1. Upload images.
2. Enter text for voiceover generation.
3. Convert text into speech using ElevenLabs.
4. Combine images and audio using FFmpeg.
5. Generate and display the video reel in the gallery.

## Installation and Setup

Clone the repository and install the dependencies:

```bash
pip install -r requirements.txt
```

Install FFmpeg and ensure it is available in your system PATH.

Create a `.env` file using `.env.example` as a reference and configure your ElevenLabs API key.

Run the application:

```bash
python main.py
```

Open `http://127.0.0.1:5000` in your browser.

## Future Enhancements

- Multiple voice options
- Background music integration
- Custom video transitions
- Cloud deployment

## Author

**Mahak Singh**

MCA – Data Science and Artificial Intelligence
