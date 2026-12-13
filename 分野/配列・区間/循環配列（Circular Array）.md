
配列の末尾と先頭がつながっているものとして扱う。

配列を実際に回転させず、剰余やオフセットによってインデックスを管理する。

## 判別

- 配列の末尾から先頭に戻る。
- 配列全体の回転操作が繰り返される。
- 円環状に並んだ要素を扱う。
- 先頭と末尾が隣接している。
- 円環上の連続区間を調べたい。
- 同じ配列を繰り返した数列を扱う。

## 基本原理

```text
通常の配列

[ A, B, C, D, E ]

循環配列

    A ─ B
   /     \
  E       C
   \     /
      D
```

インデックスは `0-indexed` とする。

配列の長さを `n` とすると、
インデックスを `n` で割った余りによって
循環する位置を取得できる。

以下、`n >= 1` を前提とする。

## 基本的なインデックス操作

### 次の要素

```cpp
int next = (i + 1) % n;
```

### 前の要素

```cpp
int prev = (i - 1 + n) % n;
```

### K個先の要素

```cpp
int next = (i + k % n) % n;
```

`k >= 0` を前提とする。

### K個前の要素

```cpp
int prev = (i - k % n + n) % n;
```

### 負のインデックスにも対応する

C++では負の数に対する剰余が負になることがある。

```cpp
auto norm = [&](ll x) -> int {
    return (x % n + n) % n;
};
```

使用例。

```cpp
int next = norm(i + k);
int prev = norm(i - k);
```

`i + k` や `i - k` が `long long` の範囲内であることを前提とする。

## 配列の回転

### 左回転

先頭の要素を末尾に移動する。

```text
回転前
A B C D E

左に1回転
B C D E A

左に2回転
C D E A B
```

### 右回転

末尾の要素を先頭に移動する。

```text
回転前
A B C D E

右に1回転
E A B C D

右に2回転
D E A B C
```

## 実際に配列を回転する

`std::rotate` を使用する。

### 左にK回転

```cpp
int k = 2;
k %= n;

rotate(a.begin(), a.begin() + k, a.end());
```

### 右にK回転

```cpp
int k = 2;
k %= n;

rotate(a.begin(), a.end() - k, a.end());
```

どちらも `k >= 0` を前提とする。

時間計算量：O(N)

回転操作が少ない場合は、この方法で十分。

## オフセットによる回転管理

回転操作が何度も行われる場合、
配列そのものを変更せず、先頭の位置だけを管理する。

```text
元の配列

index   0  1  2  3  4
a       A  B  C  D  E

左に2回転

index   0  1  2  3  4
表示    C  D  E  A  B
実体    A  B  C  D  E

offset = 2
```

`offset` は、現在の先頭要素が
元の配列の何番目にあるかを表す。

### 初期化

```cpp
int offset = 0;
```

### 左にK回転

```cpp
offset = (offset + k % n) % n;
```

### 右にK回転

```cpp
offset = (offset - k % n + n) % n;
```

`k >= 0` を前提とする。

### 現在のインデックスから元のインデックスを取得

```cpp
int idx = (offset + i) % n;
```

### 元のインデックスから現在のインデックスを取得

```cpp
int idx = (i - offset + n) % n;
```

### 要素の取得

```cpp
auto x = a[(offset + i) % n];
```

### 要素の更新

```cpp
a[(offset + i) % n] = x;
```

### 要素の交換

```cpp
swap(
    a[(offset + i) % n],
    a[(offset + j) % n]
);
```

### 現在の配列を取得

```cpp
vector<int> b(n);

for (int i = 0; i < n; i++) {
    b[i] = a[(offset + i) % n];
}
```

| 操作 | 時間計算量 |
|---|---|
| 左回転 | O(1) |
| 右回転 | O(1) |
| 要素の取得 | O(1) |
| 要素の更新 | O(1) |
| 要素の交換 | O(1) |
| 配列全体の取得 | O(N) |

## 汎用テンプレート

回転操作、要素へのアクセス、更新をまとめて管理する。

```cpp
template<class T>
struct CircularArray {
    int n;
    int offset = 0;
    vector<T> a;

    CircularArray(vector<T> init)
        : n(ssize(init)), a(move(init)) {}

    int norm(ll x) const {
        return (x % n + n) % n;
    }

    // 現在の位置から元の配列の位置を取得
    int index(ll i) const {
        return norm(offset + i % n);
    }

    // 左回転
    void rotate_left(ll k = 1) {
        offset = norm(offset + k % n);
    }

    // 右回転
    void rotate_right(ll k = 1) {
        offset = norm(offset - k % n);
    }

    // 要素へのアクセス
    decltype(auto) operator[](ll i) {
        return a[index(i)];
    }

    decltype(auto) operator[](ll i) const {
        return a[index(i)];
    }

    // 元の配列の位置から現在の位置を取得
    int position(ll i) const {
        return norm(i % n - offset);
    }

    // 現在の配列を取得
    vector<T> get() const {
        vector<T> res;
        res.reserve(n);

        for (int i = 0; i < n; i++) {
            res.push_back((*this)[i]);
        }

        return res;
    }
};
```

