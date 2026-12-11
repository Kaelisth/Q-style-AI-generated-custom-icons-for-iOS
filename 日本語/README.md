# AI で作る iOS 用ちびキャラ風カスタムアイコン

<p align="center">
  <a href="../README.md">🇨🇳 简体中文</a> | <a href="../繁體中文/README.md">🇭🇰 繁體中文</a> | <a href="../English/README.md">🇺🇸 English</a> | <strong><a href="./README.md">🇯🇵 日本語</a></strong> | <a href="../Français/README.md">🇫🇷 Français</a>
</p>

好きなアプリのアイコンを AI で擬人化し、顔を大きく描いたアニメ調のちびキャラに仕上げます。iPhone のホーム画面を、おそろいの絵柄で飾れます。

> **デザインの考え方**　白い髪にアホ毛、シンプルな顔立ちをキャラクターの基本にします。左下から顔をのぞかせ、右上に単色の余白を広く取る構図と比率も共通です。AI がアプリのブランドに合わせて配色や瞳と髪のメッシュの色、小さな髪飾りを変えるので、別のアプリでも同じシリーズだとひと目で分かります。

<a name="作例"></a>

## 作例（参考用。実際の仕上がりは生成のたびに異なります）

### iPhone のホーム画面での表示例

<p align="center">
  <img src="https://raw.githubusercontent.com/Kaelisth/Q-style-AI-generated-custom-icons-for-iOS/0a2369122dee5312e21c69a8b030c0a9ddbfc7ff/b280a8369167b4ce5759e9ded1ee6a8422a3f090c44c7c3f50b71874af0f39ce.webp" alt="iPhone のフォルダに並んだ9個のカスタムアイコン" width="240">
</p>

### カスタムアイコン

