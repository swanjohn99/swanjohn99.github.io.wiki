<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Project Git Workflow Guide</h1>
<h2>1. Initial Setup: GitHub CLI</h2>
<p>The GitHub CLI (<code>gh</code>) is the recommended tool for managing your repository via the command line.</p>
<h3>Windows</h3>
<ol>
<li>Open PowerShell as Administrator</li>
<li>Run:
<pre><code class="language-powershell">winget install --id GitHub.cli
</code></pre></li>
<li>Restart your terminal and run <code>gh --version</code> to verify</li>
</ol>
<h3>Linux (Ubuntu/Debian)</h3>
<ol>
<li>
<p>Add the key:</p>
<pre><code class="language-bash">curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg
</code></pre>
</li>
<li>
<p>Add the repository:</p>
<pre><code class="language-bash">echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list &gt; /dev/null
</code></pre>
</li>
<li>
<p>Install:</p>
<pre><code class="language-bash">sudo apt update &amp;&amp; sudo apt install gh
</code></pre>
</li>
</ol>
<h3>Authentication</h3>
<p>Once installed, run this command and follow the interactive prompts:</p>
<pre><code class="language-bash">gh auth login
</code></pre>
<hr>
<h2>2. Creating the Remote Repository</h2>
<p>Use these steps to turn your local project folder into a private GitHub repository.</p>
<h3>Initialize Local Git</h3>
<p>In your project root, run:</p>
<pre><code class="language-bash">git init -b main
</code></pre>
<h3>Create Private Repo on GitHub</h3>
<p>Run the following command. Replace <code>&lt;project-name&gt;</code> with your desired name:</p>
<pre><code class="language-bash">gh repo create &lt;project-name&gt; --private --source=. --remote=origin --push
</code></pre>
<p><strong>Flags explanation:</strong></p>
<ul>
<li><code>--private</code>: Ensures the code isn't public</li>
<li><code>--source=.</code>: Uses the current folder as the repository content</li>
<li><code>--remote=origin</code>: Automatically sets up the link to GitHub</li>
<li><code>--push</code>: Pushes your current files to the new repo immediately</li>
</ul>
<hr>
<h2>3. Managing .gitignore</h2>
<p>The <code>.gitignore</code> file tells Git which files to ignore (e.g., secrets, logs, temporary files).</p>
<h3>Create the file</h3>
<p>Run in your project root:</p>
<pre><code class="language-bash">touch .gitignore
</code></pre>
<h3>Add patterns</h3>
<p>Open the file and add filenames or folder names, one per line (e.g., <code>.env</code>, <code>node_modules/</code>, <code>*.log</code>).</p>
<p>"folder_name/" | Out-File -FilePath .gitignore -Append -Encoding utf8</p>
<p>Get-Content .gitignore</p>
<h3>Remove tracked files</h3>
<p>If you accidentally committed a file that should be ignored, remove it from Git's tracking (but keep it on your disk) using:</p>
<pre><code class="language-bash">git rm --cached &lt;filename&gt;
</code></pre>
<hr>
<h2>4. Daily Development Workflow</h2>
<p>Since you are working solely on the <code>main</code> branch, follow this cycle:</p>
<ol>
<li>
<p><strong>Check Status:</strong></p>
<pre><code class="language-bash">git status
</code></pre>
</li>
<li>
<p><strong>Stage Changes:</strong></p>
<pre><code class="language-bash">git add .
</code></pre>
</li>
<li>
<p><strong>Commit:</strong></p>
<pre><code class="language-bash">git commit -m "Your descriptive message here"
</code></pre>
</li>
<li>
<p><strong>Push:</strong></p>
<pre><code class="language-bash">git push origin main
</code></pre>
</li>
</ol>
<hr>
<h2>5. Removing Files and Directories</h2>
<h3>Remove a File</h3>
<pre><code class="language-bash">git rm &lt;filename&gt;
git commit -m "Remove &lt;filename&gt;"
</code></pre>
<h3>Remove a Directory</h3>
<pre><code class="language-bash">git rm -r &lt;directory_name&gt;/
git commit -m "Remove directory &lt;directory_name&gt;"
</code></pre>
<blockquote>
<p><strong>Note:</strong> If you only want to remove the item from GitHub (remote) but <strong>keep</strong> the file on your local computer, use the <code>--cached</code> flag:</p>
<pre><code class="language-bash">git rm -r --cached &lt;directory_name&gt;/
</code></pre>
</blockquote>
<hr>
<h2>6. Handling Merge Conflicts</h2>
<p>If you work on different computers, your local history might get out of sync. If <code>git push</code> fails:</p>
<ol>
<li>
<p><strong>Pull the latest:</strong></p>
<pre><code class="language-bash">git pull origin main
</code></pre>
</li>
<li>
<p><strong>Resolve:</strong> Open conflicted files in your editor, remove the conflict markers (<code>&lt;&lt;&lt;&lt;&lt;&lt;&lt;</code>, <code>=======</code>, <code>&gt;&gt;&gt;&gt;&gt;&gt;&gt;</code>), and choose the code to keep.</p>
</li>
<li>
<p><strong>Finalize:</strong></p>
<pre><code class="language-bash">git add .
git commit -m "Resolved merge conflict"
git push origin main
</code></pre>
</li>
</ol>
<hr>
<h2>7. Quick Reference</h2>

Action | Command
-- | --
Authenticate CLI | gh auth login
Initialize Local Git | git init -b main
Create Private Remote | gh repo create <name> --private --source=. --remote=origin --push
Check Status | git status
Stage All Changes | git add .
Commit Changes | git commit -m "Message"
Push to GitHub | git push origin main
Pull from GitHub | git pull origin main
Delete File | git rm <filename>
Delete Directory | git rm -r <dirname>

