# Linux Fundamentals - Cheat Sheet

| Command | Purpose |
|---|---|
| `pwd` | Display the current working directory |
| `ls -la` | List files, including hidden ones and permissions |
| `cd ~/lab` | Change to the lab directory |
| `mkdir -p ~/lab` | Create the directory if necessary |
| `touch notes.txt` | Create an empty file |
| `chmod 600 notes.txt` | Give the owner read/write access only |
| `chown` | Change file ownership with appropriate permissions |
| `apt update` | Refresh package metadata |
| `dpkg -l tree` | Check whether the tree package is installed |
| `ifconfig` / `ip a` | Show network interfaces and IP addresses |
| `ping -c 4 127.0.0.1` | Test basic local IP reachability |
| `netstat -tuln` / `ss -ltn` | Inspect listening network sockets |
| `ip route` | View the routing table |
| `traceroute` | Observe the route towards a destination |

## File permissions

- Read (r): 4
- Write (w): 2
- Execute (x): 1
- Permissions are grouped as owner, group and others.

`600` means read and write permission for the owner, and no permission for the group or others.

## Practice

I created a lab directory and notes.txt, checked ownership and permissions, refreshed package metadata and checked the tree package. The report shows the terminal output, including a corrected dpkg query.
