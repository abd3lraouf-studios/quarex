# Changelog

QuaRex's releases. QuaRex began from GoRex 0.18.0, whose changelog is in
GoRex's repository (si-mods/gorex).

## 0.6.34

* On Windows, Run Pane as Administrator keeps your coding agent. Claude Code, Codex and omp come back by themselves in the administrator's pane, in the same conversation and with the options they ran with, and again when you choose Run Pane as Standard User. The agent closes and reopens, so a task under way stops. An agent that ran without asking for permission comes back that way, with the administrator's rights. Any other program is offered with Run Again. On macOS and Linux the administrator is another user, root, without your sign-in or conversations, so there the pane still starts a shell only.
* A pane that starts its shell again stays in its folder's group, and Run Pane as Standard User is in the Shell menu too.

## 0.6.33

* On Ubuntu's GNOME the quake terminal drops from the top of the screen and slides in, and slides out again. It opened wherever the desktop had put its window, without sliding. On Wayland the terminal now shows in a transparent window that fills the screen's work area, so a click below it reaches the window under it; on X11 it is a dock's kind of window, so it can start above the screen. WSL is as before.
* On Sway, and other Wayland desktops that let a panel sit above the windows, the quake terminal shows again. It stayed out of sight above the screen.

## 0.6.32

* Open a picture and the others of its folder come with it, in a strip along the bottom with the one shown marked. Left and Right, or the arrows at the picture's sides, go from one to the next. `G` shows them all as a grid.
* Pictures turn (`R`), mirror (`H`), copy to the clipboard (Ctrl+C) and play as a slideshow (Space). None of it changes the file.
* A file opened from a terminal sits inside the same folder outline as that terminal, goes with it when you `cd`, and is back there when QuaRex opens again. A terminal in another folder opens its files in a pane of its own.
* The list of open files works as the tab sidebar does: press a file to show it, drag it to another place or to another file pane. A dot marks a file that changed while another showed. Open File… at the end of the list adds more, Move to New Split gives a file its own pane, and Alt+Page Down and Alt+Page Up go along the list.
* The keyboard works in a file as soon as it opens. Its keys did nothing until you clicked in it.

## 0.6.31

* Ctrl-click (Command-click on macOS) a 3D model, a picture, a PDF or a Markdown file and it opens inside QuaRex, in a pane to the right of the terminal. 3D models turn, zoom and play their animations; glTF, OBJ, STL, PLY, FBX, USD and more open.
* The pane keeps the files you open in a list down its side that looks and works like the tab sidebar: click to switch, close with the cross or a middle click, drag its edge to resize it. Your files are there when QuaRex opens again, and each one updates as a program writes it.
* PDFs have selectable text, find (Ctrl+F), page numbers, links and passwords.
* A file flies from its link to its place in the pane, so you see where it went. It follows your animation style, and stays still with Reduce Motion or Animation off.
* Small windows work properly. The tabs used to vanish from the title bar of a narrow window with several open: the active tab now keeps its name and stays in view while the others shrink to their icons. Pane headers show the buttons that fit instead of squeezing out the title.

## 0.6.30

* Turn a tab you already have into an administrator's terminal, without opening a new one: Run Pane as Administrator, in the pane's menu (Pane), the Shell menu and the command palette, starts its shell again as the administrator in the same pane, tab and folder, with what it showed kept above the new prompt. Windows asks in its own prompt; macOS and Linux ask for your password in the pane. Choose it again, or Run Pane as Standard User, to bring the pane back to you. A program running in the pane ends, as no running program can change whom it runs as.
* A pane running as the administrator knows its folder: a split, a new tab beside it and Run Pane as Standard User start where it is, and `quarex ls` shows it. Its shell tells QuaRex at each prompt, as zsh, bash and PowerShell now do; a Command Prompt (cmd.exe) as administrator still has none.
* On macOS and Linux, a shell as root has QuaRex's shell integration too: Copy Command, Copy Output and Previous and Next Prompt work there as in your own shells.

## 0.6.29

* A link or a file you Ctrl-click in the quake terminal opens in front of it. With the quake terminal set to go up as you switch apps, the window it opened stayed behind it while it went up; now that window comes forward first, and the quake terminal goes up behind it.
* The first time the quake terminal goes up on its own, it shows a tip under its pin the next time it drops: pin it, and it stays down when you switch apps. It shows once.
* A link Claude Code breaks over two lines is one link: Ctrl-click either line to open the whole URL, and the underline follows it on both lines, without the indent between them. URLs and paths other programs break the same way join too.
* Relative paths an agent prints, such as factory/montage/walk.glb, open even when they are not in the pane's folder: QuaRex looks for them under the folders the pane named in its recent output.

## 0.6.28

* Twelve programming fonts come with QuaRex: Cascadia Code, Commit Mono, Fira Code, Geist Mono, Hack, IBM Plex Mono, Maple Mono, Monaspace Neon, OpenMono, Paper Mono, Source Code Pro and Victor Mono, each under its own open license. Pick one without installing anything.
* Settings has a Font page. Each font is a card drawn in that font on your terminal's colors. Point at a card to preview it beside the list in a terminal with code, bold and italic, box drawing and Arabic, its letters and its ligatures. Type your own sample text to see it in every font, and click a card to switch every pane at once.
* The pane you point at takes the light as a ripple on water, bending its own text as the waves cross it. A pane a split opens ripples out of the new divider. Running the pointer along a divider no longer restarts the ripple again and again, which made moving between panes stutter.
* The cursor glides to where it moves and glows as it lands, and typed letters settle into place.
* A pane alone in its folder has one bar: the folder's label sits in the pane's own header instead of a second strip above it. Folder bars wear their folder's color.
* Menus grow out of where they open. The terminal's menu is shorter: what you use every day stays at the top, the rest is under Pane and Terminal.
* Lists fade under the bars above and below them instead of being cut off, pane glass is clearer, and the buttons of a row share one piece of glass.
* When another window or the quarex command changes a tab at the same moment as you, QuaRex says so plainly and shows the tab's latest layout.
* On Windows, closing PowerShell no longer shows an "Unknown Hard Error" message.

## 0.6.27

