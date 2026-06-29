# Reliable file transfer over UDP

A small transport protocol that adds reliable delivery to UDP, written in Python with only the standard library. It implements stop-and-wait, Go-Back-N and Selective Repeat behind the same packet format, so the three can be compared on the same network.

The project calls the protocol SRTP, for Simple Reliable Transport Protocol. It is unrelated to Secure RTP. Code comments are in Portuguese.

## How it works

- A three-way handshake opens the connection and agrees on the smaller of the two window sizes.
- Each packet has a 9 byte header and up to 255 bytes of data. The header holds the flags, 14 bit sequence and acknowledgment numbers, the length and a CRC32 checksum.
- Corrupted packets are dropped. The sender retransmits after a fixed 100 ms timeout, or earlier when Go-Back-N or Selective Repeat receives a negative acknowledgment.
- The sender transmits to port `P` and receives acknowledgments on port `P+1`.

| Mode | Window | When a packet is lost |
|---|---|---|
| `saw` (stop-and-wait) | 1 | Resends that packet after the timeout. |
| `gbn` (Go-Back-N) | 1 to 255 | Resends every unacknowledged packet in the window. |
| `sr` (Selective Repeat) | 1 to 255 | Resends only the missing packet. The receiver keeps the later ones. |

## Results

Measured between two computers on a wired network, using [clumsy](https://jagt.github.io/clumsy/) to add delay, loss and reordering. Values are throughput in kbit/s, with retransmissions in parentheses. They were not compared for the first two rows.

| Network condition | Stop-and-wait | Go-Back-N, window 16 | Selective Repeat, window 16 |
|---|---:|---:|---:|
| Clean | 2,847 | 33,987 | 41,083 |
| 100 ms delay each way | 9.2 | 145.2 | 145.2 |
| 5% loss | 109 (41) | 7,072 (2,816) | 356 (114) |
| 25% reordering | not tested | 6,135 (2,367) | 33,085 (17) |

- **Delay:** a larger window helps because the sender does not wait for each packet, but the fixed timeout still causes unnecessary retransmissions once the round trip exceeds 100 ms.
- **Loss:** Go-Back-N was faster in these tests, at the cost of about 25 times more retransmissions than Selective Repeat at 5% loss.
- **Reordering:** Selective Repeat was barely affected because it keeps packets that arrive early.

## Run it

Requires Python 3.11 or newer. Start the receiver first, then run the sender in another terminal or on another computer:

```bash
python srtp.py --listen --port 6000 --mode sr --window 16 --out received.bin
python srtp.py --host 127.0.0.1 --port 6000 --mode sr --window 16 --file input.bin
```

Use the same `--mode` on both sides. Across computers, replace `127.0.0.1` with the receiver's IP address and allow UDP ports 6000 and 6001 through the firewall.

| Argument | Used by | Description |
|---|---|---|
| `--listen` | receiver | Waits for a file instead of sending one. |
| `--host` | sender | IP address of the receiver. |
| `--port` | both | Base port `P`. Required. |
| `--file` | sender | File to send. |
| `--out` | receiver | Where to save the file. Default: `received.bin`. |
| `--mode` | both | `saw`, `gbn` or `sr`. Default: `saw`. |
| `--window` | both | Proposed window, from 1 to 255. Default: 1. |

## Test and measure

```bash
python -m unittest
python bench.py --mode gbn --window 16 --loss 5
```

The tests send files through a local proxy that drops and reorders packets, then compare SHA-256 hashes. `bench.py` runs a similar simulation on one computer.

---

Started as a two-person university networking project. I wrote the implementation.
