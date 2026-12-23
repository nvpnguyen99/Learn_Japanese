# Kịch bản review – Phân tích ticket 118747

> Kịch bản trình bày bằng tiếng Nhật khi review file phân tích sửa code nhúng với khách hàng.
> Ưu tiên văn nói. Trạng thái: **đã soạn xong** (câu 1–201, phần kết và câu dùng chung).

---

## 1. Mở đầu

| # | Tiếng Nhật | Romaji | Nghĩa |
|---|---|---|---|
| 1 | お疲れ様です。 | Otsukaresama desu. | Chào anh/chị. |
| 2 | これから、チケット118747の分析結果をご説明します。 | Korekara, chiketto ichi – ichi – hachi – nana – yon – nana no bunseki kekka wo go-setsumei shimasu. | Sau đây tôi xin trình bày kết quả phân tích ticket 118747. |
| 3 | 画面を共有します。見えますか。 | Gamen wo kyōyū shimasu. Miemasu ka. | Tôi xin chia sẻ màn hình. Anh/chị có thấy không ạ? |
| 4 | 日本語がまだ不十分なため、Aにサポートをお願いいたします。 | Nihongo ga mada fujūbun na tame, A ni sapōto wo onegai itashimasu. | Vì tiếng Nhật của tôi còn chưa tốt, tôi xin nhờ anh A hỗ trợ. |

> **Lưu ý:** Anh A là người bên mình → khi nói với khách gọi **A** (không thêm さん).

## 2. Sheet「本文」

| # | Tiếng Nhật | Romaji | Nghĩa |
|---|---|---|---|
| 5 | まず、「本文」シートです。 | Mazu, "honbun" shīto desu. | Đầu tiên là sheet 本文. |
| 6 | ここには、チケット番号、チケット内容、ソフトバージョン、件名が書いてあります。 | Koko niwa, chiketto bangō, chiketto naiyō, sofuto bājon, kenmei ga kaite arimasu. | Ở đây có ghi số ticket, nội dung ticket, phiên bản phần mềm và tiêu đề. |
| 7 | 本チケットは、各画面の共通機能についてです。 | Hon-chiketto wa, kaku-gamen no kyōtsū kinō ni tsuite desu. | Ticket này là về chức năng dùng chung giữa các màn hình. |
| 8 | ここまでで大丈夫でしょうか。 | Koko made de daijōbu deshō ka. | Đến đây có ổn không ạ? |

> **Mẹo:** Câu 8 có thể dùng lại ở cuối mỗi sheet / mỗi phần.

## 3. Ticket và baseline

| # | Tiếng Nhật | Romaji | Nghĩa |
|---|---|---|---|
| 9 | このチケットは、1.75次の対象になります。 | Kono chiketto wa, itten – nana – go – ji no taishō ni narimasu. | Ticket này thuộc event 1.75. |
| 10 | ベースラインによると、1.75次のCommon社内仕様書は、リビジョン23380になります。 | Bēsurain ni yoru to, itten – nana – go – ji no Common shanai shiyōsho wa, ribijon ni – san – san – hachi – zero ni narimasu. | Theo baseline, Common社内仕様書 ở 1.75 là revision 23380. |
| 11 | そのため、このリビジョンで仕様分析します。 | Sono tame, kono ribijon de shiyō bunseki shimasu. | Vì vậy, tôi phân tích spec với revision này. |
| 12 | 今回のベースは、1.5次になります。 | Konkai no bēsu wa, itten – go – ji ni narimasu. | Bản gốc để so sánh lần này là 1.5. |
| 13 | 1.5次では、Common社内仕様書はまだ作成されていません。 | Itten – go – ji dewa, Common shanai shiyōsho wa mada sakusei sarete imasen. | Ở 1.5, Common社内仕様書 chưa được tạo. |
| 14 | 1.75次で新規作成されたので、仕様分析が必要になります。 | Itten – nana – go – ji de shinki sakusei sareta node, shiyō bunseki ga hitsuyō ni narimasu. | Tài liệu được tạo mới ở 1.75 nên cần phân tích spec. |

## 4. Các sheet của Common社内仕様書

| # | Tiếng Nhật | Romaji | Nghĩa |
|---|---|---|---|
| 15 | 最初は、「表紙」シートです。変化点ではありません。 | Saisho wa, "hyōshi" shīto desu. Henkaten dewa arimasen. | Đầu tiên là sheet 表紙. Đây không phải điểm thay đổi. |
| 16 | 次は、「変更履歴」シートです。こちらも、変化点ではありません。 | Tsugi wa, "henkō rireki" shīto desu. Kochira mo, henkaten dewa arimasen. | Tiếp theo là sheet 変更履歴. Đây cũng không phải điểm thay đổi. |
| 17 | 「関連仕様」シートも、同様です。 | "Kanren shiyō" shīto mo, dōyō desu. | Sheet 関連仕様 cũng tương tự. |
| 18 | 次は、「機能概要・機能ブロック図・入出力・内部変数」シートになります。 | Tsugi wa, "kinō gaiyō, kinō burokku-zu, nyūshutsuryoku, naibu hensū" shīto ni narimasu. | Tiếp theo là sheet 機能概要・機能ブロック図・入出力・内部変数. |
| 19 | 1番の機能概要と、4番の内部変数には、記載がありません。 | Ichi-ban no kinō gaiyō to, yon-ban no naibu hensū niwa, kisai ga arimasen. | Mục 1 機能概要 và mục 4 内部変数 không có mô tả. |
| 20 | 2番の機能ブロック図と、3番の入出力には、要求が記載されています。 | Ni-ban no kinō burokku-zu to, san-ban no nyūshutsuryoku niwa, yōkyū ga kisai sarete imasu. | Mục 2 機能ブロック図 và mục 3 入出力 có ghi các yêu cầu. |
| 21 | 詳細は、「各要求の仕様差分」で、後ほどご説明いたします。 | Shōsai wa, "kaku-yōkyū no shiyō sabun" de, nochihodo go-setsumei itashimasu. | Chi tiết tôi xin giải thích sau, ở phần 各要求の仕様差分. |
| 22 | 次は、「機能詳細」シートになります。 | Tsugi wa, "kinō shōsai" shīto ni narimasu. | Tiếp theo là sheet 機能詳細. |
| 23 | 要求が記載されているのは、5-1、5-4、5-5のみです。 | Yōkyū ga kisai sarete iru no wa, go no ichi, go no yon, go no go nomi desu. | Chỉ có mục 5-1, 5-4, 5-5 ghi các yêu cầu. |
| 24 | その他の項目には、記載がありません。 | Sono hoka no kōmoku niwa, kisai ga arimasen. | Các mục khác không có mô tả. |
| 25 | こちらの詳細も、後ほどご説明いたします。 | Kochira no shōsai mo, nochihodo go-setsumei itashimasu. | Chi tiết phần này tôi cũng xin giải thích sau. |
| 26 | 次の「制限事項」シートには、記載がありません。 | Tsugi no "seigen jikō" shīto niwa, kisai ga arimasen. | Sheet tiếp theo, 制限事項, không có mô tả. |
| 27 | 最後の「要求番号」シートは、すべての要求の一覧になります。 | Saigo no "yōkyū bangō" shīto wa, subete no yōkyū no ichiran ni narimasu. | Sheet cuối cùng, 要求番号, là bảng tổng hợp tất cả các yêu cầu. |

## 5. 各要求の仕様差分

| # | Tiếng Nhật | Romaji | Nghĩa |
|---|---|---|---|
| 28 | 続いて、「各要求の仕様差分」をご説明いたします。 | Tsuzuite, "kaku-yōkyū no shiyō sabun" wo go-setsumei itashimasu. | Tiếp theo, tôi xin giải thích phần 各要求の仕様差分. |
| 29 | こちらの3つの要求は、キーボード機能に関する内容になります。 | Kochira no mittsu no yōkyū wa, kībōdo kinō ni kansuru naiyō ni narimasu. | 3 yêu cầu này liên quan đến chức năng keyboard. |
| 30 | 内容は、システム仕様書_Commonの、キーボードのユースケース図とアクティビティ図を参照しています。 | Naiyō wa, shisutemu shiyōsho Common no, kībōdo no yūsukēsu-zu to akutibiti-zu wo sanshō shite imasu. | Nội dung tham chiếu đến hình Use case và hình Activity của keyboard trong システム仕様書_Common. |
| 31 | そのため、システム仕様書_Commonの仕様分析があります。 | Sono tame, shisutemu shiyōsho Common no shiyō bunseki ga arimasu. | Vì vậy, có phần phân tích spec của システム仕様書_Common. |

## 6. 仕様分析（システム仕様書_Common）

> **Lưu ý:** Mở sheet này trước rồi mới nói câu 32.

