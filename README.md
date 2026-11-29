**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 카파시의 방법론 — 한국어 데이터로 검증하다

안드레이 카파시가 공개한 무료 학습 저장소 7개(micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat)를
연구소가 GPU 없는 CPU에서 직접 돌리고, **네이버 영화 리뷰(NSMC) 20만 개**로 한국어에서는 무엇이 달라지는지 검증한 해설 페이지입니다.
인턴 시아·모아가 연구소 식구들(박사·조수 하루·초파리 연구원·주판봇) 앞에서 발표하고, 미공개 평가단이 점수를 매깁니다.

- 페이지: https://adminmrobo.github.io/karpathy_method_korean/
- 대상: AI를 처음 접하는 분 (코드·수식을 몰라도 읽을 수 있습니다)

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## 한국어 검증 — 다섯 가지 발견

| 단계 | 한국어로 한 일 | 결과 |
|---|---|---|
| 1 micrograd | 리뷰 긍정·부정 맞히기, 처음 보는 리뷰 1,000개로 채점 | 51.8% → 64.5% |
| 2 makemore | 4~12자 한 줄 평 27,412개로 새 한 줄 평 짓기 | 후보 1,791종 → 약 27개 |
| 3 minbpe | 한국어로 토크나이저 학습, 사전 크기 바꿔 보기 | 같은 21자가 53 / 11 / 6토큰 |
| 4 nanoGPT | 리뷰 111만 자로 GPT 학습 | 후보 2,140종 → 약 31개 |
| 7 nanochat | 리뷰 20만 개로 사전 32,768개 토크나이저 학습 | 5초 · 토큰당 2.45자 |

측정: 연구실 클라우드 작업 환경(CPU 2코어·메모리 8GB, PyTorch CPU 실행), 2026-11-19. 시간은 환경마다 다릅니다.

## 폴더

| 경로 | 내용 |
|---|---|
| `index.html` | 해설 페이지 (단일 파일, 지식 색인·꾸러미 포함) |
| `data/measurements.json` | 페이지의 모든 측정값과 조건 |
| `experiments/` | 측정에 쓴 스크립트 (각 저장소 폴더 안에서 실행) |
| `kg/` | 지식 색인 원본(`kg.json`·`refs.json`·`meta.json`)과 점검 보고 |
| `cover_manifest.json` | 표지 현황판 연결 파일 |
| `image_spec.md` | 표지·장면 그림 명세서 (16비트 RPG 픽셀아트) |

## 다시 돌려 보기

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## 출처와 라이선스

