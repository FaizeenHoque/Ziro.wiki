<html><head></head><body><h1>Installation</h1>
<p>Ziro is currently only supported on <strong>Linux</strong>. Tested on Arch Linux. Other distros may work but are untested.</p>
<blockquote>
<p>[!WARNING]
macOS and Windows are not supported. There are no plans to change this.</p>
</blockquote>
<h3>Stable</h3>
<p>Downloads a prebuilt binary. No Rust required.</p>
<pre><code class="language-bash">curl -sSL https://raw.githubusercontent.com/FaizeenHoque/ziro/main/install.sh | bash
</code></pre>
<h3>Rolling</h3>
<p>Builds from the latest commit on <code>main</code>. Requires Rust and Cargo.</p>
<pre><code class="language-bash">curl -sSL https://raw.githubusercontent.com/FaizeenHoque/ziro/main/install-rolling.sh | bash
</code></pre>
<blockquote>
<p>[!NOTE]
Rolling may be unstable. Use stable unless you want the absolute latest changes.</p>
</blockquote>
<h3>Building from source</h3>
<pre><code class="language-bash">git clone https://github.com/FaizeenHoque/ziro
cd ziro
cargo build --release
sudo mv target/release/ziro /usr/local/bin/ziro
</code></pre>
<p>Requires Rust 1.78+. Install Rust from <a href="https://rustup.rs/">rustup.rs</a>.</p>
<blockquote>
<p>[!NOTE]
Both install scripts require <code>sudo</code> to move the binary to <code>/usr/local/bin</code>. Read the script before running if you're cautious about piping curl to bash.</p>
</blockquote>
<hr>
<h2>Opening Files</h2>
<pre><code class="language-bash">ziro              # open a blank buffer
ziro file.txt     # open a specific file
</code></pre>
<p>If you open Ziro without a file, you'll start with a blank buffer. You'll be prompted for a filename when you save.</p>
<hr>
<h2>Modes</h2>
<p>Ziro uses a modal editing system, similar to Vim. There are three modes:</p>

Mode | Description
-- | --
Normal | Navigate the file. Default mode on startup.
Insert | Type and edit text.
Command | Run commands like save and quit.


<blockquote>
<p>[!WARNING]
<code>:q</code> will refuse to close if you have unsaved changes. Use <code>:!q</code> to force quit and discard them, or <code>:wq</code> to save first.</p>
</blockquote>
<hr>
<h2>Syntax Highlighting</h2>
<p>Ziro automatically detects the language from the file extension and applies syntax highlighting.</p>
<p>Supported languages include anything syntect supports out of the box: Rust, Python, JavaScript, TypeScript, Go, C, C++, HTML, CSS, JSON, TOML, Markdown, and more.</p>
<blockquote>
<p>[!NOTE]
If you open Ziro without a filename, syntax highlighting won't activate until you save the file with a name.</p>
</blockquote></body></html># Ziro Wiki

## Installation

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

Requires Rust 1.78+. Install Rust from [[rustup.rs](https://rustup.rs/)](https://rustup.rs).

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