| # | Tiếng Nhật | Romaji | Nghĩa |
|---|---|---|---|
| 32 | 続いて、こちらの仕様分析をご説明いたします。 | Tsuzuite, kochira no shiyō bunseki wo go-setsumei itashimasu. | Tiếp theo, tôi xin giải thích phần phân tích spec này. |
| 33 | 1.5次と1.75次のシステム仕様書_Commonを比較しています。 | Itten – go – ji to itten – nana – go – ji no shisutemu shiyōsho Common wo hikaku shite imasu. | Ở đây so sánh システム仕様書_Common của 1.5 và 1.75. |
| 34 | それぞれのリビジョンは、ベースラインで確認しました。 | Sorezore no ribijon wa, bēsurain de kakunin shimashita. | Revision của từng event tôi đã xác nhận theo baseline. |
| 35 | 比較の結果、キーボードのユースケース図とアクティビティ図は、1.75次で新規追加されています。 | Hikaku no kekka, kībōdo no yūsukēsu-zu to akutibiti-zu wa, itten – nana – go – ji de shinki tsuika sarete imasu. | Kết quả so sánh: hình Use case và hình Activity của keyboard được thêm mới ở 1.75. |
| 36 | ですが、チケット118747の仕様設計分析資料によると、キーボードはUserName画面に適用されています。 | Desu ga, chiketto ichi – ichi – hachi – nana – yon – nana no shiyō sekkei bunseki shiryō ni yoru to, kībōdo wa UserName gamen ni tekiyō sarete imasu. | Tuy nhiên, theo tài liệu phân tích thiết kế spec của ticket 118747, keyboard đã được áp dụng ở màn hình UserName. |
| 37a | キーボードは、1.5次のUserName画面で適用済みと認識しています。 | Kībōdo wa, itten – go – ji no UserName gamen de tekiyō-zumi to ninshiki shite imasu. | Tôi hiểu là keyboard đã được áp dụng ở màn hình UserName từ 1.5. |
| 37b | 今回は、今後ほかの機能にも適用できるように、記載をCommon仕様書に移動したと考えています。 | Konkai wa, kongo hoka no kinō ni mo tekiyō dekiru yō ni, kisai wo Common shiyōsho ni idō shita to kangaete imasu. | Lần này, tôi nghĩ mô tả được chuyển sang Common spec để sau này áp dụng được cho các chức năng khác. |
| 38 | そのため、1.5次のUserNameシステム仕様書と、1.75次のシステム仕様書_Commonの差分も確認しています。 | Sono tame, itten – go – ji no UserName shisutemu shiyōsho to, itten – nana – go – ji no shisutemu shiyōsho Common no sabun mo kakunin shite imasu. | Vì vậy, ở đây cũng kiểm tra khác biệt giữa UserNameシステム仕様書 của 1.5 và システム仕様書_Common của 1.75. |

## 7. So sánh UserName: hình Use case

| # | Tiếng Nhật | Romaji | Nghĩa |
|---|---|---|---|
| 39a | 次に、UserNameシステム仕様書と、システム仕様書_Commonの比較シートになります。 | Tsugi ni, UserName shisutemu shiyōsho to, shisutemu shiyōsho Common no hikaku shīto ni narimasu. | Tiếp theo là sheet so sánh UserNameシステム仕様書 và システム仕様書_Common. |
| 39b | まず、ユースケース図を比較します。 | Mazu, yūsukēsu-zu wo hikaku shimasu. | Trước hết, tôi so sánh hình Use case. |
| 39c | UserName画面では、ユーザー名を編集するときに、キーボードが表示されます。 | UserName gamen dewa, yūzā-mei wo henshū suru toki ni, kībōdo ga hyōji saremasu. | Ở màn hình UserName, keyboard hiển thị khi chỉnh sửa tên người dùng. |
| 39d | Commonでは、入力欄を編集すると、キーボードが表示されると記載されています。 | Common dewa, nyūryoku-ran wo henshū suru to, kībōdo ga hyōji sareru to kisai sarete imasu. | Ở Common, có ghi là khi chỉnh sửa ô nhập thì keyboard hiển thị. |
| 39e | ユースケース図には、2つのアクティビティ図が含まれています。 | Yūsukēsu-zu niwa, futatsu no akutibiti-zu ga fukumarete imasu. | Hình Use case bao gồm 2 hình Activity. |
| 39f | 1つ目は、キーボードを切り替える図です。2つ目は、キーボードで文字を入力する図です。 | Hitotsu-me wa, kībōdo wo kirikaeru zu desu. Futatsu-me wa, kībōdo de moji wo nyūryoku suru zu desu. | Hình 1 là chuyển đổi keyboard. Hình 2 là nhập ký tự bằng keyboard. |
| 39g | Commonでは、共通化のため、「ユーザー名を編集」が「入力欄を編集」に変更されているだけです。 | Common dewa, kyōtsū-ka no tame, "yūzā-mei wo henshū" ga "nyūryoku-ran wo henshū" ni henkō sarete iru dake desu. | Ở Common, để dùng chung, chỉ đổi "chỉnh sửa tên người dùng" thành "chỉnh sửa ô nhập". |
| 40 | そのため、2つのユースケース図に実質的な差分はなく、ソフト変更は不要と判定しています。 | Sono tame, futatsu no yūsukēsu-zu ni jisshitsu-teki na sabun wa naku, sofuto henkō wa fuyō to hantei shite imasu. | Vì vậy, 2 hình Use case không có khác biệt về thực chất, nên tôi đánh giá là không cần sửa soft. |

## 8. So sánh UserName: hình Activity và kết luận

| # | Tiếng Nhật | Romaji | Nghĩa |
|---|---|---|---|
| 41a | 次に、アクティビティ図は、チケット118747の仕様設計分析資料で、すでに比較済みです。 | Tsugi ni, akutibiti-zu wa, chiketto ichi – ichi – hachi – nana – yon – nana no shiyō sekkei bunseki shiryō de, sudeni hikaku-zumi desu. | Tiếp theo, hình Activity đã được so sánh sẵn trong tài liệu phân tích thiết kế spec của ticket 118747. |
| 41b | そのため、その比較結果を流用して、ソフトへの影響を判断しています。 | Sono tame, sono hikaku kekka wo ryūyō shite, sofuto e no eikyō wo handan shite imasu. | Vì vậy, tôi dùng lại kết quả so sánh đó để phán đoán ảnh hưởng đến soft. |
| 42 | キーボードを切り替える図は、UserNameの内容と差分がないため、ソフトへの影響はありません。 | Kībōdo wo kirikaeru zu wa, UserName no naiyō to sabun ga nai tame, sofuto e no eikyō wa arimasen. | Hình chuyển đổi keyboard không có khác biệt với nội dung của UserName, nên không ảnh hưởng đến soft. |
| 43a | ただ、キーボードで文字を入力する図には、差分があります。 | Tada, kībōdo de moji wo nyūryoku suru zu niwa, sabun ga arimasu. | Tuy nhiên, hình nhập ký tự bằng keyboard có khác biệt. |
| 43b | 1.75次では、このカーソルの記載が削除されています。 | Itten – nana – go – ji dewa, kono kāsoru no kisai ga sakujo sarete imasu. | Ở 1.75, mô tả về con trỏ này đã bị xóa. |
| 43c | では、この図をご説明します。 | Dewa, kono zu wo go-setsumei shimasu. | Bây giờ tôi xin giải thích hình này. |
| 43d | まず、どのキーが押されたかを判定します。 | Mazu, dono kī ga osareta ka wo hantei shimasu. | Đầu tiên, xác định phím nào được nhấn. |
| 43e | Deleteキーをタップすると、1文字削除します。長押しすると、連続で削除します。 | Derīto kī wo tappu suru to, ichi-moji sakujo shimasu. Nagaoshi suru to, renzoku de sakujo shimasu. | Chạm phím Delete thì xóa 1 ký tự. Nhấn giữ thì xóa liên tục. |
| 43f | Spaceキーをタップすると、1文字分のスペースを入力します。 | Supēsu kī wo tappu suru to, ichi-moji-bun no supēsu wo nyūryoku shimasu. | Chạm phím Space thì nhập 1 khoảng trắng. |
| 43g | 左右の矢印キーをタップすると、カーソルが左右に1文字分移動します。 | Sayū no yajirushi kī wo tappu suru to, kāsoru ga sayū ni ichi-moji-bun idō shimasu. | Chạm phím mũi tên trái/phải thì con trỏ di chuyển 1 ký tự sang trái/phải. |
| 43h | 数字・英字・記号キーをタップすると、その文字を入力欄に入力します。 | Sūji, eiji, kigō kī wo tappu suru to, sono moji wo nyūryoku-ran ni nyūryoku shimasu. | Chạm phím số, chữ, ký hiệu thì nhập ký tự đó vào ô nhập. |
| 43i | これらの処理が完了すると、文字数の変動量、または移動量に応じて、カーソル位置が移動します。 | Korera no shori ga kanryō suru to, mojisū no hendō-ryō, matawa idō-ryō ni ōjite, kāsoru ichi ga idō shimasu. | Khi xử lý xong, vị trí con trỏ di chuyển theo số ký tự thay đổi hoặc lượng di chuyển. |
| 43j | 先ほどのカーソルの記載は、1.5次では非適用という意味です。 | Sakihodo no kāsoru no kisai wa, itten – go – ji dewa hi-tekiyō to iu imi desu. | Mô tả về con trỏ lúc nãy có nghĩa là ở 1.5 không áp dụng. |
| 43k | その記載が削除されたので、1.75次では適用という意味になります。 | Sono kisai ga sakujo sareta node, itten – nana – go – ji dewa tekiyō to iu imi ni narimasu. | Mô tả đó đã bị xóa, nghĩa là ở 1.75 có áp dụng. |
| 43l | 仕様設計分析資料でも、同様に判定しています。 | Shiyō sekkei bunseki shiryō demo, dōyō ni hantei shite imasu. | Tài liệu phân tích thiết kế spec cũng đánh giá như vậy. |
| 44 | このカーソル機能は、1.75次で実装が必要なため、ソフトへの影響があります。 | Kono kāsoru kinō wa, itten – nana – go – ji de jissō ga hitsuyō na tame, sofuto e no eikyō ga arimasu. | Chức năng con trỏ này cần được implement ở 1.75 nên có ảnh hưởng đến soft. |
| 45 | そのため、これは変化点①になります。 | Sono tame, kore wa henkaten ichi ni narimasu. | Vì vậy, đây là điểm thay đổi ①. |
| 46 | ですが、分析の結果、1.5FixBug次のソースコードは、1.75次の仕様とすでに一致しています。 | Desu ga, bunseki no kekka, itten – go FixBug – ji no sōsu kōdo wa, itten – nana – go – ji no shiyō to sudeni itchi shite imasu. | Tuy nhiên, kết quả phân tích cho thấy source code của 1.5FixBug đã khớp với spec của 1.75. |
| 47 | そのため、変化点①も、ソフト変更は不要と判定しています。 | Sono tame, henkaten ichi mo, sofuto henkō wa fuyō to hantei shite imasu. | Vì vậy, với điểm thay đổi ① tôi cũng đánh giá là không cần sửa soft. |
| 48 | 詳細は、「チケット118747」シートの変化点①でご説明します。 | Shōsai wa, "chiketto ichi – ichi – hachi – nana – yon – nana" shīto no henkaten ichi de go-setsumei shimasu. | Chi tiết tôi xin giải thích ở điểm thay đổi ① trong sheet チケット118747. |

