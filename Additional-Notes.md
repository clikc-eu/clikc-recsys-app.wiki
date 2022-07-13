### Notes
- Automatic training is set to run at a specific hour.
- One training request can be accepted at a time. Next calls will be ignored until current training is done.
- Background training is performed via APScheduler library.
- Communication between microservices is performed via AIOHTTP library.
- Keyword extraction is performed via spaCy library.