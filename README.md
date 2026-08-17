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

This project began as a focused MIT-licensed derivative of
[browser-use/browser-harness](https://github.com/browser-use/browser-harness).
The original copyright and license are retained in [LICENSE](LICENSE).
