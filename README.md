# resy_sniper_bot

To fight back against toxic NYC reservation culture (never used for monetary gain).

A Python bot that automatically finds and books restaurant reservations on [Resy](https://resy.com). Based on [resy-booking-bot](https://github.com/Alkaar/resy-booking-bot).

## Requirements

- Python 3.11 or above

## Installation

```bash
pip install -e ".[dev]"
```

## How to get your Resy credentials

1. Navigate to [resy.com](https://www.resy.com)
2. Log in to your account
3. Open your browser's developer console (F12)
4. Retrieve the following values:
   - **authToken:** `window.apiAuthToken`
   - **apiKey:** `window.apiConfig.Config.apiKey`

## Usage

```python
from resy_sniper.resyApi import ResyApi

api = ResyApi(api_key="YOUR_API_KEY", auth_token="YOUR_AUTH_TOKEN")

# Search for reservations
results = api.getReservations(
    date="2026-03-15",
    partySize=2,
    venueId=12345
)
```

## License

MIT — see [LICENSE](LICENSE) for details.