空でない配列を渡すことを前提とする。

### 初期化

```cpp
vector<int> a = {10, 20, 30, 40, 50};

CircularArray<int> ca(a);
```

### 回転

```cpp
ca.rotate_left(2);
ca.rotate_right(1);
```

### 要素の取得

```cpp
cout << ca[0] << '\n';
cout << ca[1] << '\n';
```

### 要素の更新

```cpp
ca[0] = 100;
```

### 要素の交換

```cpp
swap(ca[0], ca[3]);
```

この交換例は `int` など通常の参照を返す要素型を対象とする。

### 配列全体の取得

```cpp
auto b = ca.get();
```

### 循環するインデックスへのアクセス

```cpp
auto first = ca[0];
auto last = ca[-1];
auto next = ca[n];
```

`ca[n]` は `ca[0]` と同じ要素になる。

### 使用できる操作

| コード | 意味 |
|---|---|
| `ca.rotate_left(k)` | 左にK回転 |
| `ca.rotate_right(k)` | 右にK回転 |
| `ca[i]` | 現在の位置iの要素 |
| `ca.index(i)` | 現在の位置から元の位置を取得 |
| `ca.position(i)` | 元の位置から現在の位置を取得 |
| `ca.get()` | 現在の配列を取得 |
| `ca.offset` | 現在の先頭の位置 |
| `ca.n` | 配列の長さ |

`ca.n`、`ca.offset`、`ca.a` は直接変更しない。

負の回転回数を指定した場合は、
反対方向への回転になる。

初期化：O(N)

回転・アクセス・更新：O(1)

配列全体の取得：O(N)

保持する配列の空間計算量：O(N)

## 配列を2倍にする

円環上の連続区間を扱いたい場合、
同じ配列を2つ連結すると便利。

```text
元の配列

A B C D E

2倍にした配列

A B C D E A B C D E
      └─────┘
       D E A
```

先頭と末尾をまたぐ区間も、
通常の連続区間として扱える。

### テンプレート

```cpp
vector<int> b(2 * n);

for (int i = 0; i < 2 * n; i++) {
    b[i] = a[i % n];
}
```

または、

```cpp
vector<int> b = a;
b.insert(b.end(), a.begin(), a.end());
```

時間計算量：O(N)

空間計算量：O(N)

## 円環上の連続区間

位置 `l` から時計回り（添字が増える方向）に
`len` 個の要素を取得する。

```cpp
vector<int> res;

for (int i = 0; i < len; i++) {
    res.push_back(a[(l + i) % n]);
}
```

`0 <= l < n`、`0 <= len <= n` を前提とする。

2倍にした配列を使用する場合。

```cpp
vector<int> res(
    b.begin() + l,
    b.begin() + l + len
);
```

計算量：O(len)

## 円環上の区間和

配列を2倍にして累積和を構築する。

### 前計算

```cpp
vector<ll> sum(2 * n + 1);

for (int i = 0; i < 2 * n; i++) {
    sum[i + 1] = sum[i] + a[i % n];
}
```

前計算：O(N)

空間計算量：O(N)

### 位置lからlen個の要素の合計

```cpp
ll ans = sum[l + len] - sum[l];
```

`0 <= l < n`、`0 <= len <= n` を前提とする。

計算量：O(1)

### 始点と終点を指定する

位置 `l` から位置 `r` まで、
添字が増える方向に進む。

両端を含む区間 `[l, r]` とする。

```cpp
int len = (r - l + n) % n + 1;

ll ans = sum[l + len] - sum[l];
```

例：

```text
index   0  1  2  3  4
a       1  2  3  4  5

l = 3
r = 1

対象：4, 5, 1, 2
区間和：12
```

`l == r` の場合は1要素の区間として扱う。

### 半開区間の場合

円環上の半開区間 `[l, r)` を扱う。

```cpp
int len = (r - l + n) % n;

ll ans = sum[l + len] - sum[l];
```

`l == r` の場合は空区間として扱う。

1周分の区間を表したい場合は、
区間長を直接 `n` として指定する。

## 回転する配列の区間和

配列の要素は変更されず、
回転操作と区間和クエリだけが行われる場合。

2倍の累積和とオフセットを組み合わせる。

### 前計算

```cpp
vector<ll> sum(2 * n + 1);

for (int i = 0; i < 2 * n; i++) {
    sum[i + 1] = sum[i] + a[i % n];
}

int offset = 0;
```

### 回転操作

```cpp
// 左回転
offset = (offset + k % n) % n;
```

```cpp
// 右回転
offset = (offset - k % n + n) % n;
```

`k >= 0` を前提とする。

### 現在の配列の区間和

現在の配列における半開区間 `[l, r)` の合計。

