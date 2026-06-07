<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Project Git Workflow Guide</h1>
<h2>1. Initial Setup: GitHub CLI</h2>
<p>The GitHub CLI (<code>gh</code>) is the recommended tool for managing your repository via the command line.</p>
<h3>Windows</h3>
<ol>
<li>Open PowerShell as Administrator.</li>
<li>Run: <code>winget install --id GitHub.cli</code></li>
<li>Restart your terminal and run <code>gh --version</code> to verify.</li>
</ol>
<h3>Linux (Ubuntu/Debian)</h3>
<ol>
<li>
<p>Add the key:</p>
<pre><code>curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg
</code></pre>
</li>
<li>
<p>Add the repository:</p>
<pre><code>echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list &gt; /dev/null
</code></pre>
</li>
<li>
<p>Install:</p>
<pre><code>sudo apt update &amp;&amp; sudo apt install gh
</code></pre>
</li>
</ol>
<h3>Authentication</h3>
<p>Once installed, run this command and follow the interactive prompts:</p>
<pre><code>gh auth login
</code></pre>
<h2>2. Managing .gitignore</h2>
<p>The <code>.gitignore</code> file tells Git which files to ignore (e.g., secrets, logs, temporary files).</p>
<ol>
<li>
<p><strong>Create the file:</strong> Run <code>touch .gitignore</code> in your project root.</p>
</li>
<li>
<p><strong>Add patterns:</strong> Open the file and add filenames or folder names, one per line.</p>
</li>
<li>
<p><strong>If a file was already tracked:</strong> If you accidentally committed a file that should be ignored, remove it from Git's tracking (but keep it on your disk) using:</p>
<pre><code>git rm --cached &lt;filename&gt;
</code></pre>
</li>
</ol>
<h2>3. Daily Development Workflow</h2>
<p>Since you are working solely on the <code>main</code> branch, follow this cycle:</p>
<ol>
<li>
<p><strong>Check Status:</strong> <code>git status</code></p>
</li>
<li>
<p><strong>Stage Changes:</strong> <code>git add .</code></p>
</li>
<li>
<p><strong>Commit:</strong> <code>git commit -m "Your descriptive message here"</code></p>
</li>
<li>
<p><strong>Push:</strong> <code>git push origin main</code></p>
</li>
</ol>
<h2>4. Removing Files and Directories</h2>
<ul>
<li>
<p><strong>Remove a File:</strong></p>
<pre><code>git rm &lt;filename&gt;
git commit -m "Remove &lt;filename&gt;"
</code></pre>
</li>
<li>
<p><strong>Remove a Directory:</strong></p>
<pre><code>git rm -r &lt;directory_name&gt;/
git commit -m "Remove directory &lt;directory_name&gt;"
</code></pre>
</li>
</ul>
<p><em>Note: If you only want to remove the item from Git (remote) but <strong>keep</strong> the file on your local computer, use the <code>--cached</code> flag (e.g., <code>git rm -r --cached &lt;directory_name&gt;/</code>).</em></p>
<h2>5. Handling Merge Conflicts</h2>
<p>If you work on different computers, your local history might get out of sync with GitHub. If <code>git push</code> fails:</p>
<ol>
<li>
<p><strong>Pull the latest:</strong> <code>git pull origin main</code></p>
</li>
<li>
<p><strong>Resolve:</strong> Open conflicted files in your editor, remove the markers (<code>&lt;&lt;&lt;&lt;&lt;&lt;&lt;</code>, <code>=======</code>, <code>&gt;&gt;&gt;&gt;&gt;&gt;&gt;</code>), and choose the code to keep.</p>
</li>
<li>
<p><strong>Finalize:</strong></p>
<pre><code>git add .
git commit -m "Resolved merge conflict"
git push origin main
</code></pre>
</li>
</ol>
<h2>6. Quick Reference Table</h2>

Action | Command
-- | --
Check Status | git status
Stage All | git add .
Commit | git commit -m "Message"
Push to GitHub | git push origin main
Pull from GitHub | git pull origin main
Delete File | git rm <filename>
Delete Folder | git rm -r <dirname>

</body></html><!--EndFragment-->
</body>
</html>