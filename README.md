# All4Clinic Desktop — Windows Releases

Releases do app **All4Clinic Desktop** para Windows (instalador + feed de
auto-update [Velopack](https://velopack.io)).

- **Download do instalador:**
  [`All4Clinic-win-Setup.exe`](https://github.com/All4Clinic-new/windows-releases/releases/latest/download/All4Clinic-win-Setup.exe)
  (ou pela URL estável `https://dash.all4clinic.com.br/releases/win/All4Clinic-win-Setup.exe`).
- **Feed de auto-update:** o app instalado lê
  `https://dash.all4clinic.com.br/releases/win/releases.win.json` — um redirect
  do Cloudflare Pages para `releases/latest/download/` deste repo. A release
  marcada como *latest* aqui **é** a fonte da verdade.
- **Como publicar uma versão nova:** workflow *Build All4Clinic Windows* em
  `DesignMaster-Solutions/all4clinic-windows-builder` (Actions da org
  All4Clinic-new está bloqueado por billing). O código-fonte é o monorepo
  `All4Clinic-new/all4clinic-workspace` (`dash/`), doc em
  `dash/docs/WINDOWS_DESKTOP.md`.

Este repositório não tem código — só releases.