* QuaRex no longer slows down or grows to gigabytes of memory when left running. With two folders' outlines on a large window, the outlines filled the graphics card's mask space, so every frame was drawn on the processor, and each of those drawings kept a full-window image: one window reached 9 GB after an hour and a half. Outlines now draw on the graphics card, and drawing that still falls back to the processor keeps only the area it covers.
* Streaming output, such as an agent rewriting its status lines in Arabic and English, costs about a third of the processor time it did. Output repaints only its pane instead of rebuilding the whole window, and a frame of changed rows allocates a tenth of the memory.
* On Windows, a console a session used ends with it, even when its host is stopped abruptly. It used to stay running with nothing attached.
* QuaRex's log records frame times, slow frames and graphics memory each minute, beside memory and CPU, to make a slowdown traceable.
* Reopen the last closed tab with Shift-Command-T (Alt+Shift+T on Windows and Linux). Press it again for earlier tabs.
* All spaces show together in a popover.
* Add Machine is organized around nearby machines, SSH and private addresses, and checks a machine's SSH identity before saving it.

## 0.6.26

* Start Claude Code, Codex or OpenCode in a QuaRex pane on this machine or a saved machine. With `quarex agent` you can send work, queue a follow-up, wait for a particular reply, interrupt a turn or resume the conversation. Agents can use the same commands to delegate work to one another. You need the provider's signed-in CLI. QuaRex supplies the integration.
* Follow work across machines in the Activity sidebar. See which panes need your attention and open one to take over. Trust and permission decisions stay with you.
* Scripts can launch a command, keep the pane after it exits, collect its exit status, type into it and read its screen and scrollback as text, HTML or terminal output. Follow ordered events live or continue from a saved cursor. Agent commands are also available in Lua, MCP and the QuaRex API.
* Move a pane or a whole window into Quake and bring panes back out with the return button. The machine panel fades as a unit, and folder outlines animate when a space shows several folders.
* Notifications show a countdown ring and respond as you press them. The first-launch animation carries the QuaRex mark into the welcome screen.
* On Linux, driving a pane from the CLI now uses the terminal's paste shortcut.

## 0.6.25

* Claude Code fills its pane again. Two panes showing one session took each other's sizes, so Claude Code drew at a narrower pane's width, or in the top half of a taller pane, as if it had a minimum size. A session now takes the size of the pane you are looking at, and coming back to this machine from another takes back the sizes of the sessions you see.
* `QuaRex --version` and `-v` print the version. Run from a QuaRex pane, they used to start a second, invisible QuaRex beside yours, which fought your panes for every session's size. QuaRex now runs once, also when started from one of its own panes.
* Buttons, chips, switches and popups move like Liquid Glass: they swell under the pointer, give when pressed and light where you press. Close Space is a slide to confirm.

## 0.6.24

* The focus is one light, now in your space's color. Moving between panes, whether by the pointer, a click or a key, sends it from one cursor to the other as a glowing bead with a white-hot core and a trail of sparks, the way a split does. It lands with a ripple from the cursor. With a gray cursor (Monokai Pro) the light was gray.
* Going from one QuaRex window to another, the light leaves through the edge facing the other window and comes into that window through its facing edge, with a flash at each edge. A window that loses the keyboard no longer flashes white as it goes behind.
* On dark themes the panes you are not on dim enough to tell them from the one you are on.
* Drag a pane onto the tabs: the tab under it lights in your space's color and fills over half a second, then opens. The + button turns into a New Tab slot that makes the pane a tab of its own, and holding the pane on the ‹ › buttons scrolls to tabs out of sight. Holding a pane still on a tab now opens it.
* The quake window, unpinned, goes up when you click outside it, even after a click on a panel such as Spotlight or Raycast.
* The tab bar: switching machines or spaces swaps the tabs at once with a single highlight, the machine chip keeps its width as names change, the active tab's highlight moves with the tab and fades at the scrolling strip's ends, and a tab clicked at the cut end glides fully into view.
* Claude Code's full-screen conversation reads Arabic from the right, and a list item's bold label sits next to its mark.
* Windows and Linux: Alt+W closes the pane, beside Alt+D that splits it. Ctrl+Shift+W, which both Close Pane and Close Tab claimed, closes the tab.

## 0.6.23

* Claude Code's Arabic answers read from the right as a whole. A paragraph that starts with an English word («React بيستخدم useState…», «- Tooling: الـ cargo ممتاز…») now shows from the right on macOS and Linux too, as on Windows, so a list's items no longer jump between the left and the right edge. A term in quotes («قصدك "state management"») no longer keeps its paragraph on the left.
* Markdown tables with Arabic keep their columns: a row that starts with an Arabic cell no longer shows its cells swapped.
* Windows: a line of Claude Code's with English at its left and Arabic at its right («موجود، و async و الـ traits») shows and copies in its order, no longer scrambled.
* Selecting, clicking and the cursor land on the right letter in Arabic words with a shadda («تحسّنوا»).
* For tests and bug reports: `quarex ui lint` names the rows a terminal drew wrong (glued words, letters over each other or out of order), `quarex ui record -o FILE` saves what a pane's program writes, resizes included, and `quarex ui feed --file FILE` plays it back in a test app.

## 0.6.22

* English words and numbers inside an Arabic line keep their spaces. Claude Code's mixed answers no longer read «learningcurve», «June2026» or «الـ2024edition», however often the line is drawn again (a resize, a split, a bold heading beside it).

## 0.6.21

* Claude Code's Arabic reads right in more of its lines. A line that starts with an emoji and English («🚀 React 19 جه بـ 3 حاجات») now shows from the right like the lines around it; a sign stays with its number («#42», «$5», «40%», not «42#» or «%40»); a number keeps its unit («خلص في 12s», no longer «12» on one side and «s» on the other); and a quote's Arabic, after its bar, keeps an English word whole («.env.local»).
* English words inside an Arabic sentence are set with narrow spaces, as the Arabic is: «Server Actions» and «Next.js 15» no longer read as if spaced twice.
* `quarex test stop --clean` on Windows waits for the session's host to let go of its files instead of failing with «Access is denied».

## 0.6.20

* Claude Code's Arabic replies read right to left when mixed with English. A line that starts with an English word («React بيستخدم useState عشان يحفظ الحالة.») or a bold one («**ai-security** واقف عند…») now shows from the right like the lines around it, and English words keep their punctuation: `.env`, `init()` and `broll:pick` no longer show as `env.` or `)(init`. No plugin needed; a plugin that adds bidi marks shows `�` in Claude Code, which replaces those marks before writing.
* Windows: Claude Code started from MSYS2's bash or Git Bash is recognized as Claude Code, not bash, so its Arabic no longer shows reversed letter by letter, and the pane shows the right program.
* Windows: notification cards show alone, without a rounded box and rim around them.