## 9. 変化点①: flow block

> **Lưu ý:** Mở sheet 「チケット118747」 trước rồi mới nói câu 49.

| # | Tiếng Nhật | Romaji | Nghĩa |
|---|---|---|---|
| 49 | では、変化点①の分析結果をご説明します。 | Dewa, henkaten ichi no bunseki kekka wo go-setsumei shimasu. | Bây giờ tôi xin giải thích kết quả phân tích điểm thay đổi ①. |
| 50 | まず、こちらは、UserName画面のキーボードに関する、1.5FixBug次のフローブロック図になります。 | Mazu, kochira wa, UserName gamen no kībōdo ni kansuru, itten – go FixBug – ji no furō burokku-zu ni narimasu. | Trước hết, đây là flow block của 1.5FixBug về keyboard ở màn hình UserName. |
| 51 | 最初に、A53コアのCCSが、タッチイベントを受信します。 | Saisho ni, ē go-jū-san koa no CCS ga, tatchi ibento wo jushin shimasu. | Đầu tiên, CCS ở core A53 nhận Touch event. |
| 52 | その後、データはCluster機能を通って、A7コアのDispCtrl機能に送られます。 | Sono go, dēta wa Cluster kinō wo tōtte, ē nana koa no DispCtrl kinō ni okuraremasu. | Sau đó, dữ liệu đi qua chức năng Cluster rồi đến DispCtrl ở core A7. |
| 53 | DispCtrl Taskでは、画面の状態遷移を管理しています。 | DispCtrl Task dewa, gamen no jōtai sen'i wo kanri shite imasu. | DispCtrl Task quản lý chuyển trạng thái màn hình. |
| 54 | UserName画面では、キーボードの処理を行います。 | UserName gamen dewa, kībōdo no shori wo okonaimasu. | Màn hình UserName thực hiện xử lý keyboard. |
| 55 | 最後に、表示IF情報が、UserName画面からA53コアに送られます。 | Saigo ni, hyōji IF jōhō ga, UserName gamen kara ē go-jū-san koa ni okuraremasu. | Cuối cùng, thông tin IF hiển thị được gửi từ màn hình UserName về core A53. |

## 10. 変化点①: code phía A53

| # | Tiếng Nhật | Romaji | Nghĩa |
|---|---|---|---|
| 56 | 次に、詳細なコードフローをご説明します。 | Tsugi ni, shōsai na kōdo furō wo go-setsumei shimasu. | Tiếp theo, tôi xin giải thích code flow chi tiết. |
| 57 | まず、A53側のコードです。 | Mazu, ē go-jū-san gawa no kōdo desu. | Trước hết là code phía A53. |
| 58 | Cluster Mainの無限ループで、描画処理を呼び出しています。 | Cluster Main no mugen rūpu de, byōga shori wo yobidashite imasu. | Vòng lặp vô hạn của Cluster Main gọi xử lý vẽ. |
| 59 | 描画処理には、3つの処理があります。 | Byōga shori niwa, mittsu no shori ga arimasu. | Trong xử lý vẽ có 3 xử lý. |
| 60 | 1つ目は、A7から表示情報を取得する処理です。 | Hitotsu-me wa, ē nana kara hyōji jōhō wo shutoku suru shori desu. | Thứ nhất là lấy thông tin hiển thị từ A7. |
| 61 | 2つ目は、CCSからタッチイベントを取得する処理です。 | Futatsu-me wa, CCS kara tatchi ibento wo shutoku suru shori desu. | Thứ hai là lấy Touch event từ CCS. |
| 62 | 3つ目は、A7に送るタッチイベントデータを、IDCにセットする処理です。 | Mittsu-me wa, ē nana ni okuru tatchi ibento dēta wo, IDC ni setto suru shori desu. | Thứ ba là set dữ liệu Touch event gửi cho A7 vào IDC. |
| 63 | 1つ目の処理では、A7から取得した表示情報を、CCS IFに設定します。 | Hitotsu-me no shori dewa, ē nana kara shutoku shita hyōji jōhō wo, CCS IF ni settei shimasu. | Xử lý thứ nhất set thông tin hiển thị lấy từ A7 vào CCS IF. |
| 64 | 2つ目の処理は、grepで追っていくと、こちらにたどり着きます。 | Futatsu-me no shori wa, gureppu de otte iku to, kochira ni tadoritsukimasu. | Xử lý thứ hai, grep lần theo thì đến được chỗ này. |
| 65 | ここでは、CCSのタッチイベント判定情報を取得して、A7送信用の変数に格納します。 | Koko dewa, CCS no tatchi ibento hantei jōhō wo shutoku shite, ē nana sōshin-yō no hensū ni kakunō shimasu. | Ở đây lấy thông tin phán định Touch event của CCS và lưu vào biến dùng để gửi A7. |
| 66 | 最後に、3つ目の処理で、そのデータをA7に送信するため、IDCにセットします。 | Saigo ni, mittsu-me no shori de, sono dēta wo ē nana ni sōshin suru tame, IDC ni setto shimasu. | Cuối cùng, xử lý thứ ba set dữ liệu đó vào IDC để gửi cho A7. |

## 11. 変化点①: code phía A7

| # | Tiếng Nhật | Romaji | Nghĩa |
|---|---|---|---|
| 67 | 次に、A7側のコードです。 | Tsugi ni, ē nana gawa no kōdo desu. | Tiếp theo là code phía A7. |
| 68 | 10ミリ秒の割り込みで、DispCtrl機能を呼び出しています。 | Jū miri-byō no warikomi de, DispCtrl kinō wo yobidashite imasu. | Ngắt 10ms gọi chức năng DispCtrl. |
| 69 | DispCtrl Taskには、画面状態遷移関数と、表示作成関数があります。 | DispCtrl Task niwa, gamen jōtai sen'i kansū to, hyōji sakusei kansū ga arimasu. | Trong DispCtrl Task có hàm chuyển trạng thái màn hình và hàm tạo hiển thị. |
| 70 | まず、画面状態遷移です。こちらの変数の値に従って、画面が遷移します。 | Mazu, gamen jōtai sen'i desu. Kochira no hensū no atai ni shitagatte, gamen ga sen'i shimasu. | Trước hết là chuyển trạng thái màn hình. Màn hình chuyển theo giá trị của biến này (chỉ chuột vào DispTrans_CurrDispState). |
| 71 | 状態遷移テーブルに従って、各画面の状態遷移関数を実行します。 | Jōtai sen'i tēburu ni shitagatte, kaku-gamen no jōtai sen'i kansū wo jikkō shimasu. | Theo bảng chuyển trạng thái, chạy hàm chuyển trạng thái của từng màn hình. |
| 72 | UserList画面でユーザーをタップすると、UserName画面に遷移します。 | UserList gamen de yūzā wo tappu suru to, UserName gamen ni sen'i shimasu. | Chạm vào một user ở màn hình UserList thì chuyển sang UserName. |
| 73 | 次に、表示作成処理です。A53にデータを送信するため、各画面の表示作成関数を実行します。 | Tsugi ni, hyōji sakusei shori desu. Ē go-jū-san ni dēta wo sōshin suru tame, kaku-gamen no hyōji sakusei kansū wo jikkō shimasu. | Tiếp theo là xử lý tạo hiển thị. Để gửi dữ liệu cho A53, chạy hàm tạo hiển thị của từng màn hình. |
| 74 | こちらも、先ほどの状態遷移テーブルを使っています。 | Kochira mo, sakihodo no jōtai sen'i tēburu wo tsukatte imasu. | Phần này cũng dùng bảng chuyển trạng thái lúc nãy. |
| 75 | こちらは、UserName画面の表示作成関数になります。 | Kochira wa, UserName gamen no hyōji sakusei kansū ni narimasu. | Đây là hàm tạo hiển thị của màn hình UserName. |
| 76 | この関数では、タッチイベントの取得、キーボードの処理、A53への表示データの送信を行います。 | Kono kansū dewa, tatchi ibento no shutoku, kībōdo no shori, ē go-jū-san e no hyōji dēta no sōshin wo okonaimasu. | Hàm này lấy Touch event, xử lý keyboard và gửi dữ liệu hiển thị cho A53. |

## 12. 変化点①: so code với spec

