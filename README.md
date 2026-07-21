# Port Scanner

A multi-threaded TCP port scanner written in Python. Scans a host for open
ports over a given range, labels well-known services, and can optionally
grab a service banner from each open port.

> **Note:** Only scan hosts you own or have explicit permission to test.
> Scanning systems without authorization may be illegal in your jurisdiction.

## Usage

```bash
python3 scanner.py 192.168.1.1
python3 scanner.py scanme.nmap.org --ports 1-1024
python3 scanner.py 192.168.1.1 --ports 22,80,443 --banner
```

### Options

| Flag         | Description                                      | Default |
|--------------|---------------------------------------------------|---------|
| `--ports`    | Ports to scan (`1-1024` or `22,80,443`)            | `1-1024`|
| `--timeout`  | Socket timeout per port, in seconds                | `0.5`   |
| `--threads`  | Number of concurrent threads                       | `200`   |
| `--banner`   | Attempt to grab a service banner on open ports     | off     |

## How it works

The scanner resolves the target hostname, then opens a TCP connection to
each port in the range using a thread pool for speed. A successful
connection (`connect_ex` returns `0`) means the port is open. Well-known
ports (22, 80, 443, etc.) are labeled with their typical service name.

## Ideas for later

- [ ] Add UDP scanning support
- [ ] Export results to JSON/CSV
- [ ] Add OS fingerprinting

## License

MIT
# Scanner
