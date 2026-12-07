# Sprint 5 Report: Link Degradation, Stateful Reconnection, and Architecture

**Author:** Brady Langerman
**Project:** Battleship over TCP (CS 457)
**Server:** `server.langerman.edu` (192.168.20.100), port 8080
**Capture:** `sprint_5_degraded_network.pcap` (168 packets)
**Video:** `sprint_5_video_walkthrough.mp4` (or link in README.md)

---

# Part A: Impairment and Stateful Reconnection Testing

## A.1 CML link condition

The impairment was applied to the link between router BL-R1 `Gi0/3` (192.168.20.1) and BL-Server `eth0`
(192.168.20.100). Every packet between either client and the game server crosses this link.

| Setting | Value | Effect |
|---|---|---|
| Latency | 150 ms | Every packet waits about 150 ms on the link |
| Jitter | 20 ms | The delay changes by up to 20 ms packet to packet |
| Packet loss | 10% | About 1 in 10 packets is dropped |

**Screenshot:** CML link condition settings, see `sprint_5_screenshots.pdf`.

## A.2 Wireshark analysis of `sprint_5_degraded_network.pcap`

### TCP retransmissions (`tcp.analysis.retransmission`)
The filter found **5 retransmitted segments**. For example, frame 30 is a retransmission of Client2's
SYN (192.168.11.2:48720 to 192.168.20.100:8080), because the first SYN (frame 28) was dropped by the 10%
loss. Frame 32 is the server's retransmitted SYN, ACK. TCP noticed the missing acknowledgment, waited for its
retransmission timeout, and sent the segment again, so the game connection still opened.

**Screenshot:** annotated `tcp.analysis.retransmission` filter, see `sprint_5_screenshots.pdf`.