| # | Tiếng Nhật | Romaji | Nghĩa |
|---|---|---|---|
| 77 | 続いて、1.5FixBug次のコードが、1.75次の仕様と一致していることを確認します。 | Tsuzuite, itten – go FixBug – ji no kōdo ga, itten – nana – go – ji no shiyō to itchi shite iru koto wo kakunin shimasu. | Tiếp theo, tôi xác nhận code 1.5FixBug khớp với spec 1.75. |
| 78 | まず、左右の矢印キーをタップしたときの、カーソル移動処理です。 | Mazu, sayū no yajirushi kī wo tappu shita toki no, kāsoru idō shori desu. | Trước hết là xử lý di chuyển con trỏ khi chạm phím mũi tên trái/phải. |
| 79 | こちらは、A53からタッチイベントを取得する処理です。 | Kochira wa, ē go-jū-san kara tatchi ibento wo shutoku suru shori desu. | Đây là xử lý lấy Touch event từ A53. |
| 80 | こちらは、カーソル位置の更新処理です。 | Kochira wa, kāsoru ichi no kōshin shori desu. | Đây là xử lý cập nhật vị trí con trỏ. |
| 81 | こちらは、カーソルの点滅処理です。UserNameシステム仕様書の記載と一致しているので、問題ありません。 | Kochira wa, kāsoru no tenmetsu shori desu. UserName shisutemu shiyōsho no kisai to itchi shite iru node, mondai arimasen. | Đây là xử lý nhấp nháy con trỏ. Khớp với UserNameシステム仕様書 nên không có vấn đề. |
| 82 | 左右の矢印キーをタップすると、カーソルの移動量を、それぞれの方向に1文字分加算します。 | Sayū no yajirushi kī wo tappu suru to, kāsoru no idō-ryō wo, sorezore no hōkō ni ichi-moji-bun kasan shimasu. | Chạm phím mũi tên thì lượng di chuyển của con trỏ được cộng 1 ký tự theo hướng tương ứng. |
| 83 | ソースコードは仕様の記載と一致しているため、ソフト変更は不要と判定しています。 | Sōsu kōdo wa shiyō no kisai to itchi shite iru tame, sofuto henkō wa fuyō to hantei shite imasu. | Source code khớp với spec nên tôi đánh giá là không cần sửa soft. |
| 84 | 次に、スペース、数字、英字、記号キーをタップしたときの、カーソル移動処理です。 | Tsugi ni, supēsu, sūji, eiji, kigō kī wo tappu shita toki no, kāsoru idō shori desu. | Tiếp theo là xử lý di chuyển con trỏ khi chạm phím Space, số, chữ, ký hiệu. |
| 85 | UserName表示作成関数で、キーボード入力欄の編集処理を呼び出しています。 | UserName hyōji sakusei kansū de, kībōdo nyūryoku-ran no henshū shori wo yobidashite imasu. | Hàm tạo hiển thị UserName gọi xử lý chỉnh sửa ô nhập của keyboard. |
| 86 | 文字またはスペースを、バッファに入力できた場合、カーソル位置を進めます。 | Moji matawa supēsu wo, baffa ni nyūryoku dekita baai, kāsoru ichi wo susumemasu. | Nếu nhập được ký tự hoặc khoảng trắng vào buffer thì tiến vị trí con trỏ. |
| 87 | このテーブルの、BackSpaceキー以外をタップすると、この条件を満たします。 | Kono tēburu no, bakku supēsu kī igai wo tappu suru to, kono jōken wo mitashimasu. | Chạm các phím trong bảng này, trừ BackSpace, thì thỏa điều kiện này. |
| 88 | こちらも、仕様の記載と一致しているため、ソフト変更は不要と判定しています。 | Kochira mo, shiyō no kisai to itchi shite iru tame, sofuto henkō wa fuyō to hantei shite imasu. | Phần này cũng khớp với spec nên không cần sửa soft. |
| 89 | 最後に、BackSpaceキーをタップしたときの、カーソル移動処理です。 | Saigo ni, bakku supēsu kī wo tappu shita toki no, kāsoru idō shori desu. | Cuối cùng là xử lý di chuyển con trỏ khi chạm phím BackSpace. |
| 90 | こちらも、先ほどと同じ編集処理を呼び出しています。 | Kochira mo, sakihodo to onaji henshū shori wo yobidashite imasu. | Phần này cũng gọi cùng xử lý chỉnh sửa lúc nãy. |
| 91 | 文字またはスペースを削除できた場合、カーソル位置を1つ戻します。 | Moji matawa supēsu wo sakujo dekita baai, kāsoru ichi wo hitotsu modoshimasu. | Nếu xóa được ký tự hoặc khoảng trắng thì lùi con trỏ 1 vị trí. |
| 92 | このテーブルのBackSpaceキーをタップすると、この条件を満たします。 | Kono tēburu no bakku supēsu kī wo tappu suru to, kono jōken wo mitashimasu. | Chạm phím BackSpace trong bảng này thì thỏa điều kiện này. |
| 93 | こちらも、仕様の記載と一致しているため、ソフト変更は不要と判定しています。 | Kochira mo, shiyō no kisai to itchi shite iru tame, sofuto henkō wa fuyō to hantei shite imasu. | Phần này cũng khớp với spec nên không cần sửa soft. |
| 94 | 以上の結果から、UserName画面のキーボード処理は、変化点①の仕様と一致しているため、ソフト変更は不要と判定しています。 | Ijō no kekka kara, UserName gamen no kībōdo shori wa, henkaten ichi no shiyō to itchi shite iru tame, sofuto henkō wa fuyō to hantei shite imasu. | Từ các kết quả trên, xử lý keyboard của màn hình UserName khớp với spec của điểm thay đổi ① nên không cần sửa soft. |
| 95 | キーボードに関する要求の分析は、以上になります。 | Kībōdo ni kansuru yōkyū no bunseki wa, ijō ni narimasu. | Phần phân tích các yêu cầu về keyboard đến đây là hết. |
| 96 | ここまでで、ご質問がありますか。 | Koko made de, go-shitsumon ga arimasu ka. | Đến đây anh/chị có câu hỏi nào không ạ? |

## 13. Scroll bar: giới thiệu

> **Lưu ý:** Mở sheet 仕様分析 trước rồi mới nói câu 99.

| # | Tiếng Nhật | Romaji | Nghĩa |
|---|---|---|---|
| 97 | 続いて、スクロールバーに関する3つの要求の分析をご説明します。 | Tsuzuite, sukurōru bā ni kansuru mittsu no yōkyū no bunseki wo go-setsumei shimasu. | Tiếp theo, tôi xin giải thích phân tích 3 yêu cầu về scroll bar. |
| 98 | こちらの要求も、システム仕様書_Commonを参照しているため、その仕様分析があります。 | Kochira no yōkyū mo, shisutemu shiyōsho Common wo sanshō shite iru tame, sono shiyō bunseki ga arimasu. | Các yêu cầu này cũng tham chiếu システム仕様書_Common nên có phần phân tích spec đó. |
| 99 | こちらが、システム仕様書_Commonの仕様分析シートになります。 | Kochira ga, shisutemu shiyōsho Common no shiyō bunseki shīto ni narimasu. | Đây là sheet phân tích spec của システム仕様書_Common. |
| 100 | 3つの要求は、スクロールバーのユースケース図とアクティビティ図を参照しています。 | Mittsu no yōkyū wa, sukurōru bā no yūsukēsu-zu to akutibiti-zu wo sanshō shite imasu. | 3 yêu cầu tham chiếu hình Use case và hình Activity của scroll bar. |
| 101 | 1.5次のシステム仕様書_Commonには、これらの図の記載がありません。 | Itten – go – ji no shisutemu shiyōsho Common niwa, korera no zu no kisai ga arimasen. | システム仕様書_Common của 1.5 không có các hình này. |
| 102 | これらの図は、1.75次で新規追加されています。 | Korera no zu wa, itten – nana – go – ji de shinki tsuika sarete imasu. | Các hình này được thêm mới ở 1.75. |
| 103 | ですが、チケット118747の仕様設計分析資料によると、スクロールバーは、こちらの4つの画面に適用されています。 | Desu ga, chiketto ichi – ichi – hachi – nana – yon – nana no shiyō sekkei bunseki shiryō ni yoru to, sukurōru bā wa, kochira no yottsu no gamen ni tekiyō sarete imasu. | Tuy nhiên, theo tài liệu của ticket 118747, scroll bar đã được áp dụng ở 4 màn hình này. |
| 104 | UserList、Language、OperationalInformation、CurrentTotalsです。 | UserList, Language, OperationalInformation, CurrentTotals desu. | Đó là UserList, Language, OperationalInformation, CurrentTotals. |
| 105 | そのため、1.5次の各画面のシステム仕様書と、1.75次のシステム仕様書_Commonの差分を確認しています。 | Sono tame, itten – go – ji no kaku-gamen no shisutemu shiyōsho to, itten – nana – go – ji no shisutemu shiyōsho Common no sabun wo kakunin shite imasu. | Vì vậy, ở đây kiểm tra khác biệt giữa システム仕様書 từng màn hình của 1.5 và システム仕様書_Common của 1.75. |

## 14. Scroll bar: UserList