```cpp
int start = (offset + l) % n;
int len = r - l;

ll ans = sum[start + len] - sum[start];
```

`0 <= l <= r <= n` を前提とする。

前計算：O(N)

回転：O(1)

区間和クエリ：O(1)

要素自体が変更される場合は、
Fenwick Treeやセグメント木などを利用する。

## 何周も繰り返す数列の累積和

配列を無限に繰り返した数列を考える。

```text
a = [1, 2, 3]

1 2 3 1 2 3 1 2 3 ...
```

先頭からK個の合計は、
完全な周回分と余った要素に分けて計算できる。

### 前計算

```cpp
vector<ll> sum(n + 1);

for (int i = 0; i < n; i++) {
    sum[i + 1] = sum[i] + a[i];
}
```

### 先頭からK個の合計

```cpp
auto prefix = [&](ll k) -> ll {
    return (k / n) * sum[n] + sum[k % n];
};
```

`k >= 0` を前提とする。

- `k / n`：完全な周回数
- `k % n`：余った要素数
- `sum[n]`：1周分の合計

### 任意の区間和

繰り返した数列上の半開区間 `[l, r)`。

```cpp
ll ans = prefix(r) - prefix(l);
```

`0 <= l <= r` を前提とする。

前計算：O(N)

各クエリ：O(1)

合計や途中の計算結果が `long long` の範囲を超えないようにする。

## 円環上の距離

頂点が円環状に並んでいるとする。

```text
     0 ─ 1
    /     \
   4       2
    \     /
       3
```

### 時計回りの距離

添字が増える方向に進む。

```cpp
int d = (j - i + n) % n;
```

### 反時計回りの距離

添字が減る方向に進む。

```cpp
int d = (i - j + n) % n;
```

### 最短距離

両方向に移動できる場合。

```cpp
int d = abs(i - j);
int ans = min(d, n - d);
```

`0 <= i, j < n` を前提とする。

各辺の移動コストは1とする。

計算量：O(1)

## すべての循環区間を探索

長さ `k` の連続区間について、
すべての開始位置を試す。

`1 <= k <= n` を前提とする。

### 区間和の最大値

2倍の累積和を使用する。

```cpp
ll ans = LLONG_MIN;

for (int l = 0; l < n; l++) {
    ll cur = sum[l + k] - sum[l];
    ans = max(ans, cur);
}
```

計算量：O(N)

### スライドによる更新

累積和を作らなくても、
固定長の区間を1つずつずらせる。

```cpp
ll cur = 0;

for (int i = 0; i < k; i++) {
    cur += a[i];
}

ll ans = cur;

for (int l = 1; l < n; l++) {
    cur -= a[l - 1];
    cur += a[(l + k - 1) % n];

    ans = max(ans, cur);
}
```

計算量：O(N)

追加空間計算量：O(1)

## 使い分け

| 目的 | 使用する方法 |
|---|---|
| 次・前の要素を取得 | 剰余 |
| 回転操作が少ない | `std::rotate` |
| 回転操作が多い | オフセット |
| 回転後の要素取得・更新 | `CircularArray` |
| 円環上の連続区間 | 配列を2倍にする |
| 円環上の区間和 | 2倍の累積和 |
| 回転と区間和 | オフセット＋2倍の累積和 |
| 何周も繰り返す数列 | 周回数＋余り |
| 円環上の最短距離 | 両方向の距離の最小値 |
| 固定長区間の全探索 | 累積和・スライド更新 |

## 注意点

- インデックスは `0-indexed` に統一する。
- C++の負の剰余に注意する。
- `n == 0` の場合は剰余を計算できない。
- 左回転と右回転のオフセットの更新方向を混同しない。
- 現在のインデックスと元のインデックスを区別する。
- 配列を2倍にして扱う区間長は原則としてN以下とする。
- 区間の開始位置は元の配列の範囲に正規化する。
- 閉区間 `[l, r]` と半開区間 `[l, r)` を区別する。
- `l == r` が空区間、1要素、1周のどれを表すか確認する。
- 累積和は元の要素が変更されない場合に使用する。
- 大きな周回数や区間和には `long long` を使用する。
- 計算途中の整数オーバーフローにも注意する。

## 考察時の着目点

- 配列を実際に回転させる必要があるか。
- 先頭の位置だけを管理できないか。
- 配列を2倍にすれば通常の区間問題にならないか。
- 累積和や尺取り法をそのまま利用できないか。
- 操作回数を周期で割った余りにできないか。
- 完全な周回と余りの部分に分割できないか。

## 関連

- [配列・区間の実装一覧](配列・区間の実装一覧.md)
- [累積和](累積和.md)
- [尺取り法](尺取り法.md)
- [Fenwick Tree（BIT）](../データ構造/Fenwick%20Tree（BIT%29.md)
- [Segtree（セグメント木）](../データ構造/Segtree（セグメント木）.md)
- [mod計算](../数学/mod計算.md)
- [algorithm-numeric](../../STL/algorithm-numeric.md)