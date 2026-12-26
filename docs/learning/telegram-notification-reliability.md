# Telegram notification reliability

## When should I get one message?

The [branch experiment](personal-agent-learning-log-2026-12-07-to-2026-12-25.md#december-23--a-branch-looked-like-a-new-commit) made me question what counts as new work. On a non-default branch I want one creation alert, even if the tip is old. On an existing branch I want a push alert only for distinct commits.

For same-repository PRs targeting the default branch, I care when someone can first review the work. A draft opening stays quiet. A regular opening or the first move out of draft can trigger the alert. The [workflow](../../.github/workflows/telegram-notify.yml) checks PR history to suppress later toggles. It skips reruns even after a failed send. PR history can tell me when the work was ready, but it can’t confirm delivery.

## Would a retry help?

I only retry when I can show the request never left. The workflow waits two seconds and retries once after a DNS or connection failure with no HTTP response and zero bytes sent. After a timeout, Telegram might already have accepted the message. Sending again could deliver it twice.

[PR #42](https://github.com/Bokka-kartik/GIT_LEARNING/pull/42) merged on December 25, 2026. All **215 offline checks** passed across 141 regression cases, 64 reliability cases and 10 separate simulations of reserving an event before sending. That reservation mechanism stayed experimental. Two independent runs both sent the same synthetic event.

I chose best-effort delivery. The workflow can both miss and duplicate alerts, so I can’t promise exactly-once delivery. My next check is to compare one authorized draft-to-ready transition with the messages actually received. No live test was part of those checks.
