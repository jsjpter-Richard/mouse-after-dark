# 墙缝夜行 · Mouse After Dark

第一人称 3D 老鼠潜行小游戏。躲开猫，穿过熄灯后的厨房和储藏室。主菜单和联机大厅可切换中文或 English。

A first-person 3D mouse stealth game. Sneak past the cat and explore a dark kitchen and pantry. Each player can switch between Chinese and English.

## 试玩 · Play

在 GitHub 上点 **Code → Download ZIP**，解压后用浏览器打开 `index.html`。

On GitHub, choose **Code → Download ZIP**, unzip it, and open `index.html` in a browser.

- **单人 / Single player** — 找齐三个数字，尝试不同排列来打开墙洞。 Collect three digits and try different orders to open the wall lock.
- **双人 / Co-op** — 笼外玩家找奶酪并传递举爪和吱声暗号，笼内玩家踩亮踏板、拨灯并扳动扣件。 One mouse finds cheese and signals with paws and squeaks. The other powers the cage lock and sets its switch and latches.

### 同 Wi‑Fi 联机 · Same-Wi-Fi co-op

两台设备连同一个 Wi‑Fi。开房电脑需要 Python 3.10 或更新版本。在 Mac 上可双击 `Start-LAN.command` 或 `Start-LAN-English.command`，也可以在项目目录运行以下命令。

Connect both devices to the same Wi-Fi. The host computer needs Python 3.10 or later. On macOS, open either launcher or run this command from the project folder.

```sh
python3 Start-LAN.py
# English startup
python3 Start-LAN.py --lang en
```

在打开的页面选 **联机双人 → 创建房间**，复制邀请链接给队友。队友打开链接并点 **加入房间**。联机期间保持启动窗口打开。

In the browser, choose **Two-Player Co-op → Host Room** and share the invite link. Your partner opens it and selects **Join Room**. Keep the launcher running during play.

## 关卡工作台 · Level Workbench

用浏览器打开 [`tools/level-workbench/index.html`](tools/level-workbench/index.html)，即可离线编辑第五关的学生房间示例，或新建空房间。把家具和机关拖进场景，再调整位置、高度、尺寸和方向。

选中滑索后，直接拖动 A、B 圆点来改变两端的位置。拖到桌面或地板时，端点会贴合表面。拖动圆点上方的菱形调整单端高度，或在右侧输入 X、Y、Z 坐标。新载入的示例是一端在桌上、一端在地上。

通过 **导出 → 工程文件 · JSON** 保存可以重新导入工作台的布局。也可以导出 GLB 模型或 PNG 视图。把编辑后的布局接入可玩的关卡需要在游戏中实现。

Open [`tools/level-workbench/index.html`](tools/level-workbench/index.html) in a browser to edit the Level 5 student bedroom layout or start with an empty room. Drag furniture and mechanism parts into the scene, then adjust their positions, heights, dimensions, and rotations.

Select the zipline and drag its A and B handles independently onto the desk or floor. Drag the diamond above either handle to adjust its height, or enter its X, Y, and Z coordinates in the inspector. The sample starts with one end on the desk and the other on the floor.

Use **导出 (Export) → 工程文件 · JSON** to save an editable layout. GLB model and PNG view exports are also available. Using an exported layout as a playable level requires integration with the game.

## 更新 · Updates

`index.html` 是游戏的源文件，浏览器和 Wi‑Fi 启动器都使用它。改动在这个仓库里提交，旧版本可以在 **Commits** 中找到。已下载的本地文件需要重新下载才能获得更新。

`index.html` is the game source for both the browser and the Wi-Fi launcher. Changes are committed in this repository, and older versions are available in **Commits**. Download a fresh copy to update local files.

部署到 GitHub Pages 时可使用 `main` 分支的根目录。Pages 提供静态游戏页面。同 Wi‑Fi 模式由开房电脑运行 Python 启动器。

For GitHub Pages, the root of `main` contains the static game entry point. The Python launcher runs on the host computer for same-Wi-Fi play.