## 0.6.19

* A terminal's text size chip opens a menu: the size in points, the zooms from 75% to 300% with yours checked, then Bigger, Smaller and Actual Size with their keys.

## 0.6.18

* Splitting moves as one motion. The panes beside a split make room as the new one opens, all landing with the light in about 200 ms; none slides under another, and a pane split into a folder group slides down under the group's bar instead of jumping.
* Switching tabs keeps every pane and folder group where it belongs from the first frame. On Windows the group's frame no longer shows 40 px off, or over the title bar's top left as a split moves a pane.
* The cursor's light is seen to fly: it leaves from rest and lands softly, even at 60 frames a second, and the pane it leaves no longer flashes a white outline.
* A tab's card comes out of its tab as Liquid Glass: it swells out from under the tab, joined to it, pulls away and hangs just below, and slides back in as it goes. It no longer sits over the tab.
* Many tabs keep their icon, the start of their name and their close button. Past that the tab bar scrolls: a slider under the tabs, a swipe or your mouse wheel, and ‹ › buttons that show the next page; tabs fade at the ends where more continue, and the active one always comes into view.
* The spaces indicator in the title bar is its icon alone; its name shows on hover.
* Name your machines. Each machine has a display name every connected computer and phone shows; rename one from its panel or Settings › Machines, where every machine is now one row with its state and actions.
* The quake terminal hides as soon as another window takes the keyboard, Settings included.
* Windows: a port of an ssh pane's machine is forwarded by the pane's own ssh, and a lost connection says so plainly.

## 0.6.17

* A review round runs in any shell. QuaRex starts the round in the review pane by QuaRex's own path, quoted for the pane's shell, so it works in an MSYS2 bash (whose login drops QuaRex from PATH) as in cmd, PowerShell, Git Bash and the shells of macOS and Linux, and Ctrl-C in a cmd review pane no longer asks "Terminate batch job?". A review pane showing a full-screen program, as vim or less, is refused rather than typed into.
* Windows: cmd panes show their own prompt again when QuaRex was started from a shell that exports one of its own (as zsh's powerlevel10k does); a prompt you set for cmd in Windows' environment settings still applies.
* Windows: with MSYS2's git first on PATH (a QuaRex started from MSYS2's zsh or bash), teleporting a pane works again, a review reads the right repository folder, and a pane in a linked worktree shows its branch.

## 0.6.16

* A second model reviews Claude Code's plan before it reaches you. `quarex pair ~/code/app` opens a space with Claude on the left and a review pane on the right; Claude sends each plan to the reviewer (Codex by default, Claude, or any command), reads its findings, fixes the plan, and can't leave plan mode until the reviewer says SHIP to that exact text. After coding, the change gets its own audit before Claude says it's done. The review pane's badge shows the round and the verdict. `quarex review` drives it from the command line, and the MCP tools from an agent (docs: review.md).
* Name any pane the way Rex does. `-s` picks a space, `-w` a tab in it and `-b` a pane in that, each by its ID, its name in any case, its place, or the end of its ID; `-w 2` is your space's second tab. A name that fits two panes lists them and changes nothing. New commands: `quarex focus`, `zoom`, `swap`, `move`, and `block ls`, `inspect`, `focus`, `rename`, `close`. `quarex ls` shows each pane's name, space and tab, with short IDs; a script that read IDs with `ls --short` uses `-q` now.
* `quarex settings` reads and changes every setting from the command line, checked before anything changes, and the MCP server can too. An edit made to settings.json from outside is no longer overwritten by the app.
* Open a terminal as the machine's administrator: New Admin Tab in the Shell menu and the palette, Run as Administrator on a profile, or `--admin` on `quarex new` and `split`. Windows asks in its own prompt; macOS and Linux ask for your password in the pane.
* Focus moves as one light. The cursor, a bead flying between splits, the seam a split cuts and the ring round the focused card are one light that lands in one beat, quicker than before. A close folds into its seam, a pane that needs you holds an ember on its rim, and closing a split shares its room evenly among the panes beside it.
* Typing on macOS no longer waits for each key to go up: letters show as you press them again, about 8 ms instead of up to a second.
* A new split shows in the next frame, about 11 ms after you make it, and the layout saves faster.
* Windows: a new pane no longer opens with its first lines scrolled out of sight or a blank screen; its terminal now lays out the session's first screen at the size it was drawn. A Git Bash pane reads as at its prompt when it is, so commands that wait for a shell to be ready (a review round, `quarex wait --idle`) no longer take it for busy. Ctrl-C in a review pane ends its round cleanly.

## 0.6.15

* Your other computers, in one place. Settings › Machines holds what Remote Access and Machines held: Your machines, Nearby, Let others connect, and an Advanced row for the rest. Nearby lists the computers on your network with QuaRex as soon as the page opens, and those that answer SSH (a Mac with Remote Login on, a Linux with Avahi).
* Connect to a nearby computer in one click. Connect asks it, and it shows "your computer wants to connect" with six digits that your screen shows too: Allow there, when they match, and the computer opens in a tab here. No pairing window to open first, no code to type. A computer that no longer lets yours in shows Pair Again while it is nearby. One reached over SSH without QuaRex offers Install QuaRex There, which runs its installer in an SSH terminal.
* Another computer's panes work as yours. A browser pane split beside one of its panes shows its localhost (localhost:3000 opens its port 3000), and its machine panel lists its forwarded ports with Open and Stop. Its paths and links open on it too (Open on, Show in Folder on), and a pane teleports from it to this computer or to another. `quarex split`, `rename` and the rest, run in one of its panes, act on that pane in your window, so an agent there splits its own pane.
* Settings › Server shows any of your computers: its uptime, memory, terminals and clients. Each computer has its own default shell, Settings › Integrations sets up the coding agents of any of them, and the quake terminal can open its terminals on one. A computer's spaces show as spaces of yours, named for it. Add Machine… lists the hosts your SSH knows.
* Split and New Tab open a terminal at once; the picker that asked first is gone. Tabs show their whole title, a tab rested on shows a card of its panes, and a pane's buttons show under the pointer. Notifications look like macOS 26's banners, and a click on one opens its pane again.
* Shift+Enter types a new line in zsh and bash, and Enter, Escape or Tab with a modifier, or after a program crashed, type nothing stray. A program scrolling a log redraws only its new line.
* With the quake terminal on, opening QuaRex no longer opens a window: it waits in the menu bar (the tray on Windows and Linux), and says so the first time. Your windows come back from the Dock icon, the tray icon, or by opening QuaRex again. Settings › General › At launch picks what opening it shows: a window, nothing, or the quake terminal; At login, which replaces Open a window at login, picks the same for a start at login. The first launch on a new machine still opens its window.

