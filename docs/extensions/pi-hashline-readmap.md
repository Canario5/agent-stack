## pi-hashline-readmap

- **Install:** `pi install npm:pi-hashline-readmap@x.x.x`
- **Purpose:** Replaces Pi's default file tools with hashline-based ones. You get `LINE:HASH` anchors, structural file maps, symbol reads, better grep output, and `ast_search` for structural code search.
- **Full docs:** [pi-hashline-readmap README](https://github.com/coctostan/pi-hashline-readmap#readme)

### Ask Pi to find and edit code

> Find the `App` component, show its structure and explain where it updates state.

Pi uses the replacement file tools automatically. Each `LINE:HASH` identifies the text Pi read. If an edit fails because the file changed, have Pi read it again before retrying.

`pi-hashline-readmap` replaces Pi's built-in:
- `read`
- `edit`
- `grep`
- `write`
- `ls`
- `find`

It also adds or improves:
- `ast_search`
- optional `nu` (deprecated, still available)
- compressed `bash` output for noisier commands

These are tool calls Pi can make, not shell commands:
- `read({ path: "src/App.tsx", map: true })` — read file and append a structure map
- `read({ path: "src/App.tsx", symbol: "App" })` — read one symbol only
- `grep({ pattern: "useState", path: "src" })` — get anchored grep results
- `ast_search({ pattern: "useState($$$ARGS)", path: "src/App.tsx" })` — search by code shape

### Optional tools unleashing the full power

Useful extras if you want better fallbacks and nicer output:
- `ast-grep` — fallback for `ast_search`
- `fd` — speeds up `find`
- `universal-ctags` — better symbol maps on fallback paths
- `difftastic` — better semantic edit summaries
- `shellcheck`, `yq`, `scc` — handy extra CLI support

The stack's `mise.toml` installs the cross-platform `ast-grep`, `fd`, difftastic, ShellCheck, and `yq` binaries wherever Pi runs. See the [Mise notes](../external-utilities/mise.md). `scc` stays opt-in.

Install Universal Ctags separately only if you need fallback symbol maps:

- Windows: `winget install --id UniversalCtags.Ctags --exact`
- macOS: `brew install universal-ctags`
- Linux: use the distribution package, for example `apt install universal-ctags`