</body></html><!--EndFragment-->
</body>
</html><html>
<body>
<!--StartFragment--><html><head></head><body><h1>Project Git Workflow Guide</h1>
<h2>1. Initial Setup: GitHub CLI</h2>
<p>The GitHub CLI (<code>gh</code>) is the recommended tool for managing your repository via the command line.</p>
<h3>Windows</h3>
<ol>
<li>Open PowerShell as Administrator</li>
<li>Run:
<pre><code class="language-powershell">winget install --id GitHub.cli
</code></pre></li>
<li>Restart your terminal and run <code>gh --version</code> to verify</li>
</ol>
<h3>Linux (Ubuntu/Debian)</h3>
<ol>
<li>
<p>Add the key:</p>
<pre><code class="language-bash">curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg
</code></pre>
</li>
<li>
<p>Add the repository:</p>
<pre><code class="language-bash">echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list &gt; /dev/null
</code></pre>
</li>
<li>
<p>Install:</p>
<pre><code class="language-bash">sudo apt update &amp;&amp; sudo apt install gh
</code></pre>
</li>
</ol>
<h3>Authentication</h3>
<p>Once installed, run this command and follow the interactive prompts:</p>
<pre><code class="language-bash">gh auth login
</code></pre>
<hr>
<h2>2. Creating the Remote Repository</h2>
<p>Use these steps to turn your local project folder into a private GitHub repository.</p>
<h3>Initialize Local Git</h3>
<p>In your project root, run:</p>
<pre><code class="language-bash">git init -b main
</code></pre>
<h3>Create Private Repo on GitHub</h3>
<p>Run the following command. Replace <code>&lt;project-name&gt;</code> with your desired name:</p>
<pre><code class="language-bash">gh repo create &lt;project-name&gt; --private --source=. --remote=origin --push
</code></pre>
<p><strong>Flags explanation:</strong></p>
<ul>
<li><code>--private</code>: Ensures the code isn't public</li>
<li><code>--source=.</code>: Uses the current folder as the repository content</li>
<li><code>--remote=origin</code>: Automatically sets up the link to GitHub</li>
<li><code>--push</code>: Pushes your current files to the new repo immediately</li>
</ul>
<hr>
<h2>3. Managing .gitignore</h2>
<p>The <code>.gitignore</code> file tells Git which files to ignore (e.g., secrets, logs, temporary files).</p>
<h3>Create the file</h3>
<p>Run in your project root:</p>
<pre><code class="language-bash">touch .gitignore
</code></pre>
<h3>Add patterns</h3>
<p>Open the file and add filenames or folder names, one per line (e.g., <code>.env</code>, <code>node_modules/</code>, <code>*.log</code>).</p>
<h3>Remove tracked files</h3>
<p>If you accidentally committed a file that should be ignored, remove it from Git's tracking (but keep it on your disk) using:</p>
<pre><code class="language-bash">git rm --cached &lt;filename&gt;
</code></pre>
<hr>
<h2>4. Daily Development Workflow</h2>
<p>Since you are working solely on the <code>main</code> branch, follow this cycle:</p>
<ol>
<li>
<p><strong>Check Status:</strong></p>
<pre><code class="language-bash">git status
</code></pre>
</li>
<li>
<p><strong>Stage Changes:</strong></p>
<pre><code class="language-bash">git add .
</code></pre>
</li>
<li>
<p><strong>Commit:</strong></p>
<pre><code class="language-bash">git commit -m "Your descriptive message here"
</code></pre>
</li>
<li>
<p><strong>Push:</strong></p>
<pre><code class="language-bash">git push origin main
</code></pre>
</li>
</ol>
<hr>
<h2>5. Removing Files and Directories</h2>
<h3>Remove a File</h3>
<pre><code class="language-bash">git rm &lt;filename&gt;
git commit -m "Remove &lt;filename&gt;"
</code></pre>
<h3>Remove a Directory</h3>
<pre><code class="language-bash">git rm -r &lt;directory_name&gt;/
git commit -m "Remove directory &lt;directory_name&gt;"
</code></pre>
<blockquote>
<p><strong>Note:</strong> If you only want to remove the item from GitHub (remote) but <strong>keep</strong> the file on your local computer, use the <code>--cached</code> flag:</p>
<pre><code class="language-bash">git rm -r --cached &lt;directory_name&gt;/
</code></pre>
</blockquote>
<hr>
<h2>6. Handling Merge Conflicts</h2>
<p>If you work on different computers, your local history might get out of sync. If <code>git push</code> fails:</p>
<ol>
<li>
<p><strong>Pull the latest:</strong></p>
<pre><code class="language-bash">git pull origin main
</code></pre>
</li>
<li>
<p><strong>Resolve:</strong> Open conflicted files in your editor, remove the conflict markers (<code>&lt;&lt;&lt;&lt;&lt;&lt;&lt;</code>, <code>=======</code>, <code>&gt;&gt;&gt;&gt;&gt;&gt;&gt;</code>), and choose the code to keep.</p>
</li>
<li>
<p><strong>Finalize:</strong></p>
<pre><code class="language-bash">git add .
git commit -m "Resolved merge conflict"
git push origin main
</code></pre>
</li>
</ol>
<hr>
<h2>7. Quick Reference</h2>

Action | Command
-- | --
Authenticate CLI | gh auth login
Initialize Local Git | git init -b main
Create Private Remote | gh repo create <name> --private --source=. --remote=origin --push
Check Status | git status
Stage All Changes | git add .
Commit Changes | git commit -m "Message"
Push to GitHub | git push origin main
Pull from GitHub | git pull origin main
Delete File | git rm <filename>
Delete Directory | git rm -r <dirname>

</body></html><!--EndFragment-->
</body>
</html>