# CS122_Final_Project
# Setup Instructions

## 1. Obtain the Project Files

Clone the project repository and open the project directory:

```bash
git clone https://github.com/H13NL/CS122_Final_Project.git
cd CS122_Final_Project
```

You may also download and extract the project as a ZIP file.

## 2. Install the Required Tools

This project uses:

- Python
- Django
- SQLite
- YouTube Data API
- Pandas and other Python libraries for data analysis

The YouTube Data API requires an API key created through the [Google Cloud Console](https://console.cloud.google.com/).

## 3. Install `uv`

### macOS/Linux

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### Windows PowerShell

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Verify that `uv` was installed successfully:

```bash
uv --version
```

## 4. Install Project Dependencies

From the project root directory, run:

```bash
uv sync
```

## 5. Configure the YouTube API Key

Create a file named `.env` in the project root directory and add:

```env
API_KEY=your_actual_youtube_api_key
```

Replace `your_actual_youtube_api_key` with your actual YouTube Data API key.

## 6. Download the Required NLTK Dataset

The project requires the NLTK `stopwords` dataset for keyword extraction.

```bash
uv run python -m nltk.downloader stopwords
```

## 7. Initialize the Database

Run the Django database migrations:

```bash
uv run python manage.py migrate
```

Optionally, verify the Django configuration:

```bash
uv run python manage.py check
```

## 8. Start the Application

Start the Django development server:

```bash
uv run python manage.py runserver
```

Open the URL displayed in the terminal. The default URL is:

<http://127.0.0.1:8000/>

## 9. Stop the Application

To stop the development server, return to the terminal and press:

```text
Ctrl+C
```