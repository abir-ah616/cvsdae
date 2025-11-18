# Overview

This is a Free Fire game bot/automation tool built in Python for the **Bangladesh (BD) OB51 server**. The application interacts with the Free Fire game servers using network sockets, handles encrypted communication via AES encryption, and processes Protocol Buffer messages for game data serialization. The bot can perform various automated tasks such as logging in, managing game sessions, sending invites, and interacting with game features.

The core functionality revolves around reverse-engineering game protocols, encrypting/decrypting network packets, and automating gameplay interactions through socket connections.

**Server Configuration**: This bot is configured exclusively for the Bangladesh (BD) server with no dual-server support.

# Recent Changes

**2025-11-13**: Command Management - Enabled /x and Disabled Unlisted Commands
- Added `/x [uid]` command to help menu under `/sm [uid]` section for spam join requests
- Disabled 5 unlisted commands to prevent any responses or processing: `/4`, `/info`, `/biccco`, `/ai`, `/start`
- Used existing `if False and` pattern matching other disabled commands (`/spam`, `/visit`, `/likes`)
- Commands are completely short-circuited and will not execute, send responses, or process requests
- Help menu properly displays all active commands with `/x` now visible to users
- Architect-reviewed and verified: disabled commands won't trigger any side effects

**2025-11-13**: Fixed Guild Chat Message Routing (GenResponsMsg Function)
- Corrected message routing from friend chat to guild/clan chat in GenResponsMsg function
- Fixed field 2.1 to use bot's actual UID (`self.id`) instead of hardcoded wrong UID (12947146032)
- Fixed field 2.2 to use clan_id (`self.clan_id` with fallback to `Enc_Id`) for proper channel targeting
- Fixed field 2.3 from `2` (friend chat) to `1` (guild chat) to route messages correctly
- Changes align with working implementations in oldversion (OB50) and ob51emotebot folders
- Bot now sends responses to guild chat instead of friend chat, maintaining full responsiveness
- Architect-reviewed and verified: bot will publish packets to clan chat with proper guild channel id

**2025-11-13**: Guild Chat Functionality Restored for OB51 BD Server
- Fixed critical guild chat bug preventing bot from responding in guild chat
- Implemented auto-extraction of clan_id (1005622508) and clan_key (Ie4qSXRvupLKGtzIwkrG3A) from login response
- Added joinclanchat() method to create and send guild join packet using extracted clan credentials
- Bot now connects to guild chat using whisper_ip/whisper_port from login response
- Successful guild chat integration confirmed: bot receives packets and processes commands
- All guild chat functionality fully operational on BD OB51 server

**2025-11-13**: GitHub Import Successfully Configured for Replit
- Installed all Python dependencies from `requirements.txt` (PyJWT, requests, protobuf, pycryptodome, aiogram, etc.)
- Created `.gitignore` file with standard Python exclusions
- Configured "Bot Server" workflow to run `python son.py` with console output
- Verified bot successfully connects to Free Fire BD game servers
- Watchdog script (`son.py`) functioning properly with auto-restart on connection drops
- Bot processing encrypted game packets and maintaining persistent connections
- All dependencies installed: PyJWT, requests, protobuf, protobuf-decoder, psutil, pycryptodome, urllib3, httpx, aiogram, gspread, google-auth, google-auth-oauthlib, google-auth-httplib2, pytz

**Previous Updates**:

**2025-11-13**: Updated bot commands to match oldversion (OB50) configuration
- Fixed `/status` command with proper null checks for IN ROOM status detection
- Disabled non-working commands (`/spam`, `/visit`, `/likes`) using conditional checks
- Updated `/help` command response to match oldversion format with MR OPPY credits
- Updated `/admin` command response with proper social media (Facebook: Hasanuzzaman Oppy, Instagram: @mroppy21, Discord: @x_forsaken)
- Maintained defensive error handling with try/except blocks for all commands
- Bot running successfully with all active commands functional

**2025-11-12**: Initial Replit environment setup
- Installed Python 3.11 and all required dependencies
- Fixed `son.py` to reference `app.py` instead of non-existent `bot.py`
- Created proper `.gitignore` for Python project
- Cleaned up duplicate dependencies in `requirements.txt`
- Configured workflow to run bot with console output
- Bot successfully running and processing game packets

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Network Communication Layer

**Problem**: Need to communicate with Free Fire game servers using custom binary protocols.

**Solution**: Socket-based TCP client (`client.py`) that establishes connections to game servers, sends authentication tokens, and maintains persistent connections for bidirectional communication.

**Architecture Details**:
- Custom `FF_CLIENT` class handles socket lifecycle (connect, send, receive)
- Threading used for asynchronous message reception
- Hexadecimal token-based authentication
- Raw binary packet transmission over TCP

**Pros**: Direct low-level control over network communication; efficient binary protocol handling.

**Cons**: Requires manual protocol implementation; brittle to server-side changes.

## Encryption & Security

**Problem**: Game packets are encrypted and need secure transmission.

**Solution**: AES-CBC encryption with hardcoded 16-byte keys and IVs for packet encryption/decryption.