## 0.6.14

* Arabic with harakat keeps every letter in Claude Code on Windows. Windows' own console counted each haraka as a column of its own, so Claude Code's cursor moves overwrote letters and spaces before QuaRex ever saw them: «وَيَسِّرْ لِي أَمْرِي» showed as «يرِمْيلِرْسِّيand». QuaRex now runs its Windows sessions in Microsoft's current console host (ConPTY, the one Windows Terminal ships), which counts text as QuaRex does and passes a program's output through as written. Tabs opened before the update keep the old console until you open them again.
* Typing Arabic behaves as it does in Notepad. The cursor stands after the last character you typed, a full stop, a comma or a space included, where it stopped before them. In Claude Code's prompt a space typed after an English word no longer turns the line around and throws the cursor into its middle. Left and Right move one character at a press in reading order, swapped in a right-to-left line, instead of sending Claude Code several presses for one, which it drew one by one. The prompt's ❯ no longer flips to ❮ beside Arabic.
* Arabic words stand their font's own space apart, as in Notepad: each space took a whole cell, about two letters wide, which read as extra spaces in pasted or dictated Arabic.
* In the app's text fields on Windows (tab names, the command palette, find), the arrows move one character at a press in reading order and the caret stands where your keyboard's language types next, as in Notepad.

## 0.6.13

