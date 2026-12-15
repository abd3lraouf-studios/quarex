# Notice

QuaRex's original work whose copyright Abdelraouf Sabri controls is under
the MIT License (LICENSE). Desktop packages use the mixed-license identifier
`LicenseRef-QuaRex-Mixed` because they also contain the components below.

- **GoRex** (github.com/si-mods/gorex, and egoist/gorex before it), by
  Undefined K, EGOIST and windzu: QuaRex began from GoRex 0.18.0, whose tree
  is the repository's first commit. GoRex has no published license. Its
  authors retain the rights in the inherited code.
- **MyGo** (github.com/egoist/mygo), vendored in `third_party/mygo`, MIT
  License (`third_party/mygo/LICENSE`).
- **Ghostty's libghostty-vt**, through MyGo's terminal plugin, MIT License.
- **Microsoft's ConPTY** (`conpty.dll` and `OpenConsole.exe` of the NuGet
  package Microsoft.Windows.Console.ConPTY 1.25.261109001, from
  github.com/microsoft/terminal), © Microsoft Corporation, MIT License
  (`internal/conpty/LICENSE`): the Windows app carries it, unmodified and
  signed by Microsoft, to run its sessions' consoles (`internal/conpty`).
- **Lucide** (ISC, with MIT-licensed Feather icons) and **Font Awesome Free**
  brand glyphs (CC BY 4.0). The manifests and notices in
  `internal/app/icons/assets/icons/` and `site/assets/icons/` identify the
  individual assets. The desktop app and mobile also use
  selected Font Awesome Pro glyphs under their own terms (see
  `internal/app/icons/assets/icons/SOURCES.md` and
  `mobile/assets/pane-icons/SOURCES.md`).
- **pdf.js** (Apache-2.0, Mozilla), which draws the file pane's PDFs, with its
  decoders (PDFium's JBIG2, BSD-3-Clause and Apache-2.0; QCMS, MIT; OpenJPEG,
  BSD-2-Clause), Adobe's CMaps and PDFium's Foxit fonts (BSD-3-Clause) and a
  CC0 color profile. Their licenses are beside them in
  `internal/app/preview/assets/pdf`.
- **three.js** (MIT) and what its loaders use, which draw the file preview's
  3D models and TIFF and TGA pictures: fflate, UTIF, ktx-parse, zstddec and
  meshoptimizer's decoder (MIT; zstddec's zstd BSD-3-Clause), Draco, Basis
  Universal and Chevrotain (Apache License 2.0). Their licenses are in
  `internal/app/preview/assets/LICENSES.txt`.
- **yamux** (github.com/hashicorp/yamux), by HashiCorp, Mozilla Public
  License 2.0: the streams a machine's SSH route carries
  (`internal/sshlink`). Its source is the module's, unmodified.
- **JetBrains Mono**, SIL Open Font License 1.1 (`internal/app/theme/assets/fonts/OFL.txt`).
- **Symbols Nerd Font**, its license in `internal/app/theme/assets/fonts/SymbolsNerdFont-LICENSE.txt`.
- **Noto Sans Arabic UI** (v2.011, hinted, semi-condensed regular and bold), by the Noto Project Authors, SIL Open Font License 1.1 (`internal/app/theme/assets/fonts/NotoSansArabicUI-OFL.txt`).
- **Simple Icons** brand marks of `internal/app/icons/assets/brands`, CC0 1.0 (`internal/app/icons/assets/brands/LICENSE.md`).
- The iOS app's third-party notices are in `ios/THIRD_PARTY_NOTICES.md`.
