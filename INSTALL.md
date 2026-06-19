### [SwayNotificationCenter](https://github.com/ErikReider/SwayNotificationCenter)

#### Install using Git

If you are a git user, you can install the theme and keep up to date by cloning the repo:

```bash
git clone https://github.com/dracula/swaync.git
```

#### Install manually

Download using the [GitHub `.zip` download](https://github.com/dracula/swaync/archive/main.zip) option and unzip it.

#### Activating theme

1. Copy `style.css` into your swaync configuration directory (create it if needed):

   ```bash
   mkdir -p ~/.config/swaync
   cp style.css ~/.config/swaync/style.css
   ```

   Prefer to keep it under version control with your dotfiles? Symlink it instead:

   ```bash
   ln -s "$(pwd)/style.css" ~/.config/swaync/style.css
   ```

2. Reload swaync so it picks up the new stylesheet:

   ```bash
   swaync-client --reload-css
   ```

   or restart the daemon:

   ```bash
   killall swaync && swaync &
   ```

3. Send yourself a test notification to see it in action:

   ```bash
   notify-send "Dracula" "One theme. All platforms."
   ```

4. Boom! It's working ✨
