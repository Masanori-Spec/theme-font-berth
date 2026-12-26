# ThemeFontBerth v1.0

[配布ZIPをダウンロード](./ThemeFontBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


English（配布ZIP内: README.en.md） · 検証詳細（配布ZIP内: docs/VALIDATION.md） · [MIT](LICENSE)

DOCX のテーマフォント（見出し・本文）を変更しつつ、選んだ段落の欧文フォントだけ以前のままにするローカルCLIです。既定書式・段落/文字スタイルの継承・ラン直指定を照合し、選択ランのテーマ参照を旧フォントの明示名に固定。新テーマの Major / Minor Latin フォント2個を **同じ新規ファイル内で同時に** 適用します。

実Writer描画と再保存後の再テーマ検証（配布ZIP内: examples/overview.png）

## 使い方（オフライン）

Python 3.12.16 / lxml 6.1.1 検証済み。通信、アカウント、API、課金不要。新しい出力名のみ指定できます。

```sh
# 計画のみ（本文直下の段落番号1始まり）
python3 -B theme_font.py examples/basic-source.docx --paragraph 1 --paragraph 2 --major "DejaVu Sans Mono" --minor "DejaVu Serif"
# 推奨：同時切替、実Writer / PDF / 再保存ゲート
python3 -B theme_font.py examples/basic-source.docx --paragraph 1 --paragraph 2 --major "DejaVu Sans Mono" --minor "DejaVu Serif" --verify-writer --out migrated.docx
# モデルのみ候補（実Writer未検証）
python3 -B theme_font.py examples/basic-source.docx --paragraph 1 --paragraph 2 --major "DejaVu Sans Mono" --minor "DejaVu Serif" --model-only --out model.docx
# 旧テーマのまま固定のみのプレビュー。再保存耐久は未保証
python3 -B theme_font.py examples/basic-source.docx --paragraph 1 --paragraph 2 --major "DejaVu Sans Mono" --minor "DejaVu Serif" --model-only --preview-freeze --out preview.docx
```

選択は --paragraph N の繰り返し、または全本文段落の --all。少なくとも片方のテーマ名は変更必須。計画時は出力なし。実ゲートは既存 LibreOffice Writer、Poppler (pdftoppm)、Fontconfig (fc-list)、PyMuPDF、FontTools、Pillow、python-docx を利用する。フォントは端末にある実ファミリー名を指定。新規パスを原子的に確保できるファイルシステムが必要（上書きなし）。終了0はPASS_MODEL、native.status PASS_NATIVE があれば実検証も成功。終了2はHOLD/HOLD_NATIVE、出力なし。previewは明示したモデルのみの別種。最終出力はWriter再保存物ではなく、検証した入力ZIPの局所修正版。

## なぜ同時適用が必要か

Writerでは、テーマを変える**前**にフォント名だけ固定して再保存すると、現在のテーマと同名の直指定を冗長とみなして削除することがある。実例では旧テーマのみ再保存後、21文字の選択フォント固定が失われた。旧名固定と新テーマ適用を同時に行い、実再保存のバインドを検証する。片方を旧テーマ名のままにすると冗長な直指定消失がなお起こり得るため、その実例はHOLD。

## 証明すること

- docDefaults → 段落 basedOn → 文字 basedOn → ラン直指定の順に、ascii / hAnsi スロットを独立に解決。最新宣言が有効。Major/Minor の ASCII/HAnsi テーマトークンは DrawingML a:majorFont / a:minorFont の a:latin/@typeface を参照。
- 同スロットにテーマとliteralが同居する場合、初期入力では現在の名前とliteral一致を要求。食い違う既存fallbackは保留。テーマ変更後に元fallbackの字面が新テーマ名と異なるのは意図した結果で、テーマ参照として評価し実アプリでも確認する。
- 選択ランのテーマ由来スロットのみ旧有効名をliteral直指定に置換。literal由来はそのまま。文字/段落スタイル不変。選択外全ランは不変で、テーマ由来は新テーマへ反応し、literalは動かない。
- document.xml の変更ラン以外は byte 完全一致。テーマXMLの変更 a:latin/@typeface **値のbyte範囲以外**完全一致。styles.xmlを含む全他ZIPメンバーの展開byte完全一致。テーマ色・効果・他書体は変更なし。ラン内部文字、非対象属性・書式は構造同値。圧縮表現自体の一致は主張しない。
- モデルは現在の文字に対応するフォント参照名・bindingを証明。フォント不足時の代替や全アプリの外観は保証しない。

## 対応範囲・保留

信頼できる受動Transitional DOCX、本文段落のみ、最終1節・一段組、簡素な左揃えと通常の文字書式。明示的Western docDefaults、既定段落スタイルを根に持つ一意・同種のstyle chain、明示または継承のWestern fontを要求。既定文字スタイル自体のフォント指定は保留。印字可能ASCIIとLatin-1の文字（Unicode Letter）に限定、空ラン・曖昧な空白・結合文字は保留。他書記系の許可属性は保存するが、他文字種、RTL、cs/rtl指定、EastAsiaヒント、交差テーマ参照は保留。ファミリー名は英数字等31文字以内。Latin themeのMajor/Minorに一意のa:latin、typeface以外のLatinメタデータ（panose等）は旧字体に固有の可能性があるため保留。theme extension/override等も不可。

表、箇条書き/番号、ヘッダー/フッター、インデント、フィールド、タブ/強制改行、改訂、オブジェクト、リンク、未知書式/部品、外部関係、保護、署名、マクロ、循環/欠落/異種継承、重複、曖昧な参照は保留。一般の複雑なDOCXすべてには対応しない。実ゲートはさらに各段落が抽出可能な一行、実使用文字の完全PS名/埋込SFNT family・nameID6が実ファミリーと一致、最終再保存の両Westernスロット参照種類と名前が厳密一致することを要求。折返し、代替、未知/曖昧なPDFフォント、再保存の情報消失は保留。信頼できるローカル入力向けで不正ファイルの安全な閲覧を保証しない。

## 検証結果

- 10,000 独立スロット階層全列挙（theme/literal解決各5,000、旧Major/Minor同名5,000）。
- 合成DOCX 900件：852成功、48非Latin保留。3,017段落（1,923選択）、7,552ラン（4,796選択、4,246変更）、6,304固定スロット、27,327選択文字。既存同名fallback 1,350評価、5件は選択名が全literal。5,112他部品3,314,539 byte、変更ラン外822,215 byte、テーマ変更値外1,620,198 byte保存。変更テーマ属性1,483。python-docx 312ファイル独立確認。追加34構造/指定保留、接頭辞・文字参照の保持。
- 実Writer 11例：元/固定のみ/テーマ変更のみ/同時適用の44 PDF・44 DOCX再保存、最終再保存11 PDF、追加再テーマ2 PDF。元と固定のみの描画11/11一致、**同時適用＋最終再保存＋再描画の全ゲートPASS 8、HOLD 3**。
- PASS 8件：13選択段落、15変更ラン、30固定Westernスロット、1,780実文字フォント検査。旧プレビューMuPDF19,388,160画素・Poppler6,893,568画素完全一致。素朴テーマ変更で選択174文字実フォント変化、同時適用で選択外150文字の実フォント反応を保持。全PASS局所グリフ位置差は実測0pt（ゲート許容0.01pt）、選択段落絶対原点は最大0.3500366pt移動。テーマ変更後のページ全体同一は主張しない。
- HOLD: slot_splitでは意図したASCII/HAnsi別字体のéがWriterでASCII側に描画され再保存マップも不一致。overlapでは旧minor名一致の直指定が再保存で消失。wrapでは実折返しで段落対応証明不能。
- 旧テーマのまま固定だけの再保存耐久は最終PASS8件のうち2件。基本例の旧previewを実再保存して新テーマにすると選択21文字が実際に変化。対して同時切替版を実再保存し、第三テーマへ切替えた実PDFで選択21文字の旧字体・局所位置保持、未選択13文字の第三テーマ反応を確認。この追加実証は基本1例であり任意の将来編集/アプリの保証ではない。
- PDF span名の24字切詰めは、完全なPDFリソースPS名・実埋込SFNT nameID6・familyの一意対応で照合する（文字列先頭一致で許容しない）。LiberationSerif-BoldItal は実埋込完全名 LiberationSerif-BoldItalic と一致。フォントバイナリ配布なし。
- 実CLIのモデル同時swap/preview、既存出力拒否、native成功/保留出力制御も確認。

examples/index.json、oracle.json、native-proof.jsonに全証跡。native HOLD例は元と素朴切替のみ同梱、候補なし。構造保留ファイルは検査器専用合成例でWriterには開かせない。

## 既存手段との違い・一次資料

Wordのデザイン→フォント、部分手動書式変更を置き換える一般エディタではなく、選択ランの旧継承値をスロット別に解決し、指定Latinテーマ値2個と固定操作を同時適用し、他byte保持と実Writer再保存の参照耐久まで検証する限定道具。既存 ThemeWeft はGodot UIテーマ整理でDOCXは別領域。唯一の方式とは主張しない。

- [MS-OI29500 rFonts](https://learn.microsoft.com/en-us/openspecs/office_standards/ms-oi29500/aef3c9a6-5d6c-434b-90b7-85e761fd8e62) / [RunFonts](https://learn.microsoft.com/en-us/dotnet/api/documentformat.openxml.wordprocessing.runfonts) / [ThemeFontValues](https://learn.microsoft.com/en-us/dotnet/api/documentformat.openxml.wordprocessing.themefontvalues) / [BasedOn](https://learn.microsoft.com/en-us/dotnet/api/documentformat.openxml.wordprocessing.basedon) / [ParagraphStyleId](https://learn.microsoft.com/en-us/dotnet/api/documentformat.openxml.wordprocessing.paragraphstyleid) / [RunStyle](https://learn.microsoft.com/en-us/dotnet/api/documentformat.openxml.wordprocessing.runstyle)
- [MajorFont](https://learn.microsoft.com/en-us/dotnet/api/documentformat.openxml.drawing.majorfont) / [MinorFont](https://learn.microsoft.com/en-us/dotnet/api/documentformat.openxml.drawing.minorfont) / [LatinFont](https://learn.microsoft.com/en-us/dotnet/api/documentformat.openxml.drawing.latinfont)
- [Microsoft Wordテーマフォント変更](https://support.microsoft.com/en-us/office/foundations-experiences/change-a-theme-and-make-it-the-default-in-word-or-excel) / [フォント不足・置換](https://support.microsoft.com/en-us/office/fonts/use-the-modern-font-picker-in-office)
- [FontTools naming table](https://fonttools.readthedocs.io/en/latest/ttLib/tables/_n_a_m_e.html) / [LibreOffice起動引数](https://help.libreoffice.org/latest/en-US/text/shared/guide/start_parameters.html)

sh tests/verify_release.sh new-proof でモデル・実Writer・CLI・描画図を新規生成、全同梱例byte一致確認。同じライブラリ・アプリ・フォント環境を前提。Windows Word本体や他OS/版は未検証。
