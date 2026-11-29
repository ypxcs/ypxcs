<!--
The banner is an ansi code fence: the colours are ESC[..m escapes, which
GitHub maps onto its own themed palette, so it reads correctly in light and
dark. The monogram and all text are plain characters - nothing is an image.
The stack row uses shields.io for-the-badge badges. Their brand colours are
fixed, so a single badge works on either GitHub theme - no light/dark asset
pairing and nothing to redraw when a logo changes.
The project grid is raw HTML rather than a pipe table, deliberately:
  - a pipe table always gets a <thead>, which would show as a row of empty
    bordered cells above the cards;
  - each row sits in its own <tbody> so that tr:nth-child(2n) never matches
    and the second row of cards is not shaded like a selected row;
  - width="33%" and valign="top" are the only layout controls GitHub keeps
    (style and class are stripped), and they are what make the three cards
    equal width across the line. Card height comes from content, not CSS:
    each card carries a description and a stack line, plus a trailing
    &nbsp; line so the taller cells do not collapse.
-->

```ansi
[95m██╗   ██╗[0m
[95m╚██╗ ██╔╝[0m
[95m ╚████╔╝ [0m   [1;94mYASH PATEL[0m
[95m  ╚██╔╝  [0m   [90mlocal-first · offline by default[0m
[95m   ██║   [0m   [90mmedia, desktop & terminal tools[0m
[95m   ╚═╝   [0m
```

<img src="https://img.shields.io/badge/Rust-CE422B?style=for-the-badge&logo=rust&logoColor=white" alt="Rust"> <img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="Go"> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"> <img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart"> <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white" alt="C++"> <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin"> <img src="https://img.shields.io/badge/F%23-378BBA?style=for-the-badge&logo=fsharp&logoColor=white" alt="F#"> <img src="https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt="C#"><br>
<img src="https://img.shields.io/badge/Tauri%202-24C8DB?style=for-the-badge&logo=tauri&logoColor=white" alt="Tauri 2"> <img src="https://img.shields.io/badge/SolidJS-2C4F7C?style=for-the-badge&logo=solid&logoColor=white" alt="SolidJS"> <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter"> <img src="https://img.shields.io/badge/Qt%206-41CD52?style=for-the-badge&logo=qt&logoColor=white" alt="Qt 6"> <img src="https://img.shields.io/badge/Yew-96B03B?style=for-the-badge&logo=yew&logoColor=white" alt="Yew"> <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js">

<table width="100%">
<tbody><tr><td width="33%" valign="top"><a href="https://github.com/ypxcs/ffwiz"><strong>ffwiz</strong></a><br><sub>terminal wizard that builds correct ffmpeg commands from YAML tasks</sub><br><sub><code>Go</code> <code>Bubble Tea</code> <code>YAML</code></sub><br>&nbsp;</td><td width="33%" valign="top"><a href="https://github.com/ypxcs/Sonora"><strong>Sonora</strong></a><br><sub>offline text-to-speech desktop app (Kokoro-82M), no network</sub><br><sub><code>Rust</code> <code>Tauri 2</code> <code>SolidJS</code></sub><br>&nbsp;</td><td width="33%" valign="top"><a href="https://github.com/ypxcs/ffmpegcut"><strong>ffmpegcut</strong></a><br><sub>frame-accurate, lossless video clip cutter</sub><br><sub><code>Rust</code> <code>Tauri 2</code> <code>SolidJS</code></sub><br>&nbsp;</td></tr></tbody>
<tbody><tr><td width="33%" valign="top"><a href="https://github.com/ypxcs/opencode-session-history"><strong>opencode-session-history</strong></a><br><sub>OpenCode V2 plugin that adds a Session History sidebar</sub><br><sub><code>TypeScript</code> <code>Node.js</code></sub><br>&nbsp;</td><td width="33%" valign="top"><a href="https://github.com/ypxcs/trackfit"><strong>trackfit</strong></a><br><sub>local-only timed workout tracker</sub><br><sub><code>Dart</code> <code>Flutter</code></sub><br>&nbsp;</td><td width="33%" valign="top"></td></tr></tbody>
</table>

<a href="https://www.linkedin.com/in/ypxcs"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
