# Q-01 Flattener

[简体中文](README.md) · [Deutsch](README_DE.md)

Q-01 Flattener is a **fictional spacecraft design** you can explore in a browser. The scene is generated in code, with preset viewpoints, an exploded view, and part labels. The design draws on Liu Cixin’s *Death’s End* and the concept of a warp drive. Its propulsion effects are fictional illustrations, not a physics simulation or engineering validation.

[Download the standalone GLB](models/Q01_Flattener.glb) · [View the page source](index.html)

## Run locally

Run this from the repository root with Python 3:

```bash
python3 -m http.server 5197 --bind 127.0.0.1
```

Open <http://127.0.0.1:5197>. The browser needs WebGL and access to Three.js on jsDelivr. For a first tour, choose **Side view (侧视) → Exploded view (分层结构) → Drive activation (曲率激活)**. Changing viewpoints does not automatically turn off drive effects or part labels; use their separate toggles.

## Exports and model

- **Current view PNG (当前画面 PNG)** saves the 3D canvas, not the webpage panels or HTML part labels. Use a browser or system screenshot to capture the labels.
- The webpage exports a **ZIP** with a GLB and a parts guide. Packaging also needs JSZip from cdnjs. If the viewer loads but ZIP export fails, download the standalone GLB above. It is a static model without the webpage’s interactions or animated effects; open it in a glTF 2.0 viewer.

## License

The project uses the [MIT License](LICENSE).
