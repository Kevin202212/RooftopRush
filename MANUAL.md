# 夜班送达 · RooftopRush 操作手册

## 一、环境准备

- 引擎：团结引擎 / Unity 2022.3.62t20（或兼容 Unity 2022.3 LTS）。
- 构建 Android 需要 Android Build Support、SDK、JDK 与 NDK r23b。
- 项目路径建议为纯 ASCII；中文路径下 Android 构建可能失败，可复制到例如 `D:\RooftopRushBuild`。

## 二、运行游戏

1. 用团结引擎打开本目录（`Assets/`、`ProjectSettings/`、`Packages/` 所在目录）。
2. 打开 `Assets/Scenes/SampleScene.scene`。
3. 点击 Play 进入游戏。
4. 源码仓库不含 APK 构建产物；按第五节步骤可自行构建 Android 安装包。

## 三、操作方式

| 操作 | 手机 | 键盘 |
| --- | --- | --- |
| 左移 / 右移 | 左右滑动 | `A` / `D` 或 `←` / `→` |
| 跳跃 | 上滑 | `空格` / `W` / `↑` |
| 滑铲 | 下滑 | `S` / `↓` |

## 四、玩法规则

- 玩家是深夜送夜宵的跑腿少年，在老城区屋顶无限奔跑，目标是在汤凉前送达最后一单。
- 障碍：低栏用跳跃通过，高杆用滑铲通过，水塔与晾衣绳需换道躲避。
- 收集：小费硬币、保温箱护盾、磁吸道具。
- 连击：连续拾取小费提升倍率，最高 x5；碰撞后清零。
- 磁吸：拾取后 6 秒内自动收集附近车道的小费。
- 主题：每 350 米切换夜景色调（深蓝 / 暖紫 / 青绿）。
- 结算：距离 + 小费 × 连击倍率，本地保存 Top 5 排行榜。

## 五、构建 APK

在项目根目录执行（按实际引擎路径调整）：

```
Tuanjie.exe -batchmode -quit -projectPath <本目录> -executeMethod BuildAndroid.Build
```

注意：Android NDK 偏好键为 `AndroidNdkRootR23B`，需指向 NDK r23b 目录。

## 六、网页试玩版

- `WebDemo/index.html` 是手写 HTML5 Canvas 伪 3D 版本，双击即可在浏览器试玩。
- 该版本无需 Unity WebGL 模块，适合快速分享。

## 七、目录结构

```
Assets/Scripts/    9 个 C# 游戏逻辑脚本
Assets/Editor/     BuildAndroid.cs / BuildWebGL.cs 批处理构建入口
Assets/Scenes/     示例场景
ProjectSettings/   项目设置
Packages/          包依赖清单
Builds/            RooftopRush.apk（v0.1.0 增强版）
WebDemo/           HTML5 Canvas 网页试玩版
```

## 八、许可

MIT License —— 可自由用于学习、改造与商业项目，详见 `LICENSE`。
