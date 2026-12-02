# Helium Harness

An agent-to-browser harness for [Helium](https://helium.computer/), the
privacy-focused Chromium browser. It uses the Chrome DevTools Protocol (CDP),
so agents work against your real Helium session without a browser extension.

Helium is Chromium-based, but its profile locations and launch path differ from
Chrome. This project detects Helium profiles first and opens Helium's built-in
`chrome://inspect/#remote-debugging` page when CDP access needs approval.

## Install from this checkout

```powershell
python -m pip install -e .
helium-harness --doctor
```

## Connect Helium

1. Open Helium.
2. Run `helium-harness` with a short Python task.
3. When Helium opens `chrome://inspect/#remote-debugging`, enable remote
   debugging and accept the browser prompt.

```powershell
@'
ensure_real_tab()
print(page_info())
'@ | helium-harness
```

For a non-standard executable location, set `HH_HELIUM_PATH` (or
`HELIUM_PATH`) to the full executable path before running the command.

## Development

```powershell
python -m pytest
```

## SHP x Sensor Bio hackathon

This checkout is the Team 19 harness for the
[SHP x Sensor Bio wearable data hackathon](https://luma.com/zz4ra24k).
The notes and client below are a scaffold. The product is not built yet.

- [Event context](docs/hackathon/event.md)
- [API and SDK reference](docs/hackathon/api-sdk.md)
- [Ideas to tinker with](docs/hackathon/ideas.md)

```powershell
python -m pytest tests/unit/test_sensorbio.py
```

The fixture under `hackathon/fixtures/` is synthetic. It is not a recording
from a person or from a Sensor Bio band. Live API calls read
`SENSORBIO_API_KEY` from `.env` (see `.env.example`) and need HTTP/2:

```powershell
python -m pip install "httpx[http2]"
```

This project began as a focused MIT-licensed derivative of
[browser-use/browser-harness](https://github.com/browser-use/browser-harness).
The original copyright and license are retained in [LICENSE](LICENSE).