**Architecture Details**:
- AES-CBC mode with PKCS7 padding (`pycryptodome` library)
- Hardcoded encryption keys stored in `secret.py` and embedded in utility functions
- Separate encryption functions for API calls vs game packets (`utils.py`, `important_zitado.py`)
- Key: `Yg&tc%DEuh6%Zc^8`, IV: `6oyZDr22E3ychjM%`

**Alternatives Considered**: Dynamic key exchange was not implemented, likely due to reverse-engineering constraints.

**Pros**: Standard cryptographic algorithms; relatively simple implementation.

**Cons**: Hardcoded credentials pose security risks; no key rotation mechanism.

## Protocol Buffer Message Handling

**Problem**: Game uses Protocol Buffers for structured data serialization.

**Solution**: Generated Python Protocol Buffer files (`*_pb2.py`) from `.proto` definitions, with custom parsers for unknown message structures.

**Architecture Details**:
- 20+ Protocol Buffer message definitions covering login, game data, inventory, clans, etc.
- `protobuf-decoder` library for parsing unknown/undocumented message formats
- Custom `parse_results()` function recursively parses nested protobuf structures into JSON
- Message types include: MajorLoginRes, GameData, PlayerInfo, Inventory, Clan data

**Pros**: Type-safe message handling; efficient binary serialization; supports complex nested structures.

**Cons**: Requires maintaining generated files; schema changes break compatibility.

## Authentication & Session Management

**Problem**: Need to authenticate users and maintain game sessions.

**Solution**: JWT-based authentication with custom token generation and account credential storage.

**Architecture Details**:
- JWT tokens generated and validated using `PyJWT` library
- Account credentials stored in `bot.txt` as JSON (format: `{uid: token}`)
- Login flow uses `MajorLoginRes` protobuf message containing JWT, encryption keys, and timestamps
- `utils.py` contains `parse_my_message()` for extracting auth tokens from login responses

**Pros**: Industry-standard JWT format; stateless authentication.

**Cons**: Credentials stored in plaintext file; no secure credential management.

## Bot Automation Framework

**Problem**: Need to automate repetitive game tasks and maintain persistent bot operation.

**Solution**: Multi-threaded bot controller with watchdog process for auto-restart and DNS management.

**Architecture Details**:
- Main bot logic in `app.py` with global state variables (`tempid`, `sent_inv`, `start_par`)
- Watchdog script (`son.py`) monitors bot processes and auto-restarts on crashes
- DNS configuration management for network reliability (sets to 8.8.8.8)
- Logging framework writes to both `bot_activity.log` and stdout
- Threading for concurrent operations

**Pros**: Self-healing architecture; comprehensive logging; handles network failures.

**Cons**: Global state makes code harder to test; watchdog adds deployment complexity.

## Data Processing Pipeline

**Problem**: Need to convert between hex strings, binary data, protobuf messages, and JSON.

**Solution**: Utility functions chain together conversions with intermediate format transformations.

**Architecture Details**:
- `important_zitado.py` provides hex→protobuf→JSON conversion pipeline
- `zitado_get_proto()` parses arbitrary hex data into JSON structures
- Varint encoding functions for protocol buffer wire format
- `dec_to_hex()` converts decimal to padded hex strings
- `encrypt_packet()` chains hex→binary→encrypted→hex transformations

**Pros**: Modular conversion functions; handles various data formats; reusable utilities.

**Cons**: Multiple conversion steps add overhead; error handling could be more robust.

# External Dependencies

## Third-Party Libraries

- **PyJWT**: JWT token generation and validation for authentication
- **pycryptodome**: AES encryption/decryption for secure packet transmission
- **protobuf**: Protocol Buffer message serialization/deserialization
- **protobuf-decoder**: Dynamic parsing of unknown protobuf message structures
- **requests/httpx**: HTTP client for API calls (though not heavily used in current code)
- **psutil**: System process monitoring for watchdog functionality
- **urllib3**: HTTP connection pooling and management

## Game Server Infrastructure

- **Free Fire Bangladesh (BD) Game Servers**: Primary backend servers that the bot connects to
  - Server URLs:
    - Login: `clientbp.common.ggbluefox.com`
    - Major Login: `loginbp.ggblueshark.com`
  - Custom TCP-based binary protocol
  - Protocol Buffer message format with region code "BD"
  - AES-encrypted packet layer
  - JWT-based authentication
  - API Endpoints:
    - Likes: `lkeprj1.vercel.app/like?uid={uid}&server=bd`
    - Player Info: `info-murex.vercel.app/{uid}`
    - Visits: `visit-jet.vercel.app/visit/{uid}`

## Deployment Platform

- **Replit**: Deployed on Replit for persistent long-running bot processes (setup completed on 2025-11-12)
  - Python 3.11 environment with all dependencies installed
  - Workflow configured to run `python app.py` continuously
  - Console-based output for monitoring bot activity
  - Auto-restart mechanism for handling failures (via `son.py` watchdog script)
  - Clean dependency management with deduplicated `requirements.txt`
  - Standard Python `.gitignore` file created for proper version control

## Development Tools

- **Google Protocol Buffers Compiler**: Generates Python code from `.proto` definitions (though .proto source files not included in repository)