| # | Tiếng Nhật | Romaji | Nghĩa |
|---|---|---|---|
| 106 | まず、1.5次のUserListシステム仕様書と、1.75次のシステム仕様書_Commonの比較になります。 | Mazu, itten – go – ji no UserList shisutemu shiyōsho to, itten – nana – go – ji no shisutemu shiyōsho Common no hikaku ni narimasu. | Trước hết là so sánh UserListシステム仕様書 của 1.5 với システム仕様書_Common của 1.75. |
| 107 | 最初に、スクロールバーのユースケース図を比較します。 | Saisho ni, sukurōru bā no yūsukēsu-zu wo hikaku shimasu. | Đầu tiên, tôi so sánh hình Use case của scroll bar. |
| 108 | Commonのユースケース図には、4つのアクティビティ図が含まれています。 | Common no yūsukēsu-zu niwa, yottsu no akutibiti-zu ga fukumarete imasu. | Hình Use case của Common bao gồm 4 hình Activity. |
| 109 | サム、リスト、上下矢印、背景を操作する図です。 | Samu, risuto, jōge yajirushi, haikei wo sōsa suru zu desu. | Đó là các hình thao tác thumb, danh sách, mũi tên lên/xuống và nền. |
| 110 | 1.5次のUserListシステム仕様書も、同じ内容です。 | Itten – go – ji no UserList shisutemu shiyōsho mo, onaji naiyō desu. | UserListシステム仕様書 của 1.5 cũng giống như vậy. |
| 111 | 1.5次から記載の変更がないため、ソフトへの影響はありません。 | Itten – go – ji kara kisai no henkō ga nai tame, sofuto e no eikyō wa arimasen. | Mô tả không thay đổi từ 1.5 nên không ảnh hưởng đến soft. |
| 112 | 次に、アクティビティ図です。1つ目は、スクロールバーのサムを操作する図です。 | Tsugi ni, akutibiti-zu desu. Hitotsu-me wa, sukurōru bā no samu wo sōsa suru zu desu. | Tiếp theo là hình Activity. Hình 1 là thao tác thumb của scroll bar. |
| 113a | 仕様設計分析資料では、UserListの内容と差分なしと判定されています。 | Shiyō sekkei bunseki shiryō dewa, UserList no naiyō to sabun nashi to hantei sarete imasu. | Tài liệu phân tích thiết kế spec đánh giá là không khác nội dung của UserList. |
| 113b | この結果をもとに、ソフトへの影響はないと判断しています。 | Kono kekka wo moto ni, sofuto e no eikyō wa nai to handan shite imasu. | Dựa trên kết quả này, tôi phán đoán là không ảnh hưởng đến soft. |
| 114 | 2つ目は、リストを操作する図です。 | Futatsu-me wa, risuto wo sōsa suru zu desu. | Hình 2 là thao tác danh sách. |
| 115 | Commonでは、画面をスワイプしたときのリストの動きが、より明確に記載されています。 | Common dewa, gamen wo suwaipu shita toki no risuto no ugoki ga, yori meikaku ni kisai sarete imasu. | Ở Common, chuyển động của danh sách khi vuốt màn hình được mô tả rõ hơn. |
| 116 | 記載は異なりますが、動作は同じです。 | Kisai wa kotonarimasu ga, dōsa wa onaji desu. | Mô tả khác nhau nhưng hoạt động giống nhau. |
| 117a | 仕様設計分析資料では、記載が異なる箇所はありますが、制御はUserListの内容と差分なしと判定されています。 | Shiyō sekkei bunseki shiryō dewa, kisai ga kotonaru kasho wa arimasu ga, seigyo wa UserList no naiyō to sabun nashi to hantei sarete imasu. | Tài liệu phân tích thiết kế spec đánh giá là có chỗ mô tả khác, nhưng điều khiển không khác nội dung của UserList. |
| 117b | この結果をもとに、ソフトへの影響はないと判断しています。 | Kono kekka wo moto ni, sofuto e no eikyō wa nai to handan shite imasu. | Dựa trên kết quả này, tôi phán đoán là không ảnh hưởng đến soft. |
| 118 | 3つ目は、スクロールバーの上下矢印を操作する図です。 | Mittsu-me wa, sukurōru bā no jōge yajirushi wo sōsa suru zu desu. | Hình 3 là thao tác mũi tên lên/xuống của scroll bar. |
| 119 | 上下矢印の移動範囲の図が追加されたため、参照先が、すぐ下の図に変わっています。 | Jōge yajirushi no idō han'i no zu ga tsuika sareta tame, sanshō-saki ga, sugu shita no zu ni kawatte imasu. | Vì thêm hình phạm vi di chuyển của mũi tên, chỗ tham chiếu đổi sang hình ngay bên dưới. |
| 120a | こちらも、仕様設計分析資料では、制御は差分なしと判定されています。 | Kochira mo, shiyō sekkei bunseki shiryō dewa, seigyo wa sabun nashi to hantei sarete imasu. | Hình này cũng được tài liệu phân tích thiết kế spec đánh giá là điều khiển không khác. |
| 120b | そのため、ソフトへの影響はないと判断しています。 | Sono tame, sofuto e no eikyō wa nai to handan shite imasu. | Vì vậy, tôi phán đoán là không ảnh hưởng đến soft. |
| 121 | 4つ目は、スクロールバーの背景を操作する図です。 | Yottsu-me wa, sukurōru bā no haikei wo sōsa suru zu desu. | Hình 4 là thao tác nền của scroll bar. |
| 122 | 背景の図が下に追加されたため、参照先の記載も変わっています。 | Haikei no zu ga shita ni tsuika sareta tame, sanshō-saki no kisai mo kawatte imasu. | Vì thêm hình nền ở bên dưới, thông tin tham chiếu cũng thay đổi. |
| 123a | こちらも同様に、仕様設計分析資料では、制御は差分なしと判定されています。 | Kochira mo dōyō ni, shiyō sekkei bunseki shiryō dewa, seigyo wa sabun nashi to hantei sarete imasu. | Tương tự, tài liệu phân tích thiết kế spec đánh giá là điều khiển không khác. |
| 123b | そのため、ソフトへの影響はないと判断しています。 | Sono tame, sofuto e no eikyō wa nai to handan shite imasu. | Vì vậy, tôi phán đoán là không ảnh hưởng đến soft. |
| 124 | 以上の結果から、UserListとCommonの差分は、記載改善のみです。 | Ijō no kekka kara, UserList to Common no sabun wa, kisai kaizen nomi desu. | Từ kết quả trên, khác biệt giữa UserList và Common chỉ là cải thiện mô tả. |
| 125 | そのため、ソフト変更は不要と判定しています。 | Sono tame, sofuto henkō wa fuyō to hantei shite imasu. | Vì vậy, tôi đánh giá là không cần sửa soft. |

## 15. Scroll bar: Language, OperationalInformation, CurrentTotals

