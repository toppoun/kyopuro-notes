VS Codeで使用する競技プログラミング用のC++スニペット。

定型的な処理を素早く展開し、問題固有の考察・実装に集中する。

## 早見表

| prefix | 用途 |
|---|---|
| `rep` | 0-indexedループ |
| `rep1` | 1-indexedループ |
| `repll` | ll型ループ |
| `rrep` | 逆順ループ |
| `all` | 全要素のイテレータ範囲 |
| `rall` | 全要素の逆順イテレータ範囲 |
| `vin` | vectorの入力 |
| `lb` | lower_boundのイテレータ |
| `ub` | upper_boundのイテレータ |
| `lbi` | lower_boundのインデックス |
| `ubi` | upper_boundのインデックス |
| `bounds` | lower / upper関数の定義 |
| `lambda` | ラムダ式 |
| `inside` | グリッドの範囲判定 |
| `os` | 自作構造体の出力演算子 |

## ループ

### rep

0-indexedで0からn-1まで走査する。

```cpp
for (int i = 0; i < n; i++) {

}
```

### rep1

1-indexedで1からnまで走査する。

```cpp
for (int i = 1; i <= n; i++) {

}
```

### repll

ループ変数をll型にする。

```cpp
for (ll i = 0; i < n; i++) {

}
```

### rrep

n-1から0まで逆順に走査する。

Suffixの構築やDPの降順更新などで使う。

```cpp
for (int i = n - 1; i >= 0; i--) {

}
```

nは符号付き整数を想定する。

## イテレータ

### all

```cpp
v.begin(), v.end()
```

使用例。

```cpp
sort(v.begin(), v.end());
reverse(v.begin(), v.end());
```

### rall

```cpp
v.rbegin(), v.rend()
```

使用例：降順ソート。

```cpp
sort(v.rbegin(), v.rend());
```

## 入力

### vin

vectorの全要素を入力する。

```cpp
for (auto& x : a) cin >> x;
```

## 二分探索

探索対象は昇順ソート済みであること。

### lb / ub

イテレータを取得する。

| prefix | 取得する位置 |
|---|---|
| `lb` | x以上の最小値 |
| `ub` | xより大きい最小値 |

```cpp
lower_bound(v.begin(), v.end(), x)
upper_bound(v.begin(), v.end(), x)
```

該当する要素が存在しない場合はv.end()を返す。

### lbi / ubi

インデックスを取得する。

```cpp
(int)(lower_bound(v.begin(), v.end(), x) - v.begin())
(int)(upper_bound(v.begin(), v.end(), x) - v.begin())
```

| 欲しい値 | 使用するスニペット |
|---|---|
| x以上の最小値 | `lbi` |
| xより大きい最小値 | `ubi` |
| x未満の最大値 | `lbi` から1を引く |
| x以下の最大値 | `ubi` から1を引く |

取得したインデックスが有効な範囲にあるか確認する。

### bounds

同じ配列に対して繰り返し二分探索する場合に使う。

```cpp
auto lower = [&](ll x) -> int {
    return lower_bound(a.begin(), a.end(), x) - a.begin();
};
auto upper = [&](ll x) -> int {
    return upper_bound(a.begin(), a.end(), x) - a.begin();
};
```

インデックス取得。

| 欲しい値 | 計算式 |
|---|---|
| x以上の最小値 | `lower(x)` |
| xより大きい最小値 | `upper(x)` |
| x未満の最大値 | `lower(x) - 1` |
| x以下の最大値 | `upper(x) - 1` |

個数計算。

| 条件 | 個数 |
|---|---|
| x未満 | `lower(x)` |
| x以下 | `upper(x)` |
| x以上 | `n - lower(x)` |
| xより大きい | `n - upper(x)` |
| xと等しい | `upper(x) - lower(x)` |

範囲内の個数計算。

| 条件 | 個数 |
|---|---|
| L以上R以下 | `upper(R) - lower(L)` |
| L以上R未満 | `lower(R) - lower(L)` |
| Lより大きくR以下 | `upper(R) - upper(L)` |
| Lより大きくR未満 | `lower(R) - upper(L)` |

L < R を前提とする。
L == R の場合、閉区間以外は0として扱う。

個数計算では半開区間の境界の差を取るため、
+1や-1は不要。

## ラムダ式

### lambda

main内で補助関数を定義する。

```cpp
auto f = [&](ll x) -> ll {

};
```

主な用途。

- クエリ処理
- 答えの二分探索の判定関数
- コストの計算
- 複雑な処理の関数化

外側の変数を参照できるため、
前計算した配列などを引数として渡す必要がない。

## グリッド

### inside

グリッド内の座標かどうかを判定する。

```cpp
auto inside = [&](int r, int c) -> bool {
    return 0 <= r && r < h && 0 <= c && c < w;
};
```

DIR4 / DIR8と組み合わせて使う。

```cpp
for (auto [dr, dc] : DIR4) {
    int nr = r + dr;
    int nc = c + dc;

    if (!inside(nr, nc)) continue;

    // 移動先の処理
}
```

BFS、DFS、隣接マスの探索などで使用する。

DIR4 / DIR8はC++の基本テンプレートに定義しておく。

## デバッグ

### os

自作構造体の出力演算子を定義する。

```cpp
struct state {
    int level;
    ll cost;
};

ostream& operator<<(ostream& os, const state& s) {
    return os << "(" << s.level << ", " << s.cost << ")";
}
```

atcのdebug.hppで自作構造体を出力する際に使える。

## スニペットの管理方針

### テンプレート

常に使用できる状態にしておきたいもの。

- 型エイリアス
- INF / LINF / MOD
- DIR4 / DIR8
- debug.hpp
- 高速入出力

### スニペット

定型的だが、問題ごとに変数や引数が変わるもの。

- ループ
- 入力
- イテレータ
- 二分探索
- ラムダ式
- 範囲判定

### kyopuro-notes

原理・適用条件・実装方法を確認したいもの。

- BFS / DFS
- DP
- 累積和
- 二分探索
- Union-Find
- Segment Tree

実際に精進やコンテストで繰り返し書いた処理を
必要に応じてスニペットに追加する。

## 関連

- [ラムダ式](ラムダ式.md)：`lambda`
- [sort-search](sort-search.md)：`all`, `rall`
- [lower_bound, upper_bound](lower_bound,%20upper_bound.md)：`lb`, `ub`, `lbi`, `ubi`, `bounds`
- [vector-array](vector-array.md)：`vin`
- [BFS](../分野/グラフ/BFS.md)：`inside`
- [DFS](../分野/グラフ/DFS.md)：`inside`
- [二分探索（答えを探すタイプ）](../分野/探索/二分探索（答えを探すタイプ）.md)：`lambda`, `bounds`
- [prefix-suffix](../分野/配列・区間/prefix-suffix.md)：`rep`, `rrep`
- [自作構造体のdebug出力](../自作構造体のdebug出力.md)：`os`