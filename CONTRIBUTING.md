# Contributing to SUSTech Campus Walk

**English** · [简体中文](https://github.com/sustech-campus/.github/blob/main/CONTRIBUTING.zh-CN.md)

Know a corner of campus that looks different in the viewer? **A location and a sentence are enough to start.** Reports in English and Chinese are welcome. You can help without installing Blender.

## Where to contribute

| What you noticed | Where to go |
| --- | --- |
| Controls, loading, flicker, mobile layout, viewpoints, labels or translations | [Walk issues](https://github.com/sustech-campus/sustech-campus-walk/issues) |
| A building, bridge, staircase, path or tree looks different on campus | [Studio scene reports](https://github.com/sustech-campus/sustech-campus-studio/issues) |
| Trouble downloading the [ModelScope scene](https://www.modelscope.cn/datasets/hanxudong159/sustech-campus), opening it in Blender, exporting or checking assets | [Studio tools and model issues](https://github.com/sustech-campus/sustech-campus-studio/issues) |
| A typo or a confusing example | Propose an edit in the repository that contains the file |

Search by location or keyword first. If someone has reported the same problem, add a new angle or a way to reproduce it. Unsure whether the cause is the scene or the renderer? [File one report in Walk](https://github.com/sustech-campus/sustech-campus-walk/issues/new/choose) and a maintainer can help narrow it down.

## Share what you saw

Fly to the spot in the [live viewer](https://sustech-campus.online/?lang=en). Use **Share** and copy the whole link, including the time of day and the numbers after `#fly`. The address bar can still point to where you started. If the viewer will not open, a nearby landmark is enough.

> **Example · Check the paving between the banyan tree and the library bridge**
>
> Start [under the banyan tree](https://sustech-campus.online/?lang=en&time=afternoon#fly,-461.855,32.500,425.812,51.006,9.538,3.000,70.078) and move towards Lynn Library. Look at the planter on the left as you reach the bridge. Does the paving meet its edge or is there a strip of grass? I don't have a clear photo of the ground under the canopy.

- **Campus observations** can include a date, viewing direction, source link or video timestamp. Mark what you observed and what you inferred. Even a clear view of a single corner helps.
- **Viewer reports** are easier to reproduce with steps, the actual result and what you expected. For mobile issues, add the device, browser and orientation if available. For loading issues, tell us what happens when you turn around and come back.
- **Tool reports** benefit from the command, relevant versions and a short error excerpt. Remove tokens, local usernames and private paths first.

Only upload material you can share publicly. Blur faces and licence plates, redact names and remove location metadata. For third-party images and footage, link to the original and include a timestamp where useful. Sharing a reference does not grant permission to redistribute it in the project.

## Propose a change

Small fixes can go straight to a pull request (PR). For a large rebuild, a new export format or a change spanning both repositories, we recommend discussing the scope in an issue first. Fork the relevant repository, branch from `main`, keep the change focused and target upstream `main`. Explain the change, how to reproduce it, what you verified and what remains untested.

### Viewer and controls

Follow the [Walk setup instructions](https://github.com/sustech-campus/sustech-campus-walk/blob/main/README.md). Run these commands from the Walk root with Node.js 24 and Python 3.11.

```sh
python3 tests/check_docs.py
node --test tests/flight.test.mjs
python3 -m unittest discover -s tests
python3 scripts/check-site.py
```

For README edits, start with just the first check. For interface changes, compare both languages on desktop and touch layouts. For streaming changes, descend from altitude, pass several buildings, turn quickly and retrace your flight. For camera changes, reopen a shared link in a new tab. Name the devices or emulators you tested.

### Scene and tools

Follow the [Studio setup instructions](https://github.com/sustech-campus/sustech-campus-studio/blob/main/README.md). Run the tool tests from the Studio root. These tests do not require the Blender scene.

```sh
npm ci --ignore-scripts --no-audit --no-fund
npm test
```

- To check ground surfaces in an existing Walk checkout, install NumPy, have Node.js available and run `python3 build.py --check-only`. This checks existing viewer assets. Compare them with real observations separately.
- Edit a copy of the scene. Record the source revision, affected objects and steps. A repeatable Blender script helps. For example, run `python3 build.py --model /path/to/edited.blend --out "$(mktemp -d)/campus"` from Studio on Linux or macOS. Replace the example path with your file. Compare before and after from the same viewpoint, time of day and field of view. If you cannot run a full export, say which checks you completed.
- Keep the full scene, backups and temporary exports out of GitHub. For hand-built geometry, discuss how to share just the affected objects in the issue. Maintainers integrate the scene, regenerate web assets and review the resulting tiles.

## Licensing and releases

Make sure you can contribute each change under its applicable terms. Viewer code and standalone tools use Apache-2.0. Blender scripts and their support modules use GPL-3.0-or-later. Original models, textures, images, routes, camera data and documentation use CC BY-NC 4.0. Third-party material retains its own terms. Include the source, author, licence and changes for new assets. See the [Walk licence summary](https://github.com/sustech-campus/sustech-campus-walk/blob/main/README.md) and [Studio licence scope](https://github.com/sustech-campus/sustech-campus-studio/blob/main/LICENSE).

After a merge to `main`, the public viewer updates when a maintainer publishes a version through the [Release workflow](https://github.com/sustech-campus/sustech-campus-walk/blob/main/RELEASING.md). Never push or open a PR directly against `production`.
