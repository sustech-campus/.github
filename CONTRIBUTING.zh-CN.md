# 参与南科大校园漫游

[English](https://github.com/sustech-campus/.github/blob/main/CONTRIBUTING.md) · **简体中文**

如果你熟悉校园，指出一处和实景不符的细节就能帮上忙。**一个位置和一句描述就够开始。** 欢迎用中文或英文交流，无需安装 Blender。

## 把问题发到哪里

| 你发现了什么 | 去哪里 |
| --- | --- |
| 操控、加载、闪烁、手机适配、机位、地标文字或翻译问题 | [Walk 网页问题](https://github.com/sustech-campus/sustech-campus-walk/issues) |
| 建筑轮廓、桥梁、台阶、铺装或树木位置与实景不符 | [Studio 校园纠错](https://github.com/sustech-campus/sustech-campus-studio/issues) |
| [魔搭母版](https://www.modelscope.cn/datasets/hanxudong159/sustech-campus)下载、Blender 场景、导出或检查工具问题 | [Studio 工具与模型](https://github.com/sustech-campus/sustech-campus-studio/issues) |
| 文档、示例或安装步骤有误 | 在对应仓库直接提交文档修改 |

先搜一下地名或关键词。已有相同问题时，补充新角度或复现方法即可。分不清是渲染还是模型问题？在 [Walk 提一次](https://github.com/sustech-campus/sustech-campus-walk/issues/new/choose)，维护者会协助定位。

## 让别人看到你看到的画面

打开[在线漫游](https://sustech-campus.online/?lang=zh)，飞到问题位置，点击**分享**并复制完整链接。保留时段和 `#fly` 后的数字。飞行后地址栏可能仍指向起始机位。无法打开网页时，写下地名或相邻建筑即可。

> **示例 · 复核大榕树到图书馆入口桥的铺装**
>
> 从[大榕树下](https://sustech-campus.online/?lang=zh&time=afternoon#fly,-461.855,32.500,425.812,51.006,9.538,3.000,70.078)朝琳恩图书馆走，到桥头后看左侧花池。请核对花池边缘是连续铺砖，还是留有一条绿化带。我暂时没有能看清树荫下地面的照片。

- **实景纠错**可以附现场观察日期、方向、公开来源或视频时间点。区分亲眼所见和推测。若只能确认一个角落，就标出那个角落。
- **网页问题**请写下操作、实际结果和预期结果。手机问题可以补充机型、浏览器和横竖屏。加载问题可以补充转向、折返后是否恢复。
- **工具问题**请附命令、相关版本和关键报错。分享前删掉令牌、本机用户名及私人路径。

只上传你有权公开的材料。请遮挡人脸、车牌和姓名，移除照片的定位信息。第三方图片或视频用原始链接和时间点说明。提供参考资料不会自动授予项目收录素材的权限。

## 提交改动

小修复可直接发起 Pull Request（PR）。涉及大范围重建、导出格式或跨仓库变更时，建议先开 Issue 确认范围。Fork 对应仓库，从 `main` 创建分支，一次解决一个问题，向上游 `main` 提交 PR。说明改了什么、如何复现、做过哪些验证，以及还有哪些地方没有验证。

### 网页和操控

按 [Walk 本地运行说明](https://github.com/sustech-campus/sustech-campus-walk/blob/main/README.zh-CN.md)启动网页。以下命令在 Walk 根目录运行，测试环境可用 Node.js 24 和 Python 3.11。

```sh
python3 tests/check_docs.py
node --test tests/flight.test.mjs
python3 -m unittest discover -s tests
python3 scripts/check-site.py
```

只改 README 时可先跑第一条。改界面时对照中英文、桌面和触屏布局。改加载逻辑时，从高空下降，飞过多栋建筑，快速转向再折返。改相机时，试着在新标签页打开分享链接。请写明实际测试的设备或模拟环境。

### 场景和工具

按 [Studio 使用说明](https://github.com/sustech-campus/sustech-campus-studio/blob/main/README.zh-CN.md)准备环境。工具测试在 Studio 根目录执行，无需下载母版。

```sh
npm ci --ignore-scripts --no-audit --no-fund
npm test
```

- 核对现有网页地面时，准备 Walk、NumPy 和 Node.js 后运行 `python3 build.py --check-only`。它只检查已有网页资源。实景是否一致还需人工比对。
- 修改模型时，在母版副本上操作。注明母版版本、涉及的对象和修改步骤，能提供可重放的 Blender 脚本更好。在 Linux 或 macOS 上，可在 Studio 根目录运行 `python3 build.py --model /path/to/edited.blend --out "$(mktemp -d)/campus"`，把示例路径替换成你的模型路径。导出后，在同一机位、时段和视野下对比前后画面。无法完整导出时，请写明已完成的检查。
- 不要把完整母版、备份或临时导出目录提交到 GitHub。手工建模难以用脚本表达时，先在 Issue 里与维护者商定局部模型的交接方式。维护者负责整合母版、重新导出并核对网页分块。

## 许可与发布

提交前请确认你有权按对应许可分享改动。网页与独立工具采用 Apache-2.0，Blender 脚本及配套模块采用 GPL-3.0-or-later，原创模型、纹理、图像、路线、机位数据和文档采用 CC BY-NC 4.0。第三方内容保留原有许可。引入新素材时请附来源、作者、许可及修改说明。详见 [Walk 许可说明](https://github.com/sustech-campus/sustech-campus-walk/blob/main/README.zh-CN.md)和 [Studio 许可范围](https://github.com/sustech-campus/sustech-campus-studio/blob/main/LICENSE)。

改动合入 `main` 后，维护者通过 [Release](https://github.com/sustech-campus/sustech-campus-walk/blob/main/RELEASING.md) 正式发布新版本时，网页才会更新。请勿直接向 `production` 推送或提 PR。