<p align="center">
  <img src="https://raw.githubusercontent.com/Kaelisth/Q-style-AI-generated-custom-icons-for-iOS/0a2369122dee5312e21c69a8b030c0a9ddbfc7ff/91bd60c6c38ce9c432d7c22920b452494cb5fca5402f620e96352443ab676191.webp" alt="GitHub" width="30%">
  <img src="https://raw.githubusercontent.com/Kaelisth/Q-style-AI-generated-custom-icons-for-iOS/0a2369122dee5312e21c69a8b030c0a9ddbfc7ff/a5503dfab19996cb5d86d9c4411ebb75742e6bf003380d6f414552b53c574c41.webp" alt="WeChat" width="30%">
  <img src="https://raw.githubusercontent.com/Kaelisth/Q-style-AI-generated-custom-icons-for-iOS/0a2369122dee5312e21c69a8b030c0a9ddbfc7ff/7e57cef60ee1a361bddd692f6940275c98a1d0c5d29ac48b484dfa9d0be32a9f.webp" alt="bilibili（薄いピンク）" width="30%">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Kaelisth/Q-style-AI-generated-custom-icons-for-iOS/0a2369122dee5312e21c69a8b030c0a9ddbfc7ff/ae3f22599fd13716a0947def919d80fa7b66d684e6cd59bcdf1173ea30428d81.webp" alt="美団（カンガルーのヘアピン）" width="30%">
  <img src="https://raw.githubusercontent.com/Kaelisth/Q-style-AI-generated-custom-icons-for-iOS/0a2369122dee5312e21c69a8b030c0a9ddbfc7ff/5d3fa8690c4c9e46cc4816339094cc54b3c8dc1195923d8c0dc681112de94c7c.webp" alt="bilibili（水色）" width="30%">
  <img src="https://raw.githubusercontent.com/Kaelisth/Q-style-AI-generated-custom-icons-for-iOS/0a2369122dee5312e21c69a8b030c0a9ddbfc7ff/a2b5399424e1e276e2f0df75ac2f373deadae699caf1c699095ede45f51e27a1.webp" alt="NetEase Cloud Music" width="30%">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Kaelisth/Q-style-AI-generated-custom-icons-for-iOS/0a2369122dee5312e21c69a8b030c0a9ddbfc7ff/14b9cc83e67b30b8ef24cbd37624aafdeaef3d703cbfe2fdfc6b4705dd6980b4.webp" alt="ミントグリーンのリングとしずく形の髪飾り" width="30%">
  <img src="https://raw.githubusercontent.com/Kaelisth/Q-style-AI-generated-custom-icons-for-iOS/0a2369122dee5312e21c69a8b030c0a9ddbfc7ff/b3a01ca00dbcdc4b68e21d7c4555ae3cabcafb7c3dbddd4555b8c7ccb3c6d5ac.webp" alt="Perfect World Esports" width="30%">
  <img src="https://raw.githubusercontent.com/Kaelisth/Q-style-AI-generated-custom-icons-for-iOS/0a2369122dee5312e21c69a8b030c0a9ddbfc7ff/1f5772289f78305516a378dec642725ffffe70ec8dec043d102d3bfd29d94388.webp" alt="タオバオ" width="30%">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Kaelisth/Q-style-AI-generated-custom-icons-for-iOS/0a2369122dee5312e21c69a8b030c0a9ddbfc7ff/a0aec2f9224f3cacf500defc171cc26b28404b4205f725bd5b3a892066dba652.webp" alt="抖音（Douyin）" width="30%">
  <img src="https://raw.githubusercontent.com/Kaelisth/Q-style-AI-generated-custom-icons-for-iOS/0a2369122dee5312e21c69a8b030c0a9ddbfc7ff/910c4f714f5740d251863d5f3c427a429b062a4e40f80dbc431244085fb7b6a0.webp" alt="紺色の背景に青緑色のリング" width="30%">
  <img src="https://raw.githubusercontent.com/Kaelisth/Q-style-AI-generated-custom-icons-for-iOS/0a2369122dee5312e21c69a8b030c0a9ddbfc7ff/05fcf33642f2fc19079ed5b96e705b6b99e9a15d1c7fcd6d1c1bbfc89cc9a127.webp" alt="5E 対戦プラットフォーム" width="30%">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Kaelisth/Q-style-AI-generated-custom-icons-for-iOS/0a2369122dee5312e21c69a8b030c0a9ddbfc7ff/c15248c85a3e6084cd89a5b383fb5bf3f3d969a3cf6ef0512ca40bfb84721778.webp" alt="美団（配達員のヘアピン）" width="30%">
  <img src="https://raw.githubusercontent.com/Kaelisth/Q-style-AI-generated-custom-icons-for-iOS/0a2369122dee5312e21c69a8b030c0a9ddbfc7ff/99ca6d875d0f97528c66add1311965f148fd0b1e2a0e2c2f522a104acb299050.webp" alt="小黑盒（HeyBox）" width="30%">
  <img src="https://raw.githubusercontent.com/Kaelisth/Q-style-AI-generated-custom-icons-for-iOS/0a2369122dee5312e21c69a8b030c0a9ddbfc7ff/162ed3bbef5dbe51577ebe5231bac9d180218a04effe332c5e3be3259f084cfa.webp" alt="青い背景に白い「A」のヘアピン" width="30%">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Kaelisth/Q-style-AI-generated-custom-icons-for-iOS/0a2369122dee5312e21c69a8b030c0a9ddbfc7ff/66343896ddec8913aad5249b9891a90c73d860ccf1f8cbd4e825a47b67db4598.webp" alt="青紫の背景に、紫で縁取られた白いロケットのヘアピン" width="30%">
  <img src="https://raw.githubusercontent.com/Kaelisth/Q-style-AI-generated-custom-icons-for-iOS/0a2369122dee5312e21c69a8b030c0a9ddbfc7ff/1fe799360e80abafa9df9f1c9d1f896e0ea14b16c6abb6e9447dbfa47c9df3bc.webp" alt="QQ" width="30%">
  <img src="https://raw.githubusercontent.com/Kaelisth/Q-style-AI-generated-custom-icons-for-iOS/0a2369122dee5312e21c69a8b030c0a9ddbfc7ff/f0a227ce1bdaad14331f22bea4021d466021e24f60b2bcd89c926aed07263a9c.webp" alt="bilibili（ローズピンク）" width="30%">
