# 聖誕老公公大冒險

[English README](README.md)

一款 16:9 橫向捲軸像素遊戲：聖誕老公公跑、跳、爬、鑽過 5 個隨機
產生的聖誕場景，打倒變成敵人的聖誕物品小怪和每關不同的 BOSS，
使用 [pixelcore](https://github.com/xikhar/pixelcore) skill 建立。

直接在瀏覽器玩：https://renfu-her.github.io/santa-christmas-adventure/

目前版本：**v0.1.0**（2026-12-26）

姊妹作，各自一個 repo 互相連結：
[Taiwan Night Market Snacks](https://github.com/renfu-her/taiwan-night-market-snacks)、
[Taiwan Night Market FPS](https://github.com/renfu-her/taiwan-night-market-fps)、
[Taipei 101 Pixel City](https://github.com/renfu-her/taipei-101-pixel-city)、
[Zombie Side-Scroller Adventure](https://github.com/renfu-her/zombie-side-scroller)。

## DEMO 畫面

![主選單](screenshots/demo-menu.jpg)

![遊玩畫面](screenshots/demo-gameplay.jpg)

瀏覽器截圖：主選單，以及第 1 關遊玩畫面。

## 玩法

- 聖誕老公公跑、跳、爬梯子和繩索、蹲下爬行鑽過低矮通道，
  像瑪利歐一樣踩小怪的頭。
- **5 顆愛心**。受傷會被擊退＋短暫無敵；掉進坑洞扣 1 顆心並回到
  平台上。
- **補血**：餅乾（+1♥）和牛奶（+1♥）每個場景隨機出現，BOSS 戰前
  必定有一個，打倒小怪也會掉。滿血吃到改給分數。
- **單向浮空平台**：從下方可以直接經過、跳起穿過去、落下站在上面，
  按蹲下＋跳往下穿回來。
- **地形每次隨機產生**：平台、梯子、坑洞、禮物箱、武器、補血品、
  小怪位置每局都不同，保證可以通過。BOSS 區地形每次也隨機變化。
- 背景顏色收斂：每關 2–3 種低飽和主色調，主角、小怪、武器和 HUD
  保持清楚。
- 小怪被打倒變成雪花和星光粒子消失，不血腥、不留屍體。

## 小怪：聖誕節的東西變成敵人（都會攻擊）

- **雪人怪** — 走得慢，丟雪球
- **薑餅人** — 跑得快，直線衝撞
- **聖誕襪怪** — 跳來跳去，跳躍撲擊
- **禮物盒怪** — 原地跳動後自爆式撲過來（只變雪花）
- **鈴鐺怪** — 浮在半空，發射聲波彈
- **拐杖糖怪** — 站在平台上發射糖果彈
- **聖誕樹小怪** — 血厚走得慢，會掉松果

## 武器（隨機掉落）

- 初始武器是**拐杖糖棒**，永遠不損壞（無限次近戰揮打）。
- 進階武器隨機掉落（小怪掉落、禮物箱、場景隨機位置），撿到進背包
  可以切換，**全部都有上限**：雪球 30、鈴鐺衝擊波 18、星星魔杖
  20、禮物炸彈 8、熱可可噴槍 40、煙火火箭 10。用完自動切回
  拐杖糖棒。
- **武器 Auto 預設開啟**，可以在主選單或暫停選單關閉。Auto 會自動
  攻擊射程內最近的敵人，不會幫你移動跳躍；關閉改手動攻擊。

## 5 個場景，5 隻 BOSS

1. **雪原村莊** — 巨型雪人王（大雪球、滾雪球衝撞、召喚小雪人）
2. **薑餅屋森林** — 薑餅巨人（餅乾碎片、跳躍震地、衝撞）
3. **聖誕市集** — 聖誕樹魔王（裝飾球炸彈、樹根震地、燈串電擊波）
4. **玩具工廠** — 胡桃鉗國王（大顎夾擊震波、召喚玩具兵、旋轉衝刺）
5. **北極禮物倉庫** — 坎卜斯・黑聖誕魔王（煤炭彈幕、鎖鏈橫掃、低血量狂暴）

每一關背景音樂都不一樣（聖誕鈴鐺風原創 chiptune，BOSS 戰加快）。
**背景音樂和角色聲音是兩個獨立開關**，預設都開啟，主選單和暫停
選單都能分別開關。

打贏最後 BOSS，**Congratulations!** 從畫面中間彈出，接著 **Winner**
大字和製作人員列表，有總分、送出的禮物數量、再玩一次和回主選單
按鈕。

## 操作

| 動作 | 鍵盤 |
| --- | --- |
| 移動 | A / D 或 ← / → |
| 跳 | W 或 ↑ |
| 蹲下／爬行 | S 或 ↓ |
| 爬梯子／繩索 | 在梯子旁按 W / S |
| 攻擊（手動模式） | F |
| 切換武器 | Q |
| 暫停 | 空白鍵／Esc |

畫面約佔瀏覽器寬度 80%、16:9 置中，手機等比例縮小加觸控按鈕。

## 如何執行

直接用瀏覽器打開 `index.html`，或啟動本機伺服器：

```bash
python3 -m http.server 8000
# 然後打開 http://localhost:8000/
```

或直接玩線上版：
https://renfu-her.github.io/santa-christmas-adventure/

## 更新紀錄

- **2026-12-26 — v0.1.0**：第一版。16:9 橫向捲軸，跑跳爬梯爬行加
  踩踏，5 顆愛心，餅乾和牛奶補血，武器 Auto 預設開啟可關閉，
  初始拐杖糖棒不損壞，6 種隨機掉落武器都有上限，7 種會攻擊的
  聖誕物品小怪，5 個隨機產生場景、5 隻不同 BOSS、每關不同背景
  音樂，音樂和角色聲音分開開關，單向平台，Congratulations! /
  Winner 結尾。

## 如何建立

Ren 指定玩法：橫向移動、5 個場景每關 BOSS 都不一樣、場景隨機
產生、小怪是聖誕節看到的東西變成敵人、主角是聖誕老公公可以
跑跳爬行、隨機有武器掉落、牛奶或餅乾補血、5 個血量、小怪會
攻擊。他看過完整設計 MD 後核准（「直接執行」）才開始製作。
細部規則（武器上限、Auto 預設、單向平台、背景少色調、每關音樂、
音樂／聲音分開、BOSS 區地形變化和可通過保證）照設計 MD 和之前
遊戲的慣例。遊戲是單一 HTML 檔，純 Canvas 2D，音樂音效 Web
Audio 合成，依照 [pixelcore](https://github.com/xikhar/pixelcore)
skill 建立。

## 製作人員

- Game Design / Director — Ren
- Programming / Pixel Art / Music — 阿晶 (Muse)
- Engine / Skill — [pixelcore](https://github.com/xikhar/pixelcore)
