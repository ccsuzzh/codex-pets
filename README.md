# Codex Pets

一个可直接安装到 Codex 的自定义宠物合集。每只宠物都包含 `pet.json` 和透明动画图集 `spritesheet.webp`。

> 本仓库中的“银月”是基于用户提供参考图制作的非官方同人宠物，与原作品版权方或 OpenAI 无隶属或授权关系。

## 宠物列表

| 宠物 | ID | 风格 | 预览 |
| --- | --- | --- | --- |
| 银月 | `yinyue` | 3D 国风狐耳修仙角色 | [动画与状态总览](pets/yinyue/preview.png) |

![银月待机动画](pets/yinyue/previews/idle.gif)

## 安装

### macOS / Linux

```bash
git clone https://github.com/ccsuzzh/codex-pets.git
cd codex-pets

PET_ID=yinyue
PET_HOME="${CODEX_HOME:-$HOME/.codex}/pets/$PET_ID"
mkdir -p "$PET_HOME"
cp "pets/$PET_ID/pet.json" "pets/$PET_ID/spritesheet.webp" "$PET_HOME/"
```

### Windows PowerShell

```powershell
git clone https://github.com/ccsuzzh/codex-pets.git
Set-Location codex-pets

$PetId = "yinyue"
$CodexRoot = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME ".codex" }
$PetHome = Join-Path $CodexRoot "pets/$PetId"
New-Item -ItemType Directory -Force -Path $PetHome | Out-Null
Copy-Item "pets/$PetId/pet.json", "pets/$PetId/spritesheet.webp" -Destination $PetHome
```

安装完成后重新打开 Codex；如果宠物列表没有自动刷新，请完全退出后再启动，并选择“银月”。

## 手动下载安装

不使用 Git 时，下载目标宠物目录中的 `pet.json` 与 `spritesheet.webp`，把两个文件放在同一个目录：

```text
${CODEX_HOME:-$HOME/.codex}/pets/yinyue/
├── pet.json
└── spritesheet.webp
```

## 合集目录约定

```text
pets/<pet-id>/
├── pet.json             # 宠物名称、描述和图集路径
├── spritesheet.webp     # 1536×1872 RGBA 动画图集
├── preview.png          # 全部状态预览
└── previews/            # 可选 GIF 动画预览
```

新增宠物时，请使用唯一的小写 `pet-id`，确保 `pet.json` 中的 `id` 与目录名一致，并让 `spritesheetPath` 指向同目录下的 `spritesheet.webp`。

## Uninstall / 卸载

删除对应宠物目录即可：

```bash
rm -rf "${CODEX_HOME:-$HOME/.codex}/pets/yinyue"
```

