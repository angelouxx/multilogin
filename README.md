# Multilogin Profile Automation

Python client for the [Multilogin](https://multilogin.com) API. It handles authentication, folder and profile management, and launches Selenium sessions on browser profiles.

## Features
- **Authentication**: signs in with email and an MD5-hashed password, and caches tokens in `token.json`.
- **Token reuse**: reuses a saved token until it expires, then logs in again.
- **Folders**: list and create workspace folders.
- **Profiles**: list, create (basic profile with a chosen browser, OS and screen size), read a summary, start, and delete profiles.
- **Selenium integration**: starts a profile, then attaches a Selenium `webdriver.Remote` to it at `127.0.0.1:<port>`.

## Project Structure
| File | Purpose |
|---|---|
| `user_auth.py` | `UserAuth`: login, token storage, auth header |
| `profile_management.py` | `ProfileManagement`: folder and profile API calls |
| `main.py` | Example flow: login, pick a folder and profile, launch it with Selenium |

## Tech Stack
- Python 3
- requests
- Selenium
- python-decouple

## Installation
```bash
git clone https://github.com/angelouxx/multilogin.git
cd multilogin
pip install -r requirements.txt
```

## Configuration
Create a `.env` file in the project root with your Multilogin account credentials:
```
EMAIL=your_email
PASSWORD=your_password
```
Never commit `.env` or `token.json`.

## Usage
The Multilogin launcher must be running on your machine. Then:
```bash
python main.py
```

## Notes
- This is an unofficial personal project and is not affiliated with Multilogin.
- Multilogin's API requires the account password as an MD5 hash, which is why `UserAuth` hashes it.
