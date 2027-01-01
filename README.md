<div dir="ltr" align="left">

# MacroLab
**Interactive Macroeconomics Teaching Laboratory**

MacroLab is an offline-first Windows desktop application for teaching and exploring macroeconomic models through interactive diagrams. Version 0.1 establishes the Persian RTL desktop shell and a model-independent graph engine.

## Requirements
- Node.js 22+
- npm 10+

## Development
```bash
npm install
npm run electron:dev
```

For the browser-based UI preview only, use `npm run dev`.

## Quality checks
```bash
npm test
npm run typecheck
npm run build:web
npm run build:electron
```

## Windows packaging
```bash
npm run dist:win
```

## Version 0.1 scope
- Electron desktop shell with context isolation and Node integration disabled.
- Persian RTL interface.
- Interactive coordinate plane with free, horizontal, vertical, and curve-constrained movement.
- Live mathematical coordinates, guide lines, pause, and reset.
- Unit tests for coordinate transforms and interaction constraints.

No external API, CDN, or runtime network connection is required. Dependencies are bundled at build time.

</div>
