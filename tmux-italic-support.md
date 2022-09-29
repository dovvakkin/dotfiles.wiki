**1. Create temporary `terminfo` file**
```
tmux|tmux terminal multiplexer,
     ritm=\E[23m, rmso=\E[27m, sitm=\E[3m, smso=\E[7m, Ms@,
     use=xterm, use=screen,

tmux-256color|tmux with 256 colors,
     use=xterm-256color, use=tmux,
```

**2. Create new entry in `terminfo` database**
```bash
tic -x terminfo
```

**3. Set new terminal in `.tmux.conf`**
```bash
set -g default-terminal "tmux-256color"
set -as terminal-overrides ',xterm*:sitm=\E[3m'
```

**4. Check everything works fine**
```bash
echo -e "\e[3mitalic\e[23m"
```

Got from [https://weibeld.net/terminals-and-shells/italics.html](https://weibeld.net/terminals-and-shells/italics.html)