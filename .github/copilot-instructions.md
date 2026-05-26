# Copilot Workspace Instructions

## Mandatory Development Checklist
Before opening a PR or committing:

- [ ] Lint/style check: `dotnet format --verify-no-changes`
- [ ] Build: `dotnet build SocOps/SocOps.csproj`
- [ ] Test: `dotnet test` (when test projects exist)

## Project Snapshot
Soc Ops is a Blazor WebAssembly (.NET 10) social bingo app. Players mark squares based on prompts and win by completing a line.

## Architecture Map
- `SocOps/Components`: UI components (`StartScreen`, `GameScreen`, board, modal, square)
- `SocOps/Services`: game state and bingo logic (`BingoGameService`, `BingoLogicService`)
- `SocOps/Models`: shared data models (`GameState`, `BingoSquareData`, `BingoLine`)
- `SocOps/Data`: prompt/question source (`Questions.cs`)
- `SocOps/wwwroot`: static assets and utility CSS

## Run Commands
- Run app: `dotnet run --project SocOps/SocOps.csproj`
- Build app: `dotnet build SocOps/SocOps.csproj`
- Run tests: `dotnet test`

## Coding Conventions
- Keep component logic lean; move reusable behavior into services.
- Use PascalCase for public C# members and meaningful names for events/state.
- Prefer small, focused methods and immutable data where practical.
- Avoid introducing dependencies unless they clearly simplify maintenance.

## Styling Guidance
- Reuse utility classes defined in `SocOps/wwwroot/css/app.css`.
- Follow `.github/instructions/css-utilities.instructions.md` for CSS patterns.
- For design-heavy requests, follow `.github/instructions/frontend-design.instructions.md`.

## State and UI Behavior
- `BingoGameService` is the primary state owner.
- Persisted state relies on local storage integration.
- UI components should subscribe/unsubscribe cleanly to state change events.
