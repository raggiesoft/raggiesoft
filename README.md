# Hi, I'm Michael P. Ragsdale (`@raggiesoft`)

**Full-Stack Web Developer, Native Systems & Web Accessibility Engineer**  
**[Portfolio (`michaelpragsdale.com`)](https://michaelpragsdale.com)** · **[Developer Hub (`raggiesoft.dev`)](https://raggiesoft.dev)** · **[Contact (`hello@michaelpragsdale.com`)](mailto:hello@michaelpragsdale.com)**

---

## Flagship Engineering Project — [RaggieSoft Installer Studio](https://github.com/raggiesoft/installer-studio)

**Install Without Limits.** Since writing my first Visual Basic 6.0 application in 1998, I spent 28 years shipping Windows software across more than a dozen packaging tools—never finding one that didn't force a painful tradeoff between multi-gigabyte bloat, 32-bit legacy debt, opaque binary project files, steep XML boilerplate, or broken Dark Mode and screen-reader accessibility.

So I built the Windows packaging suite I always wished existed from first principles: a **zero-dependency, static `/MT` native Win32 C++20** Visual IDE, relational `.msi`/`.msm`/`.mst`/`.msp` compiler, `LZMS` bootstrapper, 64-bit SQL inspector, and offline `F1` Help Viewer for **`x64`** and **`ARM64`** Windows 11—with **Community Edition permanently maintaining 100% technical feature parity with Premier**.

<p align="center">
  <a href="https://github.com/raggiesoft/installer-studio">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://assets.raggiesoft.com/desktop-apps/windows/apps/installer-studio/screenshots/setupwizard-setup-type.png">
      <source media="(prefers-color-scheme: light)" srcset="https://assets.raggiesoft.com/desktop-apps/windows/apps/installer-studio/screenshots/setupwizard-setup-type-light.png">
      <img alt="RaggieSoft Installer Studio SetupWizard.exe running natively on Windows 11 — automatically adapts to your GitHub Dark or Light theme" src="https://assets.raggiesoft.com/desktop-apps/windows/apps/installer-studio/screenshots/setupwizard-setup-type.png" width="640">
    </picture>
  </a>
</p>

- **Zero Runtime Dependencies**: Five static `/MT` C++20 executables (`InstallerStudio.exe`, `instbuild.exe`, `SetupWizard.exe`, `msiprism.exe`, and `RaggieSoftHelp.exe`) calling stock `System32` APIs (`msi.dll`, `cabinet.dll` `LZMS`, `gdiplus.dll`, and `Msftedit.dll`).
- **Live OS Dark Mode & Code-Level WCAG 2.2 AA**: Custom-subclassed Win32 push buttons, option cards, checkboxes, and report headers preserving native Windows UI Automation semantics (`Narrator`, `NVDA`, `JAWS`), sub-16ms `WM_SETTINGCHANGE(ImmersiveColorSet)` Light/Dark hot-swapping, `SPI_GETHIGHCONTRAST` overrides, and automated HTML5 **VPAT 2.5** reports (`--emit-vpat`).
- **AI-Agent Native**: Plain-text comment-preserving `.rsip` projects, `.rsis` suites, and `.rsii` includes paired with compiler-emitted [`/llms-full.txt`](https://raggiesoftstudio.com/llms-full.txt) and `SKILL.md` specs (`--emit-ai-spec`).

**[Explore the C++20 Source →](https://github.com/raggiesoft/installer-studio)** · **[Product Portal & Gallery (`raggiesoftstudio.com`)](https://raggiesoftstudio.com)** · **[Public Engineering Roadmap](https://raggiesoftstudio.com/roadmap)** · **[Changelog (`v0.9.2`)](https://raggiesoftstudio.com/changelog)**

---

## Companion Open-Source Suites & Frameworks

| Project | Stack | Highlights |
| :--- | :--- | :--- |
| **[RaggieSoft Accessibility Studio](https://github.com/raggiesoft/accessibility-studio)** | `C# / .NET 11` · WinForms + Monaco | Source-level WCAG 2.2 AA & Revised Section 508 web engineering IDE + headless OASIS SARIF 2.1.0 CI scanner ([raggiesoftstudio.com/accessibility-studio](https://raggiesoftstudio.com/accessibility-studio)). |
| **[Help Studio, Showcase Studio & RaggieScript v1.3](https://raggiesoftstudio.com/help-studio)** | `Win32 C++20` · `LSP` · `.NET` | Zero-dependency `.CHM`/`.HLP` decompilers, Reference Portal SSG, shared C++20 2D WYSIWYG canvas, `< 5ms` `F1` IPC, and 31-namespace `RSWBC2` bytecode VM + LSP ([raggiesoft.dev](https://raggiesoft.dev)). |
| **[Stardust Engine CMS](https://github.com/raggiesoft/stardust-engine-cms)** | `PHP 8.5` MVC · Vanilla JS SPA | Zero-database flat-file MVC framework with hierarchical JSON routing, persistent audio SPA transitions, and WCAG 2.1 AA theming. |
| **[RaggieSoft StoreTrainer](https://github.com/raggiesoft/storetrainer)** | `VB6` · `.NET 11` WPF · `C++20` | Preserved pre-AI Visual Basic 6.0 desktop utility alongside its modern `.NET` WPF v2.0 edition ([storetrainer.raggiesoft.com](https://storetrainer.raggiesoft.com)). |
| **[Engineering Portfolio](https://github.com/raggiesoft/raggiesoft-portfolio)** | `Angular 19` Zoneless Signals | Live architecture case studies across 21 decoupled production web applications ([michaelpragsdale.com](https://michaelpragsdale.com)). |
