# Reflow

**One master in, every size out — in a single click.**

Reflow is an After Effects panel for slot-game video ads. Build one 1920×1920 master, assign layer roles (Logo, Title, Slot, CTA, Disclaimer, Coin FX, BG…), press **Generate**, and Reflow lays out every size for you — 16:9, 1:1, 9:16, 4:5, 4:3, 3:4, 17:8 and custom sizes.

- Reels and title designs are never cropped
- No blurred duplicate backgrounds — the original background covers the screen
- Works with 3D layers and moving cameras
- Korean / English UI

## Install (Windows)

1. Download **`Reflow_Install.exe`** from the [latest release](../../releases/latest)
2. Close After Effects and run the installer (no admin rights needed)
3. Open After Effects → **Window ▸ Extensions ▸ Reflow**

Updates: when a new version is out, an **⬆ Update** button appears at the top of the panel.

> Windows may show a SmartScreen warning because the installer is not code-signed. Choose **More info ▸ Run anyway**.

### Manual install

Unzip `Reflow-x.y.z.zip` to `%APPDATA%\Adobe\CEP\extensions\com.minwoo.reflow`, then set the string value `PlayerDebugMode` = `1` under `HKEY_CURRENT_USER\Software\Adobe\CSXS.11` (and `.12`, `.13`) so After Effects loads unsigned panels.

## Quick start

1. Open your master comp and press **Set master**
2. Press **Auto roles**, then fix any wrong role by selecting the layer and clicking a role tile
3. Turn on the sizes you need
4. Press **Generate** — results are placed in the `Reflow Output` folder

## 설치 (한국어)

1. [최신 릴리스](../../releases/latest)에서 **`Reflow_Install.exe`** 를 받습니다
2. After Effects를 닫고 설치 파일을 실행합니다 (관리자 권한 불필요)
3. After Effects → **창 ▸ 확장 ▸ Reflow**

새 버전이 나오면 패널 맨 위에 **⬆ 업데이트** 버튼이 뜹니다.

---

Made by Miles (Heo Minwoo)