* Lines of output that start in Arabic or Hebrew show from the right by default (Settings › Terminal › Right-to-left lines), their punctuation where it reads; full-screen programs such as vim, less and htop keep their layout unless they ask for it. A shell's prompt stays on the left when a command starts in Arabic, and Arabic typed at the prompt no longer turns round mid-word.
* Claude Code's Arabic on Windows shows as Claude Code writes it, a reply of one word too: QuaRex knows when a pane runs Claude Code on a Windows machine and no longer guesses each row's order from its letters. A code line with Arabic in it stays as written, and tables of many numbers redraw faster.
* Copying Arabic gives the text each row shows: a row copies by the settings and the program it was written under, and Claude Code's output copies right on more lines (over 10,543 real lines, wrong copies fell from 645 to 382), and its dates and numbers no longer turn around (2026-10-14 copied as 14-10-2026). A table row copied alone, or one with an emoji such as ✅, keeps its cells in order, and a selection or search match that ends on an emoji covers all of it.
* The cursor in mixed Arabic and English: Left and Right move it the way they point, and it stands where the next letter goes (in Claude Code's prompt it jumped with every space typed after an Arabic word). Where Arabic and English meet it follows your keyboard's language, which Windows and macOS tell QuaRex (elsewhere the last letter typed decides), and a bar cursor beside Arabic shows a small flag on the side typing goes. An emoji inside Arabic no longer makes the arrows skip a letter.
* Long lines: a wrapped line keeps one direction and one order across its rows, also once its first row scrolls away; an Arabic word cut by the wrap stays joined; a window that attaches to a session keeps long lines wrapped, where they came back as separate rows; and no row flashes its old direction while you scroll. A heading's `##` before Arabic no longer draws over the space after it.
* Persian lines a program wrote reversed show the right way round, as Arabic ones do. The command palette and the project and machine filters find Arabic names with or without harakat or hamza (احمد finds أحمد), Persian letters their Arabic twins. In every text field, Backspace after a letter with a haraka takes out the haraka alone.
* Arabic in the app's own text reads in order: paths and names in tabs, pane headers, the palette, menus and notifications, where a path's Arabic folders showed swapped. A label cut short after Arabic shows its ellipsis where the Arabic stops, and tab names keep the marks under their letters. A program's title, or a name set through QuaRex's commands, can no longer turn the app's text around with a right-to-left override.
* For programs that follow the terminal bidi recommendation: box mirroring (DECSET 2500), saving and restoring the bidi modes, and SPD; a full-screen program's modes no longer change the text behind it. QuaRex's bidi algorithm now resolves all 91,600 of Unicode's conformance tests as Unicode does.
* Notification cards over the desktop and the window's notices share one face, with the time each came, which turns into a Dismiss button under the pointer; a permission card has Allow and Deny. A finished command is the program the shell ran, not the prompt's helper (oh-my-posh, Starship), and only a command that ran ten seconds or more is news.
* A resumed agent runs with the config directory it ran with, also when a shell function named `claude` keeps two accounts apart: its conversation was not found. A program that asks the terminal's colors as it starts, as Codex does, gets the app's appearance: it drew light input boxes in a dark window. A tab whose program titles itself with its name and task (`codex.exe: fix the login bug`) shows that title.
* On Windows, a new tab gets the environment variables set after QuaRex's server started (a `CLAUDE_CONFIG_DIR`, a proxy). A pane started with a command shows its program's tile, the iPhone's Settings shows each host's version (it showed 0.0.0-quarex), and a host whose server restarted is reachable again without restarting QuaRex.
* Clicking a path to a pipe in a pane no longer holds a file transfer, and a file fetched from a pane never follows a link out of its folder. A change to the layout always shows in the window, where three races left it hidden until the next save. QuaRex installed for all users, in Program Files, removes the copies of replaced files that earlier updates left there.

## 0.6.13-rc.1

* A test build of the update flow, on the Preview channel only: Stable users never see it.
* An update installed for all users, in Program Files, removes the copies of replaced files that earlier updates left there.

## 0.6.12

* An update keeps the version it replaced. If a new version doesn't get going three launches in a row, QuaRex goes back to the previous one by itself and doesn't install the failed one again on its own. Settings › About (Previous version, Roll back) and the command palette (Roll Back to the Previous Version) go back by hand. QuaRex installed for all users, in Program Files, can't roll back.
* A machine you connect to whose server runs an older QuaRex says so in its panel (the machine chip), with **Update**: its server installs the new version and restarts into it, its sessions kept. On a headless Linux machine, `quarex update --auto on` has its server do that by itself every few hours.

## 0.6.11

* Updates install by themselves, and QuaRex tells you when one is ready: QuaRex checks every six hours and installs a new version in the background, never restarting on its own. A **Restart to update** chip then shows in the title bar; its panel says what the version brings, with its notes, and what a restart does to your panes, with **Restart now** and **Later**. The tray's menu, the command palette and About offer the same restart, and with QuaRex not in front a notification says it once per version.
* While a version installs the chip says how far it is; one that fails says why, with Try again, and QuaRex tries again within the hour. An important update shows in the attention color and is told even while QuaRex is in front. Settings › About › Updates says when QuaRex last checked, checks at once when you change the channel, and has a switch for the notification.
* With downloading off, a version found shows as an **Update** chip rather than a window opening on its own, and an install that would need an administrator's approval waits for you rather than asking unprompted.
* A table in Claude Code whose rows hold Arabic keeps its columns: a row whose first cell is a number and whose next is Arabic showed reversed whole, its cells from the right, its bars out of the table's lines and a number moved into the next cell. It now shows as the other rows do, each cell's Arabic read from the right in its cell, and copies so.
* Paste without invisible characters (Settings › Terminal, off by default): pasted text loses the zero-width spaces, direction marks and bidirectional overrides that show nothing but can break a command copied from a web page or a chat, or make code read other than it runs. Joiners inside emoji stay. Persian's half-space is one of these characters, so leave it off for Persian.

## 0.6.10

* Typing after Arabic goes where the cursor shows: the cursor stood far from the text, past the room Arabic leaves in its columns, while what you typed showed elsewhere, after a dictated Arabic prompt and an English word typed after it in Claude Code, and after an Arabic paste at a PowerShell prompt. It now stands at the letter it is on, and after the last one as you type, the arrow keys moving it through the Arabic.
* Selecting, clicking and highlighting Arabic follow its letters: a selection covered the columns past the last letter, a click could land on another letter, and search matches, backgrounds, underlines, links and an input method's window stood off the text.
* Each row of an Arabic paragraph in Claude Code reads from the right, rows that start with a path or an English word (`C:\Users…`, `QuadCast`) too, which Claude Code laid out from the left, their parts out of order; its `/command` before Arabic no longer turns its row around.
* A full stop in Arabic no longer shows as a second space after it, and a word typed two spaces after an Arabic sentence stays beside it.
* Arabic typed or pasted on a shell's prompt line stays beside the prompt when the prompt shows a clock at the line's end: it sat in the middle of the line.
* `quarex ui` drives and reads the app from its command line, as a user does and sees: it types, pastes, presses keys, clicks and drags, captures the window, and reports in JSON what a terminal drew, where each column shows, and the cursor and the selection; `quarex test start` runs an app of its own for tests, apart from the one in use ([cli.md](docs/cli.md)). A remote client may not use them.

## 0.6.9

* On macOS, the Start at login switches respond at once, in Settings, the welcome and the menu bar's menu: QuaRex asked macOS about its login item every time it drew them, and waited for macOS to register it before the switch moved.

## 0.6.8

* On macOS, QuaRex opens no window of its own as it starts when none was open as it quit, while the quake terminal or the menu bar icon runs it: a small window of the space closed last opened at every launch and every update. The Dock's icon or the menu bar's opens one as before. Its first launch still opens a window.
* As the keyboard moves to a pane that shows no cursor, as Claude Code asking a question or a page, the cursor's flight lands on the whole pane instead of its top-left corner.

## 0.6.7

* When a tab holds terminals of more than one project, each terminal's background takes a faint wash of its project's color, a group's and a lone pane's alike, so projects side by side tell apart at a glance. The text and the colors programs set keep their look. Project color, in a pane's menu, changes it, and the tab's dots show each project.
* The splits you are not on dim a little: the one under the pointer stays bright, else the focused one. Settings › Appearance › Dim other splits turns it off, and Dimming sets how much.
* On macOS, QuaRex started at login opens no window when Open a window at login is off: it always opened one.
* On Windows, Start at login can be turned on again after an update: the switch stayed greyed out until QuaRex was started anew.
* Arabic that Claude Code writes on Windows shows right when it holds only common words, as كمّل, which showed reversed.

## 0.6.6

* Long Arabic and Hebrew lines draw as one line of text: the gaps as wide as words that opened between Arabic and the numbers or English words inside it (`11:05`, `128`, `AI`) are gone, in Claude Code's answers too. Text after two spaces or a table's `|` keeps its columns.
* Lines mixing Arabic, a number and English show in the right order: `a مدرس 42 ok` no longer puts `ok` before the Arabic, and table rows keep their cells in order. QuaRex now lays out right-to-left text by the Unicode Bidirectional Algorithm itself, matching a reference implementation on every line tested.
* Copying Arabic that Claude Code wrote on Windows gives it in reading order: a list's `-` or `1.` first, the full stop last, numbers in place. Brackets around English in an Arabic sentence (`[Y/n]`) face the right way.

## 0.6.5

* On Windows, `quarex` runs in Git Bash and MSYS2 too, the shells AI agents' command tools use (Claude Code's among them): it said `command not found` there, so an agent's `quarex rename` and every other `quarex` command it ran failed. cmd and PowerShell run it as before.
* Arabic that Claude Code writes on Windows no longer shows reversed where it holds ولا ("or") or words such as مثلًا and فعلًا: QuaRex took those lines for already in reading order and reversed them a second time, and the lines after them too.
* Arabic and Hebrew read as they are set: a phrase's words are a space apart instead of spread over the terminal's columns, quotes and full stops stay beside the words, and in Claude Code's output on Windows commas and colons join their words, brackets and guillemets face the right way, and a line no longer shows reversed because one line near it was misjudged. Copied Arabic keeps its shadda and harakat on the right letters.

## 0.6.4

* AI agents get the whole terminal through MCP: `quarex mcp` is a Model Context Protocol server whose tools read and type into any pane (text, keys such as ctrl+c, pastes, clicks), wait for output, a prompt or an exit, run commands, and open, split, move, resize, zoom, focus, rename and close panes, tabs and spaces, with or without a window open; every action of the app runs too. Add it to Claude Code with `claude mcp add quarex -- quarex mcp`; `quarex mcp config` prints the entry for other agents. An agent cannot close or restart the pane it runs in unless it says so.
* Browser panes open this machine's files: type a path such as `C:\site\index.html` or `~/site/index.html`, quoted or not, or a `file:` URL, and the page opens with its styles, images and links beside it. The pane's tab names the file, and it opens again when QuaRex starts. A website still cannot open a file of yours, and a typed path of no file says so.
* On Windows, the agent hooks `quarex skill setup` installed ran through Git Bash as an interactive cmd that read each prompt as commands: a `>` in a prompt made a file, and the agents' status never reached QuaRex. The hooks are now one line every shell runs alike, and QuaRex repairs the old ones as it starts.
* On Windows, `quarex` commands print in cmd and PowerShell again (they printed nothing unless piped), and Ctrl-C ends `quarex run` and its session.
* Moving one box of a canvas to another window or a tab of its own no longer takes the whole canvas with it.
* A pane no longer inherits an agent's no-color, no-pager settings when a `quarex` command an agent ran started the session server; on Windows a pane has one search path, with `quarex` on it.
* Update checks no longer hang, and stop for good, after the network drops a connection, as a laptop waking on another network.
* A phone that stops reading no longer holds up QuaRex's other remote clients; omp keeps its name and resumes after it updates itself on Windows; uploads the server would refuse are refused before they start.

