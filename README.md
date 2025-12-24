# Free Fire Visitor Bot

Bot for sending visitors to Free Fire accounts.

## Setup on Vercel

1. Fork this repository
2. Go to [Vercel](https://vercel.com)
3. Import your repository
4. Add environment variables:
   - `ENCRYPTION_KEY` (optional)
   - `ENCRYPTION_IV` (optional)
   - `ACCOUNTS_DATA` (accounts in format: UID:password)

## Usage

Endpoints:
- `GET /` - Home page
- `GET /ban_visit?uid=UID` - Start sending visits
- `GET /stop_visit?uid=UID` - Stop visits
- `GET /player_info?uid=UID` - Get player info
- `GET /jwt_status` - Check JWT status
- `GET /update_jwt` - Update JWT tokens

## Developer
ZIX OFFICIAL