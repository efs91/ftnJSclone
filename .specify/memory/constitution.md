# Fortnite Clone (JavaScript/HTML) Constitution

## Core Principles

### I. Performance-First Architecture (NON-NEGOTIABLE)
**60 FPS minimum is the baseline for all features**
- Every system must be profiled before merge (Chrome DevTools Performance tab)
- Frame budget: 16.67ms max per frame (60 FPS)
- Object pooling mandatory for frequently created/destroyed objects (bullets, effects, building pieces)
- LOD (Level of Detail) system required for all 3D models
- Draw calls must be batched and minimized
- Texture atlases preferred over individual textures
- Performance degradation blocks feature implementation

### II. Modular System Architecture
**Every game system is an independent, self-contained module**
- Clear separation: Rendering, Physics, Networking, Input, Audio, UI, Game Logic
- Each module has a single responsibility and well-defined interface
- Modules communicate through event system or message passing (no direct coupling)
- Module dependencies must be explicitly declared and minimal
- Each module can be developed, tested, and debugged independently
- Example modules: `PhysicsEngine`, `NetworkManager`, `BuildingSystem`, `WeaponSystem`, `InventoryManager`

### III. Test-Driven Development
**Core systems require unit tests; gameplay features require integration tests**
- Critical systems (physics, networking, collision) must have unit tests
- Test coverage target: 70%+ for core systems
- Integration tests for gameplay loops (building, shooting, looting)
- Visual regression tests for UI components
- Performance benchmarks as automated tests (fail if FPS drops below 60)
- Test before implementation for complex systems

### IV. Documentation & Code Quality
**Code must be self-documenting and maintainable**
- JSDoc comments mandatory for all public functions, classes, and modules
- Complex algorithms require inline explanations
- Architecture decisions documented in `/docs/architecture/`
- README.md in each module folder explaining purpose and usage
- Code style: ESLint + Prettier with Airbnb config
- Maximum function length: 50 lines
- Maximum file length: 300 lines (split into smaller modules if exceeded)

### V. Multiplayer-Ready from Day One
**All features must support networked multiplayer**
- Client-side prediction for player movement
- Server authoritative for game state (no client-side cheating)
- Lag compensation for hit detection
- Delta compression for network updates
- Graceful degradation on poor connections
- Replay system captures all network events
- WebSocket for real-time communication, HTTP/REST for lobby/matchmaking

## Technology Stack & Constraints

### Mandatory Stack
- **3D Engine**: Three.js (r158+) for rendering
- **Physics**: Cannon.js or Rapier.js for collision detection and rigid body dynamics
- **Networking**: WebSocket (Socket.io or native WebSocket API) + WebRTC for peer-to-peer
- **Build Tool**: Vite for fast development and optimized production builds
- **Testing**: Vitest for unit tests, Playwright for E2E tests
- **State Management**: Custom event-driven architecture or lightweight library (Zustand acceptable)

### Allowed Frameworks/Libraries
- **UI**: Vanilla JS + HTML/CSS or lightweight framework (Lit, Preact)
- **Audio**: Howler.js or Web Audio API
- **Math**: gl-matrix for vector/matrix operations
- **Utilities**: Lodash (tree-shakeable imports only)

### Performance Constraints
- **Bundle size**: < 5MB total (gzipped)
- **Initial load time**: < 3 seconds on 4G connection
- **Memory usage**: < 512MB RAM during gameplay
- **Network bandwidth**: < 100KB/s sustained for 100-player match
- **Asset optimization**: Textures compressed (WebP/Basis), models optimized (< 50k polygons per LOD0)

### Browser Support
- Chrome 100+, Firefox 100+, Safari 16+ (primary targets)
- WebGL 2.0 required
- WebAssembly support required for physics engine

## Development Workflow

### Code Review Process
- All code requires self-review before commit
- Performance profiling screenshots required for performance-critical PRs
- Breaking changes require migration guide
- No merge without passing all tests

### Quality Gates
1. **Pre-commit**: Linting (ESLint), formatting (Prettier)
2. **Pre-push**: Unit tests pass, build succeeds
3. **Pre-merge**: Integration tests pass, performance benchmarks green, code review approved
4. **Post-deploy**: Smoke tests in production, monitoring alerts configured

### Feature Development Cycle
1. Design system architecture (define interfaces and events)
2. Write tests for critical paths
3. Implement minimum viable version
4. Profile and optimize (meet performance budget)
5. Document API and usage
6. Integration testing with other systems
7. Code review and merge

### Performance Profiling Workflow
- Profile every feature with Chrome DevTools
- Generate flame graphs for CPU-heavy operations
- Memory snapshots before/after feature usage
- Network waterfall analysis for asset loading
- Report metrics: FPS, draw calls, memory usage, network latency

## Game-Specific Standards

### Building System
- Grid-based placement system (1m x 1m grid)
- Material types: Wood (100 HP), Stone (200 HP), Metal (300 HP)
- Build preview with collision detection
- Networked build replication < 100ms latency

### Combat System
- Hitscan weapons: Instant raycast hit detection
- Projectile weapons: Physics-based trajectories
- Server-side hit validation (client sends raycast, server confirms)
- Weapon stats configurable via JSON files

### Map & World
- Battle Royale map: 2km x 2km playable area
- Storm/zone system with configurable shrink timings
- Procedural or hand-crafted terrain (decision documented)
- Level streaming for performance (chunk-based loading)

### Player Systems
- 100 HP + 100 Shield
- Inventory: 5 weapon slots + consumables
- Movement: Run, sprint, crouch, jump (7m/s run, 10m/s sprint)
- Animation system with state machine

## Governance

### Constitution Authority
- This constitution supersedes all other development practices
- Violations must be documented and justified in commit messages
- Emergency exceptions allowed with immediate post-merge documentation

### Amendment Process
- Proposed amendments discussed in `/docs/rfcs/` (Request for Comments)
- Amendments require rationale and impact analysis
- Approved amendments update this document with version bump

### Compliance Verification
- Automated checks in CI/CD pipeline
- Manual review of performance profiles
- Quarterly architecture review meetings
- Use `/docs/guidance.md` for day-to-day development decisions not covered here

### Conflict Resolution
- Performance trumps features
- Security trumps performance
- User experience trumps developer convenience
- Simplicity trumps cleverness

**Version**: 1.0.0 | **Ratified**: 2025-11-15 | **Last Amended**: 2025-11-15
