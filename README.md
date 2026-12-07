# Hi, I'm Michael P. Ragsdale (`@raggiesoft`)

**Full-Stack Web Developer, Native Systems & Web Accessibility Engineer**  
**[Portfolio (`michaelpragsdale.com`)](https://michaelpragsdale.com)** · **[Developer Hub (`raggiesoft.dev`)](https://raggiesoft.dev)** · **[Contact (`hello@michaelpragsdale.com`)](mailto:hello@michaelpragsdale.com)**

---

## Flagship Engineering Project — [RaggieSoft Delivery Studio](https://raggiesoftstudio.com/delivery-studio)

**Install Without Limits.** Historically, legacy software vendors split the application installer (`setup.exe`), the optical/USB launchpad (`autorun.exe`), and the desktop update shelf into separate commercial SKUs—forcing teams into multi-gigabyte bloat, opaque binary project files, steep XML boilerplate, or broken Windows 11 Dark Mode and screen-reader accessibility.

So I built **RaggieSoft Delivery Studio** from first principles: a **zero-dependency, static `/MT` native Win32 C++20** 12-view Visual IDE (`DeliveryStudio.exe`) and headless CI/CD compiler (`rsdeliver.exe`) uniting relational `.msi`/`.msm`/`.mst`/`.msp` packaging, a ~320 KB `.ico`-only Stage 1 Web Bootstrapper (`RsWebStub.exe`), a context-aware Stage 2 Full-Screen Immersive `SetupWizard.exe` (`release-manifest.json` online vs. `disc-manifest.json` on DVD-ROM), facility kiosks, static-CDN app shelves, and offline `F1` Help across **`x64`** and **`ARM64`** Windows 11 (plus Wine & macOS Whisky).

<p align="center">
  <a href="https://raggiesoftstudio.com/delivery-studio">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://assets.raggiesoft.com/desktop-apps/windows/apps/installer-studio/screenshots/setupwizard-setup-type.png">
      <source media="(prefers-color-scheme: light)" srcset="https://assets.raggiesoft.com/desktop-apps/windows/apps/installer-studio/screenshots/setupwizard-setup-type-light.png">
      <img alt="RaggieSoft Delivery Studio SetupWizard.exe running natively on Windows 11 — automatically adapts to your GitHub Dark or Light theme" src="https://assets.raggiesoft.com/desktop-apps/windows/apps/installer-studio/screenshots/setupwizard-setup-type.png" width="640">
    </picture>
  </a>
</p>

- **Zero Runtime Dependencies**: Native static `/MT` C++20 executables (`DeliveryStudio.exe`, `rsdeliver.exe`, `RsWebStub.exe`, `SetupWizard.exe`, `msiprism.exe`, `rswsfx.exe`, and `RaggieSoftHelp.exe`) calling stock `System32` APIs (`msi.dll`, `cabinet.dll` `LZMS`, `bcrypt.dll`, `gdiplus.dll`, and `Msftedit.dll`).
- **Live OS Dark Mode & Code-Level WCAG 2.2 AA**: Honors WCAG 2.2 AA (`>= 4.5:1`, `>= 44px`), dual-palette Light/Dark themes (`AppsUseLightTheme`), Reduced Motion (`SPI_GETCLIENTAREAANIMATION`), Windows Contrast Themes (`SPI_GETHIGHCONTRAST`), screen-reader startup auto-mute (`SPI_GETSCREENREADER`), and automated HTML5 **VPAT 2.5** reports (`--emit-vpat`).
- **AI-Agent Native**: Plain-text comment-preserving `.rsdp` projects, `.rsds` suites, and `.rsdi` includes paired with compiler-emitted [`/llms-full.txt`](https://raggiesoftstudio.com/llms-full.txt) and `SKILL.md` specs (`--emit-ai-spec`).

**[RaggieSoft Studio 8-Tool Portal (`raggiesoftstudio.com`) →](https://raggiesoftstudio.com)** · **[Executive & Procurement Brief](https://raggiesoftstudio.com/why-switch)** · **[Trust & Compliance Center](https://raggiesoftstudio.com/trust)** · **[Licensing (`v1.0 GA` Roadmap)](https://raggiesoftstudio.com/licensing)**

---

## Companion Suites & Open-Source Frameworks

| Project | Stack | Highlights |
| :--- | :--- | :--- |
| **[RaggieSoft Studio (8-Tool Suite)](https://raggiesoftstudio.com)** | `Win32 C++20` · `.NET 11` | `4 × 2` pillar ecosystem: `Delivery`, `Help`, `Accessibility`, `Document` (`.rsdoc`), `Training`, & `Localization Studio` + free MIT `Publishing` & `Audio Studio` ([raggiesoftstudio.com](https://raggiesoftstudio.com)). |
| **[Runebreaker: The Grand Decree](https://michaelpragsdale.com/case-studies/runebreaker-collector-delivery)** | `.NET 11` · `C++20 .MSM` · `MSI` | Flagship 60 FPS consumer game & Studio testbed battle-testing two-stage web/DVD setups, multi-runtime prerequisites, `msi.dll` Install-on-Demand, and Red Book `CD-DA` mastering. |
| **[RaggieScript & Fin# Compiler Labs](https://raggiesoft.dev)** | `Win32 C++20` · `LSP` · `.NET` | 31-namespace `RSWBC2` bytecode VM + LSP (`raggiescript.raggiesoft.dev`) and linear-type financial compiler (`finsharp.raggiesoft.dev`). |
| **[Stardust Engine CMS](https://github.com/raggiesoft/stardust-engine-cms)** | `PHP 8.5` MVC · Vanilla JS SPA | Zero-database flat-file MVC framework with hierarchical JSON routing, persistent audio SPA transitions, and WCAG 2.1 AA theming. |
| **[RaggieSoft StoreTrainer](https://github.com/raggiesoft/storetrainer)** | `VB6` · `.NET 11` WPF · `C++20` | Preserved pre-AI Visual Basic 6.0 desktop utility alongside its modern `.NET` WPF v2.0 edition ([storetrainer.raggiesoft.com](https://storetrainer.raggiesoft.com)). |
| **[Engineering Portfolio](https://github.com/raggiesoft/raggiesoft-portfolio)** | `Angular 19` Zoneless Signals | Live architecture case studies across 21 decoupled production web applications ([michaelpragsdale.com](https://michaelpragsdale.com)). |
