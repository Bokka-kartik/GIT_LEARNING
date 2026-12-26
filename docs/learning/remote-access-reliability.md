# Remote access reliability

## How would I know the laptop had gone offline?

My [earlier phone test](personal-agent-learning-log-2026-12-07-to-2026-12-25.md#what-did-one-click-prove) proved SSH worked once. Later the SSH session stopped responding and Tailscale showed the laptop offline. It was tempting to assume the laptop had stayed connected because my apps were still open.

Windows logs showed a possible sequence on December 23. Modern Standby coincided with a Wi-Fi disconnect. Reconnection failed, and the Tailscale network profile returned hours before Windows reported Wi-Fi Internet access again. I couldn’t match those events to the failed session. The cause is still unknown.

## Who notices a missing heartbeat?

A laptop that loses its connection can’t reliably send its own outage alert. I chose an independent monitor with a heartbeat every 30 minutes and 30 minutes of grace. That one-hour threshold delays detection but filters out brief gaps. I want one alert for sustained silence and a recovery message only after health is confirmed.

A simple Healthchecks.io monitor could detect silence. I also wanted to distinguish failed recovery attempts from silence. The Watchdog prototype allows at most three simulated recovery attempts across all services per incident, at least 30 minutes apart. In a crash simulation, recording each attempt before acting prevented a fourth try after restart.

**Provisional checkpoint, December 26, 2026.** All 49 offline tests passed (36 Go tests plus 13 monitor and integration tests). Live Telegram delivery and Healthchecks.io monitoring remain untested. Next I want to check SSH and T3 over mobile data with the laptop locked, then test a separately approved, reversible recovery. Local listeners alone can’t prove either works.