## 0.6.3

* On Windows, programs keep running through an update: Claude Code mid-answer, a build, a server. Each pane's program now runs in a small session host of its own, which the updated QuaRex takes over, its screen and all; a crash of the session server leaves them running too, and the next one takes them back.
* A pane that ran Claude Code, Codex or omp comes back running it after a crash, a reboot or a restart, on its own conversation and with the options it ran with, with no click: two agents in one folder each get their own conversation back. Settings › Terminal › Resume agents after a restart turns it off.
* A pane that comes back after a crash or a reboot shows what it showed before, dimmed, above its new prompt. Settings › Terminal › Keep pane text for a restart turns it off.
* What each pane ran is kept in the layout's journal too, so a crash that leaves layout.json behind still brings back the programs and the agents' conversations.

## 0.6.2

* On macOS, the new tab picker's Option shortcuts work in its search field: Option+1 to 9 chooses a project, Option+O adds one and Option+H hides the selected row, where they typed ¡, ø and ˙ before.

## 0.6.1

* Arabic and Hebrew that a program writes already reversed, as Claude Code and many other programs do on Windows for terminals without right-to-left support, read in their order, a word's letters joined, with no setting and no list of programs: QuaRex tells such text by the letters that only end words (ة, ى, Hebrew's final letters) standing at a word's start, and a line too short to tell follows the lines of the same command's output that do, never those of another program or command. Copying such text, and screen readers, give it in its reading order too.
* A program that lays out its own right-to-left text can also say so with `CSI 8 l` (ECMA-48's BDSM, as iTerm2 reads it); QuaRex then keeps its columns and only joins its letters. `CSI 8 h` gives the layout back. A pane that reattaches, as after QuaRex restarts, keeps the modes its program set.
* Brackets, guillemets and other mirrored punctuation in right-to-left text show their mirror, as `(نص)` reads.
* Right-to-left support covers every right-to-left script Unicode knows (Syriac, Thaana, N'Ko and more), by Unicode's own data.
* On Windows, a Git Bash tab shows the program running in it, as Claude Code, instead of always bash.
* Arabic, Persian and Urdu in the terminal draw in QuaRex's own font, Noto Sans Arabic UI, the same on Windows, macOS and Linux, narrower so that words fit their cells, in regular and bold.
* Settings › Terminal › Right-to-left lines aligns a line that starts in Arabic or Hebrew to the right edge, its punctuation where it reads. Programs can ask for it themselves, or set a line's direction, with the escape sequences iTerm2 also reads (CSI ? 2501 h, CSI 2 SP k). Each line keeps the direction it was written with after the program changes it, and after QuaRex reattaches or the window resizes.
* In a right-to-left line the Left and Right arrow keys swap, so the one pointing left moves left as the text shows; programs can stop it (CSI ? 1243 l), and their queries of the right-to-left modes are answered.
* Find matches Arabic with or without its harakat and tatweel, alef with hamza or madda as alef, ى as ي and ة as ه, presentation forms as their letters, and Hebrew with or without its niqqud: a search for الذاكرة finds الذّاكرة and الذاكره, and finds it in text a program wrote reversed. It selects the newest match first and stays right after full-screen programs and as the scrollback fills.

## 0.6.0

* Arabic and Hebrew in the terminal read right to left, an Arabic word's letters joined and its tashkeel in its places, in bold, italic, underlined, struck or colored text too, even when only part of a word is, while tables, prompts and copied text keep their order. Settings › Terminal › Right-to-left text turns it off for a program that reverses such text itself.
* Split Right, Split Down and New Tab ask where and with what in one picker: your projects beside what opens in them (profiles, bookmarks, shells, WSL, SSH hosts, pages), each program with its own mark. The search field keeps the keyboard: Tab switches columns, Alt+1–9 picks a project, Alt+O adds a folder, and ? shows every key.
* QuaRex reaches a machine over SSH as well as Tailscale, by whichever route is ready first. Settings › Machines shows the route a machine uses and lets you set its SSH host or choose one route, and Add Remote Host… lists the hosts of your SSH configuration.
* On Windows, MSYS2's zsh, bash and fish start as MSYS2's own launcher starts them, so Oh My Zsh and powerlevel10k load as on the Mac. Settings › Profiles › Default shell chooses what new tabs and panes start. Every WSL distribution and Windows Terminal profile shows once, the default distribution first.
* Tint with Theme (Settings › Appearance) colors every window from the terminal theme, Settings too: the background, panels, text, hover and the accent, kept readable whatever the theme. A space's color stays its accent.
* A trackpad scroll past the top of the scrollback no longer shakes the rows.
* A Settings switch redrawn during an animation no longer crashes QuaRex.
* Two notices that come at the same moment no longer replace each other.
* Screen readers tell the Add Remote Host sheet's Add buttons apart: Add by address, Add SSH host, and Add beside each SSH host.

## 0.5.0

* While QuaRex is not in front, notices are QuaRex’s own cards that float over every app, one per session. A permission’s card has Allow and Deny. A Quake pane’s card drops in at the top of Quake’s screen (Settings › Quake › Peek from the top). Settings › Notifications chooses cards or the system’s notices and lists recent ones.
* Claude Code, Codex, Gemini CLI, OpenCode and Pi report whether they are working, waiting for you or done through their own hooks, which `quarex skill setup` installs. QuaRex knows an agent waits for a permission even when it prints nothing.
* The Quake hotkey drops on the pane that needs you most. Stay While Working keeps Quake down while an agent works. Open in the Folder You Are In opens Quake in the folder of the File Explorer or editor window in front. With several screens, Quake keeps a height per screen.
* A link or a file you open from QuaRex comes up in front of it, and of the Quake terminal, even when the browser was already running.
* The focus comet between panes lands on the cursor an agent draws itself.
* On Windows, the Quake terminal stays down while a screen capture tool’s selector (Shutr, Snipping Tool, ShareX, Greenshot) is in front, so it can be captured.

## 0.4.1

* An update asks once whether to restart. Installing it, in the background too, never restarts your sessions or opens a second dialog. On Windows, Restart QuaRex says that running programs and their scrollback end, then reopens your tabs and folders on the new session server.
* The updater's windows stay above a pinned Quake terminal.

## 0.4.0

* Each desktop Settings pane has an illustrated header and subtitle tuned for light and dark appearances. Visual indicators show server and permission states, with details available on hover and through assistive technology.
* Settings headings and controls move again, and the Server pane shows live connections with a typing prompt and readouts that count up. Settings search finds more controls and moves keyboard focus to the selected result.
* Settings stays above pinned Quake. Returning to Settings restores keyboard input there, and opening Quake before its first terminal is ready creates a single tab.
* On macOS, the menu bar item opens its menu on the display where you click it.
* Sessions, notes and layouts recover from interrupted saves. A rejected tab close preserves its notes.
* Remote control requires explicit LAN access and rejects untrusted browser origins.
* Cancelling a download before it is saved discards the partial file, even if the final bytes have already arrived.

## 0.3.0

### Features

* **settings:** Settings look and work as macOS 26's: the page's title in the title bar, capsule switches, segmented controls with icons, pop-up buttons, and pages that fill a wide window. Every page is reworded: short, plain, and a hint only where the label can't say it
* **settings:** Appearance picks the color scheme, the interface style (Classic or Glass) and the app icon from pictures, on QuaRex's own field of glyphs
* **settings:** theme cards show each theme's text, QuaRex's prompt in its green, its cursor and all sixteen of its colors
* **settings:** the Server page is a stage: the machine lights up in its server's state, its name decodes, the devices attached orbit it with live connections, and the numbers that matter count up on frosted glass
* **settings:** Integrations show each agent's skill and session hook, with Let agents name sessions, and the text agents read as a session starts
* **agents:** agents label their session after their task when you let them, OpenCode and Pi too, which learn it from QuaRex's skill
* **app:** six app icons, Default, Bright, Twilight, Aurora, Ember and Glacier, on macOS, Windows, Linux and iOS
* **app:** as a split or a close moves the focus, the cursor flies to the pane that takes it

### Fixes

* **quake:** notifications from the quake terminal show again once it is hidden
* **cli:** `quarex rename` takes flags after the name, as `quarex rename -s ID NAME --json`
* **settings:** rows no longer show twice their padding

## 0.2.0

### Features

* **welcome:** a walkthrough greets the first launch, on a stage over the whole window: it types and runs `quarex init`, then takes you through the look, the agents' skill and Full Disk Access, your keys migrated by an agent, and the keys worth knowing. It fits every window, from a small one to a 4K screen
* **app:** the Cinematic motion style, the default: things come into focus, panes rise into place, a space opens on a ripple of glyphs, Settings' titles are typed and decode, and new tabs' names decode
* **settings:** a Permissions page shows each macOS permission's state live, with Grant…, Ask… or Open, and a guide that walks you through System Settings in eleven languages; programs in QuaRex can ask for the microphone, the camera and the rest
* **settings:** a Server page controls the session server: restart it, update it keeping every program, end its sessions, turn Remote Control on or off, see the clients attached, open its log or copy a debug report
* **settings:** more of what Rex's Settings have: notifications per kind of news with sounds and the Dock badge, notices in the window, the agents' skill and hooks per agent, Developer Mode with an API console, a global key to show or hide QuaRex, tinting, compact panes, headers on hover, pinch to zoom, three app icons, a theme for light and dark, Ghostty and iTerm2 theme import and a theme editor
* **terminal:** Insert Path (⌃⌘I) browses the pane's machine and types a path at the cursor, with the paths used last
* **terminal:** Display P3, a forced cursor style, the blink's speed, smooth scrolling, rounded selections, the selection in QuaRex red with a flash on copy, Force Theme Palette for Text, and the cursor is a bar by default
* **updates:** About has the update channel, Stable or Preview, and automatic checks and downloads
* **windows:** QuaRex installs with a setup wizard, for all users in Program Files or for you alone. The setup closes a running QuaRex first, an install for all users replaces your own, and it updates itself with an administrator's approval
* **launcher:** a split's picker opens in the half its pane will take, and blurs into place
* **app:** a folder group's bar drags the panes under it, as a pane's header would
* **quake:** Settings › Quake › Resize from the Window's Edges, on by default

### Fixes

* **quake:** on macOS the quake terminal slides in from above its screen and back out, as its Slide styles say: macOS kept it under the menu bar, where it only zoomed in and out
* **quake:** resizing stays on the quake terminal's screen and keeps what it shows; the grabber keeps the spot under the pointer and snaps to presets with no jump
* **windows:** a server the installer started finds pwsh, oh-my-posh and zoxide for its sessions, instead of falling back to Windows PowerShell

## 0.1.5

### Changes

* **updates:** QuaRex updates from [github.com/abd3lraouf-studios/quarex](https://github.com/abd3lraouf-studios/quarex), where its source and its releases are now public. Installs of 0.1.4 and before, which read their updates from `abd3lraouf-studios/quarex-releases`, move there with this update; nothing else changes for them

### Fixes

* **app:** a terminal belongs to the group of the folder its shell is in now, so a `cd` takes it out of its group and into the group of the folder it went to; a zoomed group whose focused terminal leaves it gives the tab back its panes

## 0.1.4

### Features

* **app:** terminals opened in one folder, side by side in a tab, form a group of that folder: a box in the folder's color under a bar with its name, path, Git branch, what its terminals are doing and how many there are. The bar zooms the group, splits in its folder, renames it, sets its color, copies its path and closes its terminals; the palette has Zoom Group, Next and Previous Pane in Group and Close Folder Group. A pane dragged next to its folder's panes joins the group
* **app:** the file manager's menu of a folder has Open in QuaRex (a tab in that folder) and Open in Quake Terminal; Settings › General turns them off, and the uninstall removes them
* **tray:** the tray's menu is in groups, each item with an icon of its own
* **windows:** menus are compact, as Windows 11's own, and a checked item in a menu with icons shows its check in place of its icon

### Fixes

* **quake:** dragging the grabber up to make the quake terminal small no longer puts it away when let go: it stops at the smallest height and stays down
* **quake:** on Windows another window, the taskbar's too, comes over the quake terminal, which stayed on top of every app the taskbar, Start or Alt-Tab opened
* **linux:** on Sway, Hyprland and KDE a click on another window takes the keyboard from the quake terminal, which now goes under the windows
* **terminal:** a double click selects a Windows path whole, its drive letter included, and a word, URL or path that a soft wrap splits across rows
* **menus:** a menu shows a separator only between two groups of items, never two in a row or one at an end

## 0.1.3

### Fixes

* **windows:** the installer is a Windows Installer package, `quarex-setup-0.1.3-amd64.msi` and `-arm64.msi`, built by the release itself: it runs no script of its own, so Microsoft Defender no longer mistakes it for a trojan as it did 0.1.2's first `.exe`. It installs for your user where the `.exe` did, takes over an install the `.exe` made, and `install.ps1` runs it with `msiexec`
* **settings:** on macOS the tray icon's switch and its hint say Show in the Menu Bar, where the icon lives; searching for "tray" still finds it
* **rex api:** a second QuaRex server on the same data directory, as one left running from another install, no longer writes over the listening gateway's status, so Settings stops saying "Not listening" while the local network listener serves

## 0.1.2

### Features

* **pairing:** pairing over the local network asks for a pairing code: the machine that pairs shows six digits (Settings › Remote, or `quarex remote pair start`), and Pair, on the other machine, takes them. Both prove they know the code without sending it (CPace), so neither the code nor the address crosses the network in clear, a device that does not know the code gets nothing, and one that answers in the machine's name is found out. A machine still on 0.1.1 does not answer one on 0.1.2: update both
* **remotectl:** `find` lists the servers of the local network, and `pairlan` pairs with one by its code
* **config:** a Rex `init.lua` loads: the `rex` table, Rex's action names (`client.tab.new`, `pane.balance`, `client.mode.enter`…), `require` beside the file, and a bad call, key or action skipped with its file and line while the rest loads. Keys can run Lua functions; `bindings()`, `modes()`, unbinding one binding, a whole mode or the app's own shortcut; keys a mode blocks; Escape leaves a mode; `meta`, `win` and physical keys (`ctrl+[KeyA]`)
* **config:** custom actions take `category`, `keywords`, `repeats`, object and array arguments and a JSON Schema, get `ctx.session_id` and `block_id`, and return a result; `quarex.exec`, `exec.start`, `json`, `log` and `client.queue`. The configuration hears the terminal's `bell`, `title_changed`, `pwd_changed`, `process_changed` and `child_exited`
* **actions:** split left, up and best fit, focus the next and previous pane, move (swap) a pane, close other panes and tabs, send a key, copy the pane's ID, copy and paste, rename a pane, go to a tab, move a tab back and forward, full screen, copy the config path, Install QuaRex for Agents
* **cli:** `quarex do` runs Lua scripts against the server's API, as `rex do` (`rex.call`, `rex.session.*`, `rex.on`, `rex.wait`, timers, `--all`, `--for`, `--action`), and actions by name; `actions`, `keymap`, `send-key`, `kill`, `whoami`, `api list|describe|call`, `completion`, `server start|stop|status|logs`; `split --left --up --ratio --label`, `ls -q`, `send -`, `capture --trim`
* **app:** the window shows the key mode it is in, and the keys of a sequence typed so far
* **rex api:** `desktop_notification` and `progress_report` events; `server.config_reload` reloads the Lua file
* **status:** a program that only reports its progress (OSC 9;4) shows as working, or failed, on its tab, its pane and the iPhone's inbox, as one that reports its status does; and the answer to the status protocol's query lists the states and kinds QuaRex takes

### Fixes

* **pairing:** a Mac finds the machines of its network though it has ports with no cable or a bridge, where it found none; a Windows PC no longer tells its virtual adapters' addresses
* **ios:** the Add button of a computer found on the network keeps its width
* **server:** a client told it is attached is the one whose terminal answers the program from then
* **status:** a program that asks whether the terminal knows the status protocol (OSC 7501) gets that answer before the device attributes', always; it could come second, and the program then reported nothing. A progress with a sign (`+40`) is none, and messages lose more characters that show nothing
* **app:** Reload Config reloads the Lua file too
* **windows:** the installer is a Windows Installer package, `quarex-setup-0.1.2-amd64.msi` and `-arm64.msi`, in place of the NSIS `.exe` that Microsoft Defender quarantined as `Trojan:Win32/Bearfoos.B!ml`, a false positive: the release's `.exe` files were replaced by packages of the same app. It installs where the `.exe` did, takes over its install, and `install.ps1` runs it with `msiexec`

## 0.1.1

### Features

* **pairing:** desktops pair over the local network, with no address to paste: Add Remote Host lists the machines found On this network, and Pair asks for the address, then pairs as with one pasted (the request, the fingerprint, the approval there)
* **ios:** the iPhone app finds the QuaRex servers of the local network, in Settings › Remote Hosts › On This Network, and a host added so follows its machine to a new address

### Fixes

* **pairing:** a look at the network that fails no longer closes the Add Remote Host sheet with a crash
* **app:** the installed app may start at login again, on macOS, Windows and Linux

## 0.1.0

### Features

* **app:** GoRex is QuaRex: its own name, identifier (dev.abd3lraouf.quarex), icon, data directory and command (quarex), which takes GoRex's settings, keys and remote access the first time it runs
* **quake:** a terminal that drops down from the top of the screen at a key that can be any, on the screen of the pointer or one of the user's, with spaces of its own, a tray menu, and windows of QuaRex's that come over it as any app's do
* **terminal:** iTerm2's menu of a selection, a link and a command, shell integration (OSC 133) for PowerShell, zsh and bash, Copy Mode, annotations, snippets, and prompts that draw again as a pane narrows
* **panes:** drag a pane or a tab between windows, the quake terminal's too, or out into a window of its own on any screen; splits start in their pane's directory
* **spaces:** quake spaces wear a badge; the spaces list draws each tab's splits and previews a space under the pointer
* **settings:** a search; pages that keep related settings together, with iOS-style tiles; the scrollback, the clipboard, contrast and padding; Restore Defaults; export and import
* **icons:** Font Awesome Pro throughout

### Changes

* **env:** the environment variables are QUAREX_*, and GOREX_* still read; sessions export both
* **module:** the Go module is github.com/abd3lraouf-studios/quarex
