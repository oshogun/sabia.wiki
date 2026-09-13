# msfslogger wiki

msfslogger is a self-hosted flight logger for Microsoft Flight Simulator 2020,
Microsoft Flight Simulator 2024, and FSX. It records a GPS point every second
while airborne, derives flight time from the recorded track, and stores the
result in a local SQLite database.

The React web application provides a live simulator view, a searchable flight
log, trips, route maps, altitude profiles, attached flight-plan PDFs, Little
Navmap route planning, and PDF/KML export.

## Start here

- **New installation:** [Installation](Installation)
- **Docker installation:** [Docker](Docker)
- **Simulator and server on different PCs:** [Windows Agent](Windows-Agent)
- **Environment variables, accounts, and TLS:** [Configuration and Security](Configuration-and-Security)
- **Using the flight log:** [Features and Workflow](Features-and-Workflow)
- **PDF and KML output:** [Exports](Exports)
- **Backups and upgrades:** [Operations and Backups](Operations-and-Backups)
- **Working on the code:** [Development](Development)

## Architecture

```text
MSFS / FSX
    |
    | local SimConnect
    v
Node agent on Windows ---- HTTPS ingest ----> Express server
                                                 |
                                      SQLite + flight_plans/
                                                 |
                                             React UI
```

When the simulator and server run on the same Windows machine, the server can
connect to SimConnect locally and the separate agent is unnecessary. Remote
SimConnect over TCP is not supported.

The graphical Tauri Windows client under
[`windows-client/`](https://github.com/oshogun/msfslogger/tree/main/windows-client)
is still in development. The Node agent remains the supported remote connection.

## Source repository

- [Project repository](https://github.com/oshogun/msfslogger)
- [Root build/install guide](https://github.com/oshogun/msfslogger#readme)
- [Node agent source](https://github.com/oshogun/msfslogger/tree/main/agent)
- [Desktop client documentation](https://github.com/oshogun/msfslogger/blob/main/windows-client/README.md)
