# probable-octo-tribble-cldlinx

This repository provides a browser-accessible Ubuntu Cloud PC dev container.

## Start

Reopen the repository in its dev container. The desktop is provided by
`desktop-lite` and is available on forwarded port `6080`.

- Open port `6080` from the VS Code Ports tab. Use
  `http://localhost:6080/vnc.html?autoconnect=true&resize=remote` to connect
  directly when opening the port manually.
- Desktop password: `vscode`

If port `6080` is not active after opening the container, rebuild the
dev container so the `desktop-lite` feature is installed.
