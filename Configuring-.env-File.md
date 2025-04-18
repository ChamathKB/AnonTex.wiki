Additional configurations can be done environment variables via `.env`:

```
# Target server (OpenAI chat completion compatible API endpoint ex: https://api.openai.com)
TARGET=
# Redis connection URL for caching
REDIS_URL=
# Time-to-live duration for cached entities
ENTITY_TTL=
# Default path to analyzer configuration file
DEFAULT_CONFIG_PATH=
# Language to detect by analyzer
LANGUAGE=
```
If `.env` not set default values will be used:
```
TARGET="https://api.openai.com"
REDIS_URL="redis://localhost:6379"
ENTITY_TTL=600
DEFAULT_CONFIG_PATH="anontex/languages-config.yml"
LANGUAGE="en"
```

