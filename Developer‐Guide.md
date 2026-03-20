Welcome to the Developer Guide for RookReader. This page explains the architecture, development setup, and contribution workflows.

## Architecture Overview

RookReader uses Tauri, combining a high-performance Rust backend with a modern React (TypeScript) frontend. The system is designed with a clear separation of concerns, utilizing the Repository pattern on the backend and Redux Toolkit for global state management on the frontend.

```mermaid
graph TD
    subgraph Frontend["Frontend (React + Vite + TypeScript)"]
        UI[User Interface / Material UI Components]
        
        subgraph StateManagement [Redux Toolkit / State]
            Slices[Slices: Read, Bookshelf, View, etc.]
            Middlewares[Middlewares: Logger, ReadingState, etc.]
            Slices <--> Middlewares
        end

        ApiBind[Tauri API Bindings]
        Hooks[Custom Hooks]

        UI <--> Hooks
        UI <--> StateManagement
        Hooks <--> ApiBind
        StateManagement <--> ApiBind
    end

    subgraph Backend ["Backend (Rust)"]
        TauriCmd[Tauri Commands]
        
        subgraph CoreLogic [Core Application Logic]
            Repository[Repository Layer]
            Container[Container Parsers]
        end

        DB[(SQLite / sqlx)]
        FileSys[File System / OS]

        TauriCmd <--> CoreLogic
        Repository <--> DB
        Container <--> FileSys
    end

    ApiBind <-->|"IPC (Inter-Process Communication)"| TauriCmd
```

### Frontend Details

- **UI Components:** Built functionally using React and composed heavily of **Material UI (MUI)** components. We utilize MUI's `sx` prop and theming system (`src/hooks/useAppTheme.ts`) for responsive and consistent styling.
- **State Management:** Complex global states are managed via **Redux Toolkit** (`src/Store.ts`). The state is divided into specific slices (e.g., `ReadReducer`, `HistoryReducer`, `BookCollectionReducer`). Middlewares handle side-effects like saving reading states asynchronously. Component-specific UI state relies on standard React hooks (`useState`, `useReducer`).
- **Custom Hooks & Bindings:** Reusable logic and Tauri IPC calls are wrapped inside custom hooks (`src/hooks/`) and strongly-typed bindings (`src/bindings/`) to keep components clean.

### Backend Details

- **Tauri Commands:** The entry points for the frontend (`src-tauri/src/commands/`). Functions like `book_commands`, `container_commands`, and `bookshelf_commands` act as controllers.
- **Repository Pattern:** All database queries and schema logic are isolated in `src-tauri/src/database/` using the Repository pattern. This abstracts the `sqlx` SQLite queries away from the command logic.
- **Container Parsers:** File parsing logic (for ZIP, RAR, PDF, EPUB) is cleanly separated into `src-tauri/src/container/`. This layer interacts with the raw OS file system to extract images and text, then returns structured data to the commands.

### Key Technologies

- **Frontend:** React, TypeScript, Vite, Material UI (MUI), Redux Toolkit.
- **Backend:** Rust, Tauri (v2), SQLite (sqlx).

## Development Environment Setup

We highly recommend using DevContainers for a consistent development environment.

1. Clone the repository: `git clone https://github.com/Rookro/RookReader.git`
1. Open the folder in VS Code (or another DevContainer-compatible editor).
1. If using VS Code, when prompted, click **Reopen in Container** (requires the Dev Containers extension). This will automatically set up Rust, Node.js, and other dependencies.
1. Prepare the database and start the development server inside the container:

   ```bash
   npm install
   cd src-tauri
   cargo sqlx database setup
   cd ..
   npm run tauri dev
   ```

## Database Migrations & Setup

RookReader uses `sqlx` for compile-time checked SQLite queries. The `sqlx-cli` tool is required for managing migrations.

### Modifying the Database Schema

If you need to change the database schema (e.g., adding a new table or column):

1. **Create a new migration:** Use the `sqlx-cli` to generate the migration files. Run the following command inside the `src-tauri` directory:
   ```bash
   cargo sqlx migrate add -r <migration_name>
   ```
   This will create a new set of `.sql` files in the `src-tauri/migrations/` directory. `sqlx` applies these migrations in order.
1. **Apply migrations locally:** After writing your SQL schema changes in the generated files, apply them to your local database to test your changes:
   ```bash
   cargo sqlx migrate run
   ```
1. **Update sqlx query data:** Because the project uses `SQLX_OFFLINE=true` in its build pipeline (including CI/CD), you **must** update the cached query metadata whenever you modify database queries or the schema.
   
   Run the following command inside the `src-tauri` directory:
   ```bash
   cargo sqlx prepare
   ```
   This will update the `.sqlx` directory. Ensure you commit these changes along with your PR.

## How to Add a New Feature

When adding a feature that requires both frontend and backend changes, follow this workflow:

```mermaid
sequenceDiagram
    participant FE as Frontend (React/TS)
    participant Bind as TS Bindings (src/bindings)
    participant Core as Backend (Rust/Tauri)
    participant Repo as Repository (src/database)
    participant DB as Database (SQLite)

    Note over Core,DB: 1. Implement Rust Logic
    Core->>Repo: Call repository method
    Repo->>DB: Database query (sqlx)
    DB-->>Repo: Query result
    Repo-->>Core: Domain model / Result
    
    Note over Core: 2. Create Tauri Command
    Core-->>Core: #[tauri::command] my_command()
    
    Note over Bind: 3. Create TS Binding
    Bind-->>Core: invoke('my_command')
    
    Note over FE: 4. Use in React
    FE->>Bind: Call binding function
    Bind-->>FE: Return data
```

### Steps

1. **Rust Logic**: Add or update repository logic in `src-tauri/src/database/` (using the Repository pattern) or container logic in `src-tauri/src/container/`.
1. **Tauri Command**: Create a command in `src-tauri/src/commands/` that utilizes your repository. Register the command in `src-tauri/src/lib.rs`.
1. **TypeScript Binding**: Create a binding in `src/bindings/` (e.g., `MyCommand.ts`).
1. **React Integration**: Use the binding in a Redux Thunk or a custom hook within `src/hooks/`.

## Testing & QA

- **Frontend Linting**: `npm run lint`
- **Frontend Testing**: `npm run test:frontend`
- **Rust Linting**: `cargo clippy --manifest-path src-tauri/Cargo.toml`
- **Rust Testing**: `npm run test:backend`
- **E2E Testing**: `npm run test:e2e` (or `npm run test:e2e:win` on windows)

Always verify your code with `cargo clippy` and `npx tsc --noEmit` before submitting a PR.
