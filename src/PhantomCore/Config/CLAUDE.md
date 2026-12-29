# Config and Database

## Config/

`ConfigManager` is the live store. Values resolve by layer, highest last:
Default, System, Enterprise, Policy, User, Session, Override. Change subscriptions give hot reload.
Persistence is `Database/ConfigurationDB` (SQLite).

`ProfileManager` is used by the scan engine and Home. `ProductTier` defines feature flags per edition.
`SettingsManager` and `PolicyManager` have no caller found.

Home's keys are declared in `src/Products/Community/PhantomHome/Config/`. Read its CLAUDE.md before
assuming that a key does something; many have no consumer.

## Database/ (`src/PhantomCore/Database`)

`DatabaseManager` wraps SQLite with pooling (SQLiteCpp). On top: `ConfigurationDB`, `LogDB`, `QuarantineDB`.
Bind parameters; `Utils/DatabaseUtils.hpp` has the escaping helpers for the rest.
Default paths are under `C:\ProgramData\ShadowStrike`.
