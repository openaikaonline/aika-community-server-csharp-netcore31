# AikaEmu - Aika Online server emulator (.NET Core 3.1)

Open-source **C# / .NET Core 3.1** emulator for the MMORPG **Aika Online**.
This archived copy includes the authentication, game and web servers, the SQL
schemas and a client-side server-list helper.

## Layout

| Path | Contents |
| --- | --- |
| `src/AikaEmu.AuthServer` | authentication / login server |
| `src/AikaEmu.GameServer` | game server (world, NPCs, items, skills) |
| `src/AikaEmu.WebServer` | ASP.NET account/web server |
| `sql/` | MySQL schemas (`aikaemu_auth`, `aikaemu_game`) |
| `client/` | client-side helper (`SL.bin`) |
| `AikaEmu.sln` | Visual Studio solution |
| `publish.sh`, `Publish_zip.sh`, `Start Servers.bat` | build and run helpers |

## Requirements

- .NET Core 3.1 SDK
- MySQL 5.7+ or MariaDB

## Quick start

1. Create the `aikaemu_auth` and `aikaemu_game` databases.
2. Run `sql/aikaemu_auth.sql` and `sql/aikaemu_game.sql`.
3. Insert a game server row and an account (see `README.upstream.md`).
4. Edit the `Config.json` of each server.
5. Start `WebServer`, `AuthServer` and `GameServer`.

## License

GNU General Public License v3.0 - see [LICENSE](LICENSE).
Based on the upstream [AikaEmu](https://github.com/lemestwo/AikaEmu)
project. The original README is preserved as `README.upstream.md`.
