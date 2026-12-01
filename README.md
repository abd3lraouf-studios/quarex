<p align="center">
    <img src="art/readme/banner.png" alt="QuaRex" width="100%">
</p>

<!-- BEGIN abd3lraouf-studios:hero -->
<h1 align="center">QuaRex — the drop-down terminal for coding agents on macOS, Windows and Linux</h1>

<p align="center">
    <strong>Press one key in any app and a terminal drops down, with your coding agents, every machine you use and sessions that never end.</strong><br>
    macOS 13+ · Windows 10+ · Linux · Free preview
</p>

<p align="center">
    <a href="https://github.com/abd3lraouf-studios/quarex/releases/latest"><strong>Download — macOS, Windows, Linux →</strong></a>
</p>

<p align="center">
    <a href="https://abd3lraouf.dev/projects/quarex/">abd3lraouf.dev/projects/quarex/</a>
</p>
<!-- END abd3lraouf-studios:hero -->

<p align="center"><strong>Quake + Rex = QuaRex</strong></p>

QuaRex is the terminal for working with coding agents across every
computer you own. Press one key in any app and it drops down from the top
of the screen, as **Quake**'s console did. Inside are spaces of tabs and
split panes that run on this computer, your other computers and your SSH
hosts, all side by side, as **Rex** keeps them. Quit it or update it and
nothing stops; after a crash or a reboot, every tab, split and agent
conversation comes back where you left it.

<p align="center">
    <img src="art/readme/screenshot-panes.png" alt="QuaRex with four panes: git history, a system monitor, tests and a dev server" width="100%">
</p>

## Why QuaRex

- **One key away.** F12 (or any key) drops a terminal over any app,
  full-screen ones too, on the screen you are looking at.
- **Built for coding agents.** Claude Code, Codex, Gemini CLI, OpenCode
  and Pi tell QuaRex when they work, wait or finish. You answer their
  permission prompts from a card over any app, a second model reviews
  Claude's plans before they reach you, and an MCP server gives an agent
  every terminal you have.
- **Every machine in one window.** One tab can hold a pane on your laptop,
  one on a Linux box and one on a Windows PC. SSH hosts connect on the
  local network at home and over Tailscale away from it, by themselves.
- **Nothing ends.** Shells and agents run in a session server, not in the
  window. Quitting, updating and even crashing bring everything back.
- **Arabic that reads right.** Right-to-left text, joined letters, harakat,
  and Claude Code's mixed Arabic and English replies, the way you would
  read them on paper. Few terminals get this right; QuaRex is built for it.
- **Scriptable to the core.** A `quarex` command line, a Lua config that
  reads Rex's, a Rex-compatible API and an MCP server drive everything the
  window does.
- **macOS, Windows and Linux.** The same app, keys and spaces on all three,
  on x64 and ARM64. Free while it is a preview, no account.

## One key, over any app

Press **F12** in any app and a QuaRex terminal drops from the top of the
screen, over full-screen apps too, on the screen the pointer is on. Press it
again, or click elsewhere, and it goes back up.

