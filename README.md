# 《傷寒辨術》（淺田宗伯，千葉大學附屬圖書館亥鼻分館，國書 300055543） / Shōkan benjutsu — Reading Zhang Zhongjing in Edo Japan (1845)

淺田宗伯的《傷寒辨術》刊於弘化二年（1845）。卷首追問張仲景著述在散佚、重編和注釋中如何改變，繼而評議中日醫家不同的讀法。千葉大學藏本正文留有朱筆句讀，卷末附門人所列著述和書林刊記，可供研究江戶醫學教育、漢文閱讀與醫籍出版。

全冊 42 幅均可定位原圖，提供逐欄本、漢文閱讀本、TXT、JSON、TSV、TEI XML 與 PDF。兩份獨立 AI 讀稿經逐欄回圖裁定，附校訂紀錄。疑讀另標，未經人工全文校訂。

In Shōkan benjutsu (1845), Asada Sōhaku asks how the writings attributed to Zhang Zhongjing changed as they were lost, rearranged and annotated. He compares readings by Chinese and Japanese physicians. Red punctuation in the Chiba University copy, a list of works compiled by pupils and a booksellers’ imprint document how medical texts circulated and were read in Edo Japan.

All 42 frames link to their images. The release includes column and reading editions in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. Doubtful readings are marked. No full human collation.

**v0.2.0** · [本版 DOI](https://doi.org/10.5281/zenodo.25432402) · [系列 DOI](https://doi.org/10.5281/zenodo.25432171) · [書誌](https://kokusho.nijl.ac.jp/biblio/300055543) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300055543/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300055543-shokan-benjutsu)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[純文字](reading.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

- 003 扉頁署「栗園淺田先生著」，005 起序，008 左起正文。正文中的朱點與字旁返點可循每幅原圖對照。
- 035 左起跋，038 左末署名。039–040 為著述目錄與刊記。目錄雙行小字內含日文假名，每雙行作一組。刊記上下分排的題頭、地名和書肆名另分組，故文字組數與版面直欄數不同。
- 004 與 041 分別重攝 003 與 040。翻角露出的墨書、印記見幅註，逐欄本按幅收錄，連讀時略去兩幅重攝。

〖 〗為暫讀，□ 為未辨，〔 〕內為小字或返點，｜分隔雙行。閱讀本用圓括號合讀雙行，略去返點，保留可辨句讀，不補現代標點。書眉、藏印及朱筆範圍見幅註。 共 663 個轉錄單位。例「006R01」是第六幅右面第一欄。各面從右向左。PDF 旁列段首欄號，分段只供檢索。原以「｜」標示的雙行小字按右、左順序合讀，置圓括號內。細部請核對逐欄本及原圖。

The preface starts at 005 and the main text at 008 L. The postface starts at 035 L. See 039–040 for the list of works and imprint. The reading edition skips the repeat exposures 004 and 041. For their annotations see frames.tsv.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 3010 段小字及訓讀標記。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。獨立於括號外的返點仍在逐欄本，可按欄內字元直接定位。

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標小字、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 26 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 25 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the 4800-pixel image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。起點從零起算，定位字串不含〖〗。 [初錄版](../v0.1.0/README.md)

## Methods

<p>兩份獨立 AI 讀稿分開封存，逐幅對照原圖，保留校記與疑讀。逐欄本保留可見句點、返點及目錄中雙行小字。閱讀本略去返點，保留句讀。朱筆和墨筆的區分見幅註。</p><p>Two independent AI readings were checked against the scans. Decisions and uncertainties are recorded. The column edition retains punctuation, reading marks and paired small print. The reading text keeps punctuation and omits return marks. Frame notes distinguish red and black marks.</p>

## Notes

<p>千葉大學藏 83248，館目作「傷寒弁術」，正文署「淺田惟常」。序署天保九年，刊記見第 040 幅。004、041 為翻角重攝，逐欄保留，閱讀版各取前一幅。未附原圖。僅供歷史研究。</p><p>Source DOI 10.20730/300055543, shelfmark 83248. The catalogue uses 傷寒弁術 and the text names 淺田惟常. The preface dates to 1838 and the imprint to 1845. Frames 004 and 041 repeat the preceding openings with a corner turned. They are retained in the column edition. Images are linked only. For historical research.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu）整理。Chu, Chen-Yu (2026). *《傷寒辨術》（淺田宗伯，千葉大學附屬圖書館亥鼻分館，國書 300055543） / Shōkan benjutsu — Reading Zhang Zhongjing in Edo Japan (1845)*. v0.2.0. Zenodo. https://doi.org/10.5281/zenodo.25432402

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300055543-shokan-benjutsu/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version DOI and column ID to report a correction. See [rights](LICENSE.md).
