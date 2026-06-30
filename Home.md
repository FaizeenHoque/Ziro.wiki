# Installation

Ziro is currently only supported on **Linux**. Tested on Arch Linux. Other distros may work but are untested.

> [!WARNING]
> macOS and Windows are not supported. There are no plans to change this.

### Stable

Downloads a prebuilt binary. No Rust required.

```bash
curl -sSL https://raw.githubusercontent.com/FaizeenHoque/ziro/main/install.sh | bash
```

### Rolling

Builds from the latest commit on `main`. Requires Rust and Cargo.

```bash
curl -sSL https://raw.githubusercontent.com/FaizeenHoque/ziro/main/install-rolling.sh | bash
```

> [!NOTE]
> Rolling may be unstable. Use stable unless you want the absolute latest changes.

### Building from source

```bash
git clone https://github.com/FaizeenHoque/ziro
cd ziro
cargo build --release
sudo mv target/release/ziro /usr/local/bin/ziro
```

Requires Rust 1.78+. Install Rust from [rustup.rs](https://rustup.rs).

> [!NOTE]
> Both install scripts require `sudo` to move the binary to `/usr/local/bin`. Read the script before running if you're cautious about piping curl to bash.

---

## Opening Files

```bash
ziro              # open a blank buffer
ziro file.txt     # open a specific file
```

If you open Ziro without a file, you'll start with a blank buffer. You'll be prompted for a filename when you save.

---

## Modes

Ziro uses a modal editing system, similar to Vim. There are three modes:

| Mode | Description |
| ---- | ----------- |
| **Normal** | Navigate the file. Default mode on startup. |
| **Insert** | Type and edit text. |
| **Command** | Run commands like save and quit. |

> [!TIP]
> If you're lost, press `Esc`. It always takes you back to Normal mode.

---

## Switching Modes

| Key | From | To |
| --- | ---- | -- |
| `i` | Normal | Insert |
| `Esc` | Insert | Normal |
| `:` | Normal | Command |
| `Esc` or `Enter` | Command | Normal |

---

## Navigation

Arrow keys work in both Normal and Insert mode.

| Key | Action |
| --- | ------ |
| `↑` | Move up |
| `↓` | Move down |
| `←` | Move left |
| `→` | Move right |

---

## Commands

Enter Command mode with `:` from Normal mode, then type a command and press `Enter`.

| Command | Action |
| ------- | ------ |
| `:w` | Save the current file |
| `:q` | Quit (warns if unsaved changes exist) |
| `:!q` | Force quit without saving |
| `:wq` | Save and quit |
| `:x` | Save and quit (same as `:wq`) |

> [!WARNING]
> `:q` will refuse to close if you have unsaved changes. Use `:!q` to force quit and discard them, or `:wq` to save first.

---

## Syntax Highlighting

Ziro automatically detects the language from the file extension and applies syntax highlighting.

Supported languages include anything syntect supports out of the box: Rust, Python, JavaScript, TypeScript, Go, C, C++, HTML, CSS, JSON, TOML, Markdown, and more.

> [!NOTE]
> If you open Ziro without a filename, syntax highlighting won't activate until you save the file with a name.