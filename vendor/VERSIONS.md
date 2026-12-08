# vendor/ の中身（版・取得元・SHA-256）

このビューアは外部の CDN から部品を読み込みません。必要な部品はこのフォルダに同梱しています。
差し替えたときは、この表の版とハッシュも必ず直してください（手元の確認で照合しています）。

最終更新: 2026-12-08（v1.9.7-q）

| ファイル | 版 | 取得元 | SHA-256 |
|---|---|---|---|
| `maplibre-gl.js` | MapLibre GL JS 5.24.1 | npm `maplibre-gl@5.24.1` の `dist/maplibre-gl.js`（無改造） | `a9c9e2aa36d4d5b63b131f27c1272f1a28883eeecc0eddd1e0dbfae4033bc7c9` |
| `maplibre-gl.css` | MapLibre GL JS 5.24.1 | npm `maplibre-gl@5.24.1` の `dist/maplibre-gl.css`（無改造。5.24.0 と同じバイト列） | `ab1e70d59ec40465bae7e7030da2f3ccf28133fd502e62bd598eefbadfd7a732` |
| `maplibre-gl-LICENSE.txt` | 同上 | npm `maplibre-gl@5.24.1` の `LICENSE.txt` | `ee5fc05a0677eaf69601d2c7db0d9ecd6cc27c3abc1d0733bc9ed34707cf8ef2` |
| `maplibre-contour-numpng.min.js` | maplibre-contour 0.1.0 相当・数値 PNG 対応版（commit `1fee70c`、2025-08-17） | GitHub `qchizu/maplibre-contour-adding-Numerical-PNG-Tile` の `dist/index.min.js`（このビューアでは無改造） | `03523a05138a74d33450d0e9b01c7ecca196c57e2098b1c02fc4e2f93dea7391` |
| `maplibre-contour-LICENSE.txt` | 同上 | 同上（BSD-3-Clause） | `b4a3261f4af65db24e6a2ca23093ac25619e6fe0b5ca5ec75fb09a49817b5c8d` |
| `fonts/Noto Sans Regular/0-255.pbf` | Noto Sans Regular のグリフ（0〜255） | `https://demotiles.maplibre.org/font/Noto Sans Regular/0-255.pbf`（MapLibre のデモ配信から 1 回だけ取得。SIL Open Font License 1.1） | `ef1f38a3f1978591e846e9eaddf8a54f7047f546fc6aaed7872cc53151a5de78` |

## MapLibre GL JS

- npm の配布物 `maplibre-gl-5.24.1.tgz` を取り、registry の `dist.integrity`
  （`sha512-HyiYBwtsbk3L1n1EPLJHWqdoyMiF80n7tEYXFZyu2m1TjvaNx6KMLiFeDdmszt1/mq2zvsR1TJuX/NMu5BonXQ==`）と一致することを確かめてから取り出した。
- 5.24.1 にした理由: 公開済みの脆弱性 **GHSA-jrc7-96c5-q579 / CVE-2026-85061**
  （`DOM.sanitize()` が続けて並んだ危険な属性を取りこぼす。出典（attribution）の文が対象。影響は 5.24.1 未満と 6.0.0〜6.4.0）。
  直しは 5.24.1 と 6.4.1 に入っている（PR #8189）。
  このビューアでは、出典に入るのは固定の文と、`esc()` で無害化した利用者の入力だけなので、悪用の経路は見つかっていない。
- v1.9-q〜v1.9.6-q の 5.24.0 は、npm `maplibre-gl@5.24.0` の `dist/` とバイト単位で一致していた（2026-12-08 確認）。
- 6 系への移行は、変更が大きいので別に検討する。

## maplibre-contour（数値 PNG 対応版）

- 元は [onthegomap/maplibre-contour](https://github.com/onthegomap/maplibre-contour)（Michael Barry、BSD-3-Clause）。
- qchizu 版（[qchizu/maplibre-contour-adding-Numerical-PNG-Tile](https://github.com/qchizu/maplibre-contour-adding-Numerical-PNG-Tile)）は、
  元の版に次を足したもの。npm に無いので、ビルド済みの `dist/index.min.js` をそのまま置いている。
  - `encoding: "numpng"`（地理院方式の数値 PNG 標高タイル）の復号
  - 周りの 8 枚の標高タイルのうち、外側が 404 でも等高線を作り続ける（中央の 404 だけで中止）。
    範囲の限られた DEM（能登）で外周が全滅しないため
- このビューアでのファイルへの改造は無い。左右の地図で標高データを共有するときの不具合
  （返したバッファが Worker へ移されて片側の等高線が消える）は、`index.html` の `contourProtocolShared()` で
  **返すたびにコピーする**ことで避けている（部品は直していない）。
- 取り込んだのは v1.7-q（2025 年）。v1.7-q の記録 `README_v1.7-q.md` §4 にも同じ版とハッシュがある。
