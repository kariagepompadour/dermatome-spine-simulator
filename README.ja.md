# 脊椎・神経根高位＆デルマトーム連動 鑑別シミュレーター
**(Dermatome Spine Simulator — Spine Level, Nerve Root & Dermatome Teaching Tool)**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Platform](https://img.shields.io/badge/Platform-Web%20Browser-green)
![Language](https://img.shields.io/badge/Language-日本語%20%2F%20English-orange)

<table>
<tr>
<td valign="top" width="480">

English: [README.md](README.md)

**脊椎・神経根・皮膚**を連動させて学ぶ、ブラウザで動く医療者向けの教育用ツールです。体表のデルマトーム、神経根のボタン、脊椎図の高位（神経根症モードではISNCSCIの感覚キーポイントも）をタップすると3つの図が同時に切り替わり、感覚障害の分布・指標となる筋・反射・誘発テスト・Red Flag・紛らわしい疾患が表示されます。

C1〜S1の26神経根とS2〜S5のサドル領域を扱い、単一の神経根症、感覚境界のある脊髄症、馬尾症候群、末梢神経の絞扼、合併例を同じ画面で比べられます。画面上部の **STEP 0** には、局所の地図を見る前に除外すべき救急・全身の病態（脳卒中・TIA、馬尾症候群、急な胸背部痛、急性の脊髄障害、急速進行性の多発ニューロパチー）を置き、選ぶとすぐ下にとるべき行動を表示します。

**公開デモ:** https://kariagepompadour.github.io/dermatome-spine-simulator/

**推奨環境:** PC・タブレット・スマホのいずれでも操作できます。スマホでは「体表図 → 所見 → 脊椎図」の順に並び、緊急時の行動はSTEP 0のボタンの直下に表示されます（幅390pxで確認。端末・文字サイズ・拡大率によって見え方は変わります）。

**不具合報告・ご意見:** アプリ上部の「📮 不具合報告」ボタン、または[こちらのフォーム](https://docs.google.com/forms/d/e/1FAIpQLSeFubPbCMs8x3hFxMKXE5KsN56Ke3uGzG4L-SAMbI5nE-nPog/viewform)から（個別のご返信はお約束できません）

</td>
<td valign="top" width="320">

<img src="poster_ja.png" width="320" alt="脊椎・神経根高位＆デルマトーム連動 鑑別シミュレーター ポスター（日本語）">

</td>
</tr>
</table>

> **⚠️ 免責事項 / Medical Disclaimer**
> 本ツールは医療者向けの教育用の模式図であり、個々の患者の診断や治療方針を決めるものではありません。デルマトームの境界は文献によって異なり、隣接する分節と重なり、個人差もあります。アプリの色の境界は模式的なものです。緊急の症状は各施設の救急体制に従って対応してください。

---

## 主な特徴

1. **STEP 0：まず救急を除外**
   - 入口は6つ：突然の局在性神経症状（脳卒中・TIA。顔面症状がなくても疑う）、馬尾症候群、急な胸背部・心窩部痛（急性冠症候群・大動脈解離・肺塞栓）、急性・急速進行性の脊髄障害、急速進行性の多発ニューロパチー（GBSなど）、慢性の手袋靴下型の多発ニューロパチー。
   - 「直ちに脳卒中救急へ」「直ちに救急評価・緊急MRIへ」「12誘導心電図」などの行動を、どちらのタブを開いていてもSTEPタブのすぐ下に表示します。STEP 0（救急を除外）とSTEP 1（障害部位の候補を選ぶ）はタブで切り替え、起動時はSTEP 0が開いています。脳卒中は「顔面＋同側の上下肢」「顔面なしの突然の片手のしびれ・脱力」「手口感覚症候群」の3つの表示例を切り替えられます。
2. **4つのモード**
   - 神経根症（C1〜S1、右・左・両側）。
   - 脊髄症・馬尾：C3/4、C5/6〜6/7、感覚境界T4・T6・T10、馬尾症候群に加え、外傷性中心性頸髄損傷、脊髄空洞症、Brown-Séquard症候群、前脊髄動脈症候群、後索障害（B12欠乏など）、脊髄円錐症候群。部分的な脊髄障害は、温痛覚と深部覚（振動覚・位置覚）を色分けして表示し、脊髄の横断面の模式図で障害される伝導路も示します。
   - 末梢神経・局所障害：手根管、肘部管、Guyon管、橈骨神経麻痺、下位腕神経叢（胸郭出口・Pancoast腫瘍）、神経痛性筋萎縮症、大腿神経障害、総腓骨神経、足根管、外側大腿皮神経痛、大後頭神経痛、ACNES、帯状疱疹、腸骨下腹・腸骨鼠径神経。
   - 合併・紛らわしい例：頸椎神経根症＋手根管症候群、糖尿病性ニューロパチー＋腰部脊柱管狭窄症、糖尿病性腰仙部神経根叢ニューロパチー、神経性 vs 血管性の間欠性跛行、多発単神経炎、透析患者のシャント肢の虚血（スチール症候群・虚血性単肢ニューロパチー）。
   - 患側の設定はモードごとに記憶します。両側で見る病態や、患側が決まっている症例では左右のボタンを固定します。
3. **ISNCSCIのキーポイントに合わせた体表図**
   - 前面・背面でC2〜S5を表示し、大腿後面のS2の帯とS3〜S5のサドル領域も描いています。緑の点はISNCSCIの感覚キーポイントで、神経根症モードでは点をタップするとその分節が選ばれます（他のモードでは関連する病態を案内します）。
   - キーポイントはISNCSCIを参考にした教育用の目安です。正式なISNCSCI評価、AIS分類、神経根症の確定診断を行うものではありません。
   - 手（掌側）・足（足背と足底）・サドル領域の拡大図があり、選択に合わせて色が付きます（足根管症候群では足底、馬尾症候群では会陰部など）。
4. **出口根と通過根がわかる脊椎図**
   - 椎体・椎間板・椎間孔を順に並べ、各神経根を脊柱管から出る高さに描いています（C1〜C7は同じ番号の椎骨の上、C8はC7/T1、T1〜L5は同じ番号の椎骨の下）。
   - 椎間板を押すとその椎間板が典型的に障害する根が、神経根のラベルを押すとその根が選ばれます。腰椎ヘルニアの型の切替は、椎間板を固定したまま障害される根を切り替えます。同じL4/5でも、典型的には後外側型で通過根L5、椎間孔内・外側型で出口根L4が障害されます。
   - 胸部の感覚境界を選んでも、脊椎図で1つの椎体を点灯させません。脊髄の髄節は同じ番号の椎体より高い位置にあるため、責任病変があり得る範囲（その髄節またはそれより頭側。頸髄を含む）を帯で示します。
5. **所見から局在の候補を出す（🔎 所見から候補を出す）**
   - 上肢・下肢の筋力（各12項目前後）、感覚、腱反射、誘発テスト（Spurlingテスト、手首・肘のTinel徴候、SLRテスト）を「正常／低下」「陰性／陽性」で入力すると、神経根・神経叢・末梢神経の候補を一致順に並べます。「正常」の所見も候補を絞る手がかりになります。
   - 候補ごとに、説明できる所見・合わない所見・区別のヒントを表示し、上位の候補を見分けるために次に確かめるとよい所見（例：下垂足ならL5と腓骨神経を分ける足の内がえし・股関節の外転）を挙げます。
   - 「下垂足：L5？ 腓骨神経？」などの例をワンタップで入れられます。サドル領域の感覚低下や反射亢進などの危険なサインにチェックすると、候補より先に注意と移動先を表示します。
   - 「高い所の物が取れない」「ペットボトルのふたが開けにくい」「スリッパが脱げる」「暗い所でふらつく」など、日常生活の困りごとから選ぶと、考えやすい部位を示し、確かめるべき所見に★印をつけます（自動では入力しません）。
   - 「左右対称で近位筋優位、感覚は正常（筋疾患・神経筋接合部）」「皮膚分節に沿わない一肢全体の症状（中枢病変）」「Lhermitte徴候（頸髄病変）」など、単一の根・神経では説明しにくいパターンも注意として表示します。
   - 各所見を障害されやすさ（典型／ときに／保たれる）で重みづけした教育用の単純なモデルです。
6. **臨床のカード**
   - 感覚障害の分布とキーポイント、指標となる筋、反射、誘発テスト、ピットフォール、主な鑑別疾患へのワンタップ切替、その高位で両側に出るときに考える病態。内臓の関連痛の注意は、必要な分節（C4、C8/T1、胸神経、L1）に表示します。
7. **日英バイリンガルUI (`JP / EN`)**
   - すべての画面と臨床の文章を日英で用意しています。URLに `?lang=en` または `?lang=ja` を付けると言語を指定できます。

---

## 類似・関連ツールとの違い

一部の機能が重なる教育用ツールがあります。得意分野が異なるので、目的に応じて使い分けてください。

| ツール | 主な内容 | このアプリとの違い |
|---|---|---|
| [Orthoverse — Dermatomes vs Peripheral Nerves](https://orthoverse.org/simulators/dermatome-map/)（Web・無料） | C2〜S4-5のデルマトームと末梢神経の感覚領域を同じ体表図で比べられるシミュレーター。ASIA感覚キーポイント、根か末梢神経かを当てる問題つき | 感覚分布の比較が中心で、根と神経を見比べる操作はこちらより直感的。椎間板高位・出口根と通過根の脊椎図、脊髄症候群の図示、Red Flagのトリアージ画面はない |
| [Nerve Whiz](https://apps.apple.com/us/app/nerve-whiz/id380714187)（iOS・無料） | 筋力低下のある筋や感覚障害の部位から、神経根・神経叢・末梢神経の候補を挙げる局在アプリ。神経叢の経路図つき | 筋ごとに細かく入力できる局在ツールで、神経叢の経路図もある。脊髄症・椎間板病変・Red Flagは扱わない |
| [Anatomy 3D: Clinical & Rehab](https://apps.apple.com/us/app/anatomy-3d-clinical-rehab/id6840547473)（iPhone・一部有料） | 3D人体モデルで神経根・神経・筋・反射・ASIAキーポイントを連動表示。根・神経叢・末梢神経の障害シミュレーションと、所見からの局在（有料版）を収録 | 3D解剖・筋・リハビリテーションまで広く扱う。このアプリはブラウザーで手早く局在とRed Flagを確かめることに絞っている |
| [Dermatomes（Codev Ltd）](https://apps.apple.com/us/app/id371093098)（iOS） | 前面・背面のデルマトームと皮神経の分布を拡大して見られる参照用の地図 | 参照用の地図で、鑑別や脊椎図との連動はない |
| [EMSCI ISNCSCI Calculator](https://calculator.emsci.org/)、[ISNCSCI Algorithm（Praxis Spinal Cord Institute）](https://praxisinstitute.org/research-care/professional-resources/isncsci-algorithm/)（Web） | ISNCSCIの診察結果（感覚・運動スコア、肛門・仙髄機能）から、神経学的高位、AIS、部分温存帯を判定する計算ツール | 脊髄損傷の正式な分類が目的。このアプリのISNCSCI感覚キーポイントは体表解剖を学ぶための参考表示で、AISの判定はしない |

このアプリは、3D解剖アトラスやISNCSCIの分類ツールの代わりではありません。症状の場所から出発して、神経根・椎間板・脊髄・末梢神経・救急疾患までを一続きに考える流れを、1つの画面で学ぶための教材です。

各ツールの内容は、2026年12月に確認した公開情報によります。機能・対応環境・料金は変わることがあります。

## 参考・関連シミュレーター
- [動かしてわかる心電図 (ECG in Motion)](https://github.com/kariagepompadour/ecg-vector-projection)
- [動かしてわかるクリアランス](https://github.com/kariagepompadour/hemodialysis-clearance-simulator)（[公開デモ](https://kariagepompadour.github.io/hemodialysis-clearance-simulator/)）
- [動かしてわかるTMP](https://github.com/kariagepompadour/hemodialysis-tmp-simulator)（[公開デモ](https://kariagepompadour.github.io/hemodialysis-tmp-simulator/)）

## 参考文献
- Rupp R, Biering-Sørensen F, Burns SP, et al. International Standards for Neurological Classification of Spinal Cord Injury: Revised 2019. *Top Spinal Cord Inj Rehabil.* 2021;27(2):1–22.
- Lee MWL, McPhee RW, Stringer MD. An evidence-based approach to human dermatomes. *Clin Anat.* 2008;21(5):363–373.
- [NICE guideline NG127: Suspected neurological conditions — recognition and referral](https://www.nice.org.uk/guidance/ng127)
- 中嶋秀人. 『3分間神経診察法 ―最も簡単で効率のよい考え方・進め方―』. 総合医学社; 2011.（日常生活の困りごとと障害部位の対応、筋力低下のパターン）
- Goldberg S. *The Four-Minute Neurologic Exam.* MedMaster; 1984.（木下眞男ほか訳『4分間神経診察法』総合医学社; 1992）
- Goldberg S. *Clinical Neuroanatomy Made Ridiculously Simple.* 2nd ed. MedMaster.（木下眞男訳『「超」入門！神経解剖 原著第2版』総合医学社; 2000）

---

## ライセンス・開発者
- **License:** MIT License — Copyright (c) 2026 Kariage POMPADOUR Entertainment Corporation
- **Developed by:** KARIAGEPOMPADOUR
