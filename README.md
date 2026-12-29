# vfl-renderers

VFL 的**渲染器 dylib 包**仓库（独立分发）。VFL 主仓库不内置任何渲染器实现，
用户在 VFL App 里手动导入本仓库发布的 dylib，并声明它的图形 API 管线。

## 为什么单独一个仓库

- **许可证隔离**：VFL 主仓库是 Apache-2.0，只内置 VFL 自己的代码。
  渲染器实现各有许可证（Mesa zink = MIT、ANGLE = BSD-3-Clause、MoltenVK = Apache-2.0），
  个别社区实现是 GPL/LGPL 系——那些不随 VFL 分发，由用户自行决定是否导入。
- **独立发版**：渲染器升级不需要重发 VFL。

## 渲染器包格式

一个渲染器包 = 一个目录，里面是 dylib + `renderer.json`：

```
<name>/
  renderer.json
  <file>.dylib
```

`renderer.json`：

```json
{
  "name": "Mesa Zink (OpenGL)",
  "file": "libEGL.dylib",
  "source_api": "opengl",
  "converter": "moltenvk",
  "target_api": "metal"
}
```

| 字段 | 取值 | 含义 |
|---|---|---|
| `name` | 任意字符串 | 显示名 |
| `file` | dylib 文件名 | 同目录下的 dylib |
| `source_api` | `opengl` / `opengles` / `vulkan` | 这个 dylib 接收的图形 API（guest 发过来的调用类型） |
| `converter` | `none` / `moltenvk` / `angle` | 中间转换器：dylib 内部还要经过哪一层（如 zink 的 Vulkan 后端需要 MoltenVK） |
| `target_api` | 固定 `metal` | 最终落地 API，锁定为 Metal |

## 在 VFL 里导入

VFL App → 设置 → GPU 加速 → **导入渲染器**：

1. 选择 dylib 文件；
2. 填**来源图形 API**（OpenGL / OpenGL ES / Vulkan）；
3. 填**中间转换器**（无 / MoltenVK / ANGLE）；
4. 结果固定为 **Metal**；
5. 导入后，该渲染器出现在「渲染器」列表里，可切换为当前使用。

导入的包保存在 `/var/mobile/Media/VFL/renderers/<name>/`。

## 本仓库发布的渲染器

| 渲染器 | 来源 API | 转换器 | 许可证 |
|---|---|---|---|
| Mesa zink（iOS arm64） | OpenGL | MoltenVK | MIT |
| ANGLE（iOS arm64） | OpenGL ES | 无（直接 Metal） | BSD-3-Clause |
| MoltenVK（iOS arm64） | Vulkan | 无（直接 Metal） | Apache-2.0 |

构建工作流在 `.github/workflows/`，产物以 release 附件形式发布。

## 不包含

GPL / LGPL 许可的渲染器实现（例如 MobileGL = LGPL-3.0、MobileGlues = LGPL-2.1、
Air = GPL-3.0）**不随本仓库发布**。用户可自行构建并手动导入，VFL 不捆绑、不分发。