- 코드: [github.com/karpathy](https://github.com/karpathy) 각 저장소 (MIT)
- 한국어 데이터: 네이버 영화 리뷰 NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- 캐릭터 이름·설정·그림 © 안상선

글 · 안상선 ([소개](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · (주)M-Robo 대표

---

<a id="en"></a>

# Karpathy's Method — Verified on Korean Data

Seven free learning repositories released by Andrej Karpathy (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat)
A walkthrough where the lab ran the code on a CPU without a GPU and used **200,000 Naver Movie Reviews (NSMC)** to check what changes for Korean.
Interns Sia and Moa present in front of the lab staff (the Doctor, assistant Haru, the Fruit Fly Researcher, and AbaBot), and an anonymous review panel scores them.

- Page: https://adminmrobo.github.io/karpathy_method_korean/index.en.html
- Audience: people new to AI (you can read it without knowing code or formulas)

## Language

This series is available in the original Korean and in six translated editions.

- To choose: pick from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. If you enter through a translated address, it opens as is.
- Add `?lang=en` (and so on) to the end of the address to open it directly in that language.
- Language edition files are named in the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Korean verification — five findings

| Stage | What I did with Korean | Result |
|---|---|---|
| 1 micrograd | Classify Korean reviews as positive or negative, scored on 1,000 unseen reviews | 51.8% → 64.5% |
| 2 makemore | Write new one-line reviews using 27,412 reviews of 4 to 12 characters | 1,791 candidate characters → about 27 |
| 3 minbpe | Training a tokenizer on Korean and trying different vocabulary sizes | The same 21 characters: 53 / 11 / 6 tokens |
| 4 nanoGPT | Training GPT on 1.11 million characters of reviews | 2,140 candidate characters → about 31 |
| 7 nanochat | Train a 32,768-entry tokenizer on 200,000 reviews | 5 s · 2.45 chars per token |

Measured: lab cloud environment (2 CPU cores, 8 GB memory, PyTorch CPU run), 2026-11-19. Times vary by environment.

## Folder

| Path | Content |
|---|---|
| `index.html` | Explainer page (single file, including knowledge index and package) |
| `data/measurements.json` | All measured values and conditions on the page |
| `experiments/` | Scripts used for the measurements (run inside each repository folder) |
| `kg/` | Knowledge index source (`kg.json`·`refs.json`·`meta.json`) and check report |
| `cover_manifest.json` | Link file for the cover status board |
| `image_spec.md` | Figure specifications for the cover and scenes (16-bit RPG pixel art) |

## Run again

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Sources and license

- Code: [github.com/karpathy](https://github.com/karpathy) each repository (MIT)
- Korean data: NAVER movie reviews NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Character names, settings, and illustrations © Ahn Sangsun

Text · Ahn Sangsun ([About](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · CEO, M-Robo Inc.

---

<a id="zh"></a>

# 卡帕西的方法——用韩语数据验证

Seven free learning repositories released by Andrej Karpathy (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat),
run by the lab on CPU without a GPU, and checked with **200,000 Naver movie reviews (NSMC)** to see what changes in Korean — a commentary page.
Interns Sia and Moa present in front of the lab members (Dr., assistant Haru, the Fruit Fly Researcher, the Abacus Bot), and an undisclosed panel scores it.

- Page: https://adminmrobo.github.io/karpathy_method_korean/index.zh.html
- Audience: people new to AI (readable without knowing code or formulas)

## Language

This series can be viewed in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. The chosen language is remembered in the browser.
- Auto switch: on first visiting a Korean page, if the browser language is supported, it moves to that language edition. Opening a translated address opens it as is.
- Append `?lang=en` (and the like) to the address to open that language directly.
- Language edition files take the form `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Korean verification — five findings

| 阶段 | 用韩语做了什么 | 结果 |
|---|---|---|
| 1 micrograd | 判断评论是正面还是负面，用从未见过的1,000条评论评分 | 51.8% → 64.5% |
| 2 makemore | 用27,412条4~12个字的一句话短评写出新的一句话短评 | 候选1,791种 → 约27个 |
| 3 minbpe | 用韩语训练分词器，改变词表大小对比 | The same 21 characters are 53 / 11 / 6 tokens |
| 4 nanoGPT | 用 111万字的评论训练 GPT | 候选2,140种 → 约31个 |
| 7 nanochat | 用20万条评论训练32,768条词表的分词器 | 5 秒 · 每词元 2.45 字 |

Measured: lab cloud work environment (2 CPU cores, 8 GB memory, PyTorch CPU execution), 2026-11-19. Times vary by environment.

## Folder

| Path | 内容 |
|---|---|
| `index.html` | Commentary page (single file, including knowledge index and bundle) |
| `data/measurements.json` | All measured values and conditions on the page |
| `experiments/` | Scripts used for the measurements (run inside each repository folder) |
| `kg/` | Original knowledge index (`kg.json`·`refs.json`·`meta.json`) and check report |
| `cover_manifest.json` | Link file for the cover status board |
| `image_spec.md` | Cover and scene image specifications (16-bit RPG pixel art) |

## Run again

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Sources and license

- Code: [github.com/karpathy](https://github.com/karpathy) each repository (MIT)
- Korean data: Naver Movie Reviews NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Character names, settings, and illustrations © Ahn Sangsun

Text · Ahn Sangsun ([About](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · CEO, M-Robo Inc.

---

<a id="ja"></a>

# カパシーの方法論 — 韓国語データで検証する

アンドレイ・カパシーが公開した無料の学習リポジトリ7つ（micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat）を、
研究所が GPU のない CPU で直接動かし、**ネイバー映画レビュー（NSMC）20万件**で韓国語では何が違うのかを検証した解説ページです。
インターンのシア・モアが研究所の仲間（博士・助手ハル・ショウジョウバエ研究員・アバボット）の前で発表し、非公開の評価団が点数をつけます。

- ページ: https://adminmrobo.github.io/karpathy_method_korean/index.ja.html
- 対象: AIに初めて触れる方（コードや数式を知らなくても読めます）

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの 🌐 言語選択ボックスか、右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## 韓国語での検証 — 五つの発見

| 段階 | 韓国語でやったこと | 結果 |
|---|---|---|
| 1 micrograd | レビューの肯定・否定を当てる。初見のレビュー1,000件で採点 | 51.8% → 64.5% |
| 2 makemore | 4〜12字の一行評27,412件で新しい一行評を作る | 候補 1,791種 → 約27個 |
| 3 minbpe | 韓国語でトークナイザーを学習し、語彙サイズを変えてみる | 同じ21字が 53 / 11 / 6 トークン |
| 4 nanoGPT | レビュー111万字でGPTを学習 | 候補 2,140種 → 約31個 |
| 7 nanochat | レビュー20万件で語彙32,768のトークナイザーを学習 | 5秒 · トークンあたり 2.45字 |

測定: 研究室のクラウド作業環境（CPU 2コア・メモリ 8GB、PyTorch CPU 実行）、2026-11-19。時間は環境ごとに異なります。

## フォルダ

| パス | 内容 |
|---|---|
| `index.html` | 解説ページ（単一ファイル、知識索引・パッケージを含む） |
| `data/measurements.json` | ページのすべての測定値と条件 |
| `experiments/` | 測定に使ったスクリプト（各リポジトリのフォルダ内で実行） |
| `kg/` | 知識索引の原本（`kg.json`・`refs.json`・`meta.json`）と点検報告 |
| `cover_manifest.json` | 表紙の現況ボードへの接続ファイル |
| `image_spec.md` | 表紙・場面の絵の仕様書（16ビット RPG ドット絵） |

## もう一度動かしてみる

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## 出典とライセンス

- コード: [github.com/karpathy](https://github.com/karpathy) 各リポジトリ（MIT）
- 韓国語データ: ネイバー映画レビュー NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc)（CC0 1.0）
- キャラクター名・設定・絵 © アン・サンソン

文 · アン・サンソン（[紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)） · M-Robo株式会社 代表

---

<a id="uz"></a>

# Karpatining metodologiyasi — Koreys ma’lumotlarida sinab ko‘rish

Andrej Karpati ochiq qilgan bepul o‘quv omborlari 7 ta (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat)ni
laboratoriya GPU’siz CPU’da bevosita ishga tushirdi va **Naver kino sharhlari (NSMC) 200 ming ta** bilan koreys tilida nima o‘zgarishini tekshirgan tahlil sahifasi.
Stajyorlar Sia va Moa laboratoriya a’zolari (Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot) oldida taqdimot qiladi, nomaʼlum baholovchilar ball qo‘yadi.

- Sahifa: https://adminmrobo.github.io/karpathy_method_korean/index.uz.html
- Kimlar uchun: sun’iy intellektni birinchi marta o‘rganayotganlar (kod va formulalarni bilmasangiz ham o‘qiy olasiz)

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet tilidagi variantda ko‘rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxati yoki pastki o‘ng burchakdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreys sahifasiga birinchi marta kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi variantga o‘tiladi. Tarjima manziliga kirsangiz, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Koreys tilida tekshiruv — besh xulosa

| Bosqich | Koreys tilida nima qilindi | Natija |
|---|---|---|
| 1 micrograd | Kino sharhining ijobiy/salbiy ekanini topish, koʻrilmagan 1 000 sharh bilan baholash | 51.8% → 64.5% |
| 2 makemore | 4–12 belgili 27 412 ta bir qatorli sharh bilan yangi bir qatorli sharh yaratish | Nomzodlar 1 791 ta → taxminan 27 ta |
| 3 minbpe | Koreys tilida tokenizer o‘rgatish, lug‘at hajmini o‘zgartirib ko‘rish | Xuddi shu 21 belgi 53 / 11 / 6 token |
| 4 nanoGPT | 리뷰 111만 자로 GPT 학습 | Nomzodlar 2 140 ta → taxminan 31 ta |
| 7 nanochat | 200 ming sharh bilan 32 768 lugʻatli tokenizator oʻrgatish | 5 soniya · tokenga 2,45 belgi |

O‘lchov: laboratoriya bulut muhiti (CPU 2 yadro·RAM 8 GB, PyTorch CPU ishga tushirish), 2026-11-19. Vaqt muhitga qarab farq qiladi.

## Papka

| Yo‘l | Mazmun |
|---|---|
| `index.html` | Tahlil sahifasi (yagona fayl, bilimlar indeksi va to‘plam bilan) |
| `data/measurements.json` | Sahifadagi barcha o‘lchov qiymatlari va shartlari |
| `experiments/` | O‘lchovda ishlatilgan skriptlar (har bir ombor papkasida ishga tushiriladi) |
| `kg/` | Bilimlar indeksi asl nusxasi (`kg.json`·`refs.json`·`meta.json`) va tekshiruv hisoboti |
| `cover_manifest.json` | Muqova holati paneli bog‘lanish fayli |
| `image_spec.md` | Muqova va sahna rasm tavsifi (16-bit RPG piksel san’ati) |

## Qayta ko‘rib chiqish

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Manba va litsenziya

- Kod: [github.com/karpathy](https://github.com/karpathy) har bir ombor (MIT)
- Koreys ma’lumotlari: Naver kino sharhlari NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Qahramonlar nomi·sozlamasi·rasmlar © An Sangsun

Matn · An Sangsun ([tanishtiruv](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · M-Robo kompaniyasi rahbari

---

<a id="ru"></a>

# Каждый шаг Карпати — проверено на корейских данных

Семь бесплатных учебных репозиториев, которые открыл Андрей Карпати (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat),
этот разбор — проверка того, что меняется для корейского языка: лаборатория запускала их на CPU без GPU и использовала **200 000 отзывов о фильмах с Naver (NSMC)**.
Стажёрки Сия и Моа выступают перед сотрудниками лаборатории (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот), а оценку ставит закрытая группа экспертов.

- Страница: https://adminmrobo.github.io/karpathy_method_korean/index.ru.html
- Для кого: тех, кто впервые знакомится с ИИ (читать можно без знания кода и формул)

## Язык

Эта серия доступна на корейском оригинале и на 6 переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 языка или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница перейдёт на версию на этом языке. Если вы открыли адрес перевода, он откроется сразу.
- Добавьте в конец адреса `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Проверка на корейских данных — пять выводов

| Этап | Что сделано на корейском | Результат |
|---|---|---|
| 1 micrograd | Угадывание позитив/негатив по кинорецензиям, проверка на 1 000 незнакомых рецензий | 51.8% → 64.5% |
| 2 makemore | Придумать новые однострочные отзывы по 27 412 коротким отзывам (4–12 символов) | Выбор 1 791 вида символов → около 27 |
| 3 minbpe | Обучение токенизатора на корейском, опыт с размером словаря | Одна и та же фраза из 21 символа: 53 / 11 / 6 токенов |
| 4 nanoGPT | 리뷰 111만 자로 GPT 학습 | Выбор 2 140 видов символов → около 31 |
| 7 nanochat | Обучить токенизатор со словарём 32 768 на 200 тыс. отзывов | 5 с · 2,45 символа на токен |

Измерения: облачная среда лаборатории (CPU 2 ядра, 8 ГБ ОЗУ, PyTorch на CPU), 2026-11-19. Время зависит от среды.

## Папка

| Путь | Содержание |
|---|---|
| `index.html` | Страница разбора (один файл, с указателем знаний и пакетом) |
| `data/measurements.json` | Все измеренные значения страницы и условия измерений |
| `experiments/` | Скрипты измерений (запускаются из папки каждого репозитория) |
| `kg/` | Исходные файлы указателя знаний (`kg.json`·`refs.json`·`meta.json`) и отчёт проверки |
| `cover_manifest.json` | Связующий файл сводной таблицы обложки |
| `image_spec.md` | Описание обложки и иллюстраций сцен (пиксель-арт в стиле RPG 16-bit) |

## Повторить измерения

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Источники и лицензии

- Код: [github.com/karpathy](https://github.com/karpathy), репозитории (MIT)
- Корейские данные: отзывы о фильмах Naver NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Имена персонажей, сюжет и иллюстрации © Ан Сансун

Текст · Ан Сансун ([о себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · генеральный директор M-Robo

---

<a id="vi"></a>

# Phương pháp của Karpathy — kiểm chứng trên dữ liệu tiếng Hàn

Bảy kho học tập miễn phí mà Andrej Karpathy công khai (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat)
là trang giải thích do Viện nghiên cứu chạy trực tiếp trên CPU không có GPU, và kiểm chứng xem với tiếng Hàn thì điều gì thay đổi bằng **200 nghìn đánh giá phim của Naver (NSMC)**.
Thực tập sinh Sia và Moa trình bày trước mọi người trong viện (Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm, AbaBot), và hội đồng chấm bí mật sẽ cho điểm.

- Trang: https://adminmrobo.github.io/karpathy_method_korean/index.vi.html
- Đối tượng: người mới tiếp cận AI (đọc được cả khi không biết mã hay công thức)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở ô 🌐 ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu mở trang tiếng Hàn, nếu ngôn ngữ trình duyệt là một ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Mở bằng địa chỉ bản dịch thì giữ nguyên.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Kiểm chứng tiếng Hàn — năm phát hiện

| Bước | Việc đã làm với tiếng Hàn | Kết quả |
|---|---|---|
| 1 micrograd | Đoán đánh giá tích cực·tiêu cực của bình luận, chấm điểm trên 1.000 bình luận chưa từng thấy | 51.8% → 64.5% |
| 2 makemore | Viết bình luận mới từ 27.412 câu đánh giá 4~12 ký tự | Ứng viên 1.791 → khoảng 27 |
| 3 minbpe | Học bộ token tiếng Hàn, thử thay đổi kích thước từ điển | Cùng 21 ký tự cho 53 / 11 / 6 token |
| 4 nanoGPT | Huấn luyện GPT bằng 1.11 triệu chữ bình luận | Ứng viên 2.140 → khoảng 31 |
| 7 nanochat | Học bộ token với từ điển 32.768 từ trên 200 nghìn bình luận | 5 giây · 2,45 ký tự mỗi token |

Đo đạc: môi trường làm việc đám mây của phòng thí nghiệm (CPU 2 nhân·RAM 8GB, chạy PyTorch CPU), ngày 19-11-2026. Thời gian tùy môi trường.

## Thư mục

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang giải thích (một tệp, gồm chỉ mục tri thức·gói) |
| `data/measurements.json` | Tất cả giá trị đo và điều kiện trên trang |
| `experiments/` | Mã kịch bản đã dùng để đo (chạy trong thư mục từng kho) |
| `kg/` | Bản gốc chỉ mục tri thức (`kg.json`·`refs.json`·`meta.json`) và báo cáo kiểm tra |
| `cover_manifest.json` | Tệp liên kết bảng điều khiển bìa |
| `image_spec.md` | Bản đặc tả hình bìa·cảnh (pixel art RPG 16-bit) |

## Chạy lại để xem

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Nguồn và giấy phép

- Mã: [github.com/karpathy](https://github.com/karpathy) các kho (MIT)
- Dữ liệu tiếng Hàn: NSMC bình luận phim Naver — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Tên nhân vật·thiết lập·hình vẽ © Ahn Sangsun

Bài viết · Ahn Sangsun ([Giới thiệu](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · Giám đốc điều hành M-Robo

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Karpathy's Method — Verified on Korean Data

Seven free learning repositories released by Andrej Karpathy (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat)
A walkthrough where the lab ran the code on a CPU without a GPU and used **200,000 Naver Movie Reviews (NSMC)** to check what changes for Korean.
Interns Sia and Moa present in front of the lab staff (the Doctor, assistant Haru, the Fruit Fly Researcher, and AbaBot), and an anonymous review panel scores them.

- Page: https://adminmrobo.github.io/karpathy_method_korean/index.en.html
- Audience: people new to AI (you can read it without knowing code or formulas)

## Language

This series is available in the original Korean and in six translated editions.

- To choose: pick from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. If you enter through a translated address, it opens as is.
- Add `?lang=en` (and so on) to the end of the address to open it directly in that language.
- Language edition files are named in the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Korean verification — five findings

| Stage | What I did with Korean | Result |
|---|---|---|
| 1 micrograd | Classify Korean reviews as positive or negative, scored on 1,000 unseen reviews | 51.8% → 64.5% |
| 2 makemore | Write new one-line reviews using 27,412 reviews of 4 to 12 characters | 1,791 candidate characters → about 27 |
| 3 minbpe | Training a tokenizer on Korean and trying different vocabulary sizes | The same 21 characters: 53 / 11 / 6 tokens |
| 4 nanoGPT | Training GPT on 1.11 million characters of reviews | 2,140 candidate characters → about 31 |
| 7 nanochat | Train a 32,768-entry tokenizer on 200,000 reviews | 5 s · 2.45 chars per token |

Measured: lab cloud environment (2 CPU cores, 8 GB memory, PyTorch CPU run), 2026-11-19. Times vary by environment.

## Folder

| Path | Content |
|---|---|
| `index.html` | Explainer page (single file, including knowledge index and package) |
| `data/measurements.json` | All measured values and conditions on the page |
| `experiments/` | Scripts used for the measurements (run inside each repository folder) |
| `kg/` | Knowledge index source (`kg.json`·`refs.json`·`meta.json`) and check report |
| `cover_manifest.json` | Link file for the cover status board |
| `image_spec.md` | Figure specifications for the cover and scenes (16-bit RPG pixel art) |

## Run again

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Sources and license

- Code: [github.com/karpathy](https://github.com/karpathy) each repository (MIT)
- Korean data: NAVER movie reviews NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Character names, settings, and illustrations © Ahn Sangsun

Text · Ahn Sangsun ([About](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · CEO, M-Robo Inc.

---

<a id="en"></a>

# Karpathy's Method — Verified on Korean Data

Seven free learning repositories released by Andrej Karpathy (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat)
A walkthrough where the lab ran the code on a CPU without a GPU and used **200,000 Naver Movie Reviews (NSMC)** to check what changes for Korean.
Interns Sia and Moa present in front of the lab staff (the Doctor, assistant Haru, the Fruit Fly Researcher, and AbaBot), and an anonymous review panel scores them.

- Page: https://adminmrobo.github.io/karpathy_method_korean/index.en.html
- Audience: people new to AI (you can read it without knowing code or formulas)

## Language

This series is available in the original Korean and in six translated editions.

- To choose: pick from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. If you enter through a translated address, it opens as is.
- Add `?lang=en` (and so on) to the end of the address to open it directly in that language.
- Language edition files are named in the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Korean verification — five findings

| Stage | What I did with Korean | Result |
|---|---|---|
| 1 micrograd | Classify Korean reviews as positive or negative, scored on 1,000 unseen reviews | 51.8% → 64.5% |
| 2 makemore | Write new one-line reviews using 27,412 reviews of 4 to 12 characters | 1,791 candidate characters → about 27 |
| 3 minbpe | Training a tokenizer on Korean and trying different vocabulary sizes | The same 21 characters: 53 / 11 / 6 tokens |
| 4 nanoGPT | Training GPT on 1.11 million characters of reviews | 2,140 candidate characters → about 31 |
| 7 nanochat | Train a 32,768-entry tokenizer on 200,000 reviews | 5 s · 2.45 chars per token |

Measured: lab cloud environment (2 CPU cores, 8 GB memory, PyTorch CPU run), 2026-11-19. Times vary by environment.

## Folder

| Path | Content |
|---|---|
| `index.html` | Explainer page (single file, including knowledge index and package) |
| `data/measurements.json` | All measured values and conditions on the page |
| `experiments/` | Scripts used for the measurements (run inside each repository folder) |
| `kg/` | Knowledge index source (`kg.json`·`refs.json`·`meta.json`) and check report |
| `cover_manifest.json` | Link file for the cover status board |
| `image_spec.md` | Figure specifications for the cover and scenes (16-bit RPG pixel art) |

## Run again

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Sources and license

- Code: [github.com/karpathy](https://github.com/karpathy) each repository (MIT)
- Korean data: NAVER movie reviews NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Character names, settings, and illustrations © Ahn Sangsun

Text · Ahn Sangsun ([About](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · CEO, M-Robo Inc.

---

<a id="zh"></a>

# 卡帕西的方法——用韩语数据验证

Seven free learning repositories released by Andrej Karpathy (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat),
run by the lab on CPU without a GPU, and checked with **200,000 Naver movie reviews (NSMC)** to see what changes in Korean — a commentary page.
Interns Sia and Moa present in front of the lab members (Dr., assistant Haru, the Fruit Fly Researcher, the Abacus Bot), and an undisclosed panel scores it.

- Page: https://adminmrobo.github.io/karpathy_method_korean/index.zh.html
- Audience: people new to AI (readable without knowing code or formulas)

## Language

This series can be viewed in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. The chosen language is remembered in the browser.
- Auto switch: on first visiting a Korean page, if the browser language is supported, it moves to that language edition. Opening a translated address opens it as is.
- Append `?lang=en` (and the like) to the address to open that language directly.
- Language edition files take the form `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Korean verification — five findings

| 阶段 | 用韩语做了什么 | 结果 |
|---|---|---|
| 1 micrograd | 判断评论是正面还是负面，用从未见过的1,000条评论评分 | 51.8% → 64.5% |
| 2 makemore | 用27,412条4~12个字的一句话短评写出新的一句话短评 | 候选1,791种 → 约27个 |
| 3 minbpe | 用韩语训练分词器，改变词表大小对比 | The same 21 characters are 53 / 11 / 6 tokens |
| 4 nanoGPT | 用 111万字的评论训练 GPT | 候选2,140种 → 约31个 |
| 7 nanochat | 用20万条评论训练32,768条词表的分词器 | 5 秒 · 每词元 2.45 字 |

Measured: lab cloud work environment (2 CPU cores, 8 GB memory, PyTorch CPU execution), 2026-11-19. Times vary by environment.

## Folder

| Path | 内容 |
|---|---|
| `index.html` | Commentary page (single file, including knowledge index and bundle) |
| `data/measurements.json` | All measured values and conditions on the page |
| `experiments/` | Scripts used for the measurements (run inside each repository folder) |
| `kg/` | Original knowledge index (`kg.json`·`refs.json`·`meta.json`) and check report |
| `cover_manifest.json` | Link file for the cover status board |
| `image_spec.md` | Cover and scene image specifications (16-bit RPG pixel art) |

## Run again

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Sources and license

- Code: [github.com/karpathy](https://github.com/karpathy) each repository (MIT)
- Korean data: Naver Movie Reviews NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Character names, settings, and illustrations © Ahn Sangsun

Text · Ahn Sangsun ([About](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · CEO, M-Robo Inc.

---

<a id="ja"></a>

# カパシーの方法論 — 韓国語データで検証する

アンドレイ・カパシーが公開した無料の学習リポジトリ7つ（micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat）を、
研究所が GPU のない CPU で直接動かし、**ネイバー映画レビュー（NSMC）20万件**で韓国語では何が違うのかを検証した解説ページです。
インターンのシア・モアが研究所の仲間（博士・助手ハル・ショウジョウバエ研究員・アバボット）の前で発表し、非公開の評価団が点数をつけます。

- ページ: https://adminmrobo.github.io/karpathy_method_korean/index.ja.html
- 対象: AIに初めて触れる方（コードや数式を知らなくても読めます）

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの 🌐 言語選択ボックスか、右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## 韓国語での検証 — 五つの発見

| 段階 | 韓国語でやったこと | 結果 |
|---|---|---|
| 1 micrograd | レビューの肯定・否定を当てる。初見のレビュー1,000件で採点 | 51.8% → 64.5% |
| 2 makemore | 4〜12字の一行評27,412件で新しい一行評を作る | 候補 1,791種 → 約27個 |
| 3 minbpe | 韓国語でトークナイザーを学習し、語彙サイズを変えてみる | 同じ21字が 53 / 11 / 6 トークン |
| 4 nanoGPT | レビュー111万字でGPTを学習 | 候補 2,140種 → 約31個 |
| 7 nanochat | レビュー20万件で語彙32,768のトークナイザーを学習 | 5秒 · トークンあたり 2.45字 |

測定: 研究室のクラウド作業環境（CPU 2コア・メモリ 8GB、PyTorch CPU 実行）、2026-11-19。時間は環境ごとに異なります。

## フォルダ

| パス | 内容 |
|---|---|
| `index.html` | 解説ページ（単一ファイル、知識索引・パッケージを含む） |
| `data/measurements.json` | ページのすべての測定値と条件 |
| `experiments/` | 測定に使ったスクリプト（各リポジトリのフォルダ内で実行） |
| `kg/` | 知識索引の原本（`kg.json`・`refs.json`・`meta.json`）と点検報告 |
| `cover_manifest.json` | 表紙の現況ボードへの接続ファイル |
| `image_spec.md` | 表紙・場面の絵の仕様書（16ビット RPG ドット絵） |

## もう一度動かしてみる

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## 出典とライセンス

- コード: [github.com/karpathy](https://github.com/karpathy) 各リポジトリ（MIT）
- 韓国語データ: ネイバー映画レビュー NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc)（CC0 1.0）
- キャラクター名・設定・絵 © アン・サンソン

文 · アン・サンソン（[紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)） · M-Robo株式会社 代表

---

<a id="uz"></a>

# Karpatining metodologiyasi — Koreys ma’lumotlarida sinab ko‘rish

Andrej Karpati ochiq qilgan bepul o‘quv omborlari 7 ta (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat)ni
laboratoriya GPU’siz CPU’da bevosita ishga tushirdi va **Naver kino sharhlari (NSMC) 200 ming ta** bilan koreys tilida nima o‘zgarishini tekshirgan tahlil sahifasi.
Stajyorlar Sia va Moa laboratoriya a’zolari (Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot) oldida taqdimot qiladi, nomaʼlum baholovchilar ball qo‘yadi.

- Sahifa: https://adminmrobo.github.io/karpathy_method_korean/index.uz.html
- Kimlar uchun: sun’iy intellektni birinchi marta o‘rganayotganlar (kod va formulalarni bilmasangiz ham o‘qiy olasiz)

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet tilidagi variantda ko‘rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxati yoki pastki o‘ng burchakdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreys sahifasiga birinchi marta kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi variantga o‘tiladi. Tarjima manziliga kirsangiz, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Koreys tilida tekshiruv — besh xulosa

| Bosqich | Koreys tilida nima qilindi | Natija |
|---|---|---|
| 1 micrograd | Kino sharhining ijobiy/salbiy ekanini topish, koʻrilmagan 1 000 sharh bilan baholash | 51.8% → 64.5% |
| 2 makemore | 4–12 belgili 27 412 ta bir qatorli sharh bilan yangi bir qatorli sharh yaratish | Nomzodlar 1 791 ta → taxminan 27 ta |
| 3 minbpe | Koreys tilida tokenizer o‘rgatish, lug‘at hajmini o‘zgartirib ko‘rish | Xuddi shu 21 belgi 53 / 11 / 6 token |
| 4 nanoGPT | Training GPT on 1.11 million characters of reviews | Nomzodlar 2 140 ta → taxminan 31 ta |
| 7 nanochat | 200 ming sharh bilan 32 768 lugʻatli tokenizator oʻrgatish | 5 soniya · tokenga 2,45 belgi |

O‘lchov: laboratoriya bulut muhiti (CPU 2 yadro·RAM 8 GB, PyTorch CPU ishga tushirish), 2026-11-19. Vaqt muhitga qarab farq qiladi.

## Papka

| Yo‘l | Mazmun |
|---|---|
| `index.html` | Tahlil sahifasi (yagona fayl, bilimlar indeksi va to‘plam bilan) |
| `data/measurements.json` | Sahifadagi barcha o‘lchov qiymatlari va shartlari |
| `experiments/` | O‘lchovda ishlatilgan skriptlar (har bir ombor papkasida ishga tushiriladi) |
| `kg/` | Bilimlar indeksi asl nusxasi (`kg.json`·`refs.json`·`meta.json`) va tekshiruv hisoboti |
| `cover_manifest.json` | Muqova holati paneli bog‘lanish fayli |
| `image_spec.md` | Muqova va sahna rasm tavsifi (16-bit RPG piksel san’ati) |

## Qayta ko‘rib chiqish

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Manba va litsenziya

- Kod: [github.com/karpathy](https://github.com/karpathy) har bir ombor (MIT)
- Koreys ma’lumotlari: Naver kino sharhlari NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Qahramonlar nomi·sozlamasi·rasmlar © An Sangsun

Matn · An Sangsun ([tanishtiruv](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · M-Robo kompaniyasi rahbari

---

<a id="ru"></a>

# Каждый шаг Карпати — проверено на корейских данных

Семь бесплатных учебных репозиториев, которые открыл Андрей Карпати (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat),
этот разбор — проверка того, что меняется для корейского языка: лаборатория запускала их на CPU без GPU и использовала **200 000 отзывов о фильмах с Naver (NSMC)**.
Стажёрки Сия и Моа выступают перед сотрудниками лаборатории (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот), а оценку ставит закрытая группа экспертов.

- Страница: https://adminmrobo.github.io/karpathy_method_korean/index.ru.html
- Для кого: тех, кто впервые знакомится с ИИ (читать можно без знания кода и формул)

## Язык

Эта серия доступна на корейском оригинале и на 6 переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 языка или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница перейдёт на версию на этом языке. Если вы открыли адрес перевода, он откроется сразу.
- Добавьте в конец адреса `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Проверка на корейских данных — пять выводов

| Этап | Что сделано на корейском | Результат |
|---|---|---|
| 1 micrograd | Угадывание позитив/негатив по кинорецензиям, проверка на 1 000 незнакомых рецензий | 51.8% → 64.5% |
| 2 makemore | Придумать новые однострочные отзывы по 27 412 коротким отзывам (4–12 символов) | Выбор 1 791 вида символов → около 27 |
| 3 minbpe | Обучение токенизатора на корейском, опыт с размером словаря | Одна и та же фраза из 21 символа: 53 / 11 / 6 токенов |
| 4 nanoGPT | Training GPT on 1.11 million characters of reviews | Выбор 2 140 видов символов → около 31 |
| 7 nanochat | Обучить токенизатор со словарём 32 768 на 200 тыс. отзывов | 5 с · 2,45 символа на токен |

Измерения: облачная среда лаборатории (CPU 2 ядра, 8 ГБ ОЗУ, PyTorch на CPU), 2026-11-19. Время зависит от среды.

## Папка

| Путь | Содержание |
|---|---|
| `index.html` | Страница разбора (один файл, с указателем знаний и пакетом) |
| `data/measurements.json` | Все измеренные значения страницы и условия измерений |
| `experiments/` | Скрипты измерений (запускаются из папки каждого репозитория) |
| `kg/` | Исходные файлы указателя знаний (`kg.json`·`refs.json`·`meta.json`) и отчёт проверки |
| `cover_manifest.json` | Связующий файл сводной таблицы обложки |
| `image_spec.md` | Описание обложки и иллюстраций сцен (пиксель-арт в стиле RPG 16-bit) |

## Повторить измерения

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Источники и лицензии

- Код: [github.com/karpathy](https://github.com/karpathy), репозитории (MIT)
- Корейские данные: отзывы о фильмах Naver NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Имена персонажей, сюжет и иллюстрации © Ан Сансун

Текст · Ан Сансун ([о себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · генеральный директор M-Robo

---

<a id="vi"></a>

# Phương pháp của Karpathy — kiểm chứng trên dữ liệu tiếng Hàn

Bảy kho học tập miễn phí mà Andrej Karpathy công khai (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat)
là trang giải thích do Viện nghiên cứu chạy trực tiếp trên CPU không có GPU, và kiểm chứng xem với tiếng Hàn thì điều gì thay đổi bằng **200 nghìn đánh giá phim của Naver (NSMC)**.
Thực tập sinh Sia và Moa trình bày trước mọi người trong viện (Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm, AbaBot), và hội đồng chấm bí mật sẽ cho điểm.

- Trang: https://adminmrobo.github.io/karpathy_method_korean/index.vi.html
- Đối tượng: người mới tiếp cận AI (đọc được cả khi không biết mã hay công thức)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở ô 🌐 ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu mở trang tiếng Hàn, nếu ngôn ngữ trình duyệt là một ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Mở bằng địa chỉ bản dịch thì giữ nguyên.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Kiểm chứng tiếng Hàn — năm phát hiện

| Bước | Việc đã làm với tiếng Hàn | Kết quả |
|---|---|---|
| 1 micrograd | Đoán đánh giá tích cực·tiêu cực của bình luận, chấm điểm trên 1.000 bình luận chưa từng thấy | 51.8% → 64.5% |
| 2 makemore | Viết bình luận mới từ 27.412 câu đánh giá 4~12 ký tự | Ứng viên 1.791 → khoảng 27 |
| 3 minbpe | Học bộ token tiếng Hàn, thử thay đổi kích thước từ điển | Cùng 21 ký tự cho 53 / 11 / 6 token |
| 4 nanoGPT | Huấn luyện GPT bằng 1.11 triệu chữ bình luận | Ứng viên 2.140 → khoảng 31 |
| 7 nanochat | Học bộ token với từ điển 32.768 từ trên 200 nghìn bình luận | 5 giây · 2,45 ký tự mỗi token |

Đo đạc: môi trường làm việc đám mây của phòng thí nghiệm (CPU 2 nhân·RAM 8GB, chạy PyTorch CPU), ngày 19-11-2026. Thời gian tùy môi trường.

## Thư mục

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang giải thích (một tệp, gồm chỉ mục tri thức·gói) |
| `data/measurements.json` | Tất cả giá trị đo và điều kiện trên trang |
| `experiments/` | Mã kịch bản đã dùng để đo (chạy trong thư mục từng kho) |
| `kg/` | Bản gốc chỉ mục tri thức (`kg.json`·`refs.json`·`meta.json`) và báo cáo kiểm tra |
| `cover_manifest.json` | Tệp liên kết bảng điều khiển bìa |
| `image_spec.md` | Bản đặc tả hình bìa·cảnh (pixel art RPG 16-bit) |

## Chạy lại để xem

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Nguồn và giấy phép

- Mã: [github.com/karpathy](https://github.com/karpathy) các kho (MIT)
- Dữ liệu tiếng Hàn: NSMC bình luận phim Naver — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Tên nhân vật·thiết lập·hình vẽ © Ahn Sangsun

Bài viết · Ahn Sangsun ([Giới thiệu](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · Giám đốc điều hành M-Robo

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 卡帕西的方法——用韩语数据验证

Seven free learning repositories released by Andrej Karpathy (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat),
run by the lab on CPU without a GPU, and checked with **200,000 Naver movie reviews (NSMC)** to see what changes in Korean — a commentary page.
Interns Sia and Moa present in front of the lab members (Dr., assistant Haru, the Fruit Fly Researcher, the Abacus Bot), and an undisclosed panel scores it.

- Page: https://adminmrobo.github.io/karpathy_method_korean/index.zh.html
- Audience: people new to AI (readable without knowing code or formulas)

## Language

This series can be viewed in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. The chosen language is remembered in the browser.
- Auto switch: on first visiting a Korean page, if the browser language is supported, it moves to that language edition. Opening a translated address opens it as is.
- Append `?lang=en` (and the like) to the address to open that language directly.
- Language edition files take the form `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Korean verification — five findings

| 阶段 | 用韩语做了什么 | 结果 |
|---|---|---|
| 1 micrograd | 判断评论是正面还是负面，用从未见过的1,000条评论评分 | 51.8% → 64.5% |
| 2 makemore | 用27,412条4~12个字的一句话短评写出新的一句话短评 | 候选1,791种 → 约27个 |
| 3 minbpe | 用韩语训练分词器，改变词表大小对比 | The same 21 characters are 53 / 11 / 6 tokens |
| 4 nanoGPT | 用 111万字的评论训练 GPT | 候选2,140种 → 约31个 |
| 7 nanochat | 用20万条评论训练32,768条词表的分词器 | 5 秒 · 每词元 2.45 字 |

Measured: lab cloud work environment (2 CPU cores, 8 GB memory, PyTorch CPU execution), 2026-11-19. Times vary by environment.

## Folder

| Path | 内容 |
|---|---|
| `index.html` | Commentary page (single file, including knowledge index and bundle) |
| `data/measurements.json` | All measured values and conditions on the page |
| `experiments/` | Scripts used for the measurements (run inside each repository folder) |
| `kg/` | Original knowledge index (`kg.json`·`refs.json`·`meta.json`) and check report |
| `cover_manifest.json` | Link file for the cover status board |
| `image_spec.md` | Cover and scene image specifications (16-bit RPG pixel art) |

## Run again

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Sources and license

- Code: [github.com/karpathy](https://github.com/karpathy) each repository (MIT)
- Korean data: Naver Movie Reviews NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Character names, settings, and illustrations © Ahn Sangsun

Text · Ahn Sangsun ([About](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · CEO, M-Robo Inc.

---

<a id="en"></a>

# Karpathy's Method — Verified on Korean Data

Seven free learning repositories released by Andrej Karpathy (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat)
A walkthrough where the lab ran the code on a CPU without a GPU and used **200,000 Naver Movie Reviews (NSMC)** to check what changes for Korean.
Interns Sia and Moa present in front of the lab staff (the Doctor, assistant Haru, the Fruit Fly Researcher, and AbaBot), and an anonymous review panel scores them.

- Page: https://adminmrobo.github.io/karpathy_method_korean/index.en.html
- Audience: people new to AI (you can read it without knowing code or formulas)

## Language

This series is available in the original Korean and in six translated editions.

- To choose: pick from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. If you enter through a translated address, it opens as is.
- Add `?lang=en` (and so on) to the end of the address to open it directly in that language.
- Language edition files are named in the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Korean verification — five findings

| Stage | What I did with Korean | Result |
|---|---|---|
| 1 micrograd | Classify Korean reviews as positive or negative, scored on 1,000 unseen reviews | 51.8% → 64.5% |
| 2 makemore | Write new one-line reviews using 27,412 reviews of 4 to 12 characters | 1,791 candidate characters → about 27 |
| 3 minbpe | Training a tokenizer on Korean and trying different vocabulary sizes | The same 21 characters: 53 / 11 / 6 tokens |
| 4 nanoGPT | Training GPT on 1.11 million characters of reviews | 2,140 candidate characters → about 31 |
| 7 nanochat | Train a 32,768-entry tokenizer on 200,000 reviews | 5 s · 2.45 chars per token |

Measured: lab cloud environment (2 CPU cores, 8 GB memory, PyTorch CPU run), 2026-11-19. Times vary by environment.

## Folder

| Path | Content |
|---|---|
| `index.html` | Explainer page (single file, including knowledge index and package) |
| `data/measurements.json` | All measured values and conditions on the page |
| `experiments/` | Scripts used for the measurements (run inside each repository folder) |
| `kg/` | Knowledge index source (`kg.json`·`refs.json`·`meta.json`) and check report |
| `cover_manifest.json` | Link file for the cover status board |
| `image_spec.md` | Figure specifications for the cover and scenes (16-bit RPG pixel art) |

## Run again

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Sources and license

- Code: [github.com/karpathy](https://github.com/karpathy) each repository (MIT)
- Korean data: NAVER movie reviews NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Character names, settings, and illustrations © Ahn Sangsun

Text · Ahn Sangsun ([About](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · CEO, M-Robo Inc.

---

<a id="zh"></a>

# 卡帕西的方法——用韩语数据验证

Seven free learning repositories released by Andrej Karpathy (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat),
run by the lab on CPU without a GPU, and checked with **200,000 Naver movie reviews (NSMC)** to see what changes in Korean — a commentary page.
Interns Sia and Moa present in front of the lab members (Dr., assistant Haru, the Fruit Fly Researcher, the Abacus Bot), and an undisclosed panel scores it.

- Page: https://adminmrobo.github.io/karpathy_method_korean/index.zh.html
- Audience: people new to AI (readable without knowing code or formulas)

## Language

This series can be viewed in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. The chosen language is remembered in the browser.
- Auto switch: on first visiting a Korean page, if the browser language is supported, it moves to that language edition. Opening a translated address opens it as is.
- Append `?lang=en` (and the like) to the address to open that language directly.
- Language edition files take the form `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Korean verification — five findings

| 阶段 | 用韩语做了什么 | 结果 |
|---|---|---|
| 1 micrograd | 判断评论是正面还是负面，用从未见过的1,000条评论评分 | 51.8% → 64.5% |
| 2 makemore | 用27,412条4~12个字的一句话短评写出新的一句话短评 | 候选1,791种 → 约27个 |
| 3 minbpe | 用韩语训练分词器，改变词表大小对比 | The same 21 characters are 53 / 11 / 6 tokens |
| 4 nanoGPT | 用 111万字的评论训练 GPT | 候选2,140种 → 约31个 |
| 7 nanochat | 用20万条评论训练32,768条词表的分词器 | 5 秒 · 每词元 2.45 字 |

Measured: lab cloud work environment (2 CPU cores, 8 GB memory, PyTorch CPU execution), 2026-11-19. Times vary by environment.

## Folder

| Path | 内容 |
|---|---|
| `index.html` | Commentary page (single file, including knowledge index and bundle) |
| `data/measurements.json` | All measured values and conditions on the page |
| `experiments/` | Scripts used for the measurements (run inside each repository folder) |
| `kg/` | Original knowledge index (`kg.json`·`refs.json`·`meta.json`) and check report |
| `cover_manifest.json` | Link file for the cover status board |
| `image_spec.md` | Cover and scene image specifications (16-bit RPG pixel art) |

## Run again

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Sources and license

- Code: [github.com/karpathy](https://github.com/karpathy) each repository (MIT)
- Korean data: Naver Movie Reviews NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Character names, settings, and illustrations © Ahn Sangsun

Text · Ahn Sangsun ([About](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · CEO, M-Robo Inc.

---

<a id="ja"></a>

# カパシーの方法論 — 韓国語データで検証する

アンドレイ・カパシーが公開した無料の学習リポジトリ7つ（micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat）を、
研究所が GPU のない CPU で直接動かし、**ネイバー映画レビュー（NSMC）20万件**で韓国語では何が違うのかを検証した解説ページです。
インターンのシア・モアが研究所の仲間（博士・助手ハル・ショウジョウバエ研究員・アバボット）の前で発表し、非公開の評価団が点数をつけます。

- ページ: https://adminmrobo.github.io/karpathy_method_korean/index.ja.html
- 対象: AIに初めて触れる方（コードや数式を知らなくても読めます）

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの 🌐 言語選択ボックスか、右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## 韓国語での検証 — 五つの発見

| 段階 | 韓国語でやったこと | 結果 |
|---|---|---|
| 1 micrograd | レビューの肯定・否定を当てる。初見のレビュー1,000件で採点 | 51.8% → 64.5% |
| 2 makemore | 4〜12字の一行評27,412件で新しい一行評を作る | 候補 1,791種 → 約27個 |
| 3 minbpe | 韓国語でトークナイザーを学習し、語彙サイズを変えてみる | 同じ21字が 53 / 11 / 6 トークン |
| 4 nanoGPT | レビュー111万字でGPTを学習 | 候補 2,140種 → 約31個 |
| 7 nanochat | レビュー20万件で語彙32,768のトークナイザーを学習 | 5秒 · トークンあたり 2.45字 |

測定: 研究室のクラウド作業環境（CPU 2コア・メモリ 8GB、PyTorch CPU 実行）、2026-11-19。時間は環境ごとに異なります。

## フォルダ

| パス | 内容 |
|---|---|
| `index.html` | 解説ページ（単一ファイル、知識索引・パッケージを含む） |
| `data/measurements.json` | ページのすべての測定値と条件 |
| `experiments/` | 測定に使ったスクリプト（各リポジトリのフォルダ内で実行） |
| `kg/` | 知識索引の原本（`kg.json`・`refs.json`・`meta.json`）と点検報告 |
| `cover_manifest.json` | 表紙の現況ボードへの接続ファイル |
| `image_spec.md` | 表紙・場面の絵の仕様書（16ビット RPG ドット絵） |

## もう一度動かしてみる

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## 出典とライセンス

- コード: [github.com/karpathy](https://github.com/karpathy) 各リポジトリ（MIT）
- 韓国語データ: ネイバー映画レビュー NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc)（CC0 1.0）
- キャラクター名・設定・絵 © アン・サンソン

文 · アン・サンソン（[紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)） · M-Robo株式会社 代表

---

<a id="uz"></a>

# Karpatining metodologiyasi — Koreys ma’lumotlarida sinab ko‘rish

Andrej Karpati ochiq qilgan bepul o‘quv omborlari 7 ta (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat)ni
laboratoriya GPU’siz CPU’da bevosita ishga tushirdi va **Naver kino sharhlari (NSMC) 200 ming ta** bilan koreys tilida nima o‘zgarishini tekshirgan tahlil sahifasi.
Stajyorlar Sia va Moa laboratoriya a’zolari (Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot) oldida taqdimot qiladi, nomaʼlum baholovchilar ball qo‘yadi.

- Sahifa: https://adminmrobo.github.io/karpathy_method_korean/index.uz.html
- Kimlar uchun: sun’iy intellektni birinchi marta o‘rganayotganlar (kod va formulalarni bilmasangiz ham o‘qiy olasiz)

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet tilidagi variantda ko‘rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxati yoki pastki o‘ng burchakdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreys sahifasiga birinchi marta kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi variantga o‘tiladi. Tarjima manziliga kirsangiz, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Koreys tilida tekshiruv — besh xulosa

| Bosqich | Koreys tilida nima qilindi | Natija |
|---|---|---|
| 1 micrograd | Kino sharhining ijobiy/salbiy ekanini topish, koʻrilmagan 1 000 sharh bilan baholash | 51.8% → 64.5% |
| 2 makemore | 4–12 belgili 27 412 ta bir qatorli sharh bilan yangi bir qatorli sharh yaratish | Nomzodlar 1 791 ta → taxminan 27 ta |
| 3 minbpe | Koreys tilida tokenizer o‘rgatish, lug‘at hajmini o‘zgartirib ko‘rish | Xuddi shu 21 belgi 53 / 11 / 6 token |
| 4 nanoGPT | 用 111万字的评论训练 GPT | Nomzodlar 2 140 ta → taxminan 31 ta |
| 7 nanochat | 200 ming sharh bilan 32 768 lugʻatli tokenizator oʻrgatish | 5 soniya · tokenga 2,45 belgi |

O‘lchov: laboratoriya bulut muhiti (CPU 2 yadro·RAM 8 GB, PyTorch CPU ishga tushirish), 2026-11-19. Vaqt muhitga qarab farq qiladi.

## Papka

| Yo‘l | Mazmun |
|---|---|
| `index.html` | Tahlil sahifasi (yagona fayl, bilimlar indeksi va to‘plam bilan) |
| `data/measurements.json` | Sahifadagi barcha o‘lchov qiymatlari va shartlari |
| `experiments/` | O‘lchovda ishlatilgan skriptlar (har bir ombor papkasida ishga tushiriladi) |
| `kg/` | Bilimlar indeksi asl nusxasi (`kg.json`·`refs.json`·`meta.json`) va tekshiruv hisoboti |
| `cover_manifest.json` | Muqova holati paneli bog‘lanish fayli |
| `image_spec.md` | Muqova va sahna rasm tavsifi (16-bit RPG piksel san’ati) |

## Qayta ko‘rib chiqish

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Manba va litsenziya

- Kod: [github.com/karpathy](https://github.com/karpathy) har bir ombor (MIT)
- Koreys ma’lumotlari: Naver kino sharhlari NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Qahramonlar nomi·sozlamasi·rasmlar © An Sangsun

Matn · An Sangsun ([tanishtiruv](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · M-Robo kompaniyasi rahbari

---

<a id="ru"></a>

# Каждый шаг Карпати — проверено на корейских данных

Семь бесплатных учебных репозиториев, которые открыл Андрей Карпати (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat),
этот разбор — проверка того, что меняется для корейского языка: лаборатория запускала их на CPU без GPU и использовала **200 000 отзывов о фильмах с Naver (NSMC)**.
Стажёрки Сия и Моа выступают перед сотрудниками лаборатории (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот), а оценку ставит закрытая группа экспертов.

- Страница: https://adminmrobo.github.io/karpathy_method_korean/index.ru.html
- Для кого: тех, кто впервые знакомится с ИИ (читать можно без знания кода и формул)

## Язык

Эта серия доступна на корейском оригинале и на 6 переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 языка или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница перейдёт на версию на этом языке. Если вы открыли адрес перевода, он откроется сразу.
- Добавьте в конец адреса `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Проверка на корейских данных — пять выводов

| Этап | Что сделано на корейском | Результат |
|---|---|---|
| 1 micrograd | Угадывание позитив/негатив по кинорецензиям, проверка на 1 000 незнакомых рецензий | 51.8% → 64.5% |
| 2 makemore | Придумать новые однострочные отзывы по 27 412 коротким отзывам (4–12 символов) | Выбор 1 791 вида символов → около 27 |
| 3 minbpe | Обучение токенизатора на корейском, опыт с размером словаря | Одна и та же фраза из 21 символа: 53 / 11 / 6 токенов |
| 4 nanoGPT | 用 111万字的评论训练 GPT | Выбор 2 140 видов символов → около 31 |
| 7 nanochat | Обучить токенизатор со словарём 32 768 на 200 тыс. отзывов | 5 с · 2,45 символа на токен |

Измерения: облачная среда лаборатории (CPU 2 ядра, 8 ГБ ОЗУ, PyTorch на CPU), 2026-11-19. Время зависит от среды.

## Папка

| Путь | Содержание |
|---|---|
| `index.html` | Страница разбора (один файл, с указателем знаний и пакетом) |
| `data/measurements.json` | Все измеренные значения страницы и условия измерений |
| `experiments/` | Скрипты измерений (запускаются из папки каждого репозитория) |
| `kg/` | Исходные файлы указателя знаний (`kg.json`·`refs.json`·`meta.json`) и отчёт проверки |
| `cover_manifest.json` | Связующий файл сводной таблицы обложки |
| `image_spec.md` | Описание обложки и иллюстраций сцен (пиксель-арт в стиле RPG 16-bit) |

## Повторить измерения

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Источники и лицензии

- Код: [github.com/karpathy](https://github.com/karpathy), репозитории (MIT)
- Корейские данные: отзывы о фильмах Naver NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Имена персонажей, сюжет и иллюстрации © Ан Сансун

Текст · Ан Сансун ([о себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · генеральный директор M-Robo

---

<a id="vi"></a>

# Phương pháp của Karpathy — kiểm chứng trên dữ liệu tiếng Hàn

Bảy kho học tập miễn phí mà Andrej Karpathy công khai (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat)
là trang giải thích do Viện nghiên cứu chạy trực tiếp trên CPU không có GPU, và kiểm chứng xem với tiếng Hàn thì điều gì thay đổi bằng **200 nghìn đánh giá phim của Naver (NSMC)**.
Thực tập sinh Sia và Moa trình bày trước mọi người trong viện (Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm, AbaBot), và hội đồng chấm bí mật sẽ cho điểm.

- Trang: https://adminmrobo.github.io/karpathy_method_korean/index.vi.html
- Đối tượng: người mới tiếp cận AI (đọc được cả khi không biết mã hay công thức)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở ô 🌐 ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu mở trang tiếng Hàn, nếu ngôn ngữ trình duyệt là một ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Mở bằng địa chỉ bản dịch thì giữ nguyên.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Kiểm chứng tiếng Hàn — năm phát hiện

| Bước | Việc đã làm với tiếng Hàn | Kết quả |
|---|---|---|
| 1 micrograd | Đoán đánh giá tích cực·tiêu cực của bình luận, chấm điểm trên 1.000 bình luận chưa từng thấy | 51.8% → 64.5% |
| 2 makemore | Viết bình luận mới từ 27.412 câu đánh giá 4~12 ký tự | Ứng viên 1.791 → khoảng 27 |
| 3 minbpe | Học bộ token tiếng Hàn, thử thay đổi kích thước từ điển | Cùng 21 ký tự cho 53 / 11 / 6 token |
| 4 nanoGPT | Huấn luyện GPT bằng 1.11 triệu chữ bình luận | Ứng viên 2.140 → khoảng 31 |
| 7 nanochat | Học bộ token với từ điển 32.768 từ trên 200 nghìn bình luận | 5 giây · 2,45 ký tự mỗi token |

Đo đạc: môi trường làm việc đám mây của phòng thí nghiệm (CPU 2 nhân·RAM 8GB, chạy PyTorch CPU), ngày 19-11-2026. Thời gian tùy môi trường.

## Thư mục

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang giải thích (một tệp, gồm chỉ mục tri thức·gói) |
| `data/measurements.json` | Tất cả giá trị đo và điều kiện trên trang |
| `experiments/` | Mã kịch bản đã dùng để đo (chạy trong thư mục từng kho) |
| `kg/` | Bản gốc chỉ mục tri thức (`kg.json`·`refs.json`·`meta.json`) và báo cáo kiểm tra |
| `cover_manifest.json` | Tệp liên kết bảng điều khiển bìa |
| `image_spec.md` | Bản đặc tả hình bìa·cảnh (pixel art RPG 16-bit) |

## Chạy lại để xem

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Nguồn và giấy phép

- Mã: [github.com/karpathy](https://github.com/karpathy) các kho (MIT)
- Dữ liệu tiếng Hàn: NSMC bình luận phim Naver — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Tên nhân vật·thiết lập·hình vẽ © Ahn Sangsun

Bài viết · Ahn Sangsun ([Giới thiệu](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · Giám đốc điều hành M-Robo

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# カパシーの方法論 — 韓国語データで検証する

アンドレイ・カパシーが公開した無料の学習リポジトリ7つ（micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat）を、
研究所が GPU のない CPU で直接動かし、**ネイバー映画レビュー（NSMC）20万件**で韓国語では何が違うのかを検証した解説ページです。
インターンのシア・モアが研究所の仲間（博士・助手ハル・ショウジョウバエ研究員・アバボット）の前で発表し、非公開の評価団が点数をつけます。

- ページ: https://adminmrobo.github.io/karpathy_method_korean/index.ja.html
- 対象: AIに初めて触れる方（コードや数式を知らなくても読めます）

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの 🌐 言語選択ボックスか、右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## 韓国語での検証 — 五つの発見

| 段階 | 韓国語でやったこと | 結果 |
|---|---|---|
| 1 micrograd | レビューの肯定・否定を当てる。初見のレビュー1,000件で採点 | 51.8% → 64.5% |
| 2 makemore | 4〜12字の一行評27,412件で新しい一行評を作る | 候補 1,791種 → 約27個 |
| 3 minbpe | 韓国語でトークナイザーを学習し、語彙サイズを変えてみる | 同じ21字が 53 / 11 / 6 トークン |
| 4 nanoGPT | レビュー111万字でGPTを学習 | 候補 2,140種 → 約31個 |
| 7 nanochat | レビュー20万件で語彙32,768のトークナイザーを学習 | 5秒 · トークンあたり 2.45字 |

測定: 研究室のクラウド作業環境（CPU 2コア・メモリ 8GB、PyTorch CPU 実行）、2026-11-19。時間は環境ごとに異なります。

## フォルダ

| パス | 内容 |
|---|---|
| `index.html` | 解説ページ（単一ファイル、知識索引・パッケージを含む） |
| `data/measurements.json` | ページのすべての測定値と条件 |
| `experiments/` | 測定に使ったスクリプト（各リポジトリのフォルダ内で実行） |
| `kg/` | 知識索引の原本（`kg.json`・`refs.json`・`meta.json`）と点検報告 |
| `cover_manifest.json` | 表紙の現況ボードへの接続ファイル |
| `image_spec.md` | 表紙・場面の絵の仕様書（16ビット RPG ドット絵） |

## もう一度動かしてみる

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## 出典とライセンス

- コード: [github.com/karpathy](https://github.com/karpathy) 各リポジトリ（MIT）
- 韓国語データ: ネイバー映画レビュー NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc)（CC0 1.0）
- キャラクター名・設定・絵 © アン・サンソン

文 · アン・サンソン（[紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)） · M-Robo株式会社 代表

---

<a id="en"></a>

# Karpathy's Method — Verified on Korean Data

Seven free learning repositories released by Andrej Karpathy (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat)
A walkthrough where the lab ran the code on a CPU without a GPU and used **200,000 Naver Movie Reviews (NSMC)** to check what changes for Korean.
Interns Sia and Moa present in front of the lab staff (the Doctor, assistant Haru, the Fruit Fly Researcher, and AbaBot), and an anonymous review panel scores them.

- Page: https://adminmrobo.github.io/karpathy_method_korean/index.en.html
- Audience: people new to AI (you can read it without knowing code or formulas)

## Language

This series is available in the original Korean and in six translated editions.

- To choose: pick from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. If you enter through a translated address, it opens as is.
- Add `?lang=en` (and so on) to the end of the address to open it directly in that language.
- Language edition files are named in the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Korean verification — five findings

| Stage | What I did with Korean | Result |
|---|---|---|
| 1 micrograd | Classify Korean reviews as positive or negative, scored on 1,000 unseen reviews | 51.8% → 64.5% |
| 2 makemore | Write new one-line reviews using 27,412 reviews of 4 to 12 characters | 1,791 candidate characters → about 27 |
| 3 minbpe | Training a tokenizer on Korean and trying different vocabulary sizes | The same 21 characters: 53 / 11 / 6 tokens |
| 4 nanoGPT | Training GPT on 1.11 million characters of reviews | 2,140 candidate characters → about 31 |
| 7 nanochat | Train a 32,768-entry tokenizer on 200,000 reviews | 5 s · 2.45 chars per token |

Measured: lab cloud environment (2 CPU cores, 8 GB memory, PyTorch CPU run), 2026-11-19. Times vary by environment.

## Folder

| Path | Content |
|---|---|
| `index.html` | Explainer page (single file, including knowledge index and package) |
| `data/measurements.json` | All measured values and conditions on the page |
| `experiments/` | Scripts used for the measurements (run inside each repository folder) |
| `kg/` | Knowledge index source (`kg.json`·`refs.json`·`meta.json`) and check report |
| `cover_manifest.json` | Link file for the cover status board |
| `image_spec.md` | Figure specifications for the cover and scenes (16-bit RPG pixel art) |

## Run again

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Sources and license

- Code: [github.com/karpathy](https://github.com/karpathy) each repository (MIT)
- Korean data: NAVER movie reviews NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Character names, settings, and illustrations © Ahn Sangsun

Text · Ahn Sangsun ([About](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · CEO, M-Robo Inc.

---

<a id="zh"></a>

# 卡帕西的方法——用韩语数据验证

Seven free learning repositories released by Andrej Karpathy (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat),
run by the lab on CPU without a GPU, and checked with **200,000 Naver movie reviews (NSMC)** to see what changes in Korean — a commentary page.
Interns Sia and Moa present in front of the lab members (Dr., assistant Haru, the Fruit Fly Researcher, the Abacus Bot), and an undisclosed panel scores it.

- Page: https://adminmrobo.github.io/karpathy_method_korean/index.zh.html
- Audience: people new to AI (readable without knowing code or formulas)

## Language

This series can be viewed in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. The chosen language is remembered in the browser.
- Auto switch: on first visiting a Korean page, if the browser language is supported, it moves to that language edition. Opening a translated address opens it as is.
- Append `?lang=en` (and the like) to the address to open that language directly.
- Language edition files take the form `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Korean verification — five findings

| 阶段 | 用韩语做了什么 | 结果 |
|---|---|---|
| 1 micrograd | 判断评论是正面还是负面，用从未见过的1,000条评论评分 | 51.8% → 64.5% |
| 2 makemore | 用27,412条4~12个字的一句话短评写出新的一句话短评 | 候选1,791种 → 约27个 |
| 3 minbpe | 用韩语训练分词器，改变词表大小对比 | The same 21 characters are 53 / 11 / 6 tokens |
| 4 nanoGPT | 用 111万字的评论训练 GPT | 候选2,140种 → 约31个 |
| 7 nanochat | 用20万条评论训练32,768条词表的分词器 | 5 秒 · 每词元 2.45 字 |

Measured: lab cloud work environment (2 CPU cores, 8 GB memory, PyTorch CPU execution), 2026-11-19. Times vary by environment.

## Folder

| Path | 内容 |
|---|---|
| `index.html` | Commentary page (single file, including knowledge index and bundle) |
| `data/measurements.json` | All measured values and conditions on the page |
| `experiments/` | Scripts used for the measurements (run inside each repository folder) |
| `kg/` | Original knowledge index (`kg.json`·`refs.json`·`meta.json`) and check report |
| `cover_manifest.json` | Link file for the cover status board |
| `image_spec.md` | Cover and scene image specifications (16-bit RPG pixel art) |

## Run again

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Sources and license

- Code: [github.com/karpathy](https://github.com/karpathy) each repository (MIT)
- Korean data: Naver Movie Reviews NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Character names, settings, and illustrations © Ahn Sangsun

Text · Ahn Sangsun ([About](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · CEO, M-Robo Inc.

---

<a id="ja"></a>

# カパシーの方法論 — 韓国語データで検証する

アンドレイ・カパシーが公開した無料の学習リポジトリ7つ（micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat）を、
研究所が GPU のない CPU で直接動かし、**ネイバー映画レビュー（NSMC）20万件**で韓国語では何が違うのかを検証した解説ページです。
インターンのシア・モアが研究所の仲間（博士・助手ハル・ショウジョウバエ研究員・アバボット）の前で発表し、非公開の評価団が点数をつけます。

- ページ: https://adminmrobo.github.io/karpathy_method_korean/index.ja.html
- 対象: AIに初めて触れる方（コードや数式を知らなくても読めます）

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの 🌐 言語選択ボックスか、右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## 韓国語での検証 — 五つの発見

| 段階 | 韓国語でやったこと | 結果 |
|---|---|---|
| 1 micrograd | レビューの肯定・否定を当てる。初見のレビュー1,000件で採点 | 51.8% → 64.5% |
| 2 makemore | 4〜12字の一行評27,412件で新しい一行評を作る | 候補 1,791種 → 約27個 |
| 3 minbpe | 韓国語でトークナイザーを学習し、語彙サイズを変えてみる | 同じ21字が 53 / 11 / 6 トークン |
| 4 nanoGPT | レビュー111万字でGPTを学習 | 候補 2,140種 → 約31個 |
| 7 nanochat | レビュー20万件で語彙32,768のトークナイザーを学習 | 5秒 · トークンあたり 2.45字 |

測定: 研究室のクラウド作業環境（CPU 2コア・メモリ 8GB、PyTorch CPU 実行）、2026-11-19。時間は環境ごとに異なります。

## フォルダ

| パス | 内容 |
|---|---|
| `index.html` | 解説ページ（単一ファイル、知識索引・パッケージを含む） |
| `data/measurements.json` | ページのすべての測定値と条件 |
| `experiments/` | 測定に使ったスクリプト（各リポジトリのフォルダ内で実行） |
| `kg/` | 知識索引の原本（`kg.json`・`refs.json`・`meta.json`）と点検報告 |
| `cover_manifest.json` | 表紙の現況ボードへの接続ファイル |
| `image_spec.md` | 表紙・場面の絵の仕様書（16ビット RPG ドット絵） |

## もう一度動かしてみる

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## 出典とライセンス

- コード: [github.com/karpathy](https://github.com/karpathy) 各リポジトリ（MIT）
- 韓国語データ: ネイバー映画レビュー NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc)（CC0 1.0）
- キャラクター名・設定・絵 © アン・サンソン

文 · アン・サンソン（[紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)） · M-Robo株式会社 代表

---

<a id="uz"></a>

# Karpatining metodologiyasi — Koreys ma’lumotlarida sinab ko‘rish

Andrej Karpati ochiq qilgan bepul o‘quv omborlari 7 ta (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat)ni
laboratoriya GPU’siz CPU’da bevosita ishga tushirdi va **Naver kino sharhlari (NSMC) 200 ming ta** bilan koreys tilida nima o‘zgarishini tekshirgan tahlil sahifasi.
Stajyorlar Sia va Moa laboratoriya a’zolari (Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot) oldida taqdimot qiladi, nomaʼlum baholovchilar ball qo‘yadi.

- Sahifa: https://adminmrobo.github.io/karpathy_method_korean/index.uz.html
- Kimlar uchun: sun’iy intellektni birinchi marta o‘rganayotganlar (kod va formulalarni bilmasangiz ham o‘qiy olasiz)

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet tilidagi variantda ko‘rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxati yoki pastki o‘ng burchakdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreys sahifasiga birinchi marta kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi variantga o‘tiladi. Tarjima manziliga kirsangiz, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Koreys tilida tekshiruv — besh xulosa

| Bosqich | Koreys tilida nima qilindi | Natija |
|---|---|---|
| 1 micrograd | Kino sharhining ijobiy/salbiy ekanini topish, koʻrilmagan 1 000 sharh bilan baholash | 51.8% → 64.5% |
| 2 makemore | 4–12 belgili 27 412 ta bir qatorli sharh bilan yangi bir qatorli sharh yaratish | Nomzodlar 1 791 ta → taxminan 27 ta |
| 3 minbpe | Koreys tilida tokenizer o‘rgatish, lug‘at hajmini o‘zgartirib ko‘rish | Xuddi shu 21 belgi 53 / 11 / 6 token |
| 4 nanoGPT | レビュー111万字でGPTを学習 | Nomzodlar 2 140 ta → taxminan 31 ta |
| 7 nanochat | 200 ming sharh bilan 32 768 lugʻatli tokenizator oʻrgatish | 5 soniya · tokenga 2,45 belgi |

O‘lchov: laboratoriya bulut muhiti (CPU 2 yadro·RAM 8 GB, PyTorch CPU ishga tushirish), 2026-11-19. Vaqt muhitga qarab farq qiladi.

## Papka

| Yo‘l | Mazmun |
|---|---|
| `index.html` | Tahlil sahifasi (yagona fayl, bilimlar indeksi va to‘plam bilan) |
| `data/measurements.json` | Sahifadagi barcha o‘lchov qiymatlari va shartlari |
| `experiments/` | O‘lchovda ishlatilgan skriptlar (har bir ombor papkasida ishga tushiriladi) |
| `kg/` | Bilimlar indeksi asl nusxasi (`kg.json`·`refs.json`·`meta.json`) va tekshiruv hisoboti |
| `cover_manifest.json` | Muqova holati paneli bog‘lanish fayli |
| `image_spec.md` | Muqova va sahna rasm tavsifi (16-bit RPG piksel san’ati) |

## Qayta ko‘rib chiqish

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Manba va litsenziya

- Kod: [github.com/karpathy](https://github.com/karpathy) har bir ombor (MIT)
- Koreys ma’lumotlari: Naver kino sharhlari NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Qahramonlar nomi·sozlamasi·rasmlar © An Sangsun

Matn · An Sangsun ([tanishtiruv](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · M-Robo kompaniyasi rahbari

---

<a id="ru"></a>

# Каждый шаг Карпати — проверено на корейских данных

Семь бесплатных учебных репозиториев, которые открыл Андрей Карпати (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat),
этот разбор — проверка того, что меняется для корейского языка: лаборатория запускала их на CPU без GPU и использовала **200 000 отзывов о фильмах с Naver (NSMC)**.
Стажёрки Сия и Моа выступают перед сотрудниками лаборатории (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот), а оценку ставит закрытая группа экспертов.

- Страница: https://adminmrobo.github.io/karpathy_method_korean/index.ru.html
- Для кого: тех, кто впервые знакомится с ИИ (читать можно без знания кода и формул)

## Язык

Эта серия доступна на корейском оригинале и на 6 переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 языка или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница перейдёт на версию на этом языке. Если вы открыли адрес перевода, он откроется сразу.
- Добавьте в конец адреса `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Проверка на корейских данных — пять выводов

| Этап | Что сделано на корейском | Результат |
|---|---|---|
| 1 micrograd | Угадывание позитив/негатив по кинорецензиям, проверка на 1 000 незнакомых рецензий | 51.8% → 64.5% |
| 2 makemore | Придумать новые однострочные отзывы по 27 412 коротким отзывам (4–12 символов) | Выбор 1 791 вида символов → около 27 |
| 3 minbpe | Обучение токенизатора на корейском, опыт с размером словаря | Одна и та же фраза из 21 символа: 53 / 11 / 6 токенов |
| 4 nanoGPT | レビュー111万字でGPTを学習 | Выбор 2 140 видов символов → около 31 |
| 7 nanochat | Обучить токенизатор со словарём 32 768 на 200 тыс. отзывов | 5 с · 2,45 символа на токен |

Измерения: облачная среда лаборатории (CPU 2 ядра, 8 ГБ ОЗУ, PyTorch на CPU), 2026-11-19. Время зависит от среды.

## Папка

| Путь | Содержание |
|---|---|
| `index.html` | Страница разбора (один файл, с указателем знаний и пакетом) |
| `data/measurements.json` | Все измеренные значения страницы и условия измерений |
| `experiments/` | Скрипты измерений (запускаются из папки каждого репозитория) |
| `kg/` | Исходные файлы указателя знаний (`kg.json`·`refs.json`·`meta.json`) и отчёт проверки |
| `cover_manifest.json` | Связующий файл сводной таблицы обложки |
| `image_spec.md` | Описание обложки и иллюстраций сцен (пиксель-арт в стиле RPG 16-bit) |

## Повторить измерения

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Источники и лицензии

- Код: [github.com/karpathy](https://github.com/karpathy), репозитории (MIT)
- Корейские данные: отзывы о фильмах Naver NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Имена персонажей, сюжет и иллюстрации © Ан Сансун

Текст · Ан Сансун ([о себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · генеральный директор M-Robo

---

<a id="vi"></a>

# Phương pháp của Karpathy — kiểm chứng trên dữ liệu tiếng Hàn

Bảy kho học tập miễn phí mà Andrej Karpathy công khai (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat)
là trang giải thích do Viện nghiên cứu chạy trực tiếp trên CPU không có GPU, và kiểm chứng xem với tiếng Hàn thì điều gì thay đổi bằng **200 nghìn đánh giá phim của Naver (NSMC)**.
Thực tập sinh Sia và Moa trình bày trước mọi người trong viện (Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm, AbaBot), và hội đồng chấm bí mật sẽ cho điểm.

- Trang: https://adminmrobo.github.io/karpathy_method_korean/index.vi.html
- Đối tượng: người mới tiếp cận AI (đọc được cả khi không biết mã hay công thức)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở ô 🌐 ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu mở trang tiếng Hàn, nếu ngôn ngữ trình duyệt là một ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Mở bằng địa chỉ bản dịch thì giữ nguyên.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Kiểm chứng tiếng Hàn — năm phát hiện

| Bước | Việc đã làm với tiếng Hàn | Kết quả |
|---|---|---|
| 1 micrograd | Đoán đánh giá tích cực·tiêu cực của bình luận, chấm điểm trên 1.000 bình luận chưa từng thấy | 51.8% → 64.5% |
| 2 makemore | Viết bình luận mới từ 27.412 câu đánh giá 4~12 ký tự | Ứng viên 1.791 → khoảng 27 |
| 3 minbpe | Học bộ token tiếng Hàn, thử thay đổi kích thước từ điển | Cùng 21 ký tự cho 53 / 11 / 6 token |
| 4 nanoGPT | Huấn luyện GPT bằng 1.11 triệu chữ bình luận | Ứng viên 2.140 → khoảng 31 |
| 7 nanochat | Học bộ token với từ điển 32.768 từ trên 200 nghìn bình luận | 5 giây · 2,45 ký tự mỗi token |

Đo đạc: môi trường làm việc đám mây của phòng thí nghiệm (CPU 2 nhân·RAM 8GB, chạy PyTorch CPU), ngày 19-11-2026. Thời gian tùy môi trường.

## Thư mục

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang giải thích (một tệp, gồm chỉ mục tri thức·gói) |
| `data/measurements.json` | Tất cả giá trị đo và điều kiện trên trang |
| `experiments/` | Mã kịch bản đã dùng để đo (chạy trong thư mục từng kho) |
| `kg/` | Bản gốc chỉ mục tri thức (`kg.json`·`refs.json`·`meta.json`) và báo cáo kiểm tra |
| `cover_manifest.json` | Tệp liên kết bảng điều khiển bìa |
| `image_spec.md` | Bản đặc tả hình bìa·cảnh (pixel art RPG 16-bit) |

## Chạy lại để xem

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Nguồn và giấy phép

- Mã: [github.com/karpathy](https://github.com/karpathy) các kho (MIT)
- Dữ liệu tiếng Hàn: NSMC bình luận phim Naver — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Tên nhân vật·thiết lập·hình vẽ © Ahn Sangsun

Bài viết · Ahn Sangsun ([Giới thiệu](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · Giám đốc điều hành M-Robo

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Karpatining metodologiyasi — Koreys ma’lumotlarida sinab ko‘rish

Andrej Karpati ochiq qilgan bepul o‘quv omborlari 7 ta (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat)ni
laboratoriya GPU’siz CPU’da bevosita ishga tushirdi va **Naver kino sharhlari (NSMC) 200 ming ta** bilan koreys tilida nima o‘zgarishini tekshirgan tahlil sahifasi.
Stajyorlar Sia va Moa laboratoriya a’zolari (Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot) oldida taqdimot qiladi, nomaʼlum baholovchilar ball qo‘yadi.

- Sahifa: https://adminmrobo.github.io/karpathy_method_korean/index.uz.html
- Kimlar uchun: sun’iy intellektni birinchi marta o‘rganayotganlar (kod va formulalarni bilmasangiz ham o‘qiy olasiz)

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet tilidagi variantda ko‘rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxati yoki pastki o‘ng burchakdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreys sahifasiga birinchi marta kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi variantga o‘tiladi. Tarjima manziliga kirsangiz, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Koreys tilida tekshiruv — besh xulosa

| Bosqich | Koreys tilida nima qilindi | Natija |
|---|---|---|
| 1 micrograd | Kino sharhining ijobiy/salbiy ekanini topish, koʻrilmagan 1 000 sharh bilan baholash | 51.8% → 64.5% |
| 2 makemore | 4–12 belgili 27 412 ta bir qatorli sharh bilan yangi bir qatorli sharh yaratish | Nomzodlar 1 791 ta → taxminan 27 ta |
| 3 minbpe | Koreys tilida tokenizer o‘rgatish, lug‘at hajmini o‘zgartirib ko‘rish | Xuddi shu 21 belgi 53 / 11 / 6 token |
| 4 nanoGPT | 리뷰 111만 자로 GPT 학습 | Nomzodlar 2 140 ta → taxminan 31 ta |
| 7 nanochat | 200 ming sharh bilan 32 768 lugʻatli tokenizator oʻrgatish | 5 soniya · tokenga 2,45 belgi |

O‘lchov: laboratoriya bulut muhiti (CPU 2 yadro·RAM 8 GB, PyTorch CPU ishga tushirish), 2026-11-19. Vaqt muhitga qarab farq qiladi.

## Papka

| Yo‘l | Mazmun |
|---|---|
| `index.html` | Tahlil sahifasi (yagona fayl, bilimlar indeksi va to‘plam bilan) |
| `data/measurements.json` | Sahifadagi barcha o‘lchov qiymatlari va shartlari |
| `experiments/` | O‘lchovda ishlatilgan skriptlar (har bir ombor papkasida ishga tushiriladi) |
| `kg/` | Bilimlar indeksi asl nusxasi (`kg.json`·`refs.json`·`meta.json`) va tekshiruv hisoboti |
| `cover_manifest.json` | Muqova holati paneli bog‘lanish fayli |
| `image_spec.md` | Muqova va sahna rasm tavsifi (16-bit RPG piksel san’ati) |

## Qayta ko‘rib chiqish

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Manba va litsenziya

- Kod: [github.com/karpathy](https://github.com/karpathy) har bir ombor (MIT)
- Koreys ma’lumotlari: Naver kino sharhlari NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Qahramonlar nomi·sozlamasi·rasmlar © An Sangsun

Matn · An Sangsun ([tanishtiruv](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · M-Robo kompaniyasi rahbari

---

<a id="en"></a>

# Karpathy's Method — Verified on Korean Data

Seven free learning repositories released by Andrej Karpathy (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat)
A walkthrough where the lab ran the code on a CPU without a GPU and used **200,000 Naver Movie Reviews (NSMC)** to check what changes for Korean.
Interns Sia and Moa present in front of the lab staff (the Doctor, assistant Haru, the Fruit Fly Researcher, and AbaBot), and an anonymous review panel scores them.

- Page: https://adminmrobo.github.io/karpathy_method_korean/index.en.html
- Audience: people new to AI (you can read it without knowing code or formulas)

## Language

This series is available in the original Korean and in six translated editions.

- To choose: pick from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. If you enter through a translated address, it opens as is.
- Add `?lang=en` (and so on) to the end of the address to open it directly in that language.
- Language edition files are named in the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Korean verification — five findings

| Stage | What I did with Korean | Result |
|---|---|---|
| 1 micrograd | Classify Korean reviews as positive or negative, scored on 1,000 unseen reviews | 51.8% → 64.5% |
| 2 makemore | Write new one-line reviews using 27,412 reviews of 4 to 12 characters | 1,791 candidate characters → about 27 |
| 3 minbpe | Training a tokenizer on Korean and trying different vocabulary sizes | The same 21 characters: 53 / 11 / 6 tokens |
| 4 nanoGPT | Training GPT on 1.11 million characters of reviews | 2,140 candidate characters → about 31 |
| 7 nanochat | Train a 32,768-entry tokenizer on 200,000 reviews | 5 s · 2.45 chars per token |

Measured: lab cloud environment (2 CPU cores, 8 GB memory, PyTorch CPU run), 2026-11-19. Times vary by environment.

## Folder

| Path | Content |
|---|---|
| `index.html` | Explainer page (single file, including knowledge index and package) |
| `data/measurements.json` | All measured values and conditions on the page |
| `experiments/` | Scripts used for the measurements (run inside each repository folder) |
| `kg/` | Knowledge index source (`kg.json`·`refs.json`·`meta.json`) and check report |
| `cover_manifest.json` | Link file for the cover status board |
| `image_spec.md` | Figure specifications for the cover and scenes (16-bit RPG pixel art) |

## Run again

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Sources and license

- Code: [github.com/karpathy](https://github.com/karpathy) each repository (MIT)
- Korean data: NAVER movie reviews NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Character names, settings, and illustrations © Ahn Sangsun

Text · Ahn Sangsun ([About](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · CEO, M-Robo Inc.

---

<a id="zh"></a>

# 卡帕西的方法——用韩语数据验证

Seven free learning repositories released by Andrej Karpathy (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat),
run by the lab on CPU without a GPU, and checked with **200,000 Naver movie reviews (NSMC)** to see what changes in Korean — a commentary page.
Interns Sia and Moa present in front of the lab members (Dr., assistant Haru, the Fruit Fly Researcher, the Abacus Bot), and an undisclosed panel scores it.

- Page: https://adminmrobo.github.io/karpathy_method_korean/index.zh.html
- Audience: people new to AI (readable without knowing code or formulas)

## Language

This series can be viewed in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. The chosen language is remembered in the browser.
- Auto switch: on first visiting a Korean page, if the browser language is supported, it moves to that language edition. Opening a translated address opens it as is.
- Append `?lang=en` (and the like) to the address to open that language directly.
- Language edition files take the form `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Korean verification — five findings

| 阶段 | 用韩语做了什么 | 结果 |
|---|---|---|
| 1 micrograd | 判断评论是正面还是负面，用从未见过的1,000条评论评分 | 51.8% → 64.5% |
| 2 makemore | 用27,412条4~12个字的一句话短评写出新的一句话短评 | 候选1,791种 → 约27个 |
| 3 minbpe | 用韩语训练分词器，改变词表大小对比 | The same 21 characters are 53 / 11 / 6 tokens |
| 4 nanoGPT | 用 111万字的评论训练 GPT | 候选2,140种 → 约31个 |
| 7 nanochat | 用20万条评论训练32,768条词表的分词器 | 5 秒 · 每词元 2.45 字 |

Measured: lab cloud work environment (2 CPU cores, 8 GB memory, PyTorch CPU execution), 2026-11-19. Times vary by environment.

## Folder

| Path | 内容 |
|---|---|
| `index.html` | Commentary page (single file, including knowledge index and bundle) |
| `data/measurements.json` | All measured values and conditions on the page |
| `experiments/` | Scripts used for the measurements (run inside each repository folder) |
| `kg/` | Original knowledge index (`kg.json`·`refs.json`·`meta.json`) and check report |
| `cover_manifest.json` | Link file for the cover status board |
| `image_spec.md` | Cover and scene image specifications (16-bit RPG pixel art) |

## Run again

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Sources and license

- Code: [github.com/karpathy](https://github.com/karpathy) each repository (MIT)
- Korean data: Naver Movie Reviews NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Character names, settings, and illustrations © Ahn Sangsun

Text · Ahn Sangsun ([About](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · CEO, M-Robo Inc.

---

<a id="ja"></a>

# カパシーの方法論 — 韓国語データで検証する

アンドレイ・カパシーが公開した無料の学習リポジトリ7つ（micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat）を、
研究所が GPU のない CPU で直接動かし、**ネイバー映画レビュー（NSMC）20万件**で韓国語では何が違うのかを検証した解説ページです。
インターンのシア・モアが研究所の仲間（博士・助手ハル・ショウジョウバエ研究員・アバボット）の前で発表し、非公開の評価団が点数をつけます。

- ページ: https://adminmrobo.github.io/karpathy_method_korean/index.ja.html
- 対象: AIに初めて触れる方（コードや数式を知らなくても読めます）

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの 🌐 言語選択ボックスか、右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## 韓国語での検証 — 五つの発見

| 段階 | 韓国語でやったこと | 結果 |
|---|---|---|
| 1 micrograd | レビューの肯定・否定を当てる。初見のレビュー1,000件で採点 | 51.8% → 64.5% |
| 2 makemore | 4〜12字の一行評27,412件で新しい一行評を作る | 候補 1,791種 → 約27個 |
| 3 minbpe | 韓国語でトークナイザーを学習し、語彙サイズを変えてみる | 同じ21字が 53 / 11 / 6 トークン |
| 4 nanoGPT | レビュー111万字でGPTを学習 | 候補 2,140種 → 約31個 |
| 7 nanochat | レビュー20万件で語彙32,768のトークナイザーを学習 | 5秒 · トークンあたり 2.45字 |

測定: 研究室のクラウド作業環境（CPU 2コア・メモリ 8GB、PyTorch CPU 実行）、2026-11-19。時間は環境ごとに異なります。

## フォルダ

| パス | 内容 |
|---|---|
| `index.html` | 解説ページ（単一ファイル、知識索引・パッケージを含む） |
| `data/measurements.json` | ページのすべての測定値と条件 |
| `experiments/` | 測定に使ったスクリプト（各リポジトリのフォルダ内で実行） |
| `kg/` | 知識索引の原本（`kg.json`・`refs.json`・`meta.json`）と点検報告 |
| `cover_manifest.json` | 表紙の現況ボードへの接続ファイル |
| `image_spec.md` | 表紙・場面の絵の仕様書（16ビット RPG ドット絵） |

## もう一度動かしてみる

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## 出典とライセンス

- コード: [github.com/karpathy](https://github.com/karpathy) 各リポジトリ（MIT）
- 韓国語データ: ネイバー映画レビュー NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc)（CC0 1.0）
- キャラクター名・設定・絵 © アン・サンソン

文 · アン・サンソン（[紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)） · M-Robo株式会社 代表

---

<a id="uz"></a>

# Karpatining metodologiyasi — Koreys ma’lumotlarida sinab ko‘rish

Andrej Karpati ochiq qilgan bepul o‘quv omborlari 7 ta (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat)ni
laboratoriya GPU’siz CPU’da bevosita ishga tushirdi va **Naver kino sharhlari (NSMC) 200 ming ta** bilan koreys tilida nima o‘zgarishini tekshirgan tahlil sahifasi.
Stajyorlar Sia va Moa laboratoriya a’zolari (Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot) oldida taqdimot qiladi, nomaʼlum baholovchilar ball qo‘yadi.

- Sahifa: https://adminmrobo.github.io/karpathy_method_korean/index.uz.html
- Kimlar uchun: sun’iy intellektni birinchi marta o‘rganayotganlar (kod va formulalarni bilmasangiz ham o‘qiy olasiz)

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet tilidagi variantda ko‘rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxati yoki pastki o‘ng burchakdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreys sahifasiga birinchi marta kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi variantga o‘tiladi. Tarjima manziliga kirsangiz, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Koreys tilida tekshiruv — besh xulosa

| Bosqich | Koreys tilida nima qilindi | Natija |
|---|---|---|
| 1 micrograd | Kino sharhining ijobiy/salbiy ekanini topish, koʻrilmagan 1 000 sharh bilan baholash | 51.8% → 64.5% |
| 2 makemore | 4–12 belgili 27 412 ta bir qatorli sharh bilan yangi bir qatorli sharh yaratish | Nomzodlar 1 791 ta → taxminan 27 ta |
| 3 minbpe | Koreys tilida tokenizer o‘rgatish, lug‘at hajmini o‘zgartirib ko‘rish | Xuddi shu 21 belgi 53 / 11 / 6 token |
| 4 nanoGPT | 리뷰 111만 자로 GPT 학습 | Nomzodlar 2 140 ta → taxminan 31 ta |
| 7 nanochat | 200 ming sharh bilan 32 768 lugʻatli tokenizator oʻrgatish | 5 soniya · tokenga 2,45 belgi |

O‘lchov: laboratoriya bulut muhiti (CPU 2 yadro·RAM 8 GB, PyTorch CPU ishga tushirish), 2026-11-19. Vaqt muhitga qarab farq qiladi.

## Papka

| Yo‘l | Mazmun |
|---|---|
| `index.html` | Tahlil sahifasi (yagona fayl, bilimlar indeksi va to‘plam bilan) |
| `data/measurements.json` | Sahifadagi barcha o‘lchov qiymatlari va shartlari |
| `experiments/` | O‘lchovda ishlatilgan skriptlar (har bir ombor papkasida ishga tushiriladi) |
| `kg/` | Bilimlar indeksi asl nusxasi (`kg.json`·`refs.json`·`meta.json`) va tekshiruv hisoboti |
| `cover_manifest.json` | Muqova holati paneli bog‘lanish fayli |
| `image_spec.md` | Muqova va sahna rasm tavsifi (16-bit RPG piksel san’ati) |

## Qayta ko‘rib chiqish

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Manba va litsenziya

- Kod: [github.com/karpathy](https://github.com/karpathy) har bir ombor (MIT)
- Koreys ma’lumotlari: Naver kino sharhlari NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Qahramonlar nomi·sozlamasi·rasmlar © An Sangsun

Matn · An Sangsun ([tanishtiruv](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · M-Robo kompaniyasi rahbari

---

<a id="ru"></a>

# Каждый шаг Карпати — проверено на корейских данных

Семь бесплатных учебных репозиториев, которые открыл Андрей Карпати (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat),
этот разбор — проверка того, что меняется для корейского языка: лаборатория запускала их на CPU без GPU и использовала **200 000 отзывов о фильмах с Naver (NSMC)**.
Стажёрки Сия и Моа выступают перед сотрудниками лаборатории (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот), а оценку ставит закрытая группа экспертов.

- Страница: https://adminmrobo.github.io/karpathy_method_korean/index.ru.html
- Для кого: тех, кто впервые знакомится с ИИ (читать можно без знания кода и формул)

## Язык

Эта серия доступна на корейском оригинале и на 6 переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 языка или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница перейдёт на версию на этом языке. Если вы открыли адрес перевода, он откроется сразу.
- Добавьте в конец адреса `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Проверка на корейских данных — пять выводов

| Этап | Что сделано на корейском | Результат |
|---|---|---|
| 1 micrograd | Угадывание позитив/негатив по кинорецензиям, проверка на 1 000 незнакомых рецензий | 51.8% → 64.5% |
| 2 makemore | Придумать новые однострочные отзывы по 27 412 коротким отзывам (4–12 символов) | Выбор 1 791 вида символов → около 27 |
| 3 minbpe | Обучение токенизатора на корейском, опыт с размером словаря | Одна и та же фраза из 21 символа: 53 / 11 / 6 токенов |
| 4 nanoGPT | 리뷰 111만 자로 GPT 학습 | Выбор 2 140 видов символов → около 31 |
| 7 nanochat | Обучить токенизатор со словарём 32 768 на 200 тыс. отзывов | 5 с · 2,45 символа на токен |

Измерения: облачная среда лаборатории (CPU 2 ядра, 8 ГБ ОЗУ, PyTorch на CPU), 2026-11-19. Время зависит от среды.

## Папка

| Путь | Содержание |
|---|---|
| `index.html` | Страница разбора (один файл, с указателем знаний и пакетом) |
| `data/measurements.json` | Все измеренные значения страницы и условия измерений |
| `experiments/` | Скрипты измерений (запускаются из папки каждого репозитория) |
| `kg/` | Исходные файлы указателя знаний (`kg.json`·`refs.json`·`meta.json`) и отчёт проверки |
| `cover_manifest.json` | Связующий файл сводной таблицы обложки |
| `image_spec.md` | Описание обложки и иллюстраций сцен (пиксель-арт в стиле RPG 16-bit) |

## Повторить измерения

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Источники и лицензии

- Код: [github.com/karpathy](https://github.com/karpathy), репозитории (MIT)
- Корейские данные: отзывы о фильмах Naver NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Имена персонажей, сюжет и иллюстрации © Ан Сансун

Текст · Ан Сансун ([о себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · генеральный директор M-Robo

---

<a id="vi"></a>

# Phương pháp của Karpathy — kiểm chứng trên dữ liệu tiếng Hàn

Bảy kho học tập miễn phí mà Andrej Karpathy công khai (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat)
là trang giải thích do Viện nghiên cứu chạy trực tiếp trên CPU không có GPU, và kiểm chứng xem với tiếng Hàn thì điều gì thay đổi bằng **200 nghìn đánh giá phim của Naver (NSMC)**.
Thực tập sinh Sia và Moa trình bày trước mọi người trong viện (Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm, AbaBot), và hội đồng chấm bí mật sẽ cho điểm.

- Trang: https://adminmrobo.github.io/karpathy_method_korean/index.vi.html
- Đối tượng: người mới tiếp cận AI (đọc được cả khi không biết mã hay công thức)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở ô 🌐 ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu mở trang tiếng Hàn, nếu ngôn ngữ trình duyệt là một ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Mở bằng địa chỉ bản dịch thì giữ nguyên.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Kiểm chứng tiếng Hàn — năm phát hiện

| Bước | Việc đã làm với tiếng Hàn | Kết quả |
|---|---|---|
| 1 micrograd | Đoán đánh giá tích cực·tiêu cực của bình luận, chấm điểm trên 1.000 bình luận chưa từng thấy | 51.8% → 64.5% |
| 2 makemore | Viết bình luận mới từ 27.412 câu đánh giá 4~12 ký tự | Ứng viên 1.791 → khoảng 27 |
| 3 minbpe | Học bộ token tiếng Hàn, thử thay đổi kích thước từ điển | Cùng 21 ký tự cho 53 / 11 / 6 token |
| 4 nanoGPT | Huấn luyện GPT bằng 1.11 triệu chữ bình luận | Ứng viên 2.140 → khoảng 31 |
| 7 nanochat | Học bộ token với từ điển 32.768 từ trên 200 nghìn bình luận | 5 giây · 2,45 ký tự mỗi token |

Đo đạc: môi trường làm việc đám mây của phòng thí nghiệm (CPU 2 nhân·RAM 8GB, chạy PyTorch CPU), ngày 19-11-2026. Thời gian tùy môi trường.

## Thư mục

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang giải thích (một tệp, gồm chỉ mục tri thức·gói) |
| `data/measurements.json` | Tất cả giá trị đo và điều kiện trên trang |
| `experiments/` | Mã kịch bản đã dùng để đo (chạy trong thư mục từng kho) |
| `kg/` | Bản gốc chỉ mục tri thức (`kg.json`·`refs.json`·`meta.json`) và báo cáo kiểm tra |
| `cover_manifest.json` | Tệp liên kết bảng điều khiển bìa |
| `image_spec.md` | Bản đặc tả hình bìa·cảnh (pixel art RPG 16-bit) |

## Chạy lại để xem

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Nguồn và giấy phép

- Mã: [github.com/karpathy](https://github.com/karpathy) các kho (MIT)
- Dữ liệu tiếng Hàn: NSMC bình luận phim Naver — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Tên nhân vật·thiết lập·hình vẽ © Ahn Sangsun

Bài viết · Ahn Sangsun ([Giới thiệu](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · Giám đốc điều hành M-Robo

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Каждый шаг Карпати — проверено на корейских данных

Семь бесплатных учебных репозиториев, которые открыл Андрей Карпати (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat),
этот разбор — проверка того, что меняется для корейского языка: лаборатория запускала их на CPU без GPU и использовала **200 000 отзывов о фильмах с Naver (NSMC)**.
Стажёрки Сия и Моа выступают перед сотрудниками лаборатории (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот), а оценку ставит закрытая группа экспертов.

- Страница: https://adminmrobo.github.io/karpathy_method_korean/index.ru.html
- Для кого: тех, кто впервые знакомится с ИИ (читать можно без знания кода и формул)

## Язык

Эта серия доступна на корейском оригинале и на 6 переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 языка или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница перейдёт на версию на этом языке. Если вы открыли адрес перевода, он откроется сразу.
- Добавьте в конец адреса `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Проверка на корейских данных — пять выводов

| Этап | Что сделано на корейском | Результат |
|---|---|---|
| 1 micrograd | Угадывание позитив/негатив по кинорецензиям, проверка на 1 000 незнакомых рецензий | 51.8% → 64.5% |
| 2 makemore | Придумать новые однострочные отзывы по 27 412 коротким отзывам (4–12 символов) | Выбор 1 791 вида символов → около 27 |
| 3 minbpe | Обучение токенизатора на корейском, опыт с размером словаря | Одна и та же фраза из 21 символа: 53 / 11 / 6 токенов |
| 4 nanoGPT | 리뷰 111만 자로 GPT 학습 | Выбор 2 140 видов символов → около 31 |
| 7 nanochat | Обучить токенизатор со словарём 32 768 на 200 тыс. отзывов | 5 с · 2,45 символа на токен |

Измерения: облачная среда лаборатории (CPU 2 ядра, 8 ГБ ОЗУ, PyTorch на CPU), 2026-11-19. Время зависит от среды.

## Папка

| Путь | Содержание |
|---|---|
| `index.html` | Страница разбора (один файл, с указателем знаний и пакетом) |
| `data/measurements.json` | Все измеренные значения страницы и условия измерений |
| `experiments/` | Скрипты измерений (запускаются из папки каждого репозитория) |
| `kg/` | Исходные файлы указателя знаний (`kg.json`·`refs.json`·`meta.json`) и отчёт проверки |
| `cover_manifest.json` | Связующий файл сводной таблицы обложки |
| `image_spec.md` | Описание обложки и иллюстраций сцен (пиксель-арт в стиле RPG 16-bit) |

## Повторить измерения

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Источники и лицензии

- Код: [github.com/karpathy](https://github.com/karpathy), репозитории (MIT)
- Корейские данные: отзывы о фильмах Naver NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Имена персонажей, сюжет и иллюстрации © Ан Сансун

Текст · Ан Сансун ([о себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · генеральный директор M-Robo

---

<a id="en"></a>

# Karpathy's Method — Verified on Korean Data

Seven free learning repositories released by Andrej Karpathy (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat)
A walkthrough where the lab ran the code on a CPU without a GPU and used **200,000 Naver Movie Reviews (NSMC)** to check what changes for Korean.
Interns Sia and Moa present in front of the lab staff (the Doctor, assistant Haru, the Fruit Fly Researcher, and AbaBot), and an anonymous review panel scores them.

- Page: https://adminmrobo.github.io/karpathy_method_korean/index.en.html
- Audience: people new to AI (you can read it without knowing code or formulas)

## Language

This series is available in the original Korean and in six translated editions.

- To choose: pick from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. If you enter through a translated address, it opens as is.
- Add `?lang=en` (and so on) to the end of the address to open it directly in that language.
- Language edition files are named in the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Korean verification — five findings

| Stage | What I did with Korean | Result |
|---|---|---|
| 1 micrograd | Classify Korean reviews as positive or negative, scored on 1,000 unseen reviews | 51.8% → 64.5% |
| 2 makemore | Write new one-line reviews using 27,412 reviews of 4 to 12 characters | 1,791 candidate characters → about 27 |
| 3 minbpe | Training a tokenizer on Korean and trying different vocabulary sizes | The same 21 characters: 53 / 11 / 6 tokens |
| 4 nanoGPT | Training GPT on 1.11 million characters of reviews | 2,140 candidate characters → about 31 |
| 7 nanochat | Train a 32,768-entry tokenizer on 200,000 reviews | 5 s · 2.45 chars per token |

Measured: lab cloud environment (2 CPU cores, 8 GB memory, PyTorch CPU run), 2026-11-19. Times vary by environment.

## Folder

| Path | Content |
|---|---|
| `index.html` | Explainer page (single file, including knowledge index and package) |
| `data/measurements.json` | All measured values and conditions on the page |
| `experiments/` | Scripts used for the measurements (run inside each repository folder) |
| `kg/` | Knowledge index source (`kg.json`·`refs.json`·`meta.json`) and check report |
| `cover_manifest.json` | Link file for the cover status board |
| `image_spec.md` | Figure specifications for the cover and scenes (16-bit RPG pixel art) |

## Run again

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Sources and license

- Code: [github.com/karpathy](https://github.com/karpathy) each repository (MIT)
- Korean data: NAVER movie reviews NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Character names, settings, and illustrations © Ahn Sangsun

Text · Ahn Sangsun ([About](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · CEO, M-Robo Inc.

---

<a id="zh"></a>

# 卡帕西的方法——用韩语数据验证

Seven free learning repositories released by Andrej Karpathy (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat),
run by the lab on CPU without a GPU, and checked with **200,000 Naver movie reviews (NSMC)** to see what changes in Korean — a commentary page.
Interns Sia and Moa present in front of the lab members (Dr., assistant Haru, the Fruit Fly Researcher, the Abacus Bot), and an undisclosed panel scores it.

- Page: https://adminmrobo.github.io/karpathy_method_korean/index.zh.html
- Audience: people new to AI (readable without knowing code or formulas)

## Language

This series can be viewed in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. The chosen language is remembered in the browser.
- Auto switch: on first visiting a Korean page, if the browser language is supported, it moves to that language edition. Opening a translated address opens it as is.
- Append `?lang=en` (and the like) to the address to open that language directly.
- Language edition files take the form `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Korean verification — five findings

| 阶段 | 用韩语做了什么 | 结果 |
|---|---|---|
| 1 micrograd | 判断评论是正面还是负面，用从未见过的1,000条评论评分 | 51.8% → 64.5% |
| 2 makemore | 用27,412条4~12个字的一句话短评写出新的一句话短评 | 候选1,791种 → 约27个 |
| 3 minbpe | 用韩语训练分词器，改变词表大小对比 | The same 21 characters are 53 / 11 / 6 tokens |
| 4 nanoGPT | 用 111万字的评论训练 GPT | 候选2,140种 → 约31个 |
| 7 nanochat | 用20万条评论训练32,768条词表的分词器 | 5 秒 · 每词元 2.45 字 |

Measured: lab cloud work environment (2 CPU cores, 8 GB memory, PyTorch CPU execution), 2026-11-19. Times vary by environment.

## Folder

| Path | 内容 |
|---|---|
| `index.html` | Commentary page (single file, including knowledge index and bundle) |
| `data/measurements.json` | All measured values and conditions on the page |
| `experiments/` | Scripts used for the measurements (run inside each repository folder) |
| `kg/` | Original knowledge index (`kg.json`·`refs.json`·`meta.json`) and check report |
| `cover_manifest.json` | Link file for the cover status board |
| `image_spec.md` | Cover and scene image specifications (16-bit RPG pixel art) |

## Run again

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Sources and license

- Code: [github.com/karpathy](https://github.com/karpathy) each repository (MIT)
- Korean data: Naver Movie Reviews NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Character names, settings, and illustrations © Ahn Sangsun

Text · Ahn Sangsun ([About](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · CEO, M-Robo Inc.

---

<a id="ja"></a>

# カパシーの方法論 — 韓国語データで検証する

アンドレイ・カパシーが公開した無料の学習リポジトリ7つ（micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat）を、
研究所が GPU のない CPU で直接動かし、**ネイバー映画レビュー（NSMC）20万件**で韓国語では何が違うのかを検証した解説ページです。
インターンのシア・モアが研究所の仲間（博士・助手ハル・ショウジョウバエ研究員・アバボット）の前で発表し、非公開の評価団が点数をつけます。

- ページ: https://adminmrobo.github.io/karpathy_method_korean/index.ja.html
- 対象: AIに初めて触れる方（コードや数式を知らなくても読めます）

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの 🌐 言語選択ボックスか、右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## 韓国語での検証 — 五つの発見

| 段階 | 韓国語でやったこと | 結果 |
|---|---|---|
| 1 micrograd | レビューの肯定・否定を当てる。初見のレビュー1,000件で採点 | 51.8% → 64.5% |
| 2 makemore | 4〜12字の一行評27,412件で新しい一行評を作る | 候補 1,791種 → 約27個 |
| 3 minbpe | 韓国語でトークナイザーを学習し、語彙サイズを変えてみる | 同じ21字が 53 / 11 / 6 トークン |
| 4 nanoGPT | レビュー111万字でGPTを学習 | 候補 2,140種 → 約31個 |
| 7 nanochat | レビュー20万件で語彙32,768のトークナイザーを学習 | 5秒 · トークンあたり 2.45字 |

測定: 研究室のクラウド作業環境（CPU 2コア・メモリ 8GB、PyTorch CPU 実行）、2026-11-19。時間は環境ごとに異なります。

## フォルダ

| パス | 内容 |
|---|---|
| `index.html` | 解説ページ（単一ファイル、知識索引・パッケージを含む） |
| `data/measurements.json` | ページのすべての測定値と条件 |
| `experiments/` | 測定に使ったスクリプト（各リポジトリのフォルダ内で実行） |
| `kg/` | 知識索引の原本（`kg.json`・`refs.json`・`meta.json`）と点検報告 |
| `cover_manifest.json` | 表紙の現況ボードへの接続ファイル |
| `image_spec.md` | 表紙・場面の絵の仕様書（16ビット RPG ドット絵） |

## もう一度動かしてみる

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## 出典とライセンス

- コード: [github.com/karpathy](https://github.com/karpathy) 各リポジトリ（MIT）
- 韓国語データ: ネイバー映画レビュー NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc)（CC0 1.0）
- キャラクター名・設定・絵 © アン・サンソン

文 · アン・サンソン（[紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)） · M-Robo株式会社 代表

---

<a id="uz"></a>

# Karpatining metodologiyasi — Koreys ma’lumotlarida sinab ko‘rish

Andrej Karpati ochiq qilgan bepul o‘quv omborlari 7 ta (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat)ni
laboratoriya GPU’siz CPU’da bevosita ishga tushirdi va **Naver kino sharhlari (NSMC) 200 ming ta** bilan koreys tilida nima o‘zgarishini tekshirgan tahlil sahifasi.
Stajyorlar Sia va Moa laboratoriya a’zolari (Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot) oldida taqdimot qiladi, nomaʼlum baholovchilar ball qo‘yadi.

- Sahifa: https://adminmrobo.github.io/karpathy_method_korean/index.uz.html
- Kimlar uchun: sun’iy intellektni birinchi marta o‘rganayotganlar (kod va formulalarni bilmasangiz ham o‘qiy olasiz)

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet tilidagi variantda ko‘rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxati yoki pastki o‘ng burchakdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreys sahifasiga birinchi marta kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi variantga o‘tiladi. Tarjima manziliga kirsangiz, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Koreys tilida tekshiruv — besh xulosa

| Bosqich | Koreys tilida nima qilindi | Natija |
|---|---|---|
| 1 micrograd | Kino sharhining ijobiy/salbiy ekanini topish, koʻrilmagan 1 000 sharh bilan baholash | 51.8% → 64.5% |
| 2 makemore | 4–12 belgili 27 412 ta bir qatorli sharh bilan yangi bir qatorli sharh yaratish | Nomzodlar 1 791 ta → taxminan 27 ta |
| 3 minbpe | Koreys tilida tokenizer o‘rgatish, lug‘at hajmini o‘zgartirib ko‘rish | Xuddi shu 21 belgi 53 / 11 / 6 token |
| 4 nanoGPT | 리뷰 111만 자로 GPT 학습 | Nomzodlar 2 140 ta → taxminan 31 ta |
| 7 nanochat | 200 ming sharh bilan 32 768 lugʻatli tokenizator oʻrgatish | 5 soniya · tokenga 2,45 belgi |

O‘lchov: laboratoriya bulut muhiti (CPU 2 yadro·RAM 8 GB, PyTorch CPU ishga tushirish), 2026-11-19. Vaqt muhitga qarab farq qiladi.

## Papka

| Yo‘l | Mazmun |
|---|---|
| `index.html` | Tahlil sahifasi (yagona fayl, bilimlar indeksi va to‘plam bilan) |
| `data/measurements.json` | Sahifadagi barcha o‘lchov qiymatlari va shartlari |
| `experiments/` | O‘lchovda ishlatilgan skriptlar (har bir ombor papkasida ishga tushiriladi) |
| `kg/` | Bilimlar indeksi asl nusxasi (`kg.json`·`refs.json`·`meta.json`) va tekshiruv hisoboti |
| `cover_manifest.json` | Muqova holati paneli bog‘lanish fayli |
| `image_spec.md` | Muqova va sahna rasm tavsifi (16-bit RPG piksel san’ati) |

## Qayta ko‘rib chiqish

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Manba va litsenziya

- Kod: [github.com/karpathy](https://github.com/karpathy) har bir ombor (MIT)
- Koreys ma’lumotlari: Naver kino sharhlari NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Qahramonlar nomi·sozlamasi·rasmlar © An Sangsun

Matn · An Sangsun ([tanishtiruv](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · M-Robo kompaniyasi rahbari

---

<a id="ru"></a>

# Каждый шаг Карпати — проверено на корейских данных

Семь бесплатных учебных репозиториев, которые открыл Андрей Карпати (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat),
этот разбор — проверка того, что меняется для корейского языка: лаборатория запускала их на CPU без GPU и использовала **200 000 отзывов о фильмах с Naver (NSMC)**.
Стажёрки Сия и Моа выступают перед сотрудниками лаборатории (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот), а оценку ставит закрытая группа экспертов.

- Страница: https://adminmrobo.github.io/karpathy_method_korean/index.ru.html
- Для кого: тех, кто впервые знакомится с ИИ (читать можно без знания кода и формул)

## Язык

Эта серия доступна на корейском оригинале и на 6 переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 языка или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница перейдёт на версию на этом языке. Если вы открыли адрес перевода, он откроется сразу.
- Добавьте в конец адреса `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Проверка на корейских данных — пять выводов

| Этап | Что сделано на корейском | Результат |
|---|---|---|
| 1 micrograd | Угадывание позитив/негатив по кинорецензиям, проверка на 1 000 незнакомых рецензий | 51.8% → 64.5% |
| 2 makemore | Придумать новые однострочные отзывы по 27 412 коротким отзывам (4–12 символов) | Выбор 1 791 вида символов → около 27 |
| 3 minbpe | Обучение токенизатора на корейском, опыт с размером словаря | Одна и та же фраза из 21 символа: 53 / 11 / 6 токенов |
| 4 nanoGPT | 리뷰 111만 자로 GPT 학습 | Выбор 2 140 видов символов → около 31 |
| 7 nanochat | Обучить токенизатор со словарём 32 768 на 200 тыс. отзывов | 5 с · 2,45 символа на токен |

Измерения: облачная среда лаборатории (CPU 2 ядра, 8 ГБ ОЗУ, PyTorch на CPU), 2026-11-19. Время зависит от среды.

## Папка

| Путь | Содержание |
|---|---|
| `index.html` | Страница разбора (один файл, с указателем знаний и пакетом) |
| `data/measurements.json` | Все измеренные значения страницы и условия измерений |
| `experiments/` | Скрипты измерений (запускаются из папки каждого репозитория) |
| `kg/` | Исходные файлы указателя знаний (`kg.json`·`refs.json`·`meta.json`) и отчёт проверки |
| `cover_manifest.json` | Связующий файл сводной таблицы обложки |
| `image_spec.md` | Описание обложки и иллюстраций сцен (пиксель-арт в стиле RPG 16-bit) |

## Повторить измерения

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Источники и лицензии

- Код: [github.com/karpathy](https://github.com/karpathy), репозитории (MIT)
- Корейские данные: отзывы о фильмах Naver NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Имена персонажей, сюжет и иллюстрации © Ан Сансун

Текст · Ан Сансун ([о себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · генеральный директор M-Robo

---

<a id="vi"></a>

# Phương pháp của Karpathy — kiểm chứng trên dữ liệu tiếng Hàn

Bảy kho học tập miễn phí mà Andrej Karpathy công khai (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat)
là trang giải thích do Viện nghiên cứu chạy trực tiếp trên CPU không có GPU, và kiểm chứng xem với tiếng Hàn thì điều gì thay đổi bằng **200 nghìn đánh giá phim của Naver (NSMC)**.
Thực tập sinh Sia và Moa trình bày trước mọi người trong viện (Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm, AbaBot), và hội đồng chấm bí mật sẽ cho điểm.

- Trang: https://adminmrobo.github.io/karpathy_method_korean/index.vi.html
- Đối tượng: người mới tiếp cận AI (đọc được cả khi không biết mã hay công thức)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở ô 🌐 ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu mở trang tiếng Hàn, nếu ngôn ngữ trình duyệt là một ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Mở bằng địa chỉ bản dịch thì giữ nguyên.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Kiểm chứng tiếng Hàn — năm phát hiện

| Bước | Việc đã làm với tiếng Hàn | Kết quả |
|---|---|---|
| 1 micrograd | Đoán đánh giá tích cực·tiêu cực của bình luận, chấm điểm trên 1.000 bình luận chưa từng thấy | 51.8% → 64.5% |
| 2 makemore | Viết bình luận mới từ 27.412 câu đánh giá 4~12 ký tự | Ứng viên 1.791 → khoảng 27 |
| 3 minbpe | Học bộ token tiếng Hàn, thử thay đổi kích thước từ điển | Cùng 21 ký tự cho 53 / 11 / 6 token |
| 4 nanoGPT | Huấn luyện GPT bằng 1.11 triệu chữ bình luận | Ứng viên 2.140 → khoảng 31 |
| 7 nanochat | Học bộ token với từ điển 32.768 từ trên 200 nghìn bình luận | 5 giây · 2,45 ký tự mỗi token |

Đo đạc: môi trường làm việc đám mây của phòng thí nghiệm (CPU 2 nhân·RAM 8GB, chạy PyTorch CPU), ngày 19-11-2026. Thời gian tùy môi trường.

## Thư mục

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang giải thích (một tệp, gồm chỉ mục tri thức·gói) |
| `data/measurements.json` | Tất cả giá trị đo và điều kiện trên trang |
| `experiments/` | Mã kịch bản đã dùng để đo (chạy trong thư mục từng kho) |
| `kg/` | Bản gốc chỉ mục tri thức (`kg.json`·`refs.json`·`meta.json`) và báo cáo kiểm tra |
| `cover_manifest.json` | Tệp liên kết bảng điều khiển bìa |
| `image_spec.md` | Bản đặc tả hình bìa·cảnh (pixel art RPG 16-bit) |

## Chạy lại để xem

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Nguồn và giấy phép

- Mã: [github.com/karpathy](https://github.com/karpathy) các kho (MIT)
- Dữ liệu tiếng Hàn: NSMC bình luận phim Naver — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Tên nhân vật·thiết lập·hình vẽ © Ahn Sangsun

Bài viết · Ahn Sangsun ([Giới thiệu](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · Giám đốc điều hành M-Robo

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Phương pháp của Karpathy — kiểm chứng trên dữ liệu tiếng Hàn

Bảy kho học tập miễn phí mà Andrej Karpathy công khai (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat)
là trang giải thích do Viện nghiên cứu chạy trực tiếp trên CPU không có GPU, và kiểm chứng xem với tiếng Hàn thì điều gì thay đổi bằng **200 nghìn đánh giá phim của Naver (NSMC)**.
Thực tập sinh Sia và Moa trình bày trước mọi người trong viện (Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm, AbaBot), và hội đồng chấm bí mật sẽ cho điểm.

- Trang: https://adminmrobo.github.io/karpathy_method_korean/index.vi.html
- Đối tượng: người mới tiếp cận AI (đọc được cả khi không biết mã hay công thức)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở ô 🌐 ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu mở trang tiếng Hàn, nếu ngôn ngữ trình duyệt là một ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Mở bằng địa chỉ bản dịch thì giữ nguyên.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Kiểm chứng tiếng Hàn — năm phát hiện

| Bước | Việc đã làm với tiếng Hàn | Kết quả |
|---|---|---|
| 1 micrograd | Đoán đánh giá tích cực·tiêu cực của bình luận, chấm điểm trên 1.000 bình luận chưa từng thấy | 51.8% → 64.5% |
| 2 makemore | Viết bình luận mới từ 27.412 câu đánh giá 4~12 ký tự | Ứng viên 1.791 → khoảng 27 |
| 3 minbpe | Học bộ token tiếng Hàn, thử thay đổi kích thước từ điển | Cùng 21 ký tự cho 53 / 11 / 6 token |
| 4 nanoGPT | Huấn luyện GPT bằng 1.11 triệu chữ bình luận | Ứng viên 2.140 → khoảng 31 |
| 7 nanochat | Học bộ token với từ điển 32.768 từ trên 200 nghìn bình luận | 5 giây · 2,45 ký tự mỗi token |

Đo đạc: môi trường làm việc đám mây của phòng thí nghiệm (CPU 2 nhân·RAM 8GB, chạy PyTorch CPU), ngày 19-11-2026. Thời gian tùy môi trường.

## Thư mục

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang giải thích (một tệp, gồm chỉ mục tri thức·gói) |
| `data/measurements.json` | Tất cả giá trị đo và điều kiện trên trang |
| `experiments/` | Mã kịch bản đã dùng để đo (chạy trong thư mục từng kho) |
| `kg/` | Bản gốc chỉ mục tri thức (`kg.json`·`refs.json`·`meta.json`) và báo cáo kiểm tra |
| `cover_manifest.json` | Tệp liên kết bảng điều khiển bìa |
| `image_spec.md` | Bản đặc tả hình bìa·cảnh (pixel art RPG 16-bit) |

## Chạy lại để xem

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Nguồn và giấy phép

- Mã: [github.com/karpathy](https://github.com/karpathy) các kho (MIT)
- Dữ liệu tiếng Hàn: NSMC bình luận phim Naver — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Tên nhân vật·thiết lập·hình vẽ © Ahn Sangsun

Bài viết · Ahn Sangsun ([Giới thiệu](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · Giám đốc điều hành M-Robo

---

<a id="en"></a>

# Karpathy's Method — Verified on Korean Data

Seven free learning repositories released by Andrej Karpathy (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat)
A walkthrough where the lab ran the code on a CPU without a GPU and used **200,000 Naver Movie Reviews (NSMC)** to check what changes for Korean.
Interns Sia and Moa present in front of the lab staff (the Doctor, assistant Haru, the Fruit Fly Researcher, and AbaBot), and an anonymous review panel scores them.

- Page: https://adminmrobo.github.io/karpathy_method_korean/index.en.html
- Audience: people new to AI (you can read it without knowing code or formulas)

## Language

This series is available in the original Korean and in six translated editions.

- To choose: pick from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. If you enter through a translated address, it opens as is.
- Add `?lang=en` (and so on) to the end of the address to open it directly in that language.
- Language edition files are named in the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Korean verification — five findings

| Stage | What I did with Korean | Result |
|---|---|---|
| 1 micrograd | Classify Korean reviews as positive or negative, scored on 1,000 unseen reviews | 51.8% → 64.5% |
| 2 makemore | Write new one-line reviews using 27,412 reviews of 4 to 12 characters | 1,791 candidate characters → about 27 |
| 3 minbpe | Training a tokenizer on Korean and trying different vocabulary sizes | The same 21 characters: 53 / 11 / 6 tokens |
| 4 nanoGPT | Training GPT on 1.11 million characters of reviews | 2,140 candidate characters → about 31 |
| 7 nanochat | Train a 32,768-entry tokenizer on 200,000 reviews | 5 s · 2.45 chars per token |

Measured: lab cloud environment (2 CPU cores, 8 GB memory, PyTorch CPU run), 2026-11-19. Times vary by environment.

## Folder

| Path | Content |
|---|---|
| `index.html` | Explainer page (single file, including knowledge index and package) |
| `data/measurements.json` | All measured values and conditions on the page |
| `experiments/` | Scripts used for the measurements (run inside each repository folder) |
| `kg/` | Knowledge index source (`kg.json`·`refs.json`·`meta.json`) and check report |
| `cover_manifest.json` | Link file for the cover status board |
| `image_spec.md` | Figure specifications for the cover and scenes (16-bit RPG pixel art) |

## Run again

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Sources and license

- Code: [github.com/karpathy](https://github.com/karpathy) each repository (MIT)
- Korean data: NAVER movie reviews NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Character names, settings, and illustrations © Ahn Sangsun

Text · Ahn Sangsun ([About](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · CEO, M-Robo Inc.

---

<a id="zh"></a>

# 卡帕西的方法——用韩语数据验证

Seven free learning repositories released by Andrej Karpathy (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat),
run by the lab on CPU without a GPU, and checked with **200,000 Naver movie reviews (NSMC)** to see what changes in Korean — a commentary page.
Interns Sia and Moa present in front of the lab members (Dr., assistant Haru, the Fruit Fly Researcher, the Abacus Bot), and an undisclosed panel scores it.

- Page: https://adminmrobo.github.io/karpathy_method_korean/index.zh.html
- Audience: people new to AI (readable without knowing code or formulas)

## Language

This series can be viewed in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. The chosen language is remembered in the browser.
- Auto switch: on first visiting a Korean page, if the browser language is supported, it moves to that language edition. Opening a translated address opens it as is.
- Append `?lang=en` (and the like) to the address to open that language directly.
- Language edition files take the form `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Korean verification — five findings

| 阶段 | 用韩语做了什么 | 结果 |
|---|---|---|
| 1 micrograd | 判断评论是正面还是负面，用从未见过的1,000条评论评分 | 51.8% → 64.5% |
| 2 makemore | 用27,412条4~12个字的一句话短评写出新的一句话短评 | 候选1,791种 → 约27个 |
| 3 minbpe | 用韩语训练分词器，改变词表大小对比 | The same 21 characters are 53 / 11 / 6 tokens |
| 4 nanoGPT | 用 111万字的评论训练 GPT | 候选2,140种 → 约31个 |
| 7 nanochat | 用20万条评论训练32,768条词表的分词器 | 5 秒 · 每词元 2.45 字 |

Measured: lab cloud work environment (2 CPU cores, 8 GB memory, PyTorch CPU execution), 2026-11-19. Times vary by environment.

## Folder

| Path | 内容 |
|---|---|
| `index.html` | Commentary page (single file, including knowledge index and bundle) |
| `data/measurements.json` | All measured values and conditions on the page |
| `experiments/` | Scripts used for the measurements (run inside each repository folder) |
| `kg/` | Original knowledge index (`kg.json`·`refs.json`·`meta.json`) and check report |
| `cover_manifest.json` | Link file for the cover status board |
| `image_spec.md` | Cover and scene image specifications (16-bit RPG pixel art) |

## Run again

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Sources and license

- Code: [github.com/karpathy](https://github.com/karpathy) each repository (MIT)
- Korean data: Naver Movie Reviews NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Character names, settings, and illustrations © Ahn Sangsun

Text · Ahn Sangsun ([About](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · CEO, M-Robo Inc.

---

<a id="ja"></a>

# カパシーの方法論 — 韓国語データで検証する

アンドレイ・カパシーが公開した無料の学習リポジトリ7つ（micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat）を、
研究所が GPU のない CPU で直接動かし、**ネイバー映画レビュー（NSMC）20万件**で韓国語では何が違うのかを検証した解説ページです。
インターンのシア・モアが研究所の仲間（博士・助手ハル・ショウジョウバエ研究員・アバボット）の前で発表し、非公開の評価団が点数をつけます。

- ページ: https://adminmrobo.github.io/karpathy_method_korean/index.ja.html
- 対象: AIに初めて触れる方（コードや数式を知らなくても読めます）

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの 🌐 言語選択ボックスか、右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## 韓国語での検証 — 五つの発見

| 段階 | 韓国語でやったこと | 結果 |
|---|---|---|
| 1 micrograd | レビューの肯定・否定を当てる。初見のレビュー1,000件で採点 | 51.8% → 64.5% |
| 2 makemore | 4〜12字の一行評27,412件で新しい一行評を作る | 候補 1,791種 → 約27個 |
| 3 minbpe | 韓国語でトークナイザーを学習し、語彙サイズを変えてみる | 同じ21字が 53 / 11 / 6 トークン |
| 4 nanoGPT | レビュー111万字でGPTを学習 | 候補 2,140種 → 約31個 |
| 7 nanochat | レビュー20万件で語彙32,768のトークナイザーを学習 | 5秒 · トークンあたり 2.45字 |

測定: 研究室のクラウド作業環境（CPU 2コア・メモリ 8GB、PyTorch CPU 実行）、2026-11-19。時間は環境ごとに異なります。

## フォルダ

| パス | 内容 |
|---|---|
| `index.html` | 解説ページ（単一ファイル、知識索引・パッケージを含む） |
| `data/measurements.json` | ページのすべての測定値と条件 |
| `experiments/` | 測定に使ったスクリプト（各リポジトリのフォルダ内で実行） |
| `kg/` | 知識索引の原本（`kg.json`・`refs.json`・`meta.json`）と点検報告 |
| `cover_manifest.json` | 表紙の現況ボードへの接続ファイル |
| `image_spec.md` | 表紙・場面の絵の仕様書（16ビット RPG ドット絵） |

## もう一度動かしてみる

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## 出典とライセンス

- コード: [github.com/karpathy](https://github.com/karpathy) 各リポジトリ（MIT）
- 韓国語データ: ネイバー映画レビュー NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc)（CC0 1.0）
- キャラクター名・設定・絵 © アン・サンソン

文 · アン・サンソン（[紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)） · M-Robo株式会社 代表

---

<a id="uz"></a>

# Karpatining metodologiyasi — Koreys ma’lumotlarida sinab ko‘rish

Andrej Karpati ochiq qilgan bepul o‘quv omborlari 7 ta (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat)ni
laboratoriya GPU’siz CPU’da bevosita ishga tushirdi va **Naver kino sharhlari (NSMC) 200 ming ta** bilan koreys tilida nima o‘zgarishini tekshirgan tahlil sahifasi.
Stajyorlar Sia va Moa laboratoriya a’zolari (Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot) oldida taqdimot qiladi, nomaʼlum baholovchilar ball qo‘yadi.

- Sahifa: https://adminmrobo.github.io/karpathy_method_korean/index.uz.html
- Kimlar uchun: sun’iy intellektni birinchi marta o‘rganayotganlar (kod va formulalarni bilmasangiz ham o‘qiy olasiz)

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet tilidagi variantda ko‘rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxati yoki pastki o‘ng burchakdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreys sahifasiga birinchi marta kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi variantga o‘tiladi. Tarjima manziliga kirsangiz, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Koreys tilida tekshiruv — besh xulosa

| Bosqich | Koreys tilida nima qilindi | Natija |
|---|---|---|
| 1 micrograd | Kino sharhining ijobiy/salbiy ekanini topish, koʻrilmagan 1 000 sharh bilan baholash | 51.8% → 64.5% |
| 2 makemore | 4–12 belgili 27 412 ta bir qatorli sharh bilan yangi bir qatorli sharh yaratish | Nomzodlar 1 791 ta → taxminan 27 ta |
| 3 minbpe | Koreys tilida tokenizer o‘rgatish, lug‘at hajmini o‘zgartirib ko‘rish | Xuddi shu 21 belgi 53 / 11 / 6 token |
| 4 nanoGPT | Huấn luyện GPT bằng 1.11 triệu chữ bình luận | Nomzodlar 2 140 ta → taxminan 31 ta |
| 7 nanochat | 200 ming sharh bilan 32 768 lugʻatli tokenizator oʻrgatish | 5 soniya · tokenga 2,45 belgi |

O‘lchov: laboratoriya bulut muhiti (CPU 2 yadro·RAM 8 GB, PyTorch CPU ishga tushirish), 2026-11-19. Vaqt muhitga qarab farq qiladi.

## Papka

| Yo‘l | Mazmun |
|---|---|
| `index.html` | Tahlil sahifasi (yagona fayl, bilimlar indeksi va to‘plam bilan) |
| `data/measurements.json` | Sahifadagi barcha o‘lchov qiymatlari va shartlari |
| `experiments/` | O‘lchovda ishlatilgan skriptlar (har bir ombor papkasida ishga tushiriladi) |
| `kg/` | Bilimlar indeksi asl nusxasi (`kg.json`·`refs.json`·`meta.json`) va tekshiruv hisoboti |
| `cover_manifest.json` | Muqova holati paneli bog‘lanish fayli |
| `image_spec.md` | Muqova va sahna rasm tavsifi (16-bit RPG piksel san’ati) |

## Qayta ko‘rib chiqish

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Manba va litsenziya

- Kod: [github.com/karpathy](https://github.com/karpathy) har bir ombor (MIT)
- Koreys ma’lumotlari: Naver kino sharhlari NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Qahramonlar nomi·sozlamasi·rasmlar © An Sangsun

Matn · An Sangsun ([tanishtiruv](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · M-Robo kompaniyasi rahbari

---

<a id="ru"></a>

# Каждый шаг Карпати — проверено на корейских данных

Семь бесплатных учебных репозиториев, которые открыл Андрей Карпати (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat),
этот разбор — проверка того, что меняется для корейского языка: лаборатория запускала их на CPU без GPU и использовала **200 000 отзывов о фильмах с Naver (NSMC)**.
Стажёрки Сия и Моа выступают перед сотрудниками лаборатории (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот), а оценку ставит закрытая группа экспертов.

- Страница: https://adminmrobo.github.io/karpathy_method_korean/index.ru.html
- Для кого: тех, кто впервые знакомится с ИИ (читать можно без знания кода и формул)

## Язык

Эта серия доступна на корейском оригинале и на 6 переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 языка или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница перейдёт на версию на этом языке. Если вы открыли адрес перевода, он откроется сразу.
- Добавьте в конец адреса `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Проверка на корейских данных — пять выводов

| Этап | Что сделано на корейском | Результат |
|---|---|---|
| 1 micrograd | Угадывание позитив/негатив по кинорецензиям, проверка на 1 000 незнакомых рецензий | 51.8% → 64.5% |
| 2 makemore | Придумать новые однострочные отзывы по 27 412 коротким отзывам (4–12 символов) | Выбор 1 791 вида символов → около 27 |
| 3 minbpe | Обучение токенизатора на корейском, опыт с размером словаря | Одна и та же фраза из 21 символа: 53 / 11 / 6 токенов |
| 4 nanoGPT | Huấn luyện GPT bằng 1.11 triệu chữ bình luận | Выбор 2 140 видов символов → около 31 |
| 7 nanochat | Обучить токенизатор со словарём 32 768 на 200 тыс. отзывов | 5 с · 2,45 символа на токен |

Измерения: облачная среда лаборатории (CPU 2 ядра, 8 ГБ ОЗУ, PyTorch на CPU), 2026-11-19. Время зависит от среды.

## Папка

| Путь | Содержание |
|---|---|
| `index.html` | Страница разбора (один файл, с указателем знаний и пакетом) |
| `data/measurements.json` | Все измеренные значения страницы и условия измерений |
| `experiments/` | Скрипты измерений (запускаются из папки каждого репозитория) |
| `kg/` | Исходные файлы указателя знаний (`kg.json`·`refs.json`·`meta.json`) и отчёт проверки |
| `cover_manifest.json` | Связующий файл сводной таблицы обложки |
| `image_spec.md` | Описание обложки и иллюстраций сцен (пиксель-арт в стиле RPG 16-bit) |

## Повторить измерения

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Источники и лицензии

- Код: [github.com/karpathy](https://github.com/karpathy), репозитории (MIT)
- Корейские данные: отзывы о фильмах Naver NSMC — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Имена персонажей, сюжет и иллюстрации © Ан Сансун

Текст · Ан Сансун ([о себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · генеральный директор M-Robo

---

<a id="vi"></a>

# Phương pháp của Karpathy — kiểm chứng trên dữ liệu tiếng Hàn

Bảy kho học tập miễn phí mà Andrej Karpathy công khai (micrograd → makemore → minbpe → nanoGPT → build-nanogpt → llm.c → nanochat)
là trang giải thích do Viện nghiên cứu chạy trực tiếp trên CPU không có GPU, và kiểm chứng xem với tiếng Hàn thì điều gì thay đổi bằng **200 nghìn đánh giá phim của Naver (NSMC)**.
Thực tập sinh Sia và Moa trình bày trước mọi người trong viện (Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm, AbaBot), và hội đồng chấm bí mật sẽ cho điểm.

- Trang: https://adminmrobo.github.io/karpathy_method_korean/index.vi.html
- Đối tượng: người mới tiếp cận AI (đọc được cả khi không biết mã hay công thức)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở ô 🌐 ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu mở trang tiếng Hàn, nếu ngôn ngữ trình duyệt là một ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Mở bằng địa chỉ bản dịch thì giữ nguyên.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/karpathy_method_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Kiểm chứng tiếng Hàn — năm phát hiện

| Bước | Việc đã làm với tiếng Hàn | Kết quả |
|---|---|---|
| 1 micrograd | Đoán đánh giá tích cực·tiêu cực của bình luận, chấm điểm trên 1.000 bình luận chưa từng thấy | 51.8% → 64.5% |
| 2 makemore | Viết bình luận mới từ 27.412 câu đánh giá 4~12 ký tự | Ứng viên 1.791 → khoảng 27 |
| 3 minbpe | Học bộ token tiếng Hàn, thử thay đổi kích thước từ điển | Cùng 21 ký tự cho 53 / 11 / 6 token |
| 4 nanoGPT | Huấn luyện GPT bằng 1.11 triệu chữ bình luận | Ứng viên 2.140 → khoảng 31 |
| 7 nanochat | Học bộ token với từ điển 32.768 từ trên 200 nghìn bình luận | 5 giây · 2,45 ký tự mỗi token |

Đo đạc: môi trường làm việc đám mây của phòng thí nghiệm (CPU 2 nhân·RAM 8GB, chạy PyTorch CPU), ngày 19-11-2026. Thời gian tùy môi trường.

## Thư mục

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang giải thích (một tệp, gồm chỉ mục tri thức·gói) |
| `data/measurements.json` | Tất cả giá trị đo và điều kiện trên trang |
| `experiments/` | Mã kịch bản đã dùng để đo (chạy trong thư mục từng kho) |
| `kg/` | Bản gốc chỉ mục tri thức (`kg.json`·`refs.json`·`meta.json`) và báo cáo kiểm tra |
| `cover_manifest.json` | Tệp liên kết bảng điều khiển bìa |
| `image_spec.md` | Bản đặc tả hình bìa·cảnh (pixel art RPG 16-bit) |

## Chạy lại để xem

```bash
git clone https://github.com/e9t/nsmc && python3 experiments/00_prepare_nsmc.py nsmc/ratings.txt
# makemore (한국어 한 줄 평)
python makemore.py -i short_reviews.txt -o out_ko --type transformer --max-steps 2001 --device cpu --seed 3407
# nanoGPT (설명서의 CPU 설정, 데이터만 한국어로)
python train.py config/train_shakespeare_char.py --dataset=nsmc_char --device=cpu --compile=False --eval_iters=20 \
  --block_size=64 --batch_size=12 --n_layer=4 --n_head=4 --n_embd=128 --max_iters=2000 --lr_decay_iters=2000 --dropout=0.0
```

## Nguồn và giấy phép

- Mã: [github.com/karpathy](https://github.com/karpathy) các kho (MIT)
- Dữ liệu tiếng Hàn: NSMC bình luận phim Naver — [github.com/e9t/nsmc](https://github.com/e9t/nsmc) (CC0 1.0)
- Tên nhân vật·thiết lập·hình vẽ © Ahn Sangsun

Bài viết · Ahn Sangsun ([Giới thiệu](https://adminmrobo.github.io/who_am_i/who_am_i.html)) · Giám đốc điều hành M-Robo
