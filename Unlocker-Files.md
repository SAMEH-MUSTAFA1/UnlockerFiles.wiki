<message-content><h1>Unlocker Files — Wiki</h1>
<p>Welcome to the <strong>Unlocker Files</strong> wiki. This guide covers installation, command-line helper usage, Windows Explorer integration, internal architecture, and troubleshooting for <strong>Unlocker Files</strong> (<code>SAMEH-MUSTAFA1/UnlockerFiles</code>), a lightweight C# (<code>.NET Framework 4.x</code> / WinForms) utility that identifies and terminates processes locking files or folders using the Windows Restart Manager API (<code>rstrtmgr.dll</code>).</p>
<h2>Quick Navigation</h2>
<ul>
<li><a href="https://www.google.com/search?q=%23overview--screenshots">Overview &amp; Screenshots</a></li>
<li><a href="https://www.google.com/search?q=%23installation--building-from-source">Installation &amp; Building from Source</a></li>
<li><a href="https://www.google.com/search?q=%23using-the-gui">Using the GUI</a></li>
<li><a href="https://www.google.com/search?q=%23cli--explorer-helper-modes">CLI &amp; Explorer Helper Modes</a></li>
<li><a href="https://www.google.com/search?q=%23windows-explorer-context-menu-setup">Windows Explorer Context Menu Setup</a></li>
<li><a href="https://www.google.com/search?q=%23architecture--internals">Architecture &amp; Internals</a></li>
<li><a href="https://www.google.com/search?q=%23known-limitations--safety">Known Limitations &amp; Safety</a></li>
</ul>
<h2>Overview &amp; Screenshots</h2>
<p><strong>Unlocker Files</strong> queries Windows&#39; native Restart Manager session APIs without requiring third-party kernel drivers or external runtime dependencies. It shows locking process details—such as Process Name, PID, Executable Path, Start Time, CPU Time, Working Set (KB), Main Window Title, Responding status, and Session ID—and lets you terminate locking processes safely.</p>
<h3>Main Application Window</h3>
<h3>Windows Explorer Context Menu Integration</h3>
<h2>Installation &amp; Building from Source</h2>
<h3>Option 1: Release / Prebuilt Binary</h3>
<ol>
<li>Download <code>UnlockerFiles-Setup.exe</code> from the <a href="https://github.com/SAMEH-MUSTAFA1/UnlockerFiles/releases">Releases</a> page, or use <code>src/UnlockerFiles.exe</code> directly.</li>
<li>Run the installer or executable. Launch <strong>As Administrator</strong> if you need to inspect or terminate elevated or protected processes, or when registering Explorer context menus system-wide.</li>
</ol>
<h3>Option 2: Compile with <code>csc.exe</code></h3>
<p><strong>Prerequisites:</strong> Windows with <code>.NET Framework 4.x</code> installed (<code>csc.exe</code> available under <code>%WINDIR%\Microsoft.NET\Framework64\v4.0.30319\</code> or <code>%WINDIR%\Microsoft.NET\Framework\v4.0.30319\</code>).</p>
<p>Run <code>BUILD.CMD</code> inside <code>src/</code>:</p>
<pre>csc.exe /nologo /target:winexe /platform:anycpu /optimize+ /warn:4 ^
  /out:UnlockerFiles.exe ^
  /win32icon:unblock.ico ^
  /win32manifest:app.manifest ^
  /reference:System.dll ^
  /reference:System.Core.dll ^
  /reference:System.Drawing.dll ^
  /reference:System.Windows.Forms.dll ^
  Program.cs AssemblyInfo.cs
