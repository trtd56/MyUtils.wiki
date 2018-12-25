## Web

### 読み物
- [深層学習による非滑らかな関数の推定](https://pt.slideshare.net/masaakiimaizumi1/ss-87969960)
- [文は何で構成されているか？](http://www004.upp.so-net.ne.jp/kaysaka/draft/5g-kosei.htm)
- [対話モデルの訓練/評価フレームワーク ParlAI がすごい](http://deeplearning.hatenablog.com/entry/parlai)
- [Sorry I didn’t get that!](https://building.lang.ai/sorry-i-didnt-get-that-how-to-understand-what-your-users-want-a90c7ca18a8f)
  - チャットボットのストーリーを教師無しで作る
- [TIS、自然言語処理・機械学習向けデータ作成ツール「doccano」をOSSで公開](https://www.tis.co.jp/news/2018/tis_news/20181106_1.html)
- [An Overview of Multi-Task Learning in Deep Neural Networks](http://ruder.io/multi-task/)
- [Andrew先生インタビューのまとめ](https://t.co/vYFKG7t2Bm)
- [Frontiers in Natural Language Processing Expert Responses](https://docs.google.com/document/d/18NoNdArdzDLJFQGBMVMsQ-iLOowP1XXDaSVRmYN0IyM/edit)
  - 現在のNLPにおける課題のまとめ

### 動画
- [Youtube CS224N](https://www.youtube.com/playlist?list=PL3FW7Lu3i5Jsnh1rnUwq_TcylNr7EkRe6)
- [Youtube 自然言語プロジェクトの勘所](https://www.youtube.com/watch?v=jpWqz85F_4Y&list=PLBmcuObd5An7oE73XacDNJ3ZxO82ogc6j&app=desktop)
- [Youtube Kaggle芸人](https://www.youtube.com/watch?v=jm8IBBKNeA4&feature=youtu.be)
- [Youtube Andrew先生の講義](https://www.youtube.com/watch?v=NKpuX_yzdYs)
- [How to Win a Data Science Competition: Learn from Top Kagglers](https://www.coursera.org/learn/competitive-data-science)
- [BigQueryでKaggle入門](https://www.youtube.com/playlist?list=PLkBjLQIGEjJl0UNGLFBZ309WmLuY9sq77)

### 実装
- [Graph Convolutionを自然言語処理に応用する](https://medium.com/programming-soda/graph-convolutionを自然言語処理に応用する-part1-b792d53c4c18)
  - [SCDV](https://qiita.com/fufufukakaka/items/a7316273908a7c400868)と組み合わせるのが良さそう
- [機械学習で便利なluigiフレームワークの紹介](https://www.m3tech.blog/entry/2018/10/17/105115)
  - 遺伝的アルゴリズムでパイプラインを構築してくれる[tpot](https://github.com/EpistasisLab/tpot)も合わせて読みたい
- [pytorchチュートリアル](https://github.com/pukkapies/dl-imperial-maths/tree/master/pytorch-tutorial)
- [生TensorFlow七転八倒記](https://tjo.hatenablog.com/entry/2017/09/25/190000)
- [自然言語処理 100本ノック](http://www.cl.ecei.tohoku.ac.jp/nlp100/)
- [numpy 100本ノック](https://github.com/rougier/numpy-100)
- [pandas 100本ノック](https://github.com/ajcr/100-pandas-puzzles)
- [Kaggle Ensembling Guide](https://mlwave.com/kaggle-ensembling-guide/)

## ツール
- [Kubeflow Pipeline](https://github.com/kubeflow/pipelines/wiki)
- NLPモデル構築用ライブラリ
  - [allennlp](https://githubja.com/allenai/allennlp)([ELMo](https://hironsan.hatenablog.com/entry/named-entity-recognition-with-elmo)で試す？)
  - [pytext](https://github.com/facebookresearch/pytext)
- 開発環境
  - docker
  - SQL, BigQuery
- python
  - [xonsh](https://qiita.com/raragiko/items/8478a4253f4af3d2edfb)
  - [matplotlibチートシート](https://qiita.com/skotaro/items/08dc0b8c5704c94eafb9)
  - [dask(並列処理)](http://cocodrips.hateblo.jp/entry/2018/12/18/201752)

## 論文

### ウォッチ
- [arXiv(Computation and Language)](https://arxiv.org/list/cs.CL/recent)
- [arXivTimes](https://github.com/arXivTimes/arXivTimes)
- [arXivTimes Indicator](https://arxivtimes.herokuapp.com/)
- [OpenReview](https://openreview.net/)
- [Paper Survey](http://shunk031.me/paper-survey/summary/)

### 注目
- [From Neural Re-Ranking to Neural Ranking: Learning a Sparse Representation for Inverted Indexing](https://dl.acm.org/citation.cfm?id=3271800)
  - 高速・高精度なニューラル検索モデルSNRM
  - 従来のニューラル検索は高速なモデルのre-rankerでしか効率的に検索できなかった問題を解決
  - クエリと文書のスパース表現(20k次元/reluで出力)を獲得して，非ゼロ要素を潜在単語と考えて転置インデクスに登録
  - 検索時はスパース表現の内積→非ゼロの部分のみ転置インデクスを使って効率的に計算可
  - 提案のみでクエリ尤度(QL)＋re-rankerに匹敵，PRFを使うと上回る，速度もQLモデルに匹敵
  - 学習はsparsity objective（スパース表現のL1ノルムの最小化）とhinge-loss
  - スパース表現の非ゼロ要素は，クエリで平均3～4次元，文書は平均100～130次元ぐらいまで圧縮可（なので早い）
  - スパース表現の作り方はword embからn-gram表現にして全結合層，average-pooling，reluとシンプルで強力
- [Pathologies of Neural Models Make Interpretations Difficult](https://arxiv.org/abs/1804.07781)
  - モデルが自然言語を理解しているか検証した研究
  - 「重要でない単語」を落として何が残るかをみる(意味不明な単語が残るが、モデルの確信度は高い？)
  - 欠損した入力に対してはエントロピーを高くする正則化を行なうことで、精度を維持したまま解釈性を上げる手法を提案
- [Knows When it Doesn’t Know: Deep Abstaining Classifiers](https://openreview.net/forum?id=rJxF73R9tX)  
  - 学習データに含まれるノイズの影響を軽減する手法
  - 分類クラスに「不要クラス」を一つ追加
  - 既存のsoftmaxに不要クラス確率を組み込んだ式＋捨てすぎ抑制の項というloss
  - KNBコーパスでOtherラベル判定とかで試せそう？
- [Unsupervised Transfer Learning for Spoken Language Understanding in Intelligent Agents](https://arxiv.org/pdf/1811.05370.pdf)
  - 対話システムで、ラベルなしデータを有効に使う研究
  - ラベルなしの発話テキストでELMo(簡素版)を学習
  - 学習後、 発話意図/エンティティ推定のモデルに組み込み転移学習させる(ULMFiT)
- [Rationalizing Neural Predictions](http://www.anthology.aclweb.org/D/D16/D16-1011.pdf)
  - モデルが判断した過程を示す事ができる手法
  - ブラックボックス化された機械学習モデルの判断根拠の見える化を期待
- [SDCV](https://arxiv.org/pdf/1612.06778.pdf)
- [Statistical QA - Classifier vs. Re-ranker](https://pdfs.semanticscholar.org/c255/83d3623be2babfd7c3bfbb056573141c7071.pdf)