| # | Tiếng Nhật | Romaji | Nghĩa |
|---|---|---|---|
| 126 | 次に、Language、OperationalInformation、CurrentTotalsの仕様分析です。 | Tsugi ni, Language, OperationalInformation, CurrentTotals no shiyō bunseki desu. | Tiếp theo là phần phân tích spec của Language, OperationalInformation, CurrentTotals. |
| 127 | こちらの3つの画面も、UserListと同様ですので、簡単にご説明します。 | Kochira no mittsu no gamen mo, UserList to dōyō desu node, kantan ni go-setsumei shimasu. | 3 màn hình này cũng tương tự UserList nên tôi xin giải thích nhanh. |
| 127a | こちらは、Language画面のユースケース図です。差分はありません。 | Kochira wa, Language gamen no yūsukēsu-zu desu. Sabun wa arimasen. | Đây là hình Use case của màn hình Language. Không có khác biệt. |
| 127b | 次に、サムを操作する図です。記載が異なる箇所はありますが、制御はCommonの内容と差分がないため、ソフトへの影響はないと判断しています。 | Tsugi ni, samu wo sōsa suru zu desu. Kisai ga kotonaru kasho wa arimasu ga, seigyo wa Common no naiyō to sabun ga nai tame, sofuto e no eikyō wa nai to handan shite imasu. | Tiếp theo là hình thao tác thumb. Có chỗ mô tả khác, nhưng điều khiển không khác nội dung của Common nên tôi phán đoán là không ảnh hưởng đến soft. |
| 127c | リストを操作する図も、同様です。制御に差分はなく、ソフトへの影響はありません。 | Risuto wo sōsa suru zu mo, dōyō desu. Seigyo ni sabun wa naku, sofuto e no eikyō wa arimasen. | Hình thao tác danh sách cũng tương tự. Điều khiển không khác, không ảnh hưởng đến soft. |
| 127d | 上下矢印を操作する図も、制御に差分はなく、ソフトへの影響はありません。 | Jōge yajirushi wo sōsa suru zu mo, seigyo ni sabun wa naku, sofuto e no eikyō wa arimasen. | Hình thao tác mũi tên lên/xuống cũng vậy, điều khiển không khác, không ảnh hưởng đến soft. |
| 127e | 背景を操作する図も、同様に、ソフトへの影響はありません。 | Haikei wo sōsa suru zu mo, dōyō ni, sofuto e no eikyō wa arimasen. | Hình thao tác nền cũng tương tự, không ảnh hưởng đến soft. |
| 128a | 次に、OperationalInformation画面のユースケース図です。こちらも、差分はありません。 | Tsugi ni, OperationalInformation gamen no yūsukēsu-zu desu. Kochira mo, sabun wa arimasen. | Tiếp theo là hình Use case của màn hình OperationalInformation. Hình này cũng không có khác biệt. |
| 128b | サムを操作する図は、記載が異なる箇所はありますが、制御はCommonの内容と差分がないため、ソフトへの影響はないと判断しています。 | Samu wo sōsa suru zu wa, kisai ga kotonaru kasho wa arimasu ga, seigyo wa Common no naiyō to sabun ga nai tame, sofuto e no eikyō wa nai to handan shite imasu. | Hình thao tác thumb có chỗ mô tả khác, nhưng điều khiển không khác nội dung của Common nên tôi phán đoán là không ảnh hưởng đến soft. |
| 128c | リストを操作する図も、同様です。制御に差分はなく、ソフトへの影響はありません。 | Risuto wo sōsa suru zu mo, dōyō desu. Seigyo ni sabun wa naku, sofuto e no eikyō wa arimasen. | Hình thao tác danh sách cũng tương tự. Điều khiển không khác, không ảnh hưởng đến soft. |
| 128d | 上下矢印を操作する図も、制御に差分はなく、ソフトへの影響はありません。 | Jōge yajirushi wo sōsa suru zu mo, seigyo ni sabun wa naku, sofuto e no eikyō wa arimasen. | Hình thao tác mũi tên lên/xuống cũng vậy, điều khiển không khác, không ảnh hưởng đến soft. |
| 128e | 背景を操作する図も、同様に、ソフトへの影響はありません。 | Haikei wo sōsa suru zu mo, dōyō ni, sofuto e no eikyō wa arimasen. | Hình thao tác nền cũng tương tự, không ảnh hưởng đến soft. |
| 129a | 最後に、CurrentTotals画面のユースケース図です。こちらも、差分はありません。 | Saigo ni, CurrentTotals gamen no yūsukēsu-zu desu. Kochira mo, sabun wa arimasen. | Cuối cùng là hình Use case của màn hình CurrentTotals. Hình này cũng không có khác biệt. |
| 129b | サムを操作する図は、記載が異なる箇所はありますが、制御はCommonの内容と差分がないため、ソフトへの影響はないと判断しています。 | Samu wo sōsa suru zu wa, kisai ga kotonaru kasho wa arimasu ga, seigyo wa Common no naiyō to sabun ga nai tame, sofuto e no eikyō wa nai to handan shite imasu. | Hình thao tác thumb có chỗ mô tả khác, nhưng điều khiển không khác nội dung của Common nên tôi phán đoán là không ảnh hưởng đến soft. |
| 129c | リストを操作する図も、同様です。制御に差分はなく、ソフトへの影響はありません。 | Risuto wo sōsa suru zu mo, dōyō desu. Seigyo ni sabun wa naku, sofuto e no eikyō wa arimasen. | Hình thao tác danh sách cũng tương tự. Điều khiển không khác, không ảnh hưởng đến soft. |
| 129d | 上下矢印を操作する図も、制御に差分はなく、ソフトへの影響はありません。 | Jōge yajirushi wo sōsa suru zu mo, seigyo ni sabun wa naku, sofuto e no eikyō wa arimasen. | Hình thao tác mũi tên lên/xuống cũng vậy, điều khiển không khác, không ảnh hưởng đến soft. |
| 129e | 背景を操作する図も、同様に、ソフトへの影響はありません。 | Haikei wo sōsa suru zu mo, dōyō ni, sofuto e no eikyō wa arimasen. | Hình thao tác nền cũng tương tự, không ảnh hưởng đến soft. |
| 130 | 以上の結果から、4つの画面の差分は、すべて記載改善のみのため、こちらの要求は、ソフト変更は不要と判定しています。 | Ijō no kekka kara, yottsu no gamen no sabun wa, subete kisai kaizen nomi no tame, kochira no yōkyū wa, sofuto henkō wa fuyō to hantei shite imasu. | Từ các kết quả trên, khác biệt ở cả 4 màn hình đều chỉ là cải thiện mô tả, nên với yêu cầu này tôi đánh giá là không cần sửa soft. |
| 131 | スクロールバーに関する要求の分析は、以上になります。 | Sukurōru bā ni kansuru yōkyū no bunseki wa, ijō ni narimasu. | Phần phân tích các yêu cầu về scroll bar đến đây là hết. |
| 132 | ここまでで、ご質問がありますか。 | Koko made de, go-shitsumon ga arimasu ka. | Đến đây anh/chị có câu hỏi nào không ạ? |

## 16. 数値パネル

| # | Tiếng Nhật | Romaji | Nghĩa |
|---|---|---|---|
| 133 | 続いて、数値パネルに関する要求の分析をご説明します。 | Tsuzuite, sūchi paneru ni kansuru yōkyū no bunseki wo go-setsumei shimasu. | Tiếp theo, tôi xin giải thích phân tích các yêu cầu về 数値パネル. |
| 134 | こちらの要求は、システム仕様書_Commonの数値パネル要求図を参照しているため、その仕様分析があります。 | Kochira no yōkyū wa, shisutemu shiyōsho Common no sūchi paneru yōkyū-zu wo sanshō shite iru tame, sono shiyō bunseki ga arimasu. | Các yêu cầu này tham chiếu 数値パネル要求図 của システム仕様書_Common nên có phần phân tích spec đó. |
| 135 | こちらが、数値パネルの差分になります。 | Kochira ga, sūchi paneru no sabun ni narimasu. | Đây là phần khác biệt của 数値パネル. |
| 136 | 変更されているのは、「使用画面」の項目のみです。 | Henkō sarete iru no wa, "shiyō gamen" no kōmoku nomi desu. | Chỉ có mục 使用画面 là thay đổi. |
| 137 | 1.5次では、この項目に、内容が直接記載されています。 | Itten – go – ji dewa, kono kōmoku ni, naiyō ga chokusetsu kisai sarete imasu. | Ở 1.5, nội dung được ghi trực tiếp trong mục này. |
| 138 | 1.75次では、その代わりに、数値パネルを使用する各画面の仕様書を参照しています。 | Itten – nana – go – ji dewa, sono kawari ni, sūchi paneru wo shiyō suru kaku-gamen no shiyōsho wo sanshō shite imasu. | Ở 1.75, thay vào đó, mục này tham chiếu đến spec của từng màn hình sử dụng 数値パネル. |
| 139 | そのため、各画面の仕様書と比較して、差分があるかどうかを確認しています。 | Sono tame, kaku-gamen no shiyōsho to hikaku shite, sabun ga aru ka dō ka wo kakunin shite imasu. | Vì vậy, ở đây so sánh với spec của từng màn hình để kiểm tra xem có khác biệt hay không. |
| 140 | まず、7番から9番は、TimeAdjustment、IdleControlSettings、Passcode_Lockのシステム仕様書です。 | Mazu, nana-ban kara kyū-ban wa, TimeAdjustment, IdleControlSettings, Passcode Lock no shisutemu shiyōsho desu. | Trước hết, mục 7 đến 9 là システム仕様書 của TimeAdjustment, IdleControlSettings, Passcode_Lock. |
| 141 | こちらの3つの画面は、参照資料の記載名称が変更されているだけです。 | Kochira no mittsu no gamen wa, sanshō shiryō no kisai meishō ga henkō sarete iru dake desu. | Ở 3 màn hình này, chỉ thay đổi tên ghi của tài liệu tham chiếu. |
| 142 | 表示方式は変更されていないため、変化点ではありません。 | Hyōji hōshiki wa henkō sarete inai tame, henkaten dewa arimasen. | Cách hiển thị không thay đổi nên không phải điểm thay đổi. |
| 143 | 次に、10番のPump機能は、1.75次試作イベントでは、まだ適用されていません。 | Tsugi ni, jū-ban no Pump kinō wa, itten – nana – go – ji shisaku ibento dewa, mada tekiyō sarete imasen. | Tiếp theo, chức năng Pump ở mục 10 chưa được áp dụng ở event 1.75次試作. |
| 144 | 以上の結果から、数値パネルの差分も、記載改善のみのため、ソフト変更は不要と判定しています。 | Ijō no kekka kara, sūchi paneru no sabun mo, kisai kaizen nomi no tame, sofuto henkō wa fuyō to hantei shite imasu. | Từ các kết quả trên, khác biệt của 数値パネル cũng chỉ là cải thiện mô tả nên tôi đánh giá là không cần sửa soft. |
| 145 | 数値パネルに関する要求の分析は、以上になります。 | Sūchi paneru ni kansuru yōkyū no bunseki wa, ijō ni narimasu. | Phần phân tích các yêu cầu về 数値パネル đến đây là hết. |
| 146 | ここまでで大丈夫でしょうか。 | Koko made de daijōbu deshō ka. | Đến đây có ổn không ạ? |

## 17. QRコード: 仕様分析

| # | Tiếng Nhật | Romaji | Nghĩa |
|---|---|---|---|
| 147 | 続いて、QRコードに関する要求の分析をご説明します。 | Tsuzuite, kyū-āru kōdo ni kansuru yōkyū no bunseki wo go-setsumei shimasu. | Tiếp theo, tôi xin giải thích phân tích yêu cầu về QR code. |
| 148 | こちらの要求も、システム仕様書_Commonの、QRコードのアクティビティ図と要求図を参照しているため、その仕様分析があります。 | Kochira no yōkyū mo, shisutemu shiyōsho Common no, kyū-āru kōdo no akutibiti-zu to yōkyū-zu wo sanshō shite iru tame, sono shiyō bunseki ga arimasu. | Yêu cầu này cũng tham chiếu hình Activity và hình yêu cầu của QR code trong システム仕様書_Common nên có phần phân tích spec đó. |
| 149 | こちらが、QRコードの仕様分析になります。 | Kochira ga, kyū-āru kōdo no shiyō bunseki ni narimasu. | Đây là phần phân tích spec của QR code. |
| 150 | QRコードのアクティビティ図と要求図は、1.5次にはなく、1.75次で新規追加されています。 | Kyū-āru kōdo no akutibiti-zu to yōkyū-zu wa, itten – go – ji niwa naku, itten – nana – go – ji de shinki tsuika sarete imasu. | Hình Activity và hình yêu cầu của QR code không có ở 1.5, được thêm mới ở 1.75. |
| 151 | そのため、この2つの図の適用が、変化点②になります。 | Sono tame, kono futatsu no zu no tekiyō ga, henkaten ni ni narimasu. | Vì vậy, việc áp dụng 2 hình này là điểm thay đổi ②. |
| 152 | 分析の結果、現在のソースコードは、確認中の1点を除いて、仕様の記載と一致しています。 | Bunseki no kekka, genzai no sōsu kōdo wa, kakunin-chū no itten wo nozoite, shiyō no kisai to itchi shite imasu. | Kết quả phân tích cho thấy source code hiện tại khớp với spec, trừ 1 điểm đang xác nhận. |
| 153 | 詳細は、「チケット118747」シートの変化点②でご説明します。 | Shōsai wa, "chiketto ichi – ichi – hachi – nana – yon – nana" shīto no henkaten ni de go-setsumei shimasu. | Chi tiết tôi xin giải thích ở điểm thay đổi ② trong sheet チケット118747. |

