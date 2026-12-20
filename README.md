# AssetAudit Lite — Free Unity Build Size Treemap

**▶ Try the free live demo:** https://junwen0521.github.io/assetaudit-lite/

**🛒 Get AssetAudit Pro ($7.99):** https://wuyoung.gumroad.com/l/assetaudit-pro

[![AssetAudit Pro demo](demo.gif)](https://junwen0521.github.io/assetaudit-lite/)

AssetAudit Lite is a free, single-file browser tool that turns a Unity **Editor.log** build report into an interactive **squarified treemap**, so you can see exactly which folders and assets take up your build size. Everything is parsed **locally in your browser** — your log is never uploaded.

## What you can do in the free demo

- Drop your own Unity `Editor.log` (or an `assetaudit_report.json`) — 100% client-side
- Explore 3 built-in sample Unity projects:
  - **Mobile 2D RPG** (Android AAB — 184.6 MB)
  - **WebGL Arcade Shooter** (WebGL — 62.4 MB)
  - **3D URP Indie Adventure** (Windows x64 — 1.24 GB)
- Zoom into folders in the treemap, use breadcrumbs, and filter by category (Textures, Audio, Meshes, Animations, Shaders, Scripts/DLLs, Other)
- Hover any tile to see the exact path, size and percentage of the build
- View the **Top 10 largest assets** and the **category breakdown**

Where is Editor.log? Windows: `%LOCALAPPDATA%\Unity\Editor\Editor.log` · macOS: `~/Library/Logs/Unity/Editor.log` · Linux: `~/.config/unity3d/Editor.log`. Build your player once so the log contains a *Build Report* section.

## Lite vs. AssetAudit Pro

| Feature | Lite (free) | AssetAudit Pro |
| --- | --- | --- |
| Drop your own Editor.log / report JSON (local only) | ✅ | ✅ |
| 3 sample projects + zoomable squarified treemap | ✅ | ✅ |
| Top 10 largest assets + category breakdown | ✅ | ✅ |
| Full offline dashboard with searchable asset table | ❌ | ✅ |
| Optimization Audit (severity, fix advice, estimated savings) | ❌ | ✅ |
| Unity Editor package with automatic build capture (IPostprocessBuildWithReport) | ❌ | ✅ |
| Assets/ deep texture/audio/mesh/duplicate/unused scanner + safe batch fixers | ❌ | ✅ |
| Build-vs-Build Diff Comparator with CI budget | ❌ | ✅ |
| Markdown PR summary, CSV, JSON and PNG exports | ❌ | ✅ |

**[Get AssetAudit Pro on Gumroad — $7.99](https://wuyoung.gumroad.com/l/assetaudit-pro)**

## Links

- Live demo: https://junwen0521.github.io/assetaudit-lite/
- AssetAudit Pro on Gumroad: https://wuyoung.gumroad.com/l/assetaudit-pro
- Publisher page: https://junwen0521.itch.io/

## Keywords

Unity build size, Unity Editor.log viewer, Unity build report, treemap, asset optimization, Unity build analyzer
