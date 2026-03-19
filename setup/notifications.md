# Notification System

## How It Works

Claude Code fires `Notification` hooks at key moments during a session:

| Event | Meaning |
|-------|---------|
| `idle_prompt` | Claude finished work, waiting for your next prompt |
| `permission_prompt` | Claude needs you to approve a tool use |
| `elicitation_dialog` | Claude is asking you a question |

The hooks use `terminal-notifier` with `-sender com.microsoft.VSCode` to send macOS notifications that appear with the **VSCode icon**. This attributes the notification to VSCode, using its notification permissions and badge.

### Why `terminal-notifier` with `-sender`?

| Method | Issue |
|--------|-------|
| `osascript` | Works but always shows the Script Editor icon |
| `terminal-notifier` (no `-sender`) | Banner display issues on macOS 26 |
| `terminal-notifier -sender com.microsoft.VSCode` | Banners with VSCode icon |

## macOS Notification Settings

Since notifications are attributed to VSCode, configure notification settings for **Visual Studio Code** (not terminal-notifier):

**System Settings > Notifications > Visual Studio Code:**

- Allow notifications: **ON**
- Alert Style: **Temporary** (banners) or **Persistent** (alerts)
- Play sound for notification: **ON**
- Summarize notifications: **OFF** (Apple Intelligence can delay/batch notifications if this is on)

## Testing

```bash
terminal-notifier -title 'Claude Code' -message 'Test notification' -sound default -sender com.microsoft.VSCode
```

You should see a banner with the VSCode icon. If not, check notification permissions in System Settings.