## 18. 変化点②: 概要方針

> **Lưu ý:** Mở phần 変化点② trong sheet 「チケット118747」 trước rồi mới nói câu 154.

| # | Tiếng Nhật | Romaji | Nghĩa |
|---|---|---|---|
| 154 | では、変化点②の分析結果をご説明します。 | Dewa, henkaten ni no bunseki kekka wo go-setsumei shimasu. | Bây giờ tôi xin giải thích kết quả phân tích điểm thay đổi ②. |
| 155 | まず、概要方針です。 | Mazu, gaiyō hōshin desu. | Trước hết là phần 概要方針. |
| 156 | チケット118747の仕様設計分析資料によると、QRコードのアクティビティ図は、1.5次試作ではまだ適用されていません。 | Chiketto ichi – ichi – hachi – nana – yon – nana no shiyō sekkei bunseki shiryō ni yoru to, kyū-āru kōdo no akutibiti-zu wa, itten – go – ji shisaku dewa mada tekiyō sarete imasen. | Theo tài liệu phân tích thiết kế spec của ticket 118747, hình Activity của QR code chưa được áp dụng ở 1.5次試作. |
| 157 | ですが、同じ資料によると、要求No.1は、前回のイベントで実装済みです。 | Desu ga, onaji shiryō ni yoru to, yōkyū nanbā ichi wa, zenkai no ibento de jissō-zumi desu. | Tuy nhiên, cũng theo tài liệu đó, yêu cầu No.1 đã được implement ở event trước. |
| 158 | そのため、対応は不要と判定しています。 | Sono tame, taiō wa fuyō to hantei shite imasu. | Vì vậy, tôi đánh giá là không cần xử lý. |
| 159 | また、こちらの内容も、仕様設計分析資料と、通信仕様書のCANメッセージ詳細によると、前回のイベントで実装済みです。 | Mata, kochira no naiyō mo, shiyō sekkei bunseki shiryō to, tsūshin shiyōsho no kyan messēji shōsai ni yoru to, zenkai no ibento de jissō-zumi desu. | Ngoài ra, theo tài liệu phân tích thiết kế spec và phần chi tiết CAN message trong spec truyền thông, nội dung này cũng đã được implement ở event trước. |
| 160 | そのため、こちらも、対応は不要と判定しています。 | Sono tame, kochira mo, taiō wa fuyō to hantei shite imasu. | Vì vậy, phần này tôi cũng đánh giá là không cần xử lý. |

## 19. 変化点②: flow block

| # | Tiếng Nhật | Romaji | Nghĩa |
|---|---|---|---|
| 161 | 次に、フローブロック図をご説明します。 | Tsugi ni, furō burokku-zu wo go-setsumei shimasu. | Tiếp theo, tôi xin giải thích flow block. |
| 162 | まず、R5コアでは、Basic SoftwareのMCALが、外部からメッセージを受信して、CAN DRVに渡します。 | Mazu, āru go koa dewa, bēshikku sofutowea no emu-karu ga, gaibu kara messēji wo jushin shite, kyan doraiba ni watashimasu. | Trước hết, ở core R5, MCAL của Basic Software nhận message từ bên ngoài rồi đưa đến CAN DRV. |
| 163 | その後、受信メッセージは、ミドルウェア層に送られ、CAN ILに保存されます。 | Sono go, jushin messēji wa, midoruwea-sō ni okurare, kyan ai-eru ni hozon saremasu. | Sau đó, message nhận được đưa lên tầng Middleware và lưu ở CAN IL. |
| 164 | また、R5のCAN ILは、IDCを通して、A7のCAN ILにも受信メッセージを送ります。 | Mata, āru go no kyan ai-eru wa, ai-dī-shī wo tōshite, ē nana no kyan ai-eru ni mo jushin messēji wo okurimasu. | Ngoài ra, CAN IL của R5 còn gửi message nhận sang CAN IL của A7 thông qua IDC. |
| 165 | このように、受信メッセージは、それぞれのコアのCAN ILに保存されます。 | Kono yō ni, jushin messēji wa, sorezore no koa no kyan ai-eru ni hozon saremasu. | Như vậy, message nhận được lưu ở CAN IL của từng core. |
| 166 | アプリケーション層は、IFと信号の設定テーブルを使って、信号を取得できます。 | Apurikēshon-sō wa, ai-efu to shingō no settei tēburu wo tsukatte, shingō wo shutoku dekimasu. | Tầng application có thể lấy tín hiệu thông qua các IF và bảng cấu hình tín hiệu. |
| 167 | A7のQR機能は、CANデータを取得して処理し、A53に送ります。 | Ē nana no kyū-āru kinō wa, kyan dēta wo shutoku shite shori shi, ē go-jū-san ni okurimasu. | Chức năng QR của A7 lấy dữ liệu CAN, xử lý rồi gửi cho A53. |
| 168 | 最後に、A53でQRコードを生成します。 | Saigo ni, ē go-jū-san de kyū-āru kōdo wo seisei shimasu. | Cuối cùng, A53 tạo QR code. |

## 20. 変化点②: code chi tiết

| # | Tiếng Nhật | Romaji | Nghĩa |
|---|---|---|---|
| 169 | 次に、詳細なコードフローをご説明します。 | Tsugi ni, shōsai na kōdo furō wo go-setsumei shimasu. | Tiếp theo, tôi xin giải thích code flow chi tiết. |
| 170 | A53側のコードは、変化点①と同じです。 | Ē go-jū-san gawa no kōdo wa, henkaten ichi to onaji desu. | Code phía A53 giống với điểm thay đổi ①. |
| 171 | 次に、R5側のコードです。 | Tsugi ni, āru go gawa no kōdo desu. | Tiếp theo là code phía R5. |
| 172 | 1ミリ秒の割り込みで、MCALのCAN処理を呼び出して、CANメッセージを受信します。 | Ichi miri-byō no warikomi de, emu-karu no kyan shori wo yobidashite, kyan messēji wo jushin shimasu. | Ngắt 1ms gọi xử lý CAN của MCAL để nhận CAN message. |
| 173 | 10ミリ秒の割り込みでは、CAN CTRLを呼び出します。 | Jū miri-byō no warikomi dewa, kyan kontorōru wo yobidashimasu. | Ngắt 10ms gọi CAN CTRL. |
| 174 | 割り込みフラグが有効な場合、データを取得して、CAN ILに保存します。 | Warikomi furagu ga yūkō na baai, dēta wo shutoku shite, kyan ai-eru ni hozon shimasu. | Khi cờ ngắt có hiệu lực thì lấy dữ liệu và lưu vào CAN IL. |
| 175 | そのデータは、IDCを通して、A7にも送信します。 | Sono dēta wa, ai-dī-shī wo tōshite, ē nana ni mo sōshin shimasu. | Dữ liệu đó cũng được gửi sang A7 thông qua IDC. |
| 176 | 次に、A7側のコードです。 | Tsugi ni, ē nana gawa no kōdo desu. | Tiếp theo là code phía A7. |
| 177 | 10ミリ秒の割り込みで、QRコード機能を呼び出しています。 | Jū miri-byō no warikomi de, kyū-āru kōdo kinō wo yobidashite imasu. | Ngắt 10ms gọi chức năng QR code. |
| 178 | 主な処理は、CAN受信処理と、出力処理の2つです。 | Omo na shori wa, kyan jushin shori to, shutsuryoku shori no futatsu desu. | Có 2 xử lý chính: xử lý nhận CAN và xử lý output. |
| 179 | CAN受信処理では、QRコード情報のパケットが2つそろってから、A53への出力処理に進みます。 | Kyan jushin shori dewa, kyū-āru kōdo jōhō no paketto ga futatsu sorotte kara, ē go-jū-san e no shutsuryoku shori ni susumimasu. | Ở xử lý nhận CAN, phải nhận đủ 2 packet thông tin QR code thì mới chuyển sang xử lý output cho A53. |
| 180 | 出力処理では、まず、CANから受信した文字列を結合します。 | Shutsuryoku shori dewa, mazu, kyan kara jushin shita mojiretsu wo ketsugō shimasu. | Ở xử lý output, trước hết nối các chuỗi nhận được từ CAN. |
| 181 | その後、QRコード情報データをA53に送信します。 | Sono go, kyū-āru kōdo jōhō dēta wo ē go-jū-san ni sōshin shimasu. | Sau đó, gửi dữ liệu thông tin QR code cho A53. |

## 21. 変化点②: so code với spec

