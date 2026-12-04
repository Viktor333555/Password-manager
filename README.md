# Password manager

A command-line password vault in C#. Passwords are stored AES-encrypted in a "server" file; the key needed to
open it is derived from your master password **and** a secret key that lives in a separate "client" file, so
neither file alone is enough to read the vault.

![Creating a vault, storing and reading passwords](docs/demo.gif)

*Recorded from the program: create a vault, generate a password for `github`, store one for `email`,
list the entries, read one back, and look at the encrypted server file.*

## Commands

The master password is read from the console after each command.

| Command | What it does |
|---|---|
| `init <client> <server>` | Creates a new vault: a random secret key (saved in the client file, also printed) and an empty encrypted vault (server file) |
| `create <client> <server>` | Sets up a new client file for an existing vault (asks for master password + the printed secret key) — e.g. on a second computer |
| `get <client> <server>` | Lists the names of all stored entries |
| `get <client> <server> <name>` | Prints the password stored under `<name>` |
| `set <client> <server> <name>` | Stores a password under `<name>` (asks for it) |
| `set <client> <server> <name> <password>` | Stores the given password; use `-g` / `--generate` instead of a password to get a random 20-character one |
| `delete <client> <server> <name>` | Removes an entry |
| `secret <client>` | Prints the secret key from a client file |

## How it works

```
master password ─┐
                 ├─ PBKDF2 (Rfc2898, 10 000 rounds) ─► vault key ─► AES ─► server.json  { IV, Encrypted_vault }
secret key ──────┘   (secret key = salt)
(client.json)
```

* `init` makes a random AES key + IV. The key becomes the **secret key** (client file); the IV is stored in the server file.
* The **vault key** is derived from the master password, using the secret key as salt (`CreateVaultKey`).
* The vault itself is a dictionary `name → password`, serialised to JSON and encrypted with AES. Every `set`/`delete`
  decrypts it, changes it and encrypts it again.
* Code: `Program.cs` (command parsing), `init.cs` (all commands + crypto), `classes.cs` (`Vault`, `Serverfile`, `Clientfile`).

<!-- TODO: add what you learned / the course this was for -->

## Run it

Needs the [.NET 8 SDK](https://dotnet.microsoft.com/download) or newer.

```bash
dotnet run -- init client.json server.json
dotnet run -- set client.json server.json github -g
dotnet run -- get client.json server.json github
```

## Known limitations

* A school project, not for real passwords: the master password is typed in plain text (it shows on screen),
  and the same IV is reused every time the vault is saved.
* A wrong master password ends with an unhandled `CryptographicException` instead of a friendly message.
