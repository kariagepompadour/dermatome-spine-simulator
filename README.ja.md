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
   - 「直ちに脳卒中救急へ」「直ちに救急評価・緊急MRIへ」「12誘導心電図」などの行動を、バーのすぐ下に表示します。脳卒中は「顔面＋同側の上下肢」「顔面なしの突然の片手のしびれ・脱力」「手口感覚症候群」の3つの表示例を切り替えられます。
2. **4つのモード**
   - 神経根症（C1〜S1、右・左・両側）。
   - 脊髄症・馬尾：C3/4、C5/6〜6/7、感覚境界T4・T6・T10、馬尾症候群に加え、外傷性中心性頸髄損傷、脊髄空洞症、Brown-Séquard症候群、前脊髄動脈症候群、後索障害（B12欠乏など）、脊髄円錐症候群。部分的な脊髄障害は、温痛覚と深部覚（振動覚・位置覚）を色分けして表示します。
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
5. **臨床のカード**
   - 感覚障害の分布とキーポイント、指標となる筋、反射、誘発テスト、ピットフォール、主な鑑別疾患へのワンタップ切替、その高位で両側に出るときに考える病態。内臓の関連痛の注意は、必要な分節（C4、C8/T1、胸神経、L1）に表示します。
6. **日英バイリンガルUI (`JP / EN`)**
   - すべての画面と臨床の文章を日英で用意しています。URLに `?lang=en` または `?lang=ja` を付けると言語を指定できます。

---

## 類似のツール

目的の異なる関連ツールとして次のものがあります。

- [Dermatomes（Codev Ltd、iOS）](https://apps.apple.com/us/app/id371093098)：前面・背面のデルマトームと皮神経の分布を拡大して見られる参照用の地図。
- [Nerve Whiz（iOS）](https://apps.apple.com/nz/app/nerve-whiz/id380714187)：筋の一覧と、筋力低下のある筋から神経根・神経叢・末梢神経の候補を挙げる「Muscle Localizer」。
- [ISNCSCI Algorithm（Praxis Spinal Cord Institute）](https://praxisinstitute.org/research-care/professional-resources/isncsci-algorithm/)、[EMSCI ISNCSCI calculator](https://ais.emsci.org)：ISNCSCIの診察結果から脊髄損傷のレベルと重症度を判定する計算ツール。

デルマトームの地図、出口根と通過根がわかる脊椎図、Red Flagのトリアージを1つの画面で連動させる無料のツールは、調べた範囲では見つかりませんでした。

## 参考・関連シミュレーター
- [動かしてわかる心電図 (ECG in Motion)](https://github.com/kariagepompadour/ecg-vector-projection)
- [動かしてわかるクリアランス](https://github.com/kariagepompadour/hemodialysis-clearance-simulator)（[公開デモ](https://kariagepompadour.github.io/hemodialysis-clearance-simulator/)）
- [動かしてわかるTMP](https://github.com/kariagepompadour/hemodialysis-tmp-simulator)（[公開デモ](https://kariagepompadour.github.io/hemodialysis-tmp-simulator/)）

## 参考文献
- Rupp R, Biering-Sørensen F, Burns SP, et al. International Standards for Neurological Classification of Spinal Cord Injury: Revised 2019. *Top Spinal Cord Inj Rehabil.* 2021;27(2):1–22.
- Lee MWL, McPhee RW, Stringer MD. An evidence-based approach to human dermatomes. *Clin Anat.* 2008;21(5):363–373.
- [NICE guideline NG127: Suspected neurological conditions — recognition and referral](https://www.nice.org.uk/guidance/ng127)

---

## ライセンス・開発者
- **License:** MIT License — Copyright (c) 2026 Kariage POMPADOUR Entertainment Corporation
- **Developed by:** KARIAGEPOMPADOUR