| # | Tiếng Nhật | Romaji | Nghĩa |
|---|---|---|---|
| 182 | 調査の結果、QRコード機能は、1.5FixBug次のソフトに、すでに実装されています。 | Chōsa no kekka, kyū-āru kōdo kinō wa, itten – go FixBug – ji no sofuto ni, sudeni jissō sarete imasu. | Kết quả điều tra cho thấy chức năng QR code đã có trong soft 1.5FixBug. |
| 183 | 続いて、このコードが、1.75次の仕様の記載と合っているかを確認します。 | Tsuzuite, kono kōdo ga, itten – nana – go – ji no shiyō no kisai to atte iru ka wo kakunin shimasu. | Tiếp theo, tôi kiểm tra xem code này có khớp với mô tả spec 1.75 không. |
| 184 | まず、要求No.2は、メインコントローラー側で対応するため、モニターコントローラーは対象外になります。 | Mazu, yōkyū nanbā ni wa, mein kontorōrā gawa de taiō suru tame, monitā kontorōrā wa taishō-gai ni narimasu. | Trước hết, yêu cầu No.2 do phía main controller xử lý nên monitor controller không thuộc đối tượng. |
| 185 | 次に、要求No.3です。 | Tsugi ni, yōkyū nanbā san desu. | Tiếp theo là yêu cầu No.3. |
| 186 | こちらの信号設定表に基づいて、CAN ILからQRコード情報データを取得します。 | Kochira no shingō settei-hyō ni motozuite, kyan ai-eru kara kyū-āru kōdo jōhō dēta wo shutoku shimasu. | Dựa trên bảng cấu hình tín hiệu này, lấy dữ liệu thông tin QR code từ CAN IL. |
| 187 | ただ、1点、仕様とコードに差分があります。 | Tada, itten, shiyō to kōdo ni sabun ga arimasu. | Tuy nhiên, có 1 điểm khác biệt giữa spec và code. |
| 188 | 仕様では、QRコード情報の2つのバッファのデータ長は、それぞれ60バイトと50バイトです。 | Shiyō dewa, kyū-āru kōdo jōhō no futatsu no baffa no dēta-chō wa, sorezore roku-jū baito to go-jū baito desu. | Theo spec, độ dài dữ liệu của 2 buffer thông tin QR code lần lượt là 60 và 50 byte. |
| 189 | 一方、コードでは、2つとも58バイトです。 | Ippō, kōdo dewa, futatsu tomo go-jū-hachi baito desu. | Trong khi đó, ở code cả 2 đều là 58 byte. |
| 190 | そのため、通信仕様書のCANメッセージ詳細で、データ長を調査しました。 | Sono tame, tsūshin shiyōsho no kyan messēji shōsai de, dēta-chō wo chōsa shimashita. | Vì vậy, tôi đã điều tra độ dài dữ liệu trong phần chi tiết CAN message của spec truyền thông. |
| 191 | その結果、通信仕様書の記載は、コードと一致しています。 | Sono kekka, tsūshin shiyōsho no kisai wa, kōdo to itchi shite imasu. | Kết quả là mô tả trong spec truyền thông khớp với code. |
| 192 | つまり、システム仕様書_Commonと通信仕様書の記載に、差異があります。 | Tsumari, shisutemu shiyōsho Common to tsūshin shiyōsho no kisai ni, sai ga arimasu. | Tức là mô tả giữa システム仕様書_Common và spec truyền thông khác nhau. |
| 193 | この点は、OILのNo.67で確認中です。 | Kono ten wa, ō-ai-eru no nanbā roku-jū-nana de kakunin-chū desu. | Điểm này đang được xác nhận ở OIL No.67. |
| 194 | 通信仕様書の記載が正しければ、ソフト変更は不要です。 | Tsūshin shiyōsho no kisai ga tadashikereba, sofuto henkō wa fuyō desu. | Nếu mô tả trong spec truyền thông là đúng thì không cần sửa soft. |
| 195 | 次は、QRコードの表示作成に関する要求です。 | Tsugi wa, kyū-āru kōdo no hyōji sakusei ni kansuru yōkyū desu. | Tiếp theo là yêu cầu về tạo hiển thị QR code. |
| 196 | コードでは、データを結合した後、QRコードを生成するため、A53に送信しています。 | Kōdo dewa, dēta wo ketsugō shita ato, kyū-āru kōdo wo seisei suru tame, ē go-jū-san ni sōshin shite imasu. | Ở code, sau khi nối dữ liệu thì gửi cho A53 để tạo QR code. |
| 197 | 最後に、QRコード画像の生成は、CCS Modelが担当しています。 | Saigo ni, kyū-āru kōdo gazō no seisei wa, CCS moderu ga tantō shite imasu. | Cuối cùng, việc tạo hình ảnh QR code do CCS Model phụ trách. |
| 198 | 以上の結果から、OILのNo.67で、現在のソフトに問題がないと確認できれば、QRコードの要求を満たしています。 | Ijō no kekka kara, ō-ai-eru no nanbā roku-jū-nana de, genzai no sofuto ni mondai ga nai to kakunin dekireba, kyū-āru kōdo no yōkyū wo mitashite imasu. | Từ các kết quả trên, nếu OIL No.67 xác nhận soft hiện tại không có vấn đề thì soft đã thỏa mãn yêu cầu về QR code. |
| 199 | その場合、ソフト変更は不要です。 | Sono baai, sofuto henkō wa fuyō desu. | Trong trường hợp đó, không cần sửa soft. |
| 200 | QRコードに関する要求の分析は、以上になります。 | Kyū-āru kōdo ni kansuru yōkyū no bunseki wa, ijō ni narimasu. | Phần phân tích yêu cầu về QR code đến đây là hết. |
| 201 | ここまでで、ご質問がありますか。 | Koko made de, go-shitsumon ga arimasu ka. | Đến đây anh/chị có câu hỏi nào không ạ? |

## 22. Kết thúc buổi review

| # | Tiếng Nhật | Romaji | Nghĩa |
|---|---|---|---|
| C1 | チケット118747の説明は、以上になります。 | Chiketto ichi – ichi – hachi – nana – yon – nana no setsumei wa, ijō ni narimasu. | Phần trình bày ticket 118747 đến đây là hết. |
| C1b | 最後までお聞きいただき、ありがとうございました。 | Saigo made o-kiki itadaki, arigatō gozaimashita. | Cảm ơn anh/chị đã lắng nghe đến cuối. |
| C2 | それでは、本日のレビューは、ここまでにしたいと思います。 | Sore dewa, honjitsu no rebyū wa, koko made ni shitai to omoimasu. | Vậy tôi xin phép kết thúc buổi review hôm nay tại đây. |

---

## 23. Câu dùng chung (nói khi cần)

> Kiều là người bên mình → khi nói với khách gọi **キエウ** (không thêm さん).

### Nhờ hỗ trợ, xin đợi

| # | Tiếng Nhật | Romaji | Nghĩa |
|---|---|---|---|
| A1 | すみません、先ほどのご質問は、キエウにサポートをお願いしてもよろしいでしょうか。 | Sumimasen, sakihodo no go-shitsumon wa, Kieu ni sapōto wo onegai shite mo yoroshii deshō ka. | Xin lỗi, về câu hỏi lúc nãy, tôi xin phép nhờ Kiều hỗ trợ được không ạ? |
| A2 | 少々お待ちください。 | Shōshō o-machi kudasai. | Xin vui lòng đợi một chút. |
| A3 | キエウと少し相談しますので、少々お待ちください。 | Kieu to sukoshi sōdan shimasu node, shōshō o-machi kudasai. | Tôi trao đổi với Kiều một chút, xin vui lòng đợi. |

### Ghi nhận góp ý

| # | Tiếng Nhật | Romaji | Nghĩa |
|---|---|---|---|
| B1 | ご指摘の内容は、議事録に記載して、後ほどお送りします。 | Go-shiteki no naiyō wa, gijiroku ni kisai shite, nochihodo o-okuri shimasu. | Các góp ý tôi sẽ ghi vào biên bản họp và gửi sau. |
| B2 | 認識が合っているか、ご確認をお願いします。 | Ninshiki ga atte iru ka, go-kakunin wo onegai shimasu. | Nhờ anh/chị xác nhận xem cách hiểu có khớp không. |

### Khi quá giờ

> Còn nội dung chưa review thì nói D1. Đã xong hết mà quá giờ thì nói D2.

| # | Tiếng Nhật | Romaji | Nghĩa |
|---|---|---|---|
| D1 | 予定の時間を過ぎていますので、残りは、別の日に設定したいと思います。よろしいでしょうか。 | Yotei no jikan wo sugite imasu node, nokori wa, betsu no hi ni settei shitai to omoimasu. Yoroshii deshō ka. | Đã quá giờ dự kiến nên phần còn lại tôi muốn đặt lịch vào hôm khác. Như vậy được không ạ? |
| D2 | お時間を過ぎていますので、本日はここまででよろしいでしょうか。 | O-jikan wo sugite imasu node, honjitsu wa koko made de yoroshii deshō ka. | Đã quá giờ rồi, hôm nay mình dừng ở đây được không ạ? |

### Câu dự phòng (chưa chốt, tham khảo)

| # | Tiếng Nhật | Romaji | Nghĩa |
|---|---|---|---|
| E1 | すみません、もう一度お願いできますか。 | Sumimasen, mō ichido onegai dekimasu ka. | Chưa nghe rõ: xin nhắc lại một lần nữa. |
| E2 | 確認して、後ほど回答いたします。 | Kakunin shite, nochihodo kaitō itashimasu. | Chưa trả lời ngay được: tôi xác nhận rồi trả lời sau. |
| E3 | 〜という理解でよろしいでしょうか。 | ~ to iu rikai de yoroshii deshō ka. | Xác nhận lại ý khách: tôi hiểu là … có đúng không ạ? |