### TCP duplicate ACKs (`tcp.analysis.duplicate_ack || tcp.analysis.out_of_order`)
Frame 35 is a **[TCP Dup ACK 33#1]** from Client2 (192.168.11.2) to the server. Packet loss left a gap in the
sequence numbers, so the receiver repeated its last acknowledgment (Ack=1) to tell the sender which byte it
was still waiting for. Duplicate ACKs are how TCP signals a gap before a retransmission fills it.

**Screenshot:** annotated duplicate ACK filter, see `sprint_5_screenshots.pdf`.

### Delays and timeouts (`tcp.analysis.ack_rtt > 0.1`)
Wireshark measured **56 round-trip times**, from **133 ms to 1,139 ms**. Normal game messages (MOVE and
STATE_UPDATE) took about **137-167 ms** to be acknowledged, which matches the 150 ms latency plus the 20 ms
jitter (on the unimpaired network in Sprint 4, a ping took about 4 ms). The largest value, about **1.14 s**,
is the connection setup that had to wait for a retransmission timeout after the SYN was lost.

**Screenshot:** annotated RTT delay filter, see `sprint_5_screenshots.pdf`.

## A.3 Stateful disconnect and reconnect console logs

Test: during the battle, BL-Client1 (Brady, PLAYER_1) was stopped with Ctrl+C. The client closes its socket
abruptly with a TCP reset, then is started again with the same alias.

**BL-Server: the drop is caught, state is kept in memory, the socket is re-attached**
```
[SERVER] Connection from 192.168.10.2:52870
[SERVER] Brady joined as PLAYER_1
[SERVER] Connection from 192.168.11.2:48720
[SERVER] Alex joined as PLAYER_2
...
[SERVER] Caught ConnectionResetError while reading from Brady
[SERVER] Brady left (ConnectionResetError)
[SERVER] Brady (PLAYER_1) is TEMPORARILY_DISCONNECTED; holding game state for 60s
[SERVER] State kept in memory: phase=PLAYER_TURN turn=PLAYER_1 scores={'PLAYER_1': 0, 'PLAYER_2': 1} ships_placed=['PLAYER_1', 'PLAYER_2']
[SERVER] Connection from 192.168.10.2:58170
[SERVER] Brady reconnected as PLAYER_1; socket re-attached, sending STATE_RESUME
[FSM] PLAYER_TURN -> EVALUATE_MOVE
[FSM] EVALUATE_MOVE -> CHECK_WIN_DRAW
[FSM] CHECK_WIN_DRAW -> PLAYER_TURN
```

**BL-Client1: abrupt stop, then the relaunched client resumes**
```
Score  You: 0  Alex: 1   Ships left  You: 5  Alex: 5
>>> Your Turn: enter 'row col' (example: 3 4), or 'quit' to forfeit
^C
[INFO] Client stopped abruptly (Ctrl+C). Run client.py again with the same alias within 60s to rejoin.
BL-Client1:~$ python3 client.py -i server.langerman.edu -p 8080
Enter your alias (1-16 letters, digits, or _): Brady
[INFO] Connected to server.langerman.edu (192.168.20.100:8080)

[STATE_RESUME] Game resumed: you are PLAYER_1 vs Alex
...
Score  You: 0  Alex: 1   Ships left  You: 5  Alex: 5
>>> Your Turn: enter 'row col' (example: 3 4), or 'quit' to forfeit
4 5

[SHOT] You fired at (4, 5): MISS
```

**BL-Client2: notified of the drop, then resumed**
```
Score  You: 1  Brady: 0   Ships left  You: 5  Brady: 5
... Waiting for Brady (PLAYER_1) to fire...

[INFO] Brady (PLAYER_1) disconnected. Game paused; the server is holding the game for 60s so they can reconnect...

[STATE_RESUME] Game resumed: you are PLAYER_2 vs Brady
...
Score  You: 1  Brady: 0   Ships left  You: 5  Brady: 5
... Waiting for Brady (PLAYER_1) to fire...

[SHOT] Brady fired at (4, 5): MISS
```

**Result:** nothing was lost. Before and after the reconnect the score was the same (PLAYER_1: 0,
PLAYER_2: 1), it was still PLAYER_1's turn, both boards showed the same shots, and Brady's ships were redrawn
in the same places. The game then continued normally.

---

# Part B: Architectural Choices and Project Retrospective

## B.1 Concurrency model: selectors instead of threads

The server is one process with one thread. It uses `selectors.DefaultSelector()` (epoll on Linux, kqueue on
macOS) with non-blocking sockets. The event loop waits up to 1 second for any socket to be ready, handles it,
and then checks the 120 second turn timer and the 60 second reconnect grace period.

| Concern | Selectors (chosen) | Threads (not chosen) |
|---|---|---|
| Resource overhead | One thread and one loop for every client | One thread and stack per client |
| Context switching | None; the loop handles one socket at a time | The OS switches between threads |
| Synchronization | Not needed; only one handler runs at a time | Needs locks around the board, turn, and scores |
| State isolation | Each message is fully applied before the next one is read | Two threads could change the turn at the same time without a lock |
| Scalability | Handles many idle sockets cheaply | More threads use more memory |
| Downside | A handler must never block; output is queued in a buffer | Simpler blocking code per client |

Battleship is turn based and has only two players, so a single event loop fits well. Because only one handler
runs at a time, the shared state cannot have race conditions, and no locks or queues are needed. The
reconnect feature also fit easily: holding a dropped player's seat is just a dictionary entry that the loop
checks every second.

## B.2 Library choices

| Library | Used in | Why |
|---|---|---|
| `socket` | server, client | TCP sockets: bind, listen, accept, connect, send, recv. `SO_REUSEADDR` lets the server restart on the same port, and `SO_LINGER` makes Ctrl+C send a reset (an abrupt drop) |
| `selectors` | server, client | Non-blocking I/O multiplexing; the client also uses it to watch the keyboard and the socket at the same time |
| `argparse` | server, client | Command line flags `-p` (port) and `-i` (hostname) with validation and `-h` help |
| `json` | server, client | Encodes and decodes the newline-delimited JSON protocol messages |
| `re` | server, client | Checks that an alias is 1-16 letters, digits, or underscores |
| `random` | server, client | Server picks who fires first; client places ships randomly |
| `struct` | client | Packs the `SO_LINGER` option value for the abrupt Ctrl+C close |
| `time` | server, client | Message timestamps, the 120 second turn timeout, and the 60 second grace period |
| `sys` | server, client | Reads keyboard input and exits cleanly on errors |

All of these are in the Python standard library, so nothing has to be installed on the CML Alpine nodes
except Python itself.

## B.3 Project retrospective

### What went right
- **Clear protocol.** Newline-delimited JSON with the same four keys in every message made framing simple and
  made the traffic easy to read in Wireshark.
- **The FSM matched the code.** Writing the state machine first (Sprint 1) meant the server's states printed in
  the logs match the design document.
- **Network deployment.** One router gave clean routing between the three subnets. DHCP handed out client
  addresses and DNS resolved `server.langerman.edu`, so the clients never needed a hard-coded IP.
- **Resilience.** Under 150 ms latency, 20 ms jitter, and 10% loss the game still worked, because TCP
  retransmitted the lost segments. The reconnect feature kept the full game through an abrupt client drop.

### What could be improved
- **Roadblocks.** The first version treated every disconnect as a forfeit, so the reconnect feature had to be
  added in Sprint 5. Getting code onto the CML nodes also took extra setup (DNS forwarding on the router,
  installing Python, and setting the server's static IP by hand after each restart).
- **Alternative designs.** A threaded server was considered, but it would have needed locks around every
  piece of shared state. A session token could replace the alias for reconnecting, so another player could
  not take a seat just by knowing the alias.
- **Performance.** The server sends both full boards in every update; sending only the last shot would make
  messages smaller, which matters more on a lossy link.
- **Future features.** Let players place their own ships, save the leaderboard to a file, support more than
  one game room at a time, and set the server's IP in the CML node configuration so it survives a restart.
