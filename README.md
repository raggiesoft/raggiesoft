# Hi, I'm Michael P. Ragsdale (`@raggiesoft`)

**Full-Stack Web Developer, Native Systems & Web Accessibility Engineer**  
**[Portfolio (`michaelpragsdale.com`)](https://michaelpragsdale.com)** · **[Developer Hub (`raggiesoft.dev`)](https://raggiesoft.dev)** · **[Contact (`hello@michaelpragsdale.com`)](mailto:hello@michaelpragsdale.com)**

---

## Flagship Engineering Project — [RaggieSoft Installer Studio](https://raggiesoftstudio.com)

**Install Without Limits.** Since writing my first Visual Basic 6.0 application in 1998, I spent 28 years shipping Windows software across legacy packaging suites—never finding one that didn't force a painful tradeoff between multi-gigabyte bloat, 32-bit legacy debt, opaque binary project files, steep XML boilerplate, or broken Dark Mode and screen-reader accessibility.

So I built a modern Windows packaging suite from first principles: a **zero-dependency, static `/MT` native Win32 C++20** Visual IDE, relational `.msi`/`.msm`/`.mst`/`.msp` compiler, `LZMS` bootstrapper, 64-bit SQL inspector, and offline `F1` Help Viewer for **`x64`** and **`ARM64`** Windows 11—currently available in **Open Technical Preview (`v0.1.0`)**, with an organization-scaled **Community**, **Professional**, and **Enterprise & CI/CD** licensing model.

<p align="center">
  <a href="https://raggiesoftstudio.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://assets.raggiesoft.com/desktop-apps/windows/apps/installer-studio/screenshots/setupwizard-setup-type.png">
      <source media="(prefers-color-scheme: light)" srcset="https://assets.raggiesoft.com/desktop-apps/windows/apps/installer-studio/screenshots/setupwizard-setup-type-light.png">
      <img alt="RaggieSoft Installer Studio SetupWizard.exe running natively on Windows 11 — automatically adapts to your GitHub Dark or Light theme" src="https://assets.raggiesoft.com/desktop-apps/windows/apps/installer-studio/screenshots/setupwizard-setup-type.png" width="640">
    </picture>
  </a>
</p>

- **Zero Runtime Dependencies**: Native static `/MT` C++20 executables (`InstallerStudio.exe`, `instbuild.exe`, `SetupWizard.exe`, `msiprism.exe`, and `RaggieSoftHelp.exe`) calling stock `System32` APIs (`msi.dll`, `cabinet.dll` `LZMS`, `gdiplus.dll`, and `Msftedit.dll`).
- **Live OS Dark Mode & Code-Level WCAG 2.2 AA**: Custom-subclassed Win32 push buttons, option cards, checkboxes, and report headers preserving native Windows UI Automation semantics (`Narrator`, `NVDA`, `JAWS`), sub-16ms `WM_SETTINGCHANGE(ImmersiveColorSet)` Light/Dark hot-swapping, `SPI_GETHIGHCONTRAST` overrides, and automated HTML5 **VPAT 2.5** reports (`--emit-vpat`).
- **AI-Agent Native**: Plain-text comment-preserving `.rsip` projects, `.rsis` suites, and `.rsii` includes paired with compiler-emitted [`/llms-full.txt`](https://raggiesoftstudio.com/llms-full.txt) and `SKILL.md` specs (`--emit-ai-spec`).

**[RaggieSoft Studio Enterprise Portal (`raggiesoftstudio.com`) →](https://raggiesoftstudio.com)** · **[Executive & Procurement Brief](https://raggiesoftstudio.com/why-switch)** · **[Trust & Compliance Center](https://raggiesoftstudio.com/trust)** · **[Licensing (`v1.0 GA` Roadmap)](https://raggiesoftstudio.com/licensing)**

---

## Companion Suites & Open-Source Frameworks

| Project | Stack | Highlights |
| :--- | :--- | :--- |
| **[RaggieSoft Studio Platform](https://raggiesoftstudio.com)** | `Win32 C++20` · `.NET 11` | Unified B2B software delivery (Open Technical Preview), compile-time WCAG 2.2 AA & VPAT 2.5 conformance, MPL-2.0 Prism/Capsule, and offline F1 help ([raggiesoftstudio.com](https://raggiesoftstudio.com)). |
| **[Runebreaker: The Grand Decree](https://michaelpragsdale.com/case-studies/runebreaker-collector-delivery)** | `.NET 11` · `C++20 .MSM` · `MSI` | Flagship 60 FPS consumer game & Studio testbed battle-testing multi-runtime prerequisites, `msi.dll` Install-on-Demand level transitions, Showcase DVD-ROM `autorun.exe`, and Red Book `CD-DA` mastering. |
| **[RaggieScript & Fin# Compiler Labs](https://raggiesoft.dev)** | `Win32 C++20` · `LSP` · `.NET` | 31-namespace `RSWBC2` bytecode VM + LSP (`raggiescript.raggiesoft.dev`) and linear-type financial compiler (`finsharp.raggiesoft.dev`). |
| **[Stardust Engine CMS](https://github.com/raggiesoft/stardust-engine-cms)** | `PHP 8.5` MVC · Vanilla JS SPA | Zero-database flat-file MVC framework with hierarchical JSON routing, persistent audio SPA transitions, and WCAG 2.1 AA theming. |
| **[RaggieSoft StoreTrainer](https://github.com/raggiesoft/storetrainer)** | `VB6` · `.NET 11` WPF · `C++20` | Preserved pre-AI Visual Basic 6.0 desktop utility alongside its modern `.NET` WPF v2.0 edition ([storetrainer.raggiesoft.com](https://storetrainer.raggiesoft.com)). |
| **[Engineering Portfolio](https://github.com/raggiesoft/raggiesoft-portfolio)** | `Angular 19` Zoneless Signals | Live architecture case studies across 21 decoupled production web applications ([michaelpragsdale.com](https://michaelpragsdale.com)). |