</pre>
<p>Targeting <code>anycpu</code> allows the executable to run natively as a 64-bit process on 64-bit Windows, reducing cross-bitness access errors when inspecting 64-bit processes.</p>
<h2>Using the GUI</h2>
<ol>
<li>Open <code>UnlockerFiles.exe</code> (optionally pass an initial file or folder path as the first command-line argument).</li>
<li>Choose a target via <strong>Select File</strong> or <strong>Select Folder</strong>, or type/paste a path into the path box.</li>
<li>Click <strong>Scan Locks</strong> to enumerate handles and populate the process table.</li>
<li>Inspect or act on a locking process:<ul>
<li>Select a row and click <strong>Terminate Selected Process</strong>, or</li>
<li>Right-click a row in the process list for <strong>Show Process Info...</strong>, <strong>Copy Executable Path</strong>, or <strong>Terminate Process</strong>.</li>
<li>Right-click the path box for <strong>Cut</strong>, <strong>Copy</strong>, <strong>Paste</strong>, <strong>Copy Path</strong>, or <strong>Show Locking Apps Info...</strong>.</li>
</ul>
</li>
</ol>
<h2>CLI &amp; Explorer Helper Modes</h2>
<p><code>Program.Main(string[] args)</code> supports both interactive GUI launch and headless <code>/action:</code> helper calls designed for Windows Explorer commands:</p>

Mode / Syntax | Behavior
-- | --
UnlockerFiles.exe "<path>" | Launches MainForm and pre-fills <path> if it exists on disk.
UnlockerFiles.exe /action:info "<path>" | Queries locking processes and displays a summary dialog with PIDs, executable paths, and start times.
UnlockerFiles.exe /action:copyexe "<path>" | Copies locking executable paths to the clipboard (falling back to <path> if none are found or accessible).
UnlockerFiles.exe /action:terminate "<path>" | Lists locking processes, prompts for confirmation, calls Kill() and WaitForExit(3000), and reports per-process results.


<h2>Windows Explorer Context Menu Setup</h2>
<p>If you install manually or want custom registry entries, adjust the paths to match your installation directory and import a <code>.reg</code> file:</p>
<pre>Windows Registry Editor Version 5.00

; ==================== FILES ====================

[HKEY_CLASSES_ROOT\*\shell\FileLockFinderInfo]
@=&quot;Show Process Info&quot;
&quot;Icon&quot;=&quot;C:\\Program Files\\Unlocker Files\\unblock.ico&quot;

[HKEY_CLASSES_ROOT\*\shell\FileLockFinderInfo\command]
@=&quot;\&quot;C:\\Program Files\\Unlocker Files\\UnlockerFiles.exe\&quot; \&quot;/action:info\&quot; \&quot;%1\&quot;&quot;

[HKEY_CLASSES_ROOT\*\shell\FileLockFinderCopyExe]
@=&quot;Copy Executable Path&quot;
&quot;Icon&quot;=&quot;C:\\Program Files\\Unlocker Files\\unblock.ico&quot;

[HKEY_CLASSES_ROOT\*\shell\FileLockFinderCopyExe\command]
@=&quot;\&quot;C:\\Program Files\\Unlocker Files\\UnlockerFiles.exe\&quot; \&quot;/action:copyexe\&quot; \&quot;%1\&quot;&quot;

[HKEY_CLASSES_ROOT\*\shell\FileLockFinderTerminate]
@=&quot;Terminate Process&quot;
&quot;Icon&quot;=&quot;C:\\Program Files\\Unlocker Files\\unblock.ico&quot;

[HKEY_CLASSES_ROOT\*\shell\FileLockFinderTerminate\command]
@=&quot;\&quot;C:\\Program Files\\Unlocker Files\\UnlockerFiles.exe\&quot; \&quot;/action:terminate\&quot; \&quot;%1\&quot;&quot;

; ==================== FOLDERS ====================

[HKEY_CLASSES_ROOT\Directory\shell\FileLockFinderInfo]
@=&quot;Show Process Info&quot;
&quot;Icon&quot;=&quot;C:\\Program Files\\Unlocker Files\\unblock.ico&quot;

[HKEY_CLASSES_ROOT\Directory\shell\FileLockFinderInfo\command]
@=&quot;\&quot;C:\\Program Files\\Unlocker Files\\UnlockerFiles.exe\&quot; \&quot;/action:info\&quot; \&quot;%V\&quot;&quot;

[HKEY_CLASSES_ROOT\Directory\shell\FileLockFinderCopyExe]
@=&quot;Copy Executable Path&quot;
&quot;Icon&quot;=&quot;C:\\Program Files\\Unlocker Files\\unblock.ico&quot;

