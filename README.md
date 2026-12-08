# Steam Lobby Vencord Plugin

Custom Windows desktop Vencord plugin for sharing and joining Steam lobbies. Unofficial; Discord client modifications may violate its terms.

## Installation

Requires Git, Node.js and pnpm, and a Vencord source checkout. See https://docs.vencord.dev/installing/.

From PowerShell, in your Vencord source directory, run:

```powershell
 git clone https://github.com/YashDehariya/Steam-Lobby-Vencord-Plugin.git src/userplugins/LobbyLinkFinder
 pnpm.cmd build
 pnpm.cmd inject
```

For an existing plugin folder, back it up outside `src/userplugins` before cloning. Quit Discord completely before injection, then reopen and enable LobbyLinkFinder in Vencord settings.

## Usage

Enter your own 17-digit SteamID in plugin settings. Use `/sharelobby` with an optional message or manual link. Public Steam profile detection requires a visible joinable lobby. Shared URLs are fenced code blocks for copying in ordinary Discord. Click Join Steam Lobby to open Steam.

## Updating

Run `git -C src/userplugins/LobbyLinkFinder pull --ff-only` from Vencord, then `pnpm.cmd build` and restart Discord. Reinject if needed.

## Status

Experimental Windows desktop plugin; full build and runtime verification pending. No Discord token or bot required. Steam requests are on demand; HTTP 429 triggers a cooldown.

License: GPL-3.0-or-later (https://www.gnu.org/licenses/gpl-3.0.html).
