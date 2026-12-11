# Port Scanner

A multithreaded Python TCP port scanner. Give it a host and a port range, and it reports which ports accept a connection and a likely service name for each.

Only scan hosts you own or have written permission to scan.

## How it works

- Resolves the hostname to an IPv4 address once, before any threads start
- Validates the range: ports must satisfy 1 <= start <= end <= 65535
- Loads every port into a shared `queue.Queue`
- Starts 10 worker threads that pull ports with `get_nowait()` until the queue is empty (avoids the `empty()`/`get()` race that could leave a thread blocked)
- Each worker opens a TCP connection with a 1-second timeout; a successful `connect_ex` counts as open
- A lock keeps printed output and the shared results list consistent across threads
- Labels open ports from a 13-service dictionary, then prints a sorted summary and the elapsed scan time

## Run it

```
python "Port_ Scanner.py"
```

Enter a target host and a port range such as `1-1000` when prompted.

## Example runs

- `127.0.0.1` with a local `python3 -m http.server 8080` running, ports `8000-8100`: port 8080 reported open and labeled HTTP-Alt
- `127.0.0.1`, ports `1-1000` on a Windows machine: port 135 reported open and labeled Unknown, because it is not in the service dictionary

## Services it labels

FTP, SSH, Telnet, SMTP, DNS, HTTP, IMAP, HTTPS, MySQL, PostgreSQL, VNC, HTTP-Alt, HTTPS-Alt

## Performance

Worst-case scan time is roughly ports x timeout / threads. With 1,000 ports, a 1-second timeout, and 10 threads, that is about 100 seconds, and it only occurs when most ports are filtered and silently drop packets. Closed ports on an unfiltered host (including localhost) answer immediately, so those scans finish in well under a second.

Measured: _add your measured result here (target type, port range, elapsed time) after running the scan against a filtered host you own._

## Known limitations

- TCP connect scan only; no UDP, SYN, or banner grabbing
- Service names come from a port-number lookup, not from probing the service, so a service on a non-standard port is mislabeled or shown as Unknown
- Does not distinguish closed ports from filtered ones
- IPv4 only
- Only the 13 listed services are labeled

## Built with

- Python 3
- `socket` for connections
- `threading` and `queue` for parallel scanning

## Author

Mofolorunsho Adeleke - https://github.com/Mo200909