[HKEY_CLASSES_ROOT\Directory\shell\FileLockFinderCopyExe\command]
@=&quot;\&quot;C:\\Program Files\\Unlocker Files\\UnlockerFiles.exe\&quot; \&quot;/action:copyexe\&quot; \&quot;%V\&quot;&quot;

[HKEY_CLASSES_ROOT\Directory\shell\FileLockFinderTerminate]
@=&quot;Terminate Process&quot;
&quot;Icon&quot;=&quot;C:\\Program Files\\Unlocker Files\\Unblock.ico&quot;

[HKEY_CLASSES_ROOT\Directory\shell\FileLockFinderTerminate\command]
@=&quot;\&quot;C:\\Program Files\\Unlocker Files\\UnlockerFiles.exe\&quot; \&quot;/action:terminate\&quot; \&quot;%V\&quot;&quot;
</pre>
<h2>Architecture &amp; Internals</h2>
<p>All core logic resides in <code>src/Program.cs</code> under <code>WinFormsFileLockFinder</code>, organized into three classes:</p>
<ol>
<li><strong><code>Program</code> (Entry Point &amp; Dispatcher):</strong> Parses <code>/action:</code> arguments for headless execution (<code>RunHelperAction</code>) or starts <code>MainForm</code> with an optional initial path.</li>
<li><strong><code>LockFinder</code> (Restart Manager P/Invoke Wrapper):</strong><ul>
<li>Collects target files via <code>Directory.GetFiles(path, &quot;*&quot;, SearchOption.AllDirectories)</code> for directories (falling back to <code>SearchOption.TopDirectoryOnly</code> if recursive scanning throws) or <code>[ path ]</code> for a single file.</li>
<li>Opens a Restart Manager session with <code>RmStartSession</code> using a unique <code>Guid</code> key and guarantees cleanup via <code>RmEndSession</code> in a <code>finally</code> block.</li>
<li>Registers file paths in batches of <strong>256</strong> via <code>RmRegisterResources</code>.</li>
<li>Executes a two-pass <code>RmGetList</code> query: first with a null buffer to obtain <code>pnProcInfoNeeded</code> (handling <code>ERROR_MORE_DATA</code> = <code>234</code>), then with a sized <code>RM_PROCESS_INFO</code> array.</li>
<li>Deduplicates processes by PID using a <code>HashSet&lt;int&gt;</code> and guards metadata reads (<code>TryGetMainModulePath</code>, <code>SafeGet</code>) against access-denied or cross-bitness exceptions.</li>
</ul>
</li>
<li><strong><code>MainForm</code> (WinForms UI):</strong><ul>
<li>Lays out controls programmatically with <code>TableLayoutPanel</code>, <code>FlowLayoutPanel</code>, and <code>AutoScaleMode.Font</code>.</li>
<li>Loads the window icon from an embedded Base64 string via <code>LoadIconFromBase64</code>.</li>
<li>Synchronizes status messages across <code>_statusLabel</code> and <code>_statusBarStatus</code> through <code>SetStatus</code>, and populates the <strong>About</strong> dialog using <code>GetAssemblyDescription</code> and <code>GetAssemblyCopyright</code> from <code>AssemblyInfo.cs</code>.</li>
</ul>
</li>
</ol>
<h2>Known Limitations &amp; Safety</h2>
<ul>
<li><strong>Current Working Directory (CWD) Locks:</strong> Windows Restart Manager tracks open file handles. A folder held open solely as a process&#39;s working directory—without an open file handle inside it—may not appear in lock results.</li>
<li><strong>Immediate Termination (<code>Process.Kill()</code>):</strong> Terminating a process kills it immediately without prompting applications to save unsaved work. Save open work in affected programs before terminating.</li>
</ul>
</message-content>Unlocker Files — Wiki
Welcome to the Unlocker Files wiki. This guide covers installation, command-line helper usage, Windows Explorer integration, internal architecture, and troubleshooting for Unlocker Files (SAMEH-MUSTAFA1/UnlockerFiles), a lightweight C# (.NET Framework 4.x / WinForms) utility that identifies and terminates processes locking files or folders using the Windows Restart Manager API (rstrtmgr.dll).
Quick Navigation
 * [Overview & Screenshots](https://www.google.com/search?q=%23overview--screenshots)
 * [Installation & Building from Source](https://www.google.com/search?q=%23installation--building-from-source)
 * [Using the GUI](https://www.google.com/search?q=%23using-the-gui)
 * [CLI & Explorer Helper Modes](https://www.google.com/search?q=%23cli--explorer-helper-modes)
 * [Windows Explorer Context Menu Setup](https://www.google.com/search?q=%23windows-explorer-context-menu-setup)
 * [Architecture & Internals](https://www.google.com/search?q=%23architecture--internals)
 * [Known Limitations & Safety](https://www.google.com/search?q=%23known-limitations--safety)
Overview & Screenshots
Unlocker Files queries Windows' native Restart Manager session APIs without requiring third-party kernel drivers or external runtime dependencies. It shows locking process details—such as Process Name, PID, Executable Path, Start Time, CPU Time, Working Set (KB), Main Window Title, Responding status, and Session ID—and lets you terminate locking processes safely.
Main Application Window
Windows Explorer Context Menu Integration
Installation & Building from Source
Option 1: Release / Prebuilt Binary
 * Download UnlockerFiles-Setup.exe from the [Releases](https://github.com/SAMEH-MUSTAFA1/UnlockerFiles/releases) page, or use src/UnlockerFiles.exe directly.
 * Run the installer or executable. Launch As Administrator if you need to inspect or terminate elevated or protected processes, or when registering Explorer context menus system-wide.
Option 2: Compile with csc.exe
Prerequisites: Windows with .NET Framework 4.x installed (csc.exe available under %WINDIR%\Microsoft.NET\Framework64\v4.0.30319\ or %WINDIR%\Microsoft.NET\Framework\v4.0.30319\).
Run BUILD.CMD inside src/:
csc.exe /nologo /target:winexe /platform:anycpu /optimize+ /warn:4 ^
  /out:UnlockerFiles.exe ^
  /win32icon:unblock.ico ^
  /win32manifest:app.manifest ^
  /reference:System.dll ^
  /reference:System.Core.dll ^
  /reference:System.Drawing.dll ^
  /reference:System.Windows.Forms.dll ^
  Program.cs AssemblyInfo.cs

Targeting anycpu allows the executable to run natively as a 64-bit process on 64-bit Windows, reducing cross-bitness access errors when inspecting 64-bit processes.
Using the GUI
 * Open UnlockerFiles.exe (optionally pass an initial file or folder path as the first command-line argument).
 * Choose a target via Select File or Select Folder, or type/paste a path into the path box.
 * Click Scan Locks to enumerate handles and populate the process table.
 * Inspect or act on a locking process:
   * Select a row and click Terminate Selected Process, or
   * Right-click a row in the process list for Show Process Info..., Copy Executable Path, or Terminate Process.
   * Right-click the path box for Cut, Copy, Paste, Copy Path, or Show Locking Apps Info....
CLI & Explorer Helper Modes
Program.Main(string[] args) supports both interactive GUI launch and headless /action: helper calls designed for Windows Explorer commands:
| Mode / Syntax | Behavior |
|---|---|
| UnlockerFiles.exe "<path>" | Launches MainForm and pre-fills <path> if it exists on disk. |
| UnlockerFiles.exe /action:info "<path>" | Queries locking processes and displays a summary dialog with PIDs, executable paths, and start times. |
| UnlockerFiles.exe /action:copyexe "<path>" | Copies locking executable paths to the clipboard (falling back to <path> if none are found or accessible). |
| UnlockerFiles.exe /action:terminate "<path>" | Lists locking processes, prompts for confirmation, calls Kill() and WaitForExit(3000), and reports per-process results. |
Windows Explorer Context Menu Setup
If you install manually or want custom registry entries, adjust the paths to match your installation directory and import a .reg file:
Windows Registry Editor Version 5.00

; ==================== FILES ====================

[HKEY_CLASSES_ROOT\*\shell\FileLockFinderInfo]
@="Show Process Info"
"Icon"="C:\\Program Files\\Unlocker Files\\unblock.ico"

[HKEY_CLASSES_ROOT\*\shell\FileLockFinderInfo\command]
@="\"C:\\Program Files\\Unlocker Files\\UnlockerFiles.exe\" \"/action:info\" \"%1\""

[HKEY_CLASSES_ROOT\*\shell\FileLockFinderCopyExe]
@="Copy Executable Path"
"Icon"="C:\\Program Files\\Unlocker Files\\unblock.ico"

[HKEY_CLASSES_ROOT\*\shell\FileLockFinderCopyExe\command]
@="\"C:\\Program Files\\Unlocker Files\\UnlockerFiles.exe\" \"/action:copyexe\" \"%1\""

[HKEY_CLASSES_ROOT\*\shell\FileLockFinderTerminate]
@="Terminate Process"
"Icon"="C:\\Program Files\\Unlocker Files\\unblock.ico"

[HKEY_CLASSES_ROOT\*\shell\FileLockFinderTerminate\command]
@="\"C:\\Program Files\\Unlocker Files\\UnlockerFiles.exe\" \"/action:terminate\" \"%1\""

; ==================== FOLDERS ====================

[HKEY_CLASSES_ROOT\Directory\shell\FileLockFinderInfo]
@="Show Process Info"
"Icon"="C:\\Program Files\\Unlocker Files\\unblock.ico"

[HKEY_CLASSES_ROOT\Directory\shell\FileLockFinderInfo\command]
@="\"C:\\Program Files\\Unlocker Files\\UnlockerFiles.exe\" \"/action:info\" \"%V\""

[HKEY_CLASSES_ROOT\Directory\shell\FileLockFinderCopyExe]
@="Copy Executable Path"
"Icon"="C:\\Program Files\\Unlocker Files\\unblock.ico"

[HKEY_CLASSES_ROOT\Directory\shell\FileLockFinderCopyExe\command]
@="\"C:\\Program Files\\Unlocker Files\\UnlockerFiles.exe\" \"/action:copyexe\" \"%V\""

[HKEY_CLASSES_ROOT\Directory\shell\FileLockFinderTerminate]
@="Terminate Process"
"Icon"="C:\\Program Files\\Unlocker Files\\Unblock.ico"

[HKEY_CLASSES_ROOT\Directory\shell\FileLockFinderTerminate\command]
@="\"C:\\Program Files\\Unlocker Files\\UnlockerFiles.exe\" \"/action:terminate\" \"%V\""

Architecture & Internals
All core logic resides in src/Program.cs under WinFormsFileLockFinder, organized into three classes:
 * Program (Entry Point & Dispatcher): Parses /action: arguments for headless execution (RunHelperAction) or starts MainForm with an optional initial path.
 * LockFinder (Restart Manager P/Invoke Wrapper):
   * Collects target files via Directory.GetFiles(path, "*", SearchOption.AllDirectories) for directories (falling back to SearchOption.TopDirectoryOnly if recursive scanning throws) or [ path ] for a single file.
   * Opens a Restart Manager session with RmStartSession using a unique Guid key and guarantees cleanup via RmEndSession in a finally block.
   * Registers file paths in batches of 256 via RmRegisterResources.
   * Executes a two-pass RmGetList query: first with a null buffer to obtain pnProcInfoNeeded (handling ERROR_MORE_DATA = 234), then with a sized RM_PROCESS_INFO array.
   * Deduplicates processes by PID using a HashSet<int> and guards metadata reads (TryGetMainModulePath, SafeGet) against access-denied or cross-bitness exceptions.
 * MainForm (WinForms UI):
   * Lays out controls programmatically with TableLayoutPanel, FlowLayoutPanel, and AutoScaleMode.Font.
   * Loads the window icon from an embedded Base64 string via LoadIconFromBase64.
   * Synchronizes status messages across _statusLabel and _statusBarStatus through SetStatus, and populates the About dialog using GetAssemblyDescription and GetAssemblyCopyright from AssemblyInfo.cs.
Known Limitations & Safety
 * Current Working Directory (CWD) Locks: Windows Restart Manager tracks open file handles. A folder held open solely as a process's working directory—without an open file handle inside it—may not appear in lock results.
 * Immediate Termination (Process.Kill()): Terminating a process kills it immediately without prompting applications to save unsaved work. Save open work in affected programs before terminating.