- Any key you like (F9 to F12, Ctrl+\`, Alt+\`, Ctrl+Space…), and on
  Windows F12 works with no change to the system.
- A height from 30% of the screen to all of it, set by dragging its bottom
  edge, kept per screen. A pin keeps it down while you switch apps.
- It drops on **the pane that needs you**, an agent waiting for an answer
  first, and can stay down while an agent works and go up once it's done.
- It opens in the folder of the File Explorer or code editor window you
  were in (VS Code, Cursor, Windsurf, VSCodium).
- It keeps a space of its own, so your windows stay as you arranged them,
  and panes or tabs move in and out of it with their programs running.
- **Open in QuaRex** and **Open in Quake Terminal** sit in the file
  manager's menu of every folder, on all three systems.

## Built for coding agents

QuaRex knows what your agents are doing, gets their questions to you
wherever you are, and lets them drive the terminal themselves.

**They tell you when they need you.** `quarex skill setup` finds Claude
Code, Codex, Gemini CLI, OpenCode and Pi and hooks them up, adding only its
own hooks and touching nothing else. Each agent then reports whether it is
working, waiting for a permission, asking a question or done. Tabs, pane
headers and the sidebar show it, ⌘J jumps to the pane that needs you, and
⇧⌘J lists everything waiting, across windows and machines.

**Answer from any app.** While QuaRex is in the background its notices are
cards over every app, full-screen ones too. A permission card has **Allow**
and **Deny**, so you approve an agent's command without leaving the app you
are in. A click on a card opens its pane.

**A second model reviews the plan.** `quarex pair` opens Claude Code on the
left and a review pane on the right. Claude sends each plan to the reviewer
(Codex by default, Claude, or any command you name), reads its findings,
fixes the plan, and cannot leave plan mode until the reviewer says `SHIP` to
that exact text. After coding, the change gets its own audit before Claude
says it's done. The review pane's badge shows the round and the verdict.

```sh
quarex skill setup        # once: the skill, the hooks and the review's permissions
quarex pair ~/code/app    # Claude on the left, the reviewer on the right
```

**Give your agent every terminal.** `quarex mcp` is a Model Context Protocol
server. With it an agent reads any pane, types into it, presses keys, waits
for output or a prompt, runs commands out of your way, splits, moves,
renames and closes panes, changes settings, and runs any of the app's
actions. It never ends its own pane unless told to, and treats what a
terminal prints as data, not instructions.

```sh
claude mcp add quarex -- quarex mcp    # Claude Code
quarex mcp config                      # the entry for any other agent
```

**Agents come back.** A pane that ran Claude Code, Codex or omp comes back
running it after a crash, a reboot or an update, on its own conversation,
with no click. On Windows, programs keep running through an update, Claude
Code mid-answer included.

**Work follows you.** *Teleport* moves a pane's work to another machine:
the Git work tree's commits, changes and untracked files, Claude Code's
conversation, and the scrollback. Claude Code picks up there with
`--resume`.

**And your phone knows.** The iPhone app shows when an agent is waiting
for you, with the terminals of every computer in your pocket.

## Every machine in one window

New Tab and Split open on the machine of the pane you're in, and the
machine chip in the title bar opens any other. One tab can hold panes of
several machines, each header naming its machine.

- **SSH by the best route.** An SSH host opens on the local network where
  it answers and over Tailscale where it doesn't, and connects again by
  itself when you leave home. Your `ssh` keeps your user, keys and known
  hosts.
- **Other computers running QuaRex.** Nearby computers show in Settings ›
  Machines. Connect asks the other computer, both screens show the same six
  digits, and Allow there opens it in a tab here. No address to copy.
- **Their panes work as yours.** A file printed in another machine's pane
  opens here (in Quick Look on a Mac). A `localhost:3000` link from a dev
  server there opens in your browser here, through a port QuaRex forwards.
  A browser pane split beside it shows that machine's localhost.
- **Teleport** a pane, with its Git work and Claude Code conversation, to a
  connected machine (above).
- **Name your machines.** Every computer and phone connected sees the name
  you give a machine, and a machine running an older QuaRex updates from
  its panel, sessions kept.
- **From the command line too.** `-S HOST` runs any `quarex` command against
  a saved host, and a `quarex` run inside another machine's pane splits and
  focuses panes in *your* window.

## Nothing ends when you quit

Shells run in a session server, a background process of QuaRex. Quit the
app and everything keeps running. Open it again and every space, tab, split
and program comes back as it was. Full-screen programs such as vim, htop and
lazygit come back exactly, because the server keeps each screen.

After a crash or a reboot, each pane comes back in its folder showing what
it showed before, dimmed above its new prompt, and agents resume their own
conversations. Updates install in the background, and your panes come
back through the restart.

## Arabic and right-to-left, done right

Most terminals scramble Arabic: letters come apart, sentences run
backwards, and a line that mixes Arabic with English or code turns into
noise. QuaRex lays out right-to-left text with the Unicode Bidirectional
Algorithm itself, and passes all 91,600 of Unicode's conformance tests.

- **Lines read from the right.** A line that starts in Arabic or Hebrew
  aligns to the right edge, its punctuation where it reads, and every
  right-to-left script Unicode knows works: Arabic, Hebrew, Persian, Urdu,
  Syriac, Thaana, N'Ko. Full-screen programs keep their own layout.
- **Joined letters, harakat in place,** in bold, italic, underlined and
  colored text too, drawn in Noto Sans Arabic UI on every system so words
  fit their cells.
- **Claude Code's Arabic replies read right.** A reply that mixes Arabic
  and English reads right to left, and English words stay whole: `.env`,
  `init()` and `useState` never turn into `env.` or `)(init`. Text a program
  writes reversed, as many do on Windows, shows the right way round, with
  no setting and no plugin.
- **Harakat keep their letters on Windows.** QuaRex runs Windows sessions
  in Microsoft's current console host, so «وَيَسِّرْ لِي أَمْرِي» stays whole.
- **Typing works as in Notepad.** The cursor stands where the next letter
  goes, the arrow keys move the way they point, and where Arabic and
  English meet the cursor follows your keyboard's language.
- **Copying gives what you see.** Copied Arabic comes out in reading order;
  table rows keep their cells, and dates and numbers don't turn around.
- **Find forgives.** Search finds Arabic with or without harakat, tatweel or
  hamza (الذاكرة finds الذّاكرة), and the command palette finds أحمد when
  you type احمد.
- **Programs can ask for more**, with the escape sequences of the terminal
  bidi recommendation and iTerm2: right-to-left lines, a line's direction,
  box mirroring.

## Spaces, tabs and splits

<p align="center">
    <img src="art/readme/screenshot-spaces.png" alt="QuaRex's spaces list, changing to another space" width="100%">
</p>

- **Spaces** are named sets of tabs, each with its own color; a window
  shows one, and closing it keeps its programs running.
- **Splits that move as one.** Every pane is a card naming its program and
  folder. Split, zoom, resize and swap; panes spring into place, and a
  single light follows your focus between them.
- **Folder groups.** Terminals opened in one folder gather under a bar with
  the folder's name, path and Git branch. Projects side by side take a
  faint wash of their own color.
- **Drag anything anywhere.** Move a pane or a tab, its program running, to
  another window, the quake terminal, or a window of its own on any screen.
- **Tabs your way.** Along the top, or in a sidebar on either side. Many
  tabs scroll and keep their icons; resting on a tab shows a card of its
  panes.
- **Admin tabs.** New Admin Tab opens a terminal as the machine's
  administrator: Windows asks in its own prompt, macOS and Linux ask for
  your password in the pane. Scripts and agents can't type into it.

## A terminal the way iTerm2 users expect

- **A right-click menu that knows what it's on**: open, reveal or copy a
  link or a file; search the web for a selection; convert hex and Unix
  times; Base64 encode and decode; send a selection to another pane; save
  it as a snippet; broadcast input to the tab.
- **Shell integration** for zsh, bash and PowerShell: copy a command or its
  output, run it again, jump between prompts.
- **Copy Mode** from the keyboard, **Copy with Styles** as HTML, and
  **annotations** pinned to text that follow it as output scrolls.
- **Focus follows the mouse**, find in scrollback, Command-click links and
  paths, and **Insert Path** to browse the pane's machine and type a path.
- Paste without invisible characters, to strip the zero-width spaces and
  direction marks a copied command can hide.

## More than terminals

- **Browser panes** beside your terminals, which open web pages and local
  files, and another machine's localhost.
- **Note panes** that render Markdown, kept with the layout.
- **Kitty graphics**, from local and remote programs alike.
- **A command palette** for every command and every pane.
- **Every Ghostty theme**, light and dark, Tint with Theme to color the
  whole window, six app icons, and JetBrains Mono with Nerd Font icons
  built in. QuaRex reads your Ghostty config too.
- **An infinite canvas** (experimental) that lays a tab's panes out as free
  boxes on an endless plane.

<p align="center">
    <img src="art/readme/screenshot-themes.png" alt="QuaRex Settings: choosing one of Ghostty's themes" width="80%">
</p>

## The command line

`quarex` is the same binary as the app, and it is on the `PATH` of every
terminal QuaRex opens. It drives sessions with or without a window open.
Panes are named the way Rex names them: `-s` a space, `-w` a tab in it,
`-b` a pane in that, each by its name, its place or its ID.

```sh
quarex ls                                   # every pane, with its name, space and tab
quarex split --down -- npm test             # a pane below this one, running the tests
quarex rename tests                         # name this pane
quarex send -w 2 --enter 'make build'       # type into your space's second tab
quarex wait -s tests --contains PASS --timeout 2m
quarex capture -s young-ridge -b logs       # what the pane "logs" shows, as text
quarex run -- go test ./...                 # run, print the screen, exit with its status
quarex focus left; quarex zoom --on         # move around and zoom
quarex move logs below editor               # rearrange panes
quarex -S office-mac ls                     # the same commands on another machine
quarex teleport build office-mac            # move a pane's work there
quarex settings set minimumContrast 4.5     # any setting, checked before it changes
quarex action run pane.split.right host=office-mac shell=zsh
quarex events                               # every layout change, as JSON lines
quarex completion zsh                       # completions for bash, zsh and fish
```

There is more: `quarex hosts` and `remote` manage your machines and who may
connect, `server` and `update` the session server, `skill`, `pair`,
`review` and `mcp` your agents, and `ui` drives the app itself, for tests.
Every command and flag: **[docs/cli.md](docs/cli.md)**.

## Lua, actions and Rex

- **A Lua config** (`~/.config/quarex/init.lua`) binds keys, key sequences
  and modes, and defines actions of your own. It reads a Rex `init.lua`
  as it is, with Rex's action names. See **[docs/lua.md](docs/lua.md)**.
- **`quarex do`** runs Lua scripts and actions against the running app, as
  `rex do` does.
- **Rex's own apps**, the iPhone app among them, connect to QuaRex as to a
  Rex server, and `quarex rex-import` brings a Rex server's sessions into
  QuaRex.
- **The MCP server's tools**: **[docs/mcp.md](docs/mcp.md)**.

## Install

Download the file for your system from the
**[latest release](https://github.com/abd3lraouf-studios/quarex/releases/latest)**,
or use the one-line installer.

| System | Runs on | File | Notes |
|---|---|---|---|
| **macOS** | macOS 13 or later, Apple silicon | `quarex-<version>-arm64.dmg` | Signed and notarized by Apple. Open the disk image and drag QuaRex to Applications. |
| **Windows** | Windows 10 (1809) or later, x64 or ARM64 | `quarex-setup-<version>-amd64.exe`, `-arm64.exe` | A setup wizard that asks where: for all users in `C:\Program Files\QuaRex` (with an administrator's prompt, as its updates then ask too), or for you alone in `%LOCALAPPDATA%\Programs\QuaRex`. Remove it in Settings › Apps. **Not code-signed yet**, so SmartScreen warns; see below. |
| **Linux** | x64 or ARM64 | `quarex_<version>_amd64.deb`, `_arm64.deb`, or `quarex-<version>-linux-<arch>.tar.gz` | The `.deb` for Debian and Ubuntu; the tarball installs for you alone, in `~/.local`, on any distribution. |

### One-line install

macOS or Linux:

```sh
curl -fsSL https://github.com/abd3lraouf-studios/quarex/releases/latest/download/install.sh | sh
```

On a Mac the script installs the newest version in `/Applications` (or
`~/Applications` when it cannot write there) after checking its signature.
On Linux it installs for your user only (the app in `~/.local`, the
`quarex` command in `~/.local/bin` and an entry in the applications menu)
with no root. `sh install.sh --uninstall` removes it and leaves your
settings in place.

Windows, in PowerShell:

```powershell
irm https://github.com/abd3lraouf-studios/quarex/releases/latest/download/install.ps1 | iex
```

The script picks the installer for your PC (x64 or ARM64), checks it
against the release's `SHA256SUMS` and installs it silently, for you
alone. An install of 0.1.5 or before, a Windows Installer package, is
replaced in its folder.

### "Windows protected your PC"

The Windows installer is not code-signed yet, so Microsoft Defender
SmartScreen stops it the first time. Choose **More info**, then
**Run anyway**. To check the file first, compare its SHA-256 with its line
in the release's `SHA256SUMS`:

```powershell
Get-FileHash .\quarex-setup-<version>-amd64.exe
```

### Checksums

Every release carries `SHA256SUMS`, the SHA-256 of every file in it:

```sh
shasum -a 256 -c SHA256SUMS --ignore-missing
```

## Updates and security

- **Signed updates.** QuaRex updates itself from this repository's
  releases, and installs only an update signed with an Ed25519 key that
  only the maintainer holds.
- **Quiet updates.** It checks every six hours and installs in the
  background, never restarting on its own. A **Restart to update** chip
  says what the version brings; your panes keep running through the
  restart. **Check for Updates…** checks now; on Linux, `quarex update`
  does it from a terminal.
- **Safe updates.** An update keeps the version it replaced. If a new
  version fails to start three times in a row, QuaRex goes back by itself;
  Settings › About rolls back by hand.
- **Remote access is off until you turn it on.** Only devices you approve
  get in, and you choose whether they see all your sessions or only their
  own. Addresses and keys are never logged.

What each version changed is in [CHANGELOG.md](CHANGELOG.md) and on its
[release](https://github.com/abd3lraouf-studios/quarex/releases). Installs
of 0.1.4 and earlier read their updates from a repository that is gone:
install the latest release over them, which keeps your settings.

## On iPhone and iPad

QuaRex for iPhone and iPad puts the terminals of your computers in your
pocket: a Ghostty terminal with a key bar made for touch, notifications
when an agent is waiting for you, search across your computers' windows,
split layouts on iPad, photos and files sent straight to the host, and
files and `localhost` links from a session that open in the app. Pair it by
scanning a QR code from Settings › Machines. It is in **testing on
TestFlight**, not on the App Store yet.

## Coming from GoRex

QuaRex keeps its state in `QuaRex` in your configuration directory
(`QUAREX_DIR` to choose another), and takes GoRex's settings, keys and
remote access from GoRex's the first time it runs. GoRex's names still
work: every `QUAREX_*` environment variable is read under its `GOREX_*`
name too, and the command is `quarex`, with `gorex` beside it in every
QuaRex terminal.

## Documentation

| | |
|---|---|
| **[Guide](docs/guide.md)** | Every feature, key, setting and remote-access option |
| **[Command line](docs/cli.md)** | Every `quarex` command and flag, and the agents' skill and hooks |
| **[MCP server](docs/mcp.md)** | The tools an agent gets, and how to add them |
| **[Lua](docs/lua.md)** | `init.lua`: keys, modes, actions and Rex's config |
| **[Changelog](CHANGELOG.md)** | What each version changed |

## Reporting issues

Bugs and ideas are welcome as [issues](https://github.com/abd3lraouf-studios/quarex/issues),
or through the studio's contact form at
[abd3lraouf.dev/#contact](https://abd3lraouf.dev/#contact). Report a security
problem privately, through the contact form or
[GitHub's private vulnerability reporting](https://github.com/abd3lraouf-studios/quarex/security/advisories/new),
not in a public issue.

QuaRex is closed source (see [License](#license)), so this repository takes
issues, not pull requests.

## Credits

QuaRex stands on the work of others:

- **[GoRex](https://github.com/si-mods/gorex)** (and
  [egoist/gorex](https://github.com/egoist/gorex) before it), by Undefined K,
  EGOIST and windzu, a Go replica of Rex: QuaRex began from GoRex 0.18.0,
  credited to its authors. GoRex has no license, so the parts of QuaRex that
  come from it remain its authors'.
- **Rex**, by Superlogical, whose spaces of tabs and panes across machines
  GoRex replicates: QuaRex reads a Rex `init.lua`, serves Rex's API to Rex's
  clients, and imports a Rex session.
- **Quake**, by id Software, whose drop-down console gave QuaRex its first
  half and its name.
- **[MyGo](https://github.com/egoist/mygo)**, by EGOIST, MIT License: the UI,
  the build and the updates.
- **[Ghostty](https://ghostty.org)**'s libghostty-vt, MIT License: the
  terminal emulation; its themes come from
  [iTerm2-Color-Schemes](https://github.com/mbadolato/iTerm2-Color-Schemes),
  MIT License.
- **[iTerm2](https://iterm2.com)**, whose menus, shell integration and word
  selection QuaRex follows.
- **[Font Awesome Pro](https://fontawesome.com)** icons, under the
  maintainer's commercial license.
- **[JetBrains Mono](https://www.jetbrains.com/lp/mono/)** (SIL Open Font
  License 1.1), **[Noto Sans Arabic UI](https://fonts.google.com/noto)** (SIL
  Open Font License 1.1), **[Symbols Nerd Font](https://www.nerdfonts.com)**
  (MIT; its icon sets' licenses with it) and
  **[Simple Icons](https://simpleicons.org)** brand marks (CC0 1.0).
- **rootshell**, which QuaRex drives through a `herdr` shim.

Each component's terms are in [NOTICE.md](NOTICE.md).

## License

QuaRex is **closed source**, and **free to download and use**. The apps on
the [releases](https://github.com/abd3lraouf-studios/quarex/releases) may be
installed, used and shared unmodified, free of charge ([LICENSE](LICENSE)).
The parts that come from GoRex remain their authors', and third-party
components keep their own licenses ([NOTICE.md](NOTICE.md)).

<!-- BEGIN abd3lraouf-studios:press -->
## Press & marketing assets

QuaRex is a drop-down terminal for macOS, Windows and Linux, built for coding agents. One key drops it over any app; it holds spaces of tabs and split panes across this machine and others, over SSH, Tailscale or a paired QuaRex; it tells you when Claude Code, Codex and other agents need you; and its sessions keep running after the window closes. Its Arabic reads right to left, as it does on paper.

**Naming.** Written "QuaRex" — one word, capital Q and capital R, from Quake and Rex. Never "Quarex", "QuaREX" or "Qua Rex". The command it installs is lowercase: `quarex`.

The press kit — icons, screen art, boilerplate, the fact sheet and a downloadable
archive — is at **[abd3lraouf.dev/press/quarex/](https://abd3lraouf.dev/press/quarex/)**.
<!-- END abd3lraouf-studios:press -->
