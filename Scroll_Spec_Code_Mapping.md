# Scroll – Đối chiếu Spec yêu cầu ↔ Code (màn Language, core A7)

> **Phạm vi:** chức năng Scroll (スクロールバー) của màn **Language** – TCC8030, chạy trên core **A7**.
> **Nguồn spec:** Enterprise Architect – gói `スクロールバー` (ユースケース図 + 4 アクティビティ図).
> **Nguồn code:** `SSKK0006_DispCtrl_Ds_Language.c`, `SSKK0006_DispCtrl_Cmn.c`, `SSKK0006_DispCtrl_Cmn.h`.
>
> ⚠️ Code được đọc từ ảnh chụp màn hình. Số dòng là số dòng tại thời điểm chụp (file đang ở trạng thái `*` chưa lưu, nên có thể lệch vài dòng). Hàm nào **chưa xem được thân hàm** đều được ghi rõ là *chưa xác nhận*.

---

## Mục lục

1. [Tổng quan kết quả đối chiếu](#1-tổng-quan-kết-quả-đối-chiếu)
2. [Kiến trúc code liên quan](#2-kiến-trúc-code-liên-quan)
3. [Sơ đồ 0 – ユースケース図 (Use case tổng quan)](#3-sơ-đồ-0--ユースケース図-use-case-tổng-quan)
4. [Sơ đồ 1 – スクロールバーのサムを操作する (Kéo thumb)](#4-sơ-đồ-1--スクロールバーのサムを操作する-kéo-thumb)
5. [Sơ đồ 2 – スクロールバーの上下矢印を操作する (Nút mũi tên)](#5-sơ-đồ-2--スクロールバーの上下矢印を操作する-nút-mũi-tên)
6. [Sơ đồ 3 – リストを操作する (Kéo list)](#6-sơ-đồ-3--リストを操作する-kéo-list)
7. [Sơ đồ 4 – スクロールバーの背景を操作する (Chạm nền thanh cuộn)](#7-sơ-đồ-4--スクロールバーの背景を操作する-chạm-nền-thanh-cuộn)
8. [Hành vi có trong code nhưng KHÔNG có trong spec](#8-hành-vi-có-trong-code-nhưng-không-có-trong-spec)
9. [Danh sách vấn đề & đề xuất](#9-danh-sách-vấn-đề--đề-xuất)
10. [Phụ lục A – Bảng tra hàm](#10-phụ-lục-a--bảng-tra-hàm)
11. [Phụ lục B – Thuật ngữ JP ↔ VN ↔ code](#11-phụ-lục-b--thuật-ngữ-jp--vn--code)

---

## 1. Tổng quan kết quả đối chiếu

| # | Sơ đồ spec | Yêu cầu chính | Hàm code tương ứng | Kết quả |
|---|---|---|---|---|
| 0 | ユースケース図 | 4 thao tác scroll + xuất ra Display | `CtrlScrollEvent`, `Lang_CreateDisp` | ✅ Có đủ 4 nhánh |
| 1 | サムを操作する | Kéo thumb → thumb di chuyển trong phạm vi, list chạy theo | `OnTouchPress(THUMB)` → `OnTouchMove` case `MOVE_THUMB` | ❌ **Không match** – thiếu đồng bộ (xem [§4.4](#44-kết-luận)) |
| 2 | 上下矢印を操作する | Tap = 1 bước, long-press = lặp, bước = kích thước thumb | `dispctrl_cmn_step_scroll`, nhánh `SHORTTAP / LONGPRESSED / REPEATPRESSED` | ✅ Match |
| 3 | リストを操作する | Swipe list theo lượng di chuyển, chặn ở đầu/cuối, thumb chạy theo | `OnTouchMove` case `MOVE_CONTENT`, `UpdateThumbFromOffset` | ✅ Match (⚠️ có thêm flick + snap ngoài spec) |
| 4 | 背景を操作する | Tap nền → tâm thumb tới vị trí tap, chặn ở đầu/cuối, list chạy theo | `OnTouchTap(THUMB)` → `dispctrl_cmn_scrollbar_bg_tap` → `UpdateOffsetFromThumb` | ✅ Match (⚠️ snap có thể làm lệch tâm) |

---

## 2. Kiến trúc code liên quan

### 2.1 Phân vai

| Module | File | Vai trò |
|---|---|---|
| **Language** | `SSKK0006_DispCtrl_Ds_Language.c` | Cấu hình kích thước, gom touch mask, gọi Cmn, snap, xuất kết quả ra GUI |
| **Cmn** | `SSKK0006_DispCtrl_Cmn.c/.h` | Logic scroll dùng chung: drag, tap, arrow, flick, clamp, quy đổi offset ↔ thumb |
| **Dữ liệu chung** | `Lang_ScrollSys` (`T_DISPCTRL_CMN_SCROLL_SYS`) | Trạng thái scroll. Cmn **ghi**, Language **đọc** để hiển thị |

### 2.2 Sơ đồ block

```mermaid
flowchart LR
    subgraph LANG["DispCtrl_Ds_Language.c"]
        L1["Lang_InitScroll<br/>(khi RESTART)"]
        L2["DispCtrl_Ds_Lang_Main<br/>(mỗi chu kỳ)"]
        L3["Lang_CtrlScroll<br/>gom mask → input"]
        L4["Snap<br/>(khi curr_mode == NONE)"]
        L5["Lang_CreateDisp<br/>SetDispIF_*"]
    end

    subgraph CMN["DispCtrl_Cmn.c"]
        C1["DispCtrl_Cmn_InitScrollSys"]
        C2["DispCtrl_Cmn_UpdateTouchSys ×3"]
        C3["DispCtrl_Cmn_CtrlScrollEvent"]
        C4["DispCtrl_Cmn_CalcSnapPos<br/>DispCtrl_Cmn_SetScrollPos"]
    end

    SYS[("Lang_ScrollSys<br/>scroll_offset, thumb_y, curr_mode…")]
    GUI["IC_Set_D_LANGUAGE_*<br/>→ GUI / Display"]

    L1 --> C1
    L2 --> C2
    C2 -- "TouchEvtMasks" --> L3
    L3 --> C3
    L4 --> C4
    C1 -- ghi --> SYS
    C3 -- ghi --> SYS
    C4 -- ghi --> SYS
    SYS -- đọc --> L5
    L5 --> GUI
```

### 2.3 Thứ tự xử lý trong 1 chu kỳ (`DispCtrl_Ds_Lang_Main`, Language.c L577–606)

```mermaid
sequenceDiagram
    participant M as Lang_Main
    participant C as Cmn
    participant S as Lang_ScrollSys
    participant G as GUI (IC_Set_D_*)

    Note over M: req == RESTART → Lang_InitScroll() → InitScrollSys()
    M->>C: UpdateTouchSys(Cmn / Scroll / Setting)
    C-->>M: Lang_TouchEvtMasks_*
    M->>M: Lang_CtrlLangSetting()
    M->>C: Lang_CtrlScroll → CtrlScrollEvent(&sys, &input, touch_y, dir)
    C->>S: cập nhật scroll_offset / thumb_y / curr_mode
    alt curr_mode == NONE
        M->>C: CalcSnapPos() + SetScrollPos()
        C->>S: offset đã snap
    end
    M->>S: Lang_CreateDisp() đọc trạng thái
    M->>G: LIST_POS / SLIDER_POS / SLIDER_MULT
```

### 2.4 Bộ phân phối sự kiện `DispCtrl_Cmn_CtrlScrollEvent` (Cmn.c L838–902)

Chuỗi `if / else if`: **mỗi chu kỳ chỉ chạy 1 nhánh**, theo thứ tự ưu tiên content → thumb → ▲ → ▼ → không có sự kiện.

| Ưu tiên | Mask | Bit sự kiện | Hàm gọi | Thuộc sơ đồ spec |
|---|---|---|---|---|
| 1 | `mask_content` | `MOVE` | `OnTouchMove` | 3 |
| | | `PRESSED` | `OnTouchPress(CONTENT)` | 3 |
| | | `RELEASED` | `OnTouchMove` + `OnTouchRelease` | 3 |
| | | `FLICK \| THROW` | `OnTouchFlick(CONTENT)` | *ngoài spec* |
| 2 | `mask_thumb` | `TAP` | `OnTouchTap(THUMB)` | 4 |
| | | `PRESSED` | `OnTouchTap` + `OnTouchPress(THUMB)` | 1, 4 |
| | | `MOVE` | `OnTouchMove` | 1 |
| | | `RELEASED` | `OnTouchMove` + `OnTouchRelease` | 1 |
| | | `FLICK \| THROW` | `OnTouchFlick(THUMB)` | *ngoài spec* |
| 3 | `mask_arrow_up` | `SHORTTAP` | `OnTouchPress(ARROW_UP)` | 2 |
| | | `LONGPRESSED` | `OnTouchPress` + reset `repeat_press_cnt` | 2 |
| | | `REPEATPRESSED` | cứ `RP_PROC_DIV` lần → `OnTouchPress` | 2 |
| 4 | `mask_arrow_down` | (giống ▲) | `OnTouchPress(ARROW_DOWN)` | 2 |
| 5 | (không có) | — | `DispCtrl_Cmn_ScrollUpdate` (chạy flick) | *ngoài spec* |

### 2.5 Mô hình hình học (dùng chung cho mọi sơ đồ)

Các giá trị dưới đây được tính trong `DispCtrl_Cmn_InitScrollSys` (Cmn.c L424–461):

| Field | Công thức | Ý nghĩa thực tế |
|---|---|---|
| `viewport_height` | `LANG_VIEWPORT_HEIGHT` | 表示範囲 – khung vàng trong ảnh spec của sơ đồ 3 |
| `content_height` | `LANG_CONTENT_HEIGHT` | Toàn bộ list – khung đỏ trong ảnh spec của sơ đồ 3 |
| `track_height` | `LANG_TRUCK_HEIGHT` | 移動範囲 của thumb – khung vàng trong ảnh spec của sơ đồ 1, 2 |
| `start_thumb_offset` | `LANG_START_THUMB_OFFSET` | Tọa độ Y trên màn hình của **上端 (mép dưới mũi tên ▲)** |
| `scroll_max` | `content_h − viewport_h` | Offset lớn nhất: đáy list trùng đáy 表示範囲 |
| `thumb_height` | `viewport_h × track_h / content_h` | Kích thước サム – khung đỏ trong ảnh spec của sơ đồ 1, 2 |
| `thumb_y_max` | `track_h − thumb_height` | Thumb chạm **下端 (mép trên mũi tên ▼)** |

Quan hệ tỷ lệ giữa list và thumb (dùng trong `UpdateThumbFromOffset` / `UpdateOffsetFromThumb`):

```
scroll_offset : scroll_max  =  thumb_y : thumb_y_max
```

---

## 3. Sơ đồ 0 – ユースケース図 (Use case tổng quan)

### 3.1 Sơ đồ nói gì

```mermaid
flowchart LR
    Guest(["👤 Guest"]) --> Operator
    Owner(["👤 Owner"]) --> Operator
    Service(["👤 Service"]) --> Operator
    Developer(["👤 Developer"]) --> Operator
    Operator(["👤 Operator"]) -. "«use»" .-> UC0(["画面をスクロールする<br/>Cuộn màn hình"])

    subgraph MC["MonitorController"]
        UC1(["スクロールバーのサムを操作する<br/>Thao tác thumb"])
        UC2(["リストを操作する<br/>Thao tác list"])
        UC3(["スクロールバーの上下矢印を操作する<br/>Thao tác mũi tên ▲▼"])
        UC4(["スクロールバーの背景を操作する<br/>Thao tác nền thanh cuộn"])
    end

    UC0 --- UC1
    UC0 --- UC2
    UC0 --- UC3
    UC0 --- UC4
    MC --- Display(["👤 Display"])
```

| Thành phần | Ý nghĩa |
|---|---|
| Guest / Owner / Service / Developer | Các loại user, đều **kế thừa** Operator. Ai cũng được dùng scroll, không phân quyền |
| Operator «use» 画面をスクロールする | Người vận hành thực hiện việc cuộn màn hình |
| MonitorController (system boundary) | Hệ thống điều khiển màn hình, gồm 4 use case con |
| Display | Actor nhận kết quả hiển thị |

### 3.2 Yêu cầu rút ra

- **R0-1:** Cuộn màn hình được bằng **4 cách**: thumb, list, mũi tên ▲▼, nền thanh cuộn.
- **R0-2:** Kết quả cuộn phải được **xuất ra Display**.
- **R0-3:** Mọi loại user đều có quyền giống nhau với scroll.

### 3.3 Đối chiếu code

| Yêu cầu | Code | Match |
|---|---|---|
| R0-1 | `DispCtrl_Cmn_CtrlScrollEvent` có đủ 4 nhóm nhánh: `mask_content`, `mask_thumb` (gồm cả nền), `mask_arrow_up`, `mask_arrow_down` | ✅ |
| R0-1 (nguồn mask) | `Lang_CtrlScroll` (Language.c L835–865): `mask_content` = `LISTGR` OR tất cả `Setting[i]`; `mask_thumb` = `LANG_TOUCH_SCROLL`; `mask_arrow_*` = `LANG_TOUCH_UPARROW / DOWNARROW` | ✅ |
| R0-2 | `Lang_CreateDisp` (L876–886) → `Lang_SetDispIF_DispAreaPos` → `IC_Set_D_LANGUAGE_LIST_POS`; `Lang_SetDispIF_ScrollBarPos` → `IC_Set_D_LANGUAGE_SLIDER_POS`; `Lang_SetDispIF_ScrollBarSize` → `IC_Set_D_LANGUAGE_SLIDER_MULT` | ✅ |
| R0-3 | Code scroll không kiểm tra loại user | ✅ |

**Code liên quan – gom mask (Language.c L841–855):**

```c
input.mask_content = Lang_TouchEvtMasks_Scroll[LANG_TOUCH_LISTGR];
for (i = 0U; i < LANG_LIST_NUM; i++) {
    input.mask_content |= Lang_TouchEvtMasks_Setting[i];   /* chạm lên item vẫn kéo được list */
}
input.mask_thumb      = Lang_TouchEvtMasks_Scroll[LANG_TOUCH_SCROLL];
input.mask_arrow_up   = Lang_TouchEvtMasks_Scroll[LANG_TOUCH_UPARROW];
input.mask_arrow_down = Lang_TouchEvtMasks_Scroll[LANG_TOUCH_DOWNARROW];

DispCtrl_Cmn_CtrlScrollEvent(&Lang_ScrollSys, &input, IC_Get_TOUCH_DATA_Y, IC_Get_TOUCH_DATA_DIRECTION);
```

> `mask_thumb` phủ **toàn bộ thanh cuộn** (cả thumb lẫn nền). Việc phân biệt "chạm thumb" với "chạm nền" do `dispctrl_cmn_is_thumb_touch` làm (xem [§7](#7-sơ-đồ-4--スクロールバーの背景を操作する-chạm-nền-thanh-cuộn)).

---

## 4. Sơ đồ 1 – スクロールバーのサムを操作する (Kéo thumb)

### 4.1 Sơ đồ nói gì

```mermaid
flowchart TD
    S((開始)) --> D{"«Start»<br/>スクロールバーの移動判定"}
    D -- "[下に移動]" --> A1["スクロールバーのサムを下に移動する<br/>• Thumb đi xuống theo lượng di chuyển tọa độ<br/>• Không vượt quá 下端"]
    D -- "[上に移動]" --> A2["スクロールバーのサムを上に移動する<br/>• Thumb đi lên theo lượng di chuyển tọa độ<br/>• Không vượt quá 上端"]
    A1 --> B1["サムの移動に合わせてリストを移動する<br/>List chạy theo thumb"]
    A2 --> B2["サムの移動に合わせてリストを移動する<br/>List chạy theo thumb"]
    B1 --> E{"«End»"}
    B2 --> E
    E --> F((終了))
```

**Ghi chú «description» trong spec:**
- Kéo **xuống** thì thumb đi **xuống**. Kéo **lên** thì thumb đi **lên**. Thumb đi cùng chiều ngón tay.
- Ảnh `サム_下移動`: **下端 = đến mép trên của hình mũi tên ▼** (矢印意匠の上部まで).
- Ảnh `サム_上移動`: **上端 = đến mép dưới của hình mũi tên ▲** (矢印意匠の下部まで).
- Khung vàng = 移動範囲 (phạm vi di chuyển). Khung đỏ = サム.

### 4.2 Yêu cầu rút ra

| ID | Yêu cầu |
|---|---|
| R1-1 | Bắt đầu kéo khi chạm lên **thumb** |
| R1-2 | Thumb di chuyển **đúng bằng** lượng di chuyển Y của ngón tay, **cùng chiều** |
| R1-3 | Thumb không vượt 上端 (mép dưới ▲) và 下端 (mép trên ▼) |
| R1-4 | List di chuyển **tương ứng** với thumb |

### 4.3 Đối chiếu code

**Luồng gọi:**

```mermaid
flowchart LR
    P["mask_thumb PRESSED"] --> T["OnTouchTap(THUMB)"] --> PR["OnTouchPress(THUMB)<br/>is_thumb_touch == TRUE<br/>→ curr_mode = MOVE_THUMB"]
    M["mask_thumb MOVE"] --> MV["OnTouchMove<br/>case MOVE_THUMB"]
    R["mask_thumb RELEASED"] --> MV2["OnTouchMove"] --> RL["OnTouchRelease<br/>curr_mode = NONE"]
    MV -. "❌ đang thiếu" .-> U["UpdateOffsetFromThumb"]
```

| Yêu cầu | Code | Match |
|---|---|---|
| R1-1 | `DispCtrl_Cmn_OnTouchPress` (Cmn.c L583–617): `prev_touch_y = y`, `is_thumb_touch == TRUE` → `curr_mode = MOVE_THUMB` | ✅ |
| R1-2 | `OnTouchMove` case `MOVE_THUMB` (L647–656): `delta = prev_touch_y − y; new_thumb_y = thumb_y − delta;`. Ngón tay đi xuống thì `y` tăng, `delta` âm, `new_thumb_y` tăng: thumb đi xuống, cùng chiều ✅. **Nhưng `new_thumb_y` không được gán vào `sys->thumb_y`** | ❌ |
| R1-3 | Phần chặn biên nằm trong `DispCtrl_Cmn_UpdateOffsetFromThumb` (L492–502): `clamp(new_thumb_y, THUMB_Y_MIN, thumb_y_max)`. **Hàm này không được gọi** | ❌ |
| R1-4 | Cũng trong `UpdateOffsetFromThumb`: `scroll_offset = new_thumb_y × scroll_max / thumb_y_max`. **Không được gọi** | ❌ |
| R1-3 (vị trí 上端/下端) | Phụ thuộc giá trị `LANG_START_THUMB_OFFSET` (= tọa độ mép dưới ▲) và `LANG_TRUCK_HEIGHT` (= khoảng giữa mép dưới ▲ và mép trên ▼) | ⚠️ Cần kiểm tra giá trị macro |

**Code hiện tại – `OnTouchMove` (Cmn.c L629–663):**

```c
void DispCtrl_Cmn_OnTouchMove(T_DISPCTRL_CMN_SCROLL_SYS *sys, SI_16 y)
{
    SI_16 delta;
    SI_16 new_thumb_y;

    switch (sys->curr_mode) {
    case DISPCTRL_CMN_SCROLL_MODE_MOVE_CONTENT:
        /* ... (xem §6) ... */
        break;
    case DISPCTRL_CMN_SCROLL_MODE_MOVE_THUMB:
        delta = (SI_16)(sys->prev_touch_y - y);
        new_thumb_y = sys->thumb_y - delta;

        /* コンテンツ位置同期 */
                                   /* ← L654–655: TRỐNG */
        break;
    default:
        break;
    }
    sys->prev_touch_y = y;
}
```

**Hàm cần được gọi – `UpdateOffsetFromThumb` (Cmn.c L492–502):**

```c
void DispCtrl_Cmn_UpdateOffsetFromThumb(T_DISPCTRL_CMN_SCROLL_SYS *sys, SI_16 new_thumb_y)
{
    if (sys->thumb_y_max > DISPCTRL_CMN_THUMB_Y_MIN) {
        /* サムの範囲制限 → R1-3 */
        new_thumb_y  = (SI_16)dispctrl_cmn_clamp(new_thumb_y, DISPCTRL_CMN_THUMB_Y_MIN, sys->thumb_y_max);
        sys->thumb_y = new_thumb_y;
        /* サム位置 → コンテンツ位置 → R1-4 */
        sys->scroll_offset = (SI_16)((SI_32)new_thumb_y * sys->scroll_max / sys->thumb_y_max);
    }
}
```

### 4.4 Kết luận

❌ **Không match.** Với code hiện tại, kéo thumb thì **cả thumb lẫn list đều đứng yên**, vì `new_thumb_y` chỉ là biến cục bộ, tính xong rồi bỏ.

**Đề xuất sửa (1 dòng):**

```c
    case DISPCTRL_CMN_SCROLL_MODE_MOVE_THUMB:
        delta = (SI_16)(sys->prev_touch_y - y);
        new_thumb_y = sys->thumb_y - delta;

        /* コンテンツ位置同期 */
        DispCtrl_Cmn_UpdateOffsetFromThumb(sys, new_thumb_y);   /* ← thêm */
        break;
```

> Khi sửa thì nên viết thêm 1 test case: kéo thumb vượt quá 下端 và xác nhận `thumb_y == thumb_y_max`, `scroll_offset == scroll_max`.

---

## 5. Sơ đồ 2 – スクロールバーの上下矢印を操作する (Nút mũi tên)

### 5.1 Sơ đồ nói gì

```mermaid
flowchart TD
    S((開始)) --> D{"«Start»<br/>上矢印 or 下矢印の操作判定"}
    D -- "[下矢印]" --> A1["サムを下に移動する<br/>• Tap: di chuyển 1 lần<br/>• Long-press: lặp lại<br/>• Lượng di chuyển = kích thước thumb<br/>• Đến 下端 thì dừng"]
    D -- "[上矢印]" --> A2["サムを上に移動する<br/>• Tap: di chuyển 1 lần<br/>• Long-press: lặp lại<br/>• Lượng di chuyển = kích thước thumb<br/>• Đến 上端 thì dừng"]
    A1 --> B1["サムの移動に合わせてリストを移動する"]
    A2 --> B2["サムの移動に合わせてリストを移動する"]
    B1 --> E{"«End»"} --> F((終了))
    B2 --> E
```

**«decisionInput»:** thao tác trên mũi tên gồm **tap** và **long-press**. ▼ thì thumb đi xuống, ▲ thì thumb đi lên.

### 5.2 Yêu cầu rút ra

| ID | Yêu cầu |
|---|---|
| R2-1 | Tap ▼/▲ thì thumb đi xuống/lên **1 lần** |
| R2-2 | Long-press thì **lặp lại** việc di chuyển |
| R2-3 | Mỗi bước di chuyển = **kích thước thumb** (サムのサイズ) |
| R2-4 | Dừng ở 上端 / 下端 |
| R2-5 | List chạy theo thumb |

### 5.3 Đối chiếu code

**Luồng gọi:**

```mermaid
flowchart LR
    ST["mask_arrow_* SHORTTAP"] --> P1["OnTouchPress(ARROW_*)"]
    LP["mask_arrow_* LONGPRESSED"] --> P2["OnTouchPress(ARROW_*)<br/>repeat_press_cnt = INIT"]
    RP["mask_arrow_* REPEATPRESSED"] --> CNT["repeat_press_cnt++<br/>phase = cnt % RP_PROC_DIV"] -->|"phase == RP_PROC_PHASE"| P3["OnTouchPress(ARROW_*)"]
    P1 & P2 & P3 --> STEP["dispctrl_cmn_step_scroll<br/>step = thumb_height × dir"] --> U["UpdateOffsetFromThumb<br/>clamp + đồng bộ list"]
```

| Yêu cầu | Code | Match |
|---|---|---|
| R2-1 | `CtrlScrollEvent` nhánh `SHORTTAP` (L871–872, L885–886) → `OnTouchPress(ARROW_UP/DOWN)` → `dispctrl_cmn_step_scroll(sys, THUMB_STEP_DIR_UP/DOWN)` (L606–610) | ✅ |
| R2-2 | Nhánh `LONGPRESSED` (L873–875): bước 1 + reset bộ đếm. Nhánh `REPEATPRESSED` (L876–881): bộ đếm `% RP_PROC_DIV` dùng để điều tốc độ lặp | ✅ |
| R2-3 | `dispctrl_cmn_step_scroll` (L514–525): `step = sys->thumb_height * (SI_16)direction;` – comment gốc: 「サムの高さ分」移動させる | ✅ |
| R2-4 | `UpdateOffsetFromThumb` → `clamp(…, THUMB_Y_MIN, thumb_y_max)` | ✅ |
| R2-5 | `UpdateOffsetFromThumb` → `scroll_offset = thumb_y × scroll_max / thumb_y_max` | ✅ |

**Code – `dispctrl_cmn_step_scroll` (Cmn.c L514–525):**

```c
/* 備考: direction: -1 (Up), +1 (Down) */
static void dispctrl_cmn_step_scroll(T_DISPCTRL_CMN_SCROLL_SYS *sys, SI_8 direction)
{
    SI_16 step;
    SI_16 new_thumb_y;

    /* 現在のサム位置に対して「サムの高さ分」移動させる → R2-3 */
    step = sys->thumb_height * (SI_16)direction;
    new_thumb_y = (sys->thumb_y + step);

    /* コンテンツ位置同期 → R2-4, R2-5 */
    DispCtrl_Cmn_UpdateOffsetFromThumb(sys, new_thumb_y);
}
```

**Code – long-press (Cmn.c L873–881, nút ▲; ▼ tương tự L887–895):**

```c
} else if (input->mask_arrow_up & DISPCTRL_CMN_MASK_LONGPRESSED) {
    DispCtrl_Cmn_OnTouchPress(sys, touch_y, DISPCTRL_CMN_SCROLL_TARGET_ARROW_UP);
    sys->repeat_press_cnt = DISPCTRL_CMN_RP_CNT_INIT_VAL;
} else if (input->mask_arrow_up & DISPCTRL_CMN_MASK_REPEATPRESSED) {
    sys->repeat_press_cnt++;
    phase = sys->repeat_press_cnt % DISPCTRL_CMN_RP_PROC_DIV;
    if (phase == DISPCTRL_CMN_RP_PROC_PHASE) {
        DispCtrl_Cmn_OnTouchPress(sys, touch_y, DISPCTRL_CMN_SCROLL_TARGET_ARROW_UP);
    }
}
```

### 5.4 Kết luận

✅ **Match.** Hai điểm cần lưu ý:

- **Ý nghĩa thực tế của "1 bước = thumb_height":** quy đổi ra list thì 1 bước ≈ `thumb_height × scroll_max / thumb_y_max` ≈ **1 trang (viewport_h)**.
- **Tác động của snap:** `OnTouchPress` đặt `curr_mode = NONE` trước khi xử lý mũi tên. Vì vậy ở cuối `Lang_CtrlScroll`, snap luôn chạy sau mỗi bước. Nếu 1 trang không chia hết cho pitch, list sẽ bị đẩy thêm tới ranh giới item kế tiếp (snap làm tròn lên, xem [§9 – I-3](#9-danh-sách-vấn-đề--đề-xuất)). Cần xác nhận với spec xem điều này có chấp nhận được không.
- Tốc độ lặp khi long-press phụ thuộc giá trị `RP_PROC_DIV` và chu kỳ sinh `REPEATPRESSED` của TouchFramework. Spec không định nghĩa tốc độ.

---

## 6. Sơ đồ 3 – リストを操作する (Kéo list)

### 6.1 Sơ đồ nói gì

```mermaid
flowchart TD
    S((開始)) --> D{"«Start»<br/>リストのスワイプ判定"}
    D -- "[下にスワイプ]" --> A1["リストを下に移動する<br/>• List đi xuống theo lượng di chuyển → hiện item phía trên<br/>• Dừng khi mép trên list = mép trên 表示範囲"]
    D -- "[上にスワイプ]" --> A2["リストを上に移動する<br/>• List đi lên theo lượng di chuyển → hiện item phía dưới<br/>• Dừng khi mép dưới list = mép dưới 表示範囲"]
    A1 --> B1["リストの移動に合わせてスクロールバーのサムを移動する"]
    A2 --> B2["リストの移動に合わせてスクロールバーのサムを移動する"]
    B1 --> E{"«End» リストのスワイプ判定"} --> F((終了))
    B2 --> E
```

**Ảnh minh họa trong spec:**
- `表示範囲のイメージ`: khung vàng = vùng list hiển thị trên màn hình.
- `リスト_上端イメージ`: ở 上端 thì **Guest** nằm trên cùng. Swipe xuống (mũi tên đỏ) làm khung đỏ (list) đi xuống, item phía trên lộ ra trong khung vàng.
- `リスト_下端イメージ`: ở 下端 thì **nút "+" (thêm user)** nằm dưới cùng (khi số user ≤ 29). Đây là ảnh mẫu của màn UserList, nhưng quy tắc áp dụng chung cho mọi list.

### 6.2 Yêu cầu rút ra

| ID | Yêu cầu |
|---|---|
| R3-1 | Swipe trên **vùng list** thì list di chuyển theo **lượng di chuyển Y** của ngón tay, **cùng chiều** |
| R3-2 | Không cuộn quá đầu: mép trên list = mép trên 表示範囲 |
| R3-3 | Không cuộn quá cuối: mép dưới list = mép dưới 表示範囲 |
| R3-4 | Thumb chạy theo list |

### 6.3 Đối chiếu code

**Luồng gọi:**

```mermaid
flowchart LR
    P["mask_content PRESSED"] --> PR["OnTouchPress(CONTENT)<br/>prev_touch_y = y<br/>curr_mode = MOVE_CONTENT"]
    M["mask_content MOVE"] --> MV["OnTouchMove case MOVE_CONTENT<br/>offset += prev − y<br/>clamp(0, scroll_max)"] --> UT["UpdateThumbFromOffset"]
    R["mask_content RELEASED"] --> MV2["OnTouchMove"] --> RL["OnTouchRelease<br/>curr_mode = NONE"] --> SN["(Language) Snap"]
```

| Yêu cầu | Code | Match |
|---|---|---|
| R3-1 (vùng) | `mask_content` = `LISTGR` OR `Setting[i]` (Language.c L847–850). Chạm lên item vẫn kéo được list | ✅ |
| R3-1 (lượng, chiều) | `OnTouchMove` case `MOVE_CONTENT` (Cmn.c L635–646): `delta = prev_touch_y − y; scroll_offset += delta;`. Ngón tay đi xuống thì `delta < 0`, offset giảm, item phía trên hiện ra ✅ | ✅ |
| R3-2 | `clamp(scroll_offset, DISPCTRL_CMN_SCROLL_MIN, scroll_max)`, với MIN = 0 tương ứng mép trên list trùng mép trên viewport | ✅ |
| R3-3 | `scroll_max = content_h − viewport_h` (InitScrollSys L440–444): mép dưới list trùng mép dưới viewport | ✅ (*phụ thuộc `LANG_CONTENT_HEIGHT` đúng*) |
| R3-4 | `DispCtrl_Cmn_UpdateThumbFromOffset` (L473–480): `thumb_y = offset × thumb_y_max / scroll_max` | ✅ |

**Code – `OnTouchMove` case `MOVE_CONTENT` (Cmn.c L635–646):**

```c
case DISPCTRL_CMN_SCROLL_MODE_MOVE_CONTENT:
    delta = (SI_16)(sys->prev_touch_y - y);                 /* R3-1 */
    sys->scroll_offset += delta;
    sys->scroll_offset = (SI_16)dispctrl_cmn_clamp(sys->scroll_offset,
                         DISPCTRL_CMN_SCROLL_MIN, sys->scroll_max);   /* R3-2, R3-3 */
    /* サム位置同期 */
    DispCtrl_Cmn_UpdateThumbFromOffset(sys);                 /* R3-4 */
    break;
```

**Code – `UpdateThumbFromOffset` (Cmn.c L473–480):**

```c
void DispCtrl_Cmn_UpdateThumbFromOffset(T_DISPCTRL_CMN_SCROLL_SYS *sys)
{
    if ((sys->scroll_max <= DISPCTRL_CMN_SCROLL_MIN) || (sys->thumb_y_max <= DISPCTRL_CMN_THUMB_Y_MIN)) {
        sys->thumb_y = DISPCTRL_CMN_THUMB_Y_ORG;
    } else {
        sys->thumb_y = (SI_16)((SI_32)sys->scroll_offset * sys->thumb_y_max / sys->scroll_max);
    }
}
```

### 6.4 Kết luận

✅ **Match** phần lõi. Code có thêm **2 hành vi không có trong spec** (chi tiết ở [§8](#8-hành-vi-có-trong-code-nhưng-không-có-trong-spec)):

1. **Flick:** vuốt nhanh thì list tự trượt tiếp sau khi nhả tay.
2. **Snap:** khi dừng, list được đẩy về ranh giới item, luôn **làm tròn lên**.

Cả hai đều làm list di chuyển **khác với "lượng di chuyển của ngón tay"** như spec mô tả.

---

## 7. Sơ đồ 4 – スクロールバーの背景を操作する (Chạm nền thanh cuộn)

### 7.1 Sơ đồ nói gì

```mermaid
flowchart TD
    S((開始)) --> D{"«Start»<br/>スクロールバーの背景をタップ"}
    D -- "[成立]" --> A["スクロールバーのサムを移動する<br/>• Tâm thumb tới đúng vị trí tap<br/>• Nếu thumb vượt phạm vi:<br/>  – mép trên thumb = 上端 phạm vi, hoặc<br/>  – mép dưới thumb = 下端 phạm vi"]
    A --> B["サムの移動に合わせてリストを移動する"]
    D -- "[非成立]" --> E
    B --> E{"«End»"} --> F((終了))
```

- 移動範囲: tham chiếu sơ đồ 1 (thumb).
- Ảnh `背景`: phần nền của rãnh, tức vùng không có thumb.

### 7.2 Yêu cầu rút ra

| ID | Yêu cầu |
|---|---|
| R4-1 | Tap vào **nền** rãnh (không phải thumb) thì xử lý; tap trúng thumb thì không làm gì (非成立) |
| R4-2 | Thumb di chuyển sao cho **tâm thumb = vị trí tap** |
| R4-3 | Nếu bị tràn: mép trên thumb = 上端, hoặc mép dưới thumb = 下端 |
| R4-4 | List chạy theo thumb |

### 7.3 Đối chiếu code

**Luồng gọi:**

```mermaid
flowchart LR
    T["mask_thumb TAP<br/>(hoặc PRESSED)"] --> OT["OnTouchTap(THUMB)"] --> J{"dispctrl_cmn_is_thumb_touch(y)"}
    J -- "D_FALSE (nền) → 成立" --> BG["dispctrl_cmn_scrollbar_bg_tap<br/>new_thumb_y = y − start_thumb_offset − thumb_height/2"] --> U["UpdateOffsetFromThumb<br/>clamp + đồng bộ list"]
    J -- "TRUE (trúng thumb) → 非成立" --> N["không làm gì"]
```

| Yêu cầu | Code | Match |
|---|---|---|
| R4-1 | `DispCtrl_Cmn_OnTouchTap` (Cmn.c L712–727): `is_thumb_touch == D_FALSE` thì gọi `scrollbar_bg_tap`, ngược lại không làm gì | ✅ (*thân `dispctrl_cmn_is_thumb_touch` chưa xác nhận*) |
| R4-2 | `dispctrl_cmn_scrollbar_bg_tap` (L343–352): `new_thumb_y = y − start_thumb_offset − thumb_height / 2`. Đổi tọa độ màn hình sang tọa độ trong rãnh, rồi trừ nửa thumb để **tâm thumb rơi vào điểm tap** | ✅ |
| R4-3 | `UpdateOffsetFromThumb` → `clamp(new_thumb_y, THUMB_Y_MIN, thumb_y_max)`. MIN tương ứng mép trên thumb = 上端; `thumb_y_max` tương ứng mép dưới thumb = 下端 | ✅ |
| R4-4 | `UpdateOffsetFromThumb` → `scroll_offset = thumb_y × scroll_max / thumb_y_max` | ✅ |

**Code – `OnTouchTap` (Cmn.c L712–727):**

```c
void DispCtrl_Cmn_OnTouchTap(T_DISPCTRL_CMN_SCROLL_SYS *sys, SI_16 y, UI_8 target)
{
    UI_8 is_thumb_touch;

    switch (target) {
    case DISPCTRL_CMN_SCROLL_TARGET_THUMB:
        is_thumb_touch = dispctrl_cmn_is_thumb_touch(sys, y);
        if (is_thumb_touch == D_FALSE) {             /* [成立] chạm nền */
            dispctrl_cmn_scrollbar_bg_tap(sys, y);
        }                                            /* [非成立] trúng thumb → không làm gì */
        break;
    default:
        break;
    }
}
```

**Code – `scrollbar_bg_tap` (Cmn.c L343–352):**

```c
static void dispctrl_cmn_scrollbar_bg_tap(T_DISPCTRL_CMN_SCROLL_SYS *sys, SI_16 y)
{
    SI_16 new_thumb_y;

    /* スクロールバー背景タップ → R4-2 */
    new_thumb_y = y - sys->start_thumb_offset - (sys->thumb_height / DISPCTRL_CMN_DIV_2);

    /* コンテンツ位置同期 → R4-3, R4-4 */
    DispCtrl_Cmn_UpdateOffsetFromThumb(sys, new_thumb_y);
}
```

**Ví dụ số** (giả định: `start_thumb_offset` = 150, `track_h` = 300, `thumb_height` = 120, `thumb_y_max` = 180):

| Tap tại y (màn hình) | `new_thumb_y` | Sau clamp | Kết quả |
|---|---|---|---|
| 300 | 300 − 150 − 60 = 90 | 90 | Tâm thumb ở y = 300 ✅ R4-2 |
| 170 | 170 − 150 − 60 = −40 | 0 | Mép trên thumb = 上端 ✅ R4-3 |
| 440 | 440 − 150 − 60 = 230 | 180 | Mép dưới thumb = 下端 ✅ R4-3 |

### 7.4 Kết luận

✅ **Match.** Cần lưu ý:

- **Snap phá vị trí tâm:** sau `bg_tap`, nếu `curr_mode == NONE` thì Language sẽ snap. Offset bị đẩy về ranh giới item, nên thumb dịch khỏi điểm tap tới gần 1 pitch quy đổi. Cần xác nhận spec có chấp nhận việc này không.
- Nhánh `PRESSED` trên thumb cũng gọi `OnTouchTap`. Khi chạm nền, thumb nhảy ngay lúc ấn xuống, sau đó `OnTouchPress` đặt `curr_mode = MOVE_SCROLL_BG`. `OnTouchMove` **không có case** cho `MOVE_SCROLL_BG`, nên chạm nền rồi kéo tay sẽ không kéo thumb. Spec không nói gì về trường hợp này.
- Nếu `LANG_START_THUMB_OFFSET` sai, tâm thumb sẽ lệch khỏi ngón tay.

---

## 8. Hành vi có trong code nhưng KHÔNG có trong spec

| # | Hành vi | Code | Ảnh hưởng tới spec |
|---|---|---|---|
| X-1 | **Flick list** – vuốt nhanh thì list trượt tiếp `flick_dist` px trong `flick_time × 10 ms` với tốc độ đều | `OnTouchFlick(CONTENT)` (L740–787), `dispctrl_cmn_flick_scroll`, `dispctrl_cmn_scroll_update_flick`, `DispCtrl_Cmn_ScrollUpdate` (L819–824) | Sơ đồ 3 chỉ nói di chuyển "theo lượng di chuyển". List chạy **xa hơn** lượng ngón tay |
| X-2 | **Flick thumb** – vuốt nhanh trên thumb thì list trượt tiếp | `OnTouchFlick(THUMB)` | Sơ đồ 1 không có flick |
| X-3 | **Snap** – khi `curr_mode == NONE`, offset bị đẩy tới ranh giới item **kế tiếp** (làm tròn lên) | `Lang_CtrlScroll` L860–864 + `DispCtrl_Cmn_CalcSnapPos` | Ảnh hưởng sơ đồ 2, 3, 4: vị trí cuối khác yêu cầu |

**Code – `CalcSnapPos` (Cmn.c, khoảng L894–915):**

```c
SI_16 DispCtrl_Cmn_CalcSnapPos(SI_16 curr_pos, SI_16 item_pitch)
{
    SI_16 top_pos = curr_pos;
    SI_16 num_item;

    if (item_pitch > 0) {
        num_item = curr_pos / item_pitch;          /* đang ở item thứ n */
        top_pos  = num_item * item_pitch;          /* ranh giới trên của item n */
        /* 完全に境界上になく、見切れている場合は次のアイテム境界へスナップ */
        if (top_pos < curr_pos) {
            top_pos += item_pitch;                 /* luôn đẩy sang item KẾ TIẾP */
        }
    }
    return top_pos;
}
```

> Ví dụ: pitch = 90, người dùng kéo list xuống và nhả tay ở offset = 95. Snap cho ra **180**, tức list **nhảy ngược** 85 px theo hướng ngược với thao tác. **Đề xuất:** xác nhận với spec「スクロール詳細仕様」. Nếu yêu cầu là "item gần nhất" thì đổi thành làm tròn tới gần nhất (`(curr_pos + pitch/2) / pitch * pitch`).

> Mục `スクロール詳細仕様` và `スクロールバー概要` trong gói 要求図 có thể định nghĩa flick/snap. Phần đó **chưa được đối chiếu** trong tài liệu này.

---

## 9. Danh sách vấn đề & đề xuất

| ID | Mức | Vấn đề | Vị trí | Đề xuất |
|---|---|---|---|---|
| **I-1** | 🔴 Cao | Kéo thumb không có tác dụng: `new_thumb_y` không được dùng, thiếu `UpdateOffsetFromThumb` | Cmn.c `OnTouchMove` L654–655 | Thêm `DispCtrl_Cmn_UpdateOffsetFromThumb(sys, new_thumb_y);` |
| **I-2** | 🟠 Trung bình | Flick (list và thumb) không có trong spec | Cmn.c `OnTouchFlick`, `ScrollUpdate` | Xác nhận với spec / người viết spec. Nếu không cần thì bỏ nhánh `FLICK\|THROW` |
| **I-3** | 🟠 Trung bình | Snap luôn làm tròn lên, có thể nhảy ngược tới ~1 pitch. Snap cũng làm lệch tâm thumb khi chạm nền | Cmn.c `CalcSnapPos`, Language.c L860–864 | Xác nhận spec; cân nhắc làm tròn tới gần nhất |
| **I-4** | 🟡 Thấp | Nếu `RELEASED` và `FLICK` đến cùng 1 chu kỳ, nhánh `RELEASED` thắng và flick không bao giờ chạy. Nếu `FLICK` đến ở chu kỳ sau thì snap chạy trước, flick chạy sau, gây giật | Cmn.c `CtrlScrollEvent` L849–853 | Bật `DISPCTRL_CMN_DEBUG_SCROLL` để log thứ tự sự kiện |
| **I-5** | 🟡 Thấp | `thumb_height` được tính khi `content_h > CONTENT_HEIGHT_MIN` (không so với `viewport_h`). List ngắn hơn viewport thì `thumb_height > track_h` | Cmn.c `InitScrollSys` L447 | Đổi điều kiện thành `content_h > viewport_h` |
| **I-6** | 🟡 Thấp | `Lang_SetDispIF_DispAreaPos` chia cho hằng `LANG_CONTENT_SCROLL_MAX` thay vì `Lang_ScrollSys.scroll_max`, nên dễ lệch nếu số item thay đổi | Language.c L1086 | Dùng `scroll_max`, có kiểm tra khác 0 |
| **I-7** | 🟡 Thấp | `scroll_init` là biến local chưa khởi tạo | Language.c L814 | `T_DISPCTRO_CMN_SCROLL_INIT scroll_init = {0};` |
| **I-8** | ⚪ Kiểm tra | 上端/下端 của thumb phải là "mép dưới ▲ / mép trên ▼". Điều này chỉ đúng khi `LANG_START_THUMB_OFFSET` và `LANG_TRUCK_HEIGHT` khớp layout | Language.c macro | Đo lại theo layout GUI |
| **I-9** | ⚪ Kiểm tra | Flick tốc độ đều và phụ thuộc chu kỳ task (`flick_dist / flick_time` chia nguyên) | Cmn.c `dispctrl_cmn_flick_scroll` | Chỉ cần xử lý nếu giữ flick (I-2) |
| **I-10** | ⚪ Style | Lỗi chính tả: `DISPCTRO`, `TRUCK`, `Tiemr`, `Clac`, `elasped` | Nhiều nơi | Sửa một lần cho nhất quán |

---

## 10. Phụ lục A – Bảng tra hàm

### A.1 `SSKK0006_DispCtrl_Ds_Language.c`

| Hàm | Dòng | Vai trò | Sơ đồ |
|---|---|---|---|
| `DispCtrl_Ds_Lang_Main` | 577–606 | Vòng xử lý mỗi chu kỳ; khi RESTART thì gọi `Lang_InitScroll` | 0 |
| `Lang_InitScroll` | 812–824 | Điền `scroll_init` rồi gọi `DispCtrl_Cmn_InitScrollSys` | chung |
| `Lang_CtrlScroll` | 835–865 | Gom mask, gọi `CtrlScrollEvent`, snap | 0–4 |
| `Lang_CreateDisp` | 876–886 | Gọi các `Lang_SetDispIF_*` | 0 (Display) |
| `Lang_SetDispIF_DispAreaPos` | 1082–1089 | `IC_Set_D_LANGUAGE_LIST_POS(offset %)` | 0 |
| `Lang_SetDispIF_ScrollBarPos` | 1092–1099 | `IC_Set_D_LANGUAGE_SLIDER_POS(thumb_y %)` | 0 |
| `Lang_SetDispIF_ScrollBarSize` | 1102–1107 | `IC_Set_D_LANGUAGE_SLIDER_MULT(thumb_height + offset)` | 0 |

### A.2 `SSKK0006_DispCtrl_Cmn.c`

| Hàm | Dòng | Vai trò | Sơ đồ |
|---|---|---|---|
| `dispctrl_cmn_scrollbar_bg_tap` (static) | 343–352 | Tâm thumb về điểm tap | **4** |
| `DispCtrl_Cmn_InitScrollSys` | 424–461 | Init hình học + trạng thái | chung |
| `DispCtrl_Cmn_UpdateThumbFromOffset` | 473–480 | offset → thumb | **3**, X-1 |
| `DispCtrl_Cmn_UpdateOffsetFromThumb` | 492–502 | thumb → offset (có clamp) | **1** (thiếu), **2**, **4** |
| `dispctrl_cmn_step_scroll` (static) | 514–525 | Bước = `thumb_height` | **2** |
| `DispCtrl_Cmn_OnTouchPress` | 583–617 | Chọn mode: CONTENT / THUMB / SCROLL_BG / arrow step | 1, 2, 3 |
| `DispCtrl_Cmn_OnTouchMove` | 629–663 | Drag content ✅ / drag thumb ❌ | **1**, **3** |
| `DispCtrl_Cmn_OnTouchRelease` | 696–699 | `curr_mode = NONE` | 1, 3 |
| `DispCtrl_Cmn_OnTouchTap` | 712–727 | Phân biệt thumb / nền | **4** |
| `DispCtrl_Cmn_OnTouchFlick` | 740–787 | Bắt đầu flick | X-1, X-2 |
| `DispCtrl_Cmn_SetScrollPos` | 799–808 | Đặt offset (clamp) + đồng bộ thumb | X-3 |
| `DispCtrl_Cmn_ScrollUpdate` | 819–824 | Chạy flick mỗi chu kỳ | X-1 |
| `DispCtrl_Cmn_CtrlScrollEvent` | 838–902 | Bộ phân phối sự kiện | 0–4 |
| `DispCtrl_Cmn_CalcSnapPos` | ~894–915 | Snap (làm tròn lên) | X-3 |
| `dispctrl_cmn_is_thumb_touch` (static) | — | Chạm trúng thumb? | 4 – *chưa xem thân hàm* |
| `DispCtrl_Cmn_UpdateTouchSys` | — | Sinh touch mask | 0 – *chưa xem thân hàm* |

> Số dòng của `CtrlScrollEvent` và `CalcSnapPos` chồng lên nhau vì hai ảnh được chụp ở hai thời điểm khác nhau của file đang sửa.

---

## 11. Phụ lục B – Thuật ngữ JP ↔ VN ↔ code

| Tiếng Nhật (spec) | Tiếng Việt | Code |
|---|---|---|
| スクロールバー | Thanh cuộn | scrollbar |
| サム | Con trượt (thumb) | `thumb_y`, `thumb_height` |
| 移動範囲 | Phạm vi di chuyển của thumb (rãnh) | `track_height`, `thumb_y_max` |
| 上端 / 下端 | Mép trên / mép dưới | `THUMB_Y_MIN` / `thumb_y_max`; `SCROLL_MIN` / `scroll_max` |
| 矢印意匠 | Hình mũi tên ▲▼ | `LANG_TOUCH_UPARROW / DOWNARROW` |
| 背景 | Nền rãnh (ngoài thumb) | `MOVE_SCROLL_BG`, `scrollbar_bg_tap` |
| 表示範囲 | Vùng hiển thị list | `viewport_height` |
| リスト | Danh sách | `content_height`, `scroll_offset` |
| スワイプ | Vuốt / kéo | `MASK_MOVE` |
| タップ / ロングプレス | Chạm nhanh / giữ lâu | `MASK_SHORTTAP`, `MASK_TAP` / `MASK_LONGPRESSED`, `MASK_REPEATPRESSED` |
| 移動量 | Lượng di chuyển | `delta`, `step` |
| 成立 / 非成立 | Thỏa / không thỏa điều kiện | `is_thumb_touch == D_FALSE` / `TRUE` |
| コンテンツ位置同期 | Đồng bộ vị trí list | `UpdateOffsetFromThumb` |
| サム位置同期 | Đồng bộ vị trí thumb | `UpdateThumbFromOffset` |
| スナップ | Căn về ranh giới item | `CalcSnapPos` |
| フリック | Vuốt nhanh có quán tính | `OnTouchFlick`, `MODE_FLICK` |
