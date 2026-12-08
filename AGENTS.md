# TraceLens: agent instructions

Browser log investigation workspace with a C++17 engine built by CMake for the native CLI and WebAssembly. The UI uses TypeScript and Vite.

## Read first
- `README.md`, `docs/architecture.md`, `docs/log-format.md`, and `docs/verification.md`.

## Run and check
- Install Node dependencies with `npm ci`.
- Native build and tests: `npm run build:native` and `npm run test:native`.
- With Emscripten 4.0.15 installed and active, run `source ./.emsdk/emsdk_env.sh`, `npm run build:wasm`, and `npm run test:wasm`.
- Use `npm run dev` for local development and `npm run build` for the production build.
- For browser checks, run `npx playwright install chromium`, then `npm run test:e2e` after the build.

## Rules
- Keep parsing and analysis in the shared C++ engine. TypeScript owns presentation and interaction.
- Process user logs in a browser worker. Keep uploads and analytics out of the app.
- Ask the owner before deleting any file. Never force-remove (`rm -rf`, `git clean`, `git reset --hard`, `git branch -D`, `git push --force`).
- Commit, push, or deploy only when the owner asks. Stage files by name and avoid `git add -A`.
- Keep secrets, real hostnames, phone numbers, and customer data out of git.
- Report what changed, what was tested, and what was committed.
