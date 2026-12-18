# Necro-Geometry

Authoritative 60 TPS multiplayer bullet-hell arena and roguelike engine with a Go WebSocket server and a TypeScript HTML5 Canvas client. Uses a compact binary WebSocket protocol for state snapshots and supports JSON-configured items, waves, bosses, and build modifiers.

## Architecture

```text
go-server/              # Authoritative 60 TPS simulation, collision, waves, items, WebSocket hub
ts-client/              # TypeScript + Vite HTML5 Canvas renderer, HUD, and binary state decoder
config/                 # Externalized game balance and item JSON configs
build_desktop.ps1       # Optional Windows WebView2 desktop wrapper build script
```

## Requirements

- Go `1.21+`
- Node.js `>= 18` and npm

## Running Locally

```bash
git clone https://github.com/T58574/necro-geometry.git
cd necro-geometry

npm install
npm install --prefix ts-client

# Start both Go server (:8080) and Vite client (:5173)
npm start
```

## Tests

```bash
# Go server physics and game logic tests
cd go-server && go test ./...

# TypeScript client tests
cd ts-client && npm test
```

## License

MIT. See [LICENSE](LICENSE).
