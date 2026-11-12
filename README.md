# leartech-notification-templates

Git home for **neutral notification templates** — the channel-agnostic block lists
the `leartech-notification-service` renders per channel (email, Slack, Teams, web).

This repo is **config, not code**. A template is a block list + variable bindings;
the service holds the per-channel renderers. Authoring a new notification = add a
template here; it needs no code change. See `~/leartech/onboarding/PLAN-notifications.md`
and `RESEARCH-notification-rendering.md` for the model.

## Layout

```
templates/<event-name>.yaml    # one neutral template per domain event
```

## Template shape

```yaml
# templates/identity.invite.requested.yaml
event: identity.invite.requested            # the Maestro event this renders
subject: "You've been invited to {{tenant_display_name}}"   # used by channels with a subject (email)
content:                                    # the neutral block list
  - heading: "You've been invited to {{tenant_display_name}}"
  - text: "Hi {{display_name}}, set up your account to get started."
  - action: { label: "Accept invitation", url: "{{link}}" }
  - text: "This invitation expires {{expires_at | humanize}}. If you did not expect it, ignore this message."
```

### Blocks (the neutral vocabulary — grows as channels are added)

| block | fields | renders to |
|---|---|---|
| `heading` | string | email `<h*>`, Slack header, card title, web heading |
| `text` | string (markdown-light) | paragraph / section / line |
| `action` | `{label, url}` | email button, Slack button, card action, web button |
| `divider` | — | rule / divider |
| `image` | `{url, alt}` | img / Slack image / card image |

### Bindings

`{{var}}` is bound from the event's payload (annotations). A small, sandboxed
**Liquid-style** filter set is available: `humanize`, `default`, `upper`,
date formatting. No arbitrary logic in templates.

Per-channel **overrides** and raw passthrough are an escape hatch added later; the
common case is one neutral block list rendered to every subscribed channel.

## Consumed by

`leartech-notification-service` (Renovate-pins this repo). A template committed here
flows to the service on its next bump. The `notifications` MCP's `commit_template`
opens PRs against this repo.
