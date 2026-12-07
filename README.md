# Battleship over TCP (CS 457 Final Project)

**Author:** Brady Langerman  
**Server hostname:** `server.langerman.edu` (192.168.20.100)  
**Video walkthrough:** `sprint_5_video_walkthrough.mp4` (or link: PASTE_LINK_HERE)

## Project description
A two-player Battleship game played in the terminal over TCP. The server holds the
authoritative game state (ship positions, shots, scores, turn) and enforces the rules;
each client draws the boards and sends moves. The server uses one thread with
non-blocking sockets and `selectors`. Messages are newline-delimited JSON.
If a player's connection drops mid-game, the server holds the game for 60 seconds so
the player can reconnect and continue without losing progress.

## Requirements
- Python 3.8 or newer (standard library only; nothing to install with pip)
- For the network deployment: Cisco Modeling Labs with the topology in `sprint_4_topology.yaml`

## Repository layout
| File | What it is |
|---|---|
| `server.py` | Game server (selectors event loop, FSM, reconnect) |
| `client.py` | Game client (terminal boards, keyboard input) |
| `sprint_0_sow.md` | Statement of Work (Sprint 0) |
| `sprint_1_protocol.md` | Application protocol blueprint (Sprint 1) |
| `sprint_1_fsm.md` | Server finite state machine (Sprint 1) |
| `sprint_2_concurrency.md` | Concurrency architecture (Sprint 2) |
| `ai_prompts.md`, `execution_log.txt` | Sprint 3 AI prompts and test run log |
| `sprint_4_topology.yaml` | CML topology export (Sprint 4) |
| `sprint_4_dns_lookup.pcap`, `sprint_4_network_report.pdf` | Sprint 4 DNS capture and report |
| `sprint_5_report.md` + `sprint_5_screenshots.pdf` | Impairment, reconnection, and architecture report (Sprint 5) |
| `sprint_5_degraded_network.pcap` | Capture under latency, jitter, and packet loss (Sprint 5) |
| `sprint_5_video_walkthrough.mp4` | Video walkthrough (Sprint 5) |

## Network topology (CML)
One router (BL-R1) connects three subnets:

| Node | Router interface | Subnet | Address |
|---|---|---|---|
| BL-Client1 | Gi0/1 (192.168.10.1) | 192.168.10.0/24 | DHCP from R1 |
| BL-Client2 | Gi0/2 (192.168.11.1) | 192.168.11.0/24 | DHCP from R1 |
| BL-Server | Gi0/3 (192.168.20.1) | 192.168.20.0/24 | 192.168.20.100 (static) |

BL-R1 is the default gateway for all three subnets, the DHCP server for the client subnets,
and the DNS server (`ip host server.langerman.edu 192.168.20.100`). Gi0/0 goes to an
external connector (NAT) and is only used to download the code onto the nodes.

## How to run
**Server** (on BL-Server):
```
python3 server.py -p 8080
```
**Clients** (on BL-Client1 and BL-Client2):
```
python3 client.py -i server.langerman.edu -p 8080
```
**Locally on one computer** (three terminals):
```
python3 server.py -p 8080
python3 client.py -i localhost -p 8080
python3 client.py -i localhost -p 8080
```

## Command-line flags
| Program | Flag | Meaning |
|---|---|---|
| `server.py` | `-p`, `--port` | Port to listen on (1024-65535), required |
| `client.py` | `-i`, `--hostname` | Server hostname or IP (for example `server.langerman.edu`), required |
| `client.py` | `-p`, `--port` | Server port (1024-65535), required |
| both | `-h`, `--help` | Show help |

## How to play
1. Each client asks for an alias (1-16 letters, digits, or `_`). The first player is PLAYER_1, the second is PLAYER_2.
2. Ships are placed randomly. The server picks who fires first.
3. On your turn type `row col` (for example `3 4`). A hit lets you fire again; a miss passes the turn.
4. Sink all 5 enemy ships (17 cells) to win. Type `quit` to forfeit. A turn longer than 120 seconds forfeits.

## Disconnect and reconnect
- If a client closes abruptly (Ctrl+C, closed terminal, or a network drop), the server catches the
  error (`ConnectionResetError`, `BrokenPipeError`, or EOF), marks that player `TEMPORARILY_DISCONNECTED`,
  keeps the boards, scores, and turn in memory, and tells the other player the game is paused.
- Run `client.py` again with the **same alias** within **60 seconds**. The server re-attaches the new
  socket and sends `STATE_RESUME` to both players, and the game continues where it left off.
- If the player does not return within 60 seconds, the other player wins by forfeit.

## Protocol summary
Message types: `CONNECT`, `LOBBY_WAIT`, `GAME_START`, `PLACE_SHIPS`, `MOVE`, `STATE_UPDATE`, `ERROR`,
`DISCONNECT`, `GAME_OVER`, `PLAYER_DISCONNECTED`, `STATE_RESUME`. Full details are in `sprint_1_protocol.md`.