</p>

## ファイル一覧

| ファイル | 内容 |
| --- | --- |
| [プロンプト.md](./プロンプト.md) | AI 画像生成用の指示を項目別にまとめたテンプレート。全文をコピーして使います。 |
| [01-原帖全文.md](../01-原帖全文.md) | 元の投稿に掲載された前書きとプロンプト全文。 |
| [LICENSE.md](../LICENSE.md) | 非商用ライセンス「PolyForm Noncommercial License 1.0.0」の本文。 |

## 推奨ツール

- **画像生成**には、2枚の参考画像を同時に読み込めて、長い指示にも忠実に従えるツールを選びます。中国語の原文を使う場合は、中国語の指示にも対応したものを選んでください。Gemini、ChatGPT（GPT Image）、即梦 AI などが使えます。
- **アイコンの設定**には、iOS 標準の「ショートカット」アプリを使います。生成した画像を、ホーム画面からアプリを開くためのアイコンに設定できます。

## 用意するもの

1. **アプリID（アプリ名）**　対象アプリの正式名称です。プロンプト冒頭の `アプリID：` 欄に入力します。
2. **画像1（アプリアイコン）**　対象アプリの高解像度のオリジナルアイコン（PNG または JPG）です。ブランドのメインカラー、アクセントカラー、ロゴの特徴を読み取るために使います。
3. **画像2（完成イメージの参考画像）**　構図や各部分の比率、絵柄の基準にする画像です。bilibili を擬人化したアイコンを使うと、実際に良い結果が得られました。  
   参考画像の元ファイルはこのリポジトリに含まれていないため、別途用意してください。シリーズ全体で同じ画像を画像2に指定すると、絵柄がそろいます。

## 使い方

1. [プロンプトのテンプレート](./プロンプト.md)を開き、全文をコピーします。
2. プロンプト冒頭の「入力情報」で、`アプリID：` の後に対象のアプリ名を入力します。
3. 画像生成ツールに、次の順序で参考画像をアップロードします。
   - **画像1**　対象アプリのオリジナルアイコン
   - **画像2**　完成イメージの参考画像
4. プロンプトを送信してアイコンを生成します。イメージと違う場合は、次の3点を見直して指示を調整してください。
   - **構図と絵柄（画像2が基準）**　左下から大きく顔をのぞかせ、右上には単色の余白を取ります。黒い輪郭線は使わず、広い面を単色で塗り分けます。
   - **ブランドの特徴（画像1とアプリIDが基準）**　ブランドカラーを瞳、髪に少しだけ入れるメッシュ、背景に取り入れます。ロゴの特徴は小さな髪飾りの意匠に生かします。
   - **共通のキャラクターデザイン**　白かそれに近い色のふわっとした髪にアホ毛を添え、明るい肌と淡いピンクの頬にします。鼻と口は描かず、顔立ちをシンプルにまとめます。
5. 気に入った画像を iPhone の「写真」に保存します。「ショートカット」で新規ショートカットを作成し、アプリを開くアクションに対象のアプリを指定します。「ホーム画面に追加」を選び、アイコンをタップして保存した画像を設定します。

## この README の多言語訳について

翻訳には AI を使用しているため、一部に誤訳が含まれることがあります。

## 原作者からの許諾

出典は[小黑盒（HeyBox）の投稿](https://api.xiaoheihe.cn/v3/bbs/app/api/web/share?h_camp=link&h_src=YXBwX3NoYXJl&link_id=0eb67292c5d2&new_post_share_style_v2=1)です。本プロジェクトは原作者から独占的な使用許諾を得ています。ライセンスで認められた範囲内で利用し、各条項を必ず守ってください。

## ライセンス

本プロジェクトは [PolyForm Noncommercial License 1.0.0](../LICENSE.md) の下で公開されています。個人の学習および非商用目的に限り利用できます。商用販売や有料配布には使用しないでください。
