# NFSHP2 Car Slots Mod

**Up to 60 cars in one race** in *Need for Speed: Hot Pursuit 2* (PC): you + 15 rivals + 40 traffic cars, or you + 11 rivals + 8 cops + 40 traffic cars with Police On. The original game stops at 16.

> **v1.0.1.0:** with more than 8 cars, the starting grid now follows the road, and the game has more memory for races with many cars. Feedback and bug reports are welcome.

[English](#english) ・ [日本語](#日本語) ・ [繁體中文](#繁體中文)

![Full Grid 2x with Traffic On 10x: rivals and traffic cars fill a town square](images/race-town.jpg)

| | |
|---|---|
| ![Challenge Setup with Number of Opponents at Full Grid 2x and Traffic at On 10x](images/challenge-setup.png)<br>Challenge Setup: Full Grid 2x, Traffic On 10x | ![12 racers and traffic cars on a bridge shortly after the start](images/race-bridge.jpg)<br>12 racers plus traffic, Police On |
| ![Starting Grid screen listing 12 racers](images/starting-grid.jpg)<br>Starting Grid: 12 racers | ![Race Results screen listing 12 racers with their times](images/race-results.jpg)<br>Race Results: places 1 to 12 |

## ⬇️ [Download the latest release](https://github.com/m002017jp/NFSHP2-CarSlots-Mod/releases/latest)

Pick **ONE** of three packages. They contain the same `carslots.dll`; only the mod host differs. Do not mix their files.

| Package | Mod host | For |
|---|---|---|
| **Standard** | `d3d8.dll`, Windows' own Direct3D 8 | most players |
| **DXVK** | `d3d8.dll` + DXVK 3.1.1 (Vulkan, included) | PCs that need DXVK to run the game. Needs Vulkan 1.3. Does not work with an ASI loader installed as `dinput.dll` |
| **ASI** | `scripts\NFSHP2-host.asi` for the Ultimate ASI Loader | players who use ASI mods (hp2wsfix, HD Reflections) or keep DXVK / d3d8to9 in the `d3d8.dll` slot |

Already using the **Weather mod**? Take the package with the same name: either mod host runs both mods. Weather 0.9.6.1 and Track Slots 1.0.0.0 have the same mod host as this version, so the order does not matter. With older versions of them, or with PS2 Physics 0.9.9.0 or PS2 AI 0.9.9.0, copy the Car Slots package last, so that the newer mod host stays.
Not sure which package a file is from? Right-click the mod host (`d3d8.dll` or `NFSHP2-host.asi`) → Properties → Details → Product version.

---

## English

### What it does
The game keeps at most 16 cars on the track. That is not one limit but more than a dozen (vehicle objects, race records, physics objects, the traffic and AI lists, car model memory, start positions, sound slots…). Car Slots raises all of them together when the game starts. Pick the amounts in **Quick Race → Challenge Setup**:

| Option | Values |
|---|---|
| Traffic | Off / On 1x … On 10x — 4 traffic cars per step (the original On = 1x) |
| Number of Opponents | One / Full Grid 1x / Full Grid 2x — 1x = the original game, 2x = 15 rivals, or 11 rivals + 8 cops with Police On (Single Race and Tournament) |
| Lap Knockout opponents | 1 … 15, or 1 … 11 with Police On (original: 7 / 5) |

- Up to **15 AI rivals** really race (original: 7).
- **Starting grid:** with more than 8 cars, the whole field lines up along the road, one car every 8 meters, left and right in turn.
- **Traffic** keeps coming during the whole race, along the whole track.
- **Cops:** 3 patrol at once and they can chase 4 racers at the same time (original: 1 and 2).
- **Traffic drives by model and personality:** each car has its own top speed (a bus is slow, a roadster fast), keeps a gap to the car in front, and impatient drivers pull out to overtake sooner.
- The Starting Grid and results screens list every racer, and places read 9th, 10th, 11th…
- No game file is changed: everything happens in memory while the game runs.

### Requirements
- *Need for Speed: Hot Pursuit 2*, PC, **`nfshp2.exe` v2.42 No-CD fixed ONLY** (the regular exe, no LAA patch needed). On any other version the mod stays off.
- Running many or large mods together? [NFSHP2 LAA Patcher](https://github.com/m002017jp/NFSHP2-LAA-Patcher) gives the game 4 GB instead of 2 GB; this mod also runs on the patched exe.
- Windows 10 / 11.
- Many cars cost frame rate: pick a lower Traffic step if it gets slow.
- Some AMD Radeon drivers have trouble with DirectX 8 games; the mod cannot fix that.

### Install
1. Close the game and open the folder with `nfshp2.exe`.
2. **Standard / DXVK:** rename another wrapper's `d3d8.dll` (dgVoodoo, DXVK…) to `d3d8.dll.bak` — the Weather or Kintoun mod's `d3d8.dll` can simply be replaced. Copy `d3d8.dll` and the `Mod` folder from the zip.
   **ASI:** delete a `d3d8.dll` that is a mod host (Weather / Car Slots Standard or DXVK, Weather v0.9.0.0, Kintoun); keep one from hp2wsfix, DXVK or dgVoodoo. Copy `scripts` and `Mod`. No ASI loader yet? Also copy `ASI Loader\dinput.dll` next to `nfshp2.exe`.
3. Start the game: Quick Race → Single Challenge → set Number of Opponents to Full Grid 2x and Traffic to the step you like.
4. Check: in Challenge Setup, Traffic goes up to On 10x and Number of Opponents has Full Grid 2x. If the menu looks like the original one, the mod is not loaded.

Updating from an older version: replace all files with the new ones.

The full guide (uninstalling, every file in the zip) is `readme.txt` in each zip.

### Settings — `Mod\carslots\NFSHP2-carslots.ini`
Every setting is explained in English, Japanese and Chinese. The file is read when the game starts.

| Setting | Default | |
|---|---|---|
| `TrafficStyle` | 1 | 0 = the original traffic AI (every car the same speed, no gap kept) |
| `TrafficSpeedPercent` | 100 | traffic speed, 50–150 is sensible |
| `MenuOptions` | 1 | 0 = the original Challenge Setup menu |
| `TrackPoolMB` | -1 | memory for the track and the textures of all cars: -1 = chosen by the mod, 0 = the original size |
| `RenderPoolMB` | -1 | the game's drawing memory: -1 = 16 MB, 0 = the original size |
| `Diagnostics` | 0 | 1 = also note car counts, cops and traffic in the log (for a bug report, together with `Log=1` in `Mod\NFSHP2-host.ini`) |
| `Enabled` | 1 | 0 = the original car counts |

Leave the other settings as they are: they belong together.

### Known issues
- This mod raises how many cars race together, not how many are in Car Select. A car that replaces one of the game's cars can be used as before, but Car Select does not show extra entries in `Cars\Cars.ini` (`[car38]` and up), and races can crash with them. They need [NFSHP2 Added Cars Mod](https://github.com/m002017jp/NFSHP2-AddedCars-Mod).
- Traffic is placed on the road ahead of you as you drive, so there are only a few cars at the start and more as the race goes on.
- The game has 16 engine/horn sounds: each car model gets one and every car plays its own model's sound. With more than 16 different models in one race, the models left over are silent (`Audio = 1` in the ini: the old way, cars 17 and up share car 16's sound).
- After a car is reset to the road, it passes through other cars for about 2 seconds. That is the original game's behavior (it keeps a reset car from landing inside another one); with 60 cars you simply notice it more.
- Kintoun mod: the extra cars stay cars (no clouds). Use one mod at a time.
- One car model can be on the track at most 8 times, each with its own color. With the rivals' car set to *Same* and Full Grid 2x, the 9th to 12th car of your model have the same color as four other rivals; your own car keeps the color you picked.
- Very large hp2wsfix `[MEMORY]` values can leave too little memory for the mods; `memRender=512`, `memCars=128` were reported to work with the Weather mod.
- Not tested online — do not use it in multiplayer races.

### Bug reports
While you play, the log stays in memory and nothing is written to your disk.

- **The game crashed with an error window:** the log was saved at that moment. Open an [Issue](https://github.com/m002017jp/NFSHP2-CarSlots-Mod/issues) and attach `Mod\NFSHP2-mods.log` (ASI: `scripts\NFSHP2-mods.log`).
- **Anything else:** set `Log=1` in `Mod\NFSHP2-host.ini` and `Diagnostics = 1` in `Mod\carslots\NFSHP2-carslots.ini`, play until it happens again, then attach the same file. Set both back to 0 afterwards.

---

## 日本語

*Need for Speed: Hot Pursuit 2*（PC 版）で **1 レース最大 60 台**：プレイヤー + 対戦相手 15 + 一般車 40、Police On ならプレイヤー + 対戦相手 11 + 警察 8 + 一般車 40（元のゲームは 16 台まで）。感想・不具合報告を歓迎します。

- 台数は **Quick Race → Challenge Setup** で選びます：Traffic Off / On 1x～10x（1 段ごとに一般車 4 台）、Number of Opponents One / Full Grid 1x / 2x（Single Race・Tournament も）、Lap Knockout は対戦相手 1～15（Police On なら 1～11）。
- 9 台以上のレースでは、全車が道路に沿って 8 m おきに左右交互に並んでスタートします。
- AI 対戦相手は最大 15 台が実際に走ります。一般車はレース中ずっとコース全体に現れます。
- 警察は 3 台が同時にパトロールし、4 人を同時に追跡できます。
- 一般車は車種と個性に合わせて走ります（車ごとの最高速度、車間距離、追い越し）。ini の `TrafficStyle = 0` で元の一般車に戻ります。
- ゲームのファイルは何も変更しません。

**必要なもの：** `nfshp2.exe` **v2.42 No-CD fixed のみ**（LAA パッチ不要）、Windows 10 / 11。

MOD を多数・大きいものと併用する場合は、[NFSHP2 LAA Patcher](https://github.com/m002017jp/NFSHP2-LAA-Patcher) でゲームが 2 GB ではなく 4 GB 使えるようになります（この MOD はパッチ済みの exe でも動作します）。

**パッケージ：** 標準版（Windows の Direct3D 8）、DXVK 版（DXVK 3.1.1 同梱、Vulkan 1.3 が必要）、ASI 版（Ultimate ASI Loader 用。hp2wsfix・HD Reflections・d3d8to9 対応）。**1 つだけ**選び、混ぜないでください。Weather MOD を使っている場合は同じ名前のパッケージを選べば併用できます。Weather 0.9.6.1 と Track Slots 1.0.0.0 は MOD ホストが同じなので、順番は関係ありません。それより古いバージョンや、PS2 Physics 0.9.9.0、PS2 AI 0.9.9.0 と使う場合は、こちらを最後にコピーしてください（新しい MOD ホストを残すため）。

**インストール：** ゲームを閉じ、標準版・DXVK 版は `d3d8.dll` と `Mod`、ASI 版は `scripts` と `Mod` を `nfshp2.exe` のフォルダーにコピー。詳細は zip 内の `readme.txt` に。

**既知の問題：** 増えるのは 1 レースに出る車の台数で、Car Select の車種は増えません（元の車と入れ替えた車は使えますが、`Cars\Cars.ini` に追加した `[car38]` 以降の車を使うには [NFSHP2 Added Cars Mod](https://github.com/m002017jp/NFSHP2-AddedCars-Mod) が必要で、ないとレースで落ちることがあります）／一般車は走りながら前方に置かれるので、スタート直後は少なめ／エンジン音とホーンは 16 種類まで：車種ごとに 1 つ、17 車種目以降は無音（ini の `Audio = 1` で旧方式）／リセットされた車は約 2 秒ほかの車をすり抜けます（元のゲームの仕様）／Kintoun MOD とは同時に使えません／対戦相手の車を Same、Full Grid 2x にすると、同じ車種の 9～12 台目はほかの対戦相手 4 台と同じ色（自分の車は選んだ色のまま）／オンライン未対応。

**不具合の報告：** プレイ中、ログはディスクに書き込まれません。エラーのウィンドウが出て落ちた場合は、その時点で `Mod\NFSHP2-mods.log`（ASI 版は `scripts\NFSHP2-mods.log`）に保存されるので、[Issue](https://github.com/m002017jp/NFSHP2-CarSlots-Mod/issues) に添付してください。それ以外の場合は `Mod\NFSHP2-host.ini` の `Log` と `Mod\carslots\NFSHP2-carslots.ini` の `Diagnostics` を両方 1 にし、もう一度起きるまで遊んでから同じファイルを添付してください（終わったら 0 に戻します）。

---

## 繁體中文

讓 *Need for Speed: Hot Pursuit 2*（PC 版）**一場比賽最多 60 台車**：玩家 + 15 個對手 + 40 台一般車，Police On 時玩家 + 11 個對手 + 8 台警車 + 40 台一般車（原版最多 16 台）。歡迎回饋與回報問題。

- 車數在 **Quick Race → Challenge Setup** 裡選：Traffic Off / On 1x～10x（每一檔 4 台一般車）、Number of Opponents One / Full Grid 1x / 2x（Single Race 與 Tournament 也有），Lap Knockout 對手 1～15（Police On 時 1～11）。
- 超過 8 台車的比賽，整隊車沿著道路排列起跑，每 8 公尺一台、左右交錯。
- 真正會比賽的 AI 對手最多 15 個；一般車整場比賽沿著整條賽道持續出現。
- 同時有 3 台警車巡邏，可同時追捕 4 名 racer。
- 一般車依車款與個性開車（各自的最高速度、保持車距、會超車）；ini 設 `TrafficStyle = 0` 回到原版一般車。
- 不修改任何遊戲檔案。

**需求：** 只支援 `nfshp2.exe` **v2.42 No-CD fixed**（不需要 LAA patch）、Windows 10 / 11。

同時使用很多或很大的 mod 時，可以用 [NFSHP2 LAA Patcher](https://github.com/m002017jp/NFSHP2-LAA-Patcher) 讓遊戲使用 4 GB，而不是 2 GB（本 mod 在修改後的 exe 上也能執行）。

**套件：** 標準版（Windows 內建 Direct3D 8）、DXVK 版（附 DXVK 3.1.1，需要 Vulkan 1.3）、ASI 版（給 Ultimate ASI Loader，支援 hp2wsfix、HD Reflections 與 d3d8to9）。**只選一種**，不要混用。已經在用 Weather mod 的話請選同名套件，可以一起用；Weather 0.9.6.1 和 Track Slots 1.0.0.0 的 mod host 相同，順序沒有關係；更舊的版本，或 PS2 Physics 0.9.9.0、PS2 AI 0.9.9.0，請先複製它們，最後才複製本套件（留下較新的 mod host）。

**安裝：** 關閉遊戲，標準版／DXVK 版把 `d3d8.dll` 與 `Mod`、ASI 版把 `scripts` 與 `Mod` 複製到 `nfshp2.exe` 所在的資料夾。詳細說明見 zip 內的 `readme.txt`。

**已知問題：** 本 mod 增加的是同場車數，不是 Car Select 的車款（取代原廠車的車可以用，但在 `Cars\Cars.ini` 多加的 `[car38]` 以後的車要裝 [NFSHP2 Added Cars Mod](https://github.com/m002017jp/NFSHP2-AddedCars-Mod) 才能用，否則比賽可能當掉）／一般車是邊開邊放到前方路上，起跑時較少／引擎聲與喇叭最多 16 種：每個車款一種，超過 16 種車款時多出來的沒有聲音（ini 設 `Audio = 1` 回到舊方式）／被重置的車約 2 秒內會穿過其他車（原版遊戲的設計）／不能和 Kintoun mod 同時使用／對手車款設成 Same、選 Full Grid 2x 時，同款的第 9～12 台會和另外四個對手同色（你自己的車維持你選的顏色）／未支援連線對戰。

**回報問題：** 遊玩時不會把 log 寫進硬碟。遊戲跳出錯誤視窗當掉時，當下會存成 `Mod\NFSHP2-mods.log`（ASI 版是 `scripts\NFSHP2-mods.log`），請開一個 [Issue](https://github.com/m002017jp/NFSHP2-CarSlots-Mod/issues) 附上它。其他問題請先把 `Mod\NFSHP2-host.ini` 的 `Log` 和 `Mod\carslots\NFSHP2-carslots.ini` 的 `Diagnostics` 都改成 1，再玩到問題出現，附上同一個檔案（之後兩個都改回 0）。

---

Thanks to everyone who watched the demo and asked for this, and to the players whose feedback on the Weather mod made the shared mod host better.

Fan-made mod by Mori. Not affiliated with or endorsed by Electronic Arts. *Need for Speed* and *Hot Pursuit* are trademarks of Electronic Arts Inc. Source code is not published.
[DXVK](https://github.com/doitsujin/dxvk) by Philip Rebohle and contributors (zlib/libpng). [Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader) by ThirteenAG (MIT).
