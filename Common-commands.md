## Running a slow command on the HPC with screen

If I don't want to submit a job to run a command (e.g., unzipping a large file), but I'm worried that the VPN might glitch while it's running, I can use `screen`.

### Create a new session

```bash
screen
```

### Detach from the screen

```
Ctrl+a
d
```

### Reattach to the screen

```bash
screen -r
```

### List currently running screens

```bash
screen -ls
```

### Close out a screen from within

```
Ctrl+a
k
```