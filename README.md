<h1 align="center">VODKA</h1>
<p align="center"><strong>File conversion and compression for Windows</strong><br>
Convert one file or a whole batch from the File Explorer context menu.</p>
<hr>

<h2>Features</h2>
<ul>
  <li><strong>Explorer integration</strong> — Right-click files to access conversion options.</li>
  <li><strong>Batch processing</strong> — Apply one action to every selected file.</li>
  <li><strong>Compression</strong> — Reduce file sizes for storage or sharing.</li>
</ul>

<h3>Media and documents</h3>
<table>
  <thead>
    <tr><th align="left">File type</th><th align="left">Available actions</th></tr>
  </thead>
  <tbody>
    <tr><td>Video</td><td>Convert clips or compress recordings.</td></tr>
    <tr><td>Audio</td><td>Convert tracks between audio formats.</td></tr>
    <tr><td>Images</td><td>Edit images or convert multiple photos at once.</td></tr>
    <tr><td>PDF</td><td>Edit PDF documents.</td></tr>
    <tr><td>Audio CD</td><td>Extract tracks and save them as audio files.</td></tr>
  </tbody>
</table>

<h2>Getting started</h2>
<ol>
  <li>Run the VODKA installer on Windows.</li>
  <li>Open File Explorer and select one or more files.</li>
  <li>Right-click the selection.</li>
  <li>Choose an output format or a compression option.</li>
</ol>
<p><strong>Selection shortcuts</strong><br>
Hold <kbd>Ctrl</kbd> to pick individual files or <kbd>Shift</kbd> to select a range.</p>

<h2>Troubleshooting</h2>
<table>
  <thead>
    <tr><th align="left">Problem</th><th align="left">What to try</th></tr>
  </thead>
  <tbody>
    <tr><td>Missing menu entry</td><td>Restart File Explorer after installation.</td></tr>
    <tr><td>Missing conversion option</td><td>Check the available actions for a single file of that type.</td></tr>
    <tr><td>Batch conversion fails</td><td>Retry in smaller groups to isolate the file causing the error.</td></tr>
    <tr><td>Output file will not open</td><td>Check whether the destination app supports the output format.</td></tr>
  </tbody>
</table>

<h2>Localization</h2>
<details>
  <summary>View available translations</summary>
  <ul>
    <li>Arabic, Brazilian Portuguese, Czech, German, Greek, Hebrew</li>
    <li>Hindi, Hungarian, Indonesian, Italian, Japanese, Korean</li>
    <li>Persian, Polish, Portuguese, Russian, Serbian, Simplified Chinese</li>
    <li>Spanish, Swedish, Traditional Chinese, Turkish, Urdu, Vietnamese</li>
  </ul>
</details>

<h2>Development</h2>
<h3>Build requirements</h3>
<table>
  <thead>
    <tr><th align="left">Component</th><th align="left">Required tools</th></tr>
  </thead>
  <tbody>
    <tr><td>Desktop application and Explorer extension</td><td>Visual Studio 2022</td></tr>
    <tr><td>Installer</td><td>WiX Toolset 5, restored through NuGet</td></tr>
    <tr><td>Installer project integration</td><td>HeatWave Community Edition for Visual Studio</td></tr>
    <tr><td>Code signing</td><td>Windows SDK Signing Tools for Desktop Apps</td></tr>
  </tbody>
</table>

<h3>Build from source</h3>
<ol>
  <li>Open the solution in Visual Studio 2022.</li>
  <li>Restore the NuGet packages.</li>
  <li>Select the <code>Release</code> configuration.</li>
  <li>Build the desktop application and the Explorer extension.</li>
  <li>Build the installer project to create the installation package.</li>
</ol>

<details>
  <summary>Technical overview</summary>
  <ul>
    <li><strong>Windows shell extension</strong> — Adds actions to the File Explorer context menu.</li>
    <li><strong>Conversion tools</strong> — Process audio, video, images, and PDFs.</li>
    <li><strong>Audio CD reader</strong> — Extracts tracks from audio CDs.</li>
    <li><strong>WPF interface</strong> — Displays Markdown content and animated GIFs.</li>
  </ul>
</details>

<h2>Contributing</h2>
<ul>
  <li><strong>Bug reports</strong> — Include your Windows version, input format, selected action, and error message.</li>
  <li><strong>Feature requests</strong> — Describe the input files and the result you want.</li>
  <li><strong>Translations</strong> — Include the language, current wording, and suggested correction.</li>
  <li><strong>Code changes</strong> — Explain what changed and how you tested it.</li>
</ul>

<h2>License</h2>
<p>VODKA is licensed under the MIT License.</p>
