# Transcribe-Summarize

A local web application for transcribing audio files using OpenAI's Whisper and generating AI-powered summaries using local large language models (LLMs) via LM Studio. This tool is designed to run entirely on your machine for privacy and offline use.

## Features

- **Audio Transcription**: Upload audio files and get accurate transcriptions in any language supported by Whisper.
- **Short Summaries**: Generate concise, narrative-style summaries of the audio content.
- **Long Summaries**: Create detailed, in-depth explanations of the audio's purpose, theme, and key elements.
- **Local Processing**: All processing happens on your device—no data is sent to external servers.
- **Web Interface**: Simple, drag-and-drop UI built with HTML, JavaScript, and Tailwind CSS.

## Prerequisites

Before running the app, ensure you have the following installed on your system:

1. **Node.js** (version 18 or higher): Download from [nodejs.org](https://nodejs.org/).
2. **Python** (version 3.8 or higher): Required for Whisper. Download from [python.org](https://www.python.org/).
3. **LM Studio**: A local LLM server. Download from [lmstudio.ai](https://lmstudio.ai/). You'll need to download and load a compatible model (see Setup below).
4. **Git**: For cloning the repository.

### Hardware Requirements
- At least 4GB RAM (8GB recommended for larger models).
- A GPU is optional but recommended for faster Whisper processing.

## Installation

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/PabloVegaf/Transcribe-summarize-local.git
   cd Transcribe-summarize-local
   ```

2. **Install Backend Dependencies**:
   ```bash
   cd backend
   npm install
   cd ..
   ```

3. **Set Up Whisper Environment**:
   - Create a Python virtual environment:
     ```bash
     python3 -m venv whisper_env
     source whisper_env/bin/activate  # On Windows: whisper_env\Scripts\activate
     ```
   - Install Whisper:
     ```bash
     pip install openai-whisper
     ```
   - Deactivate the environment:
     ```bash
     deactivate
     ```
   - Note: The app expects the venv at `./whisper_env` by default. You can customize this via environment variables (see Configuration).

4. **Install LM Studio**:
   - Download and install LM Studio from [lmstudio.ai](https://lmstudio.ai/).
   - Download a compatible model: Search for "qwen/qwen3-4b-2507" in the LM Studio model downloader and install it. This is a lightweight, efficient model for summarization.

## Setup

1. **Configure Environment Variables** (Optional but Recommended):
   - Create a `.env` file in the root directory:
     ```
     WHISPER_ENV_PATH=./whisper_env
     LM_STUDIO_BASE_URL=http://127.0.0.1:1234/v1
     PORT=3000
     ```
   - Adjust paths if your venv or LM Studio server is elsewhere.

2. **Start LM Studio Server**:
   - Open LM Studio.
   - Load the downloaded model (qwen/qwen3-4b-2507).
   - Start the local server on port 1234 (default). Ensure it's running before using the app.

3. **Run the Application**:
   ```bash
   cd backend
   npm run dev
   ```
   - The app will start on `http://localhost:3000`.
   - Open your browser and navigate to the URL.

## Usage

1. **Access the App**: Go to `http://localhost:3000` in your browser.
2. **Upload Audio**: Drag and drop an audio file (e.g., MP3, WAV) or click "Select File".
3. **Choose Action**:
   - **Simple Transcription**: Get a plain text transcription.
   - **Short Summary**: Generate a brief, narrative summary.
   - **Long Summary**: Get a detailed explanation of the content.
4. **Process**: Click the button. The app will show progress and display the result once done.

### Supported Formats
- Audio files: MP3, WAV, M4A, etc. (anything Whisper supports).
- Language: Supports all languages supported by Whisper—no code adjustments needed.

## Configuration

- **Whisper Model**: Currently uses "small" for balance of speed/accuracy. Change in `backend/src/index.ts` (e.g., to "base", "medium", or "large" for better quality).
- **LLM Model**: Uses qwen/qwen3-4b-2507 via LM Studio. You can use any LLM available in LM Studio depending on your system's capabilities - simply load your preferred model in LM Studio and update the model name in `backend/src/index.ts` if needed.
- **File Limits**: No size limits by default—add `limits: { fileSize: 100 * 1024 * 1024 }` in Multer config for 100MB max.
- **CORS**: Restricted to localhost and 127.0.0.1 for security.

## Troubleshooting

- **Whisper Not Found**: Ensure the venv path is correct. Check `WHISPER_ENV_PATH` in `.env`.
- **LM Studio Connection Error**: Verify LM Studio is running on port 1234 and the model is loaded. Check logs in the terminal.
- **Large Files Fail**: Increase file size limits or use smaller audio chunks.
- **Transcription Errors**: Ensure audio is clear. Whisper may struggle with accents or noise.
- **Port Issues**: If 3000 is busy, change `PORT` in `.env`.
- **Model Download**: If qwen/qwen3-4b-2507 isn't available, try similar Qwen models in LM Studio.
- **Dependencies Issues**: Run `npm audit` and update packages if needed.

## Contributing

Contributions are welcome! Please:
1. Fork the repo.
2. Create a feature branch.
3. Make changes and test locally.
4. Submit a pull request with a clear description.

Ensure code follows existing conventions (TypeScript, ESLint if added).

## License

This project is licensed under the MIT License.