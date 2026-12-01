<p align="center"><img src="docs/brand/corgi-logo-256.png" width="120" alt="Corgi" /></p>

<p align="center"><img src="docs/screenshots/hero.webp" width="100%" alt="Corgi: PR review's architecture map in front of two chat bubbles from agents that wait for an answer" /></p>

Corgi is the set of mods I use to work with coding agents in [Herdr](https://herdr.dev), a desktop app for
terminals and agents.

Agents write a lot of my code now, and reading each of their pull requests line by line doesn't scale. Robert C.
Martin reviews the code his agents write by its structure, and I wanted the same for pull requests. Corgi's PR review starts
with a map of what the change does to the architecture, then the change in layers by risk, then security and
resilience, and it hands what you find back to the agent that wrote the code. The other mods cover the rest of the
window: they answer agents that wait on you, find what is already open, show work you haven't pushed, take
dictation, resume sessions after a reboot and count your work time. Accounts keeps work and personal apart in one
window, and Usage shows where your Claude Code tokens went. Everything runs locally and is free. The AI
parts run through Claude Code only when you click, and those runs cost money.

<sub>Every picture is the real app in a test window with invented repos, agents and names.</sub>

## What you get

Each mod works on its own. Install all of them or only the ones you want.

### Review

<img src="https://github.com/saefty/herdr-corgi-pr-review/raw/main/docs/screenshots/hero.webp" width="100%" alt="PR review: the architecture impact map in front of the security page" />

- **[PR review](https://github.com/saefty/herdr-corgi-pr-review)**: the branch's diff in a side panel and a
  full-window review for GitHub and GitLab, with the architecture map, layers by risk, security and resilience, and
  comments that go back to the PR's agent or out as one review. A spec or ADR pull request gets the same layers and
  diagrams, so you don't read the whole text to see what it decides.

<img src="https://github.com/saefty/herdr-corgi-pr-review/raw/main/docs/screenshots/adr.webp" width="100%" alt="PR review of an ADR: the Markdown diff, its layer with check questions and findings, the architecture map drawn from the text, and the Overview" />

### Agents

<img src="https://github.com/saefty/herdr-corgi-chatbar/raw/main/docs/screenshots/hero.webp" width="100%" alt="Chat bar: two agents wait for an answer in bubbles over the terminal" />

- **[Chat bar](https://github.com/saefty/herdr-corgi-chatbar)**: one bubble per agent that waits on you, with its
  question first, so you answer without leaving your tab.
- **[Resume](https://github.com/saefty/herdr-corgi-resume)**: after a reboot it lists the Claude Code sessions that
  were cut off and resumes the ones you tick.
- **[Dictate](https://github.com/saefty/herdr-corgi-dictate)**: press a key and speak; your Mac transcribes it and
  the text lands where your cursor is.

### Find and track work

<img src="https://github.com/saefty/herdr-corgi-goto/raw/main/docs/screenshots/hero.webp" width="100%" alt="Go to: the box lists open agents and spaces, and finds the agent that already works on a pasted PR link" />

- **[Go to](https://github.com/saefty/herdr-corgi-goto)**: a ⌘⇧P box that finds the agent, space, repo, pull request
  or file you already have open before it opens anything new.
- **[Worktrees](https://github.com/saefty/herdr-corgi-worktrees)**: shows which git checkouts hold work that exists
  only on this machine, and draws a repo's history as a tree.
- **[Time tracker](https://github.com/saefty/herdr-corgi-timetrack)**: a chip that counts today's work time while you
  or your agents work, and writes each day to an Excel workbook.

### Accounts

<img src="https://github.com/saefty/herdr-corgi-accounts/raw/main/docs/screenshots/hero.webp" width="100%" alt="Accounts: the All · Blue · Red chips over the sidebar; Blue shows only its two spaces and agents" />

- **[Accounts](https://github.com/saefty/herdr-corgi-accounts)**: keep work and personal, or two clients, apart in
  one window. Click a chip and Herdr shows only that account's spaces and agents.
  - You describe your accounts once and say which folders and git remotes belong where. A space you create belongs
    to the account in view.
  - Go to, the chat bar, Worktrees and PR review follow the switch. Agents and `gh` start with the account's own
    Claude config, so each subscription pays for its own work.
  - A hidden account with an agent waiting for you turns its chip red.

### Usage

<img src="https://github.com/saefty/herdr-corgi-usage/raw/main/docs/screenshots/overview.webp" width="100%" alt="Usage: the last 30 days in one account, total tokens, daily bars by project and the projects list" />

- **[Usage](https://github.com/saefty/herdr-corgi-usage)**: where your Claude Code tokens went, by project, model,
  session and kind of work, over 24 hours, a month or the year.
  - One sentence on top says the total and the project that took most of it. Dollars at API list prices appear when
    ccusage is installed.
  - It keeps the numbers after Claude Code deletes its transcripts (after 30 days).
  - With Accounts it shows the account in view, so you see what each subscription used.

## Limits

- It needs the Herdr desktop app, version 0.1.16 or newer.
- PR review's map, walkthrough and reviewer agents need Claude Code, and each run costs money. The diff, comments and
  the views of callers, infrastructure and schema changes need no model.
- I made it for how I work, so some parts are rough. Dictate runs only on a Mac with Apple Silicon.

## Install in three steps

<table>
<tr>
<td align="center" valign="top" width="33%"><h3>1</h3><b>Clone this repo</b><br /><sub><code>git clone https://github.com/saefty/herdr-corgi</code>, then <code>cd herdr-corgi</code>. You need Python 3 and git.</sub></td>
<td align="center" valign="top" width="33%"><h3>2</h3><b>Enable the mods</b><br /><sub><code>./corgi.py enable --all --dry-run</code> shows what it would do. <code>./corgi.py enable --all</code> does it, or name the mods you want, for the review alone <code>./corgi.py enable pr-review</code>.</sub></td>
<td align="center" valign="top" width="33%"><h3>3</h3><b>No restart needed</b><br /><sub>Herdr reloads mods as soon as their files appear. Some need a key or a block in your layout; each mod's README says which.</sub></td>
</tr>
</table>

`enable` asks before it adds shortcuts to your `keys.json`. With `--all` it never touches `keys.json` unless you add
`--keys=merge`; otherwise it prints the shortcuts for you to add by hand. A key you already use is never rebound.

## Mods that work together

If you install more than one mod, they use each other:

- **Go to + PR review:** paste a pull request link into Go to and pick "Review PR". Reviews you started show up there too,
  so you can jump back in.
- **Go to + Chat bar:** agents waiting on you show up in Go to. Press Enter to answer in their chat bubble.
- **PR review + Chat bar:** "Discuss in chat" on a finding opens the agent's bubble, so you follow its answer
  without leaving the review.
- **Chat bar + Dictate:** each bubble has a mic button. Say your reply and edit it before you send it.
- **Worktrees + Go to:** a checkout with commits that are only on this machine is a row in Go to, also when no space
  is open on it.
- **Worktrees + PR review:** a branch that has a pull request carries its mark in the Worktrees panel, and a click
  on the mark opens that pull request in the review panel.
- **PR review + your agents:** a failed CI check opens its failed steps and log. "Send to agent…" hands the log to
  the PR's agent through the usual preview, and nothing is sent before you confirm.
- **Hide names in PR review, Go to and the chat bar:** one switch in Go to, shared as `names.hidden`, draws made-up
  repo, branch, title and space names in all three while you share your screen. Clicks and search still use the real
  ones.
- **Accounts + everything else:** Go to tags results and switches the view before it jumps, the chat bar tags each
  agent's bubble, Worktrees lists only the account's checkouts, and PR review shows its pull requests and clones
  them into the account's folder.
- **Accounts + Usage:** the usage dialog follows the account in view.

Remove a mod and the rest keep working. If you write mods yourself, [CONVENTIONS.md](CONVENTIONS.md) shows how to
plug into the same places.

## Works with Herdr Power Tools

[Herdr Power Tools](https://github.com/stefanoginella/herdr-powertools) is a separate set of Herdr mods. When its File
Editor is installed, PR review's "Open in" links and Go to's file results open the file at its line there. Its Hide
Names switch sets the same `names.hidden` flag that PR review, Go to and the chat bar read.

## Let your agent install it

Give it this, in a Herdr terminal:

```text
Read ~/.config/herdr-app/AGENTS.md, clone https://github.com/saefty/herdr-corgi, read its README, run ./corgi.py enable --all --dry-run, show me the result, and run it for real after I say yes.
```

## Install as a layout

The Corgi layout sets up the whole window at once. It puts Herdr's sidebar and tab bar together with the time chip in the
tab row, the PR panel on the right, and the chat bar and dictation over your terminals.

Give your agent this, in a Herdr terminal:

```text
Read ~/.config/herdr-app/AGENTS.md, then add this layout: https://github.com/saefty/herdr-corgi/tree/main
```

It copies `layouts/corgi.json` and the folders in `mods/`, merges `keys.json` (⌘⇧P Go to, ⌘⇧M dictate, ⌘⇧B the PR
column) and switches to the layout. `ctrl-shift-l` switches back to yours. The mods in `mods/` are copies of each
mod's latest release; to get updates later, clone this repo and run `./corgi.py enable --all`.
[RECIPE.md](RECIPE.md) describes the layout piece by piece.

## Updates

```bash
./corgi.py status            # installed versions, available updates, files you changed
./corgi.py update            # every mod to its latest release, with the changelog
./corgi.py update goto@1.2.0 # one mod to one version
./corgi.py rollback goto     # back to the version before
```

Nothing updates by itself. An update shows what changed, applies it, then runs `herdr-app check` on the mod; if the
check fails, that mod goes back to its previous files.

**New releases wait 3 days.** corgi offers a release only once it is at least 3 days old (the tag's date), so people have
time to spot a bad or compromised release before it reaches your machine. `status` lists newer releases still
waiting with the day they become available. Change the wait with `./corgi.py config set min-release-age 7`.
`./corgi.py update goto@1.3.0` installs a waiting release after a warning and a yes (or `--yes`).
`./corgi.py config set early-updates on` drops the wait for every mod; it shows a security warning and asks first.
Mods run with your user's permissions, so turn it on only if you trust the authors. Dev checkouts and `sync` ignore
the wait: they install what you or `corgi.lock` name.

corgi keeps your own edits. It stores a clean copy of every version it installed. A file only you changed is kept, a
file only the release changed is replaced, and a file you both changed is merged. If the merge has a conflict, the
whole mod stays on its old version and you choose: `./corgi.py resolve <mod>` opens an agent tab that re-applies your
changes to the new version for you to review, `--keep-mine <file>` keeps yours, or `--take-theirs <file>` takes the
release and saves yours as a patch. `./corgi.py diff <mod>` shows what you changed.

**Update notices inside Herdr.** The `corgi` mod checks once a day and posts one notification when new releases are
out. Click it for the changelog and an Update button that runs `corgi.py update` in a new tab, so you see every step.
The popup also lists releases still in their waiting period ("goto 1.3.0 available on Nov 13"), and has the wait in
days and the early-updates switch (it shows the warning and asks for a second click). A waiting release posts
no notification until it becomes available. Mods can add a row of their own to the popup, for their settings or
setup: resume's row opens its dialog, where you set up or remove its Claude Code hooks.
It needs a floating block in each layout you use (`~/.config/herdr-app/layouts/<name>.json`, on the root node); the
block draws nothing:

```json
"floating": [ { "id": "corgi", "content": { "mod": "corgi" }, "edge": "bottom", "align": "end" } ]
```

To open it any time, bind a key to `mod.open {"name": "corgi"}`.

The same block runs `corgi.tab-here`: a new tab in the folder of the focused terminal, so a shell next to an agent
starts in that agent's worktree. Bind it in place of Herdr's own `tab.new`, which starts in the space's folder:
`"cmd-t": "corgi.tab-here"`.

## Develop a mod

The mod's git checkout is the source; you edit the live folder in `~/.config/herdr-app/mods/<mod>`, where Herdr
reloads it on every save.

```bash
./corgi.py dev goto ~/code/herdr-corgi-goto   # link the live folder to your checkout
./corgi.py save goto "fix(goto): rank exact titles first"   # copy live to checkout and commit
./corgi.py release goto minor                 # checks, changelog, a pull request, merge, tag
```

`save` refuses when the checkout has other uncommitted changes and never copies the files Herdr generates.
`main` takes no direct pushes. `release` runs the tests, the leak check and `herdr-app check`, writes the changelog
from your Conventional Commits and the new version on a branch `release/<mod>-vX.Y.Z`, and asks before it goes on.
Then it opens a pull request, waits for the `check` run, merges it with a merge commit, tags that commit `vX.Y.Z`
and pushes only the tag; the release workflow publishes the release. `./corgi.py bundle` does the same through a
`bundle/<date>` branch, without a tag. `--yes` skips the question, `--dry-run` shows the steps, and when a step
fails corgi stops and prints the rest, with the pull request's link.
`./corgi.py sync` installs everything in your `corgi.lock`, which is how you restore a setup on a new machine.
Each repo's CI runs its tests and a leak check on every push; `herdr-app check` needs Herdr's window, so it runs
on your machine before every release.

## Thanks

Several ideas came from [Herdr Power Tools](https://github.com/stefanoginella/herdr-powertools). Filipe Estacio
added GitLab support and more to PR review.

## License

[MIT](LICENSE)
