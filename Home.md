<html><head></head><body><h1>Using Ziro</h1>
<h2>opening files</h2>
<pre><code class="language-bash">ziro              # open a blank buffer
ziro file.txt     # open a specific file
</code></pre>
<p>If you open Ziro without a file, you'll start with a blank buffer. You'll be prompted for a filename when you save.</p>
<hr>
<h2>modes</h2>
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
<h2>syntax highlighting</h2>
<p>Ziro automatically detects the language from the file extension and applies syntax highlighting.</p>
<p>Supported languages include anything syntect supports out of the box: Rust, Python, JavaScript, TypeScript, Go, C, C++, HTML, CSS, JSON, TOML, Markdown, and more.</p>
<blockquote>
<p>[!NOTE]
If you open Ziro without a filename, syntax highlighting won't activate until you save the file with a name.</p>
</blockquote></body></html>