# 眼画像の SIFT / NBNN

2014 年に始めた眼画像向けの SIFT + NBNN です。処理の骨格は `nn_sift` と同じで、切り出し、色 SIFT、描画のシェルが眼画像用に分かれています。診断器ではありません。保守していません。

## 使い方

```bash
sh ex_file.sh good_data bad_data
```

## 主なファイル

- `sift_sh_NBNN.py` `sift_sh_NBNN_file.py` 分類
- `get_desc.cpp` `get_descriptor.py` 記述子
- `nbnn.cpp` `k-nn1.hpp` `3class.cpp` 近傍と 3 クラス
- `cut_center.sh` `color_sift.sh` `le_color_sift.sh` 前処理
- `draw.py` `draw_file.py` `draw_average_file.py` `draw_segment_file.py` 図
- `ex.sh` `ex_file_random.sh` `test.sh` 実験の入口

画像そのものは含めていません。
