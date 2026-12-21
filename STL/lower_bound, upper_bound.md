> スニペット：`lb` / `ub` / `lbi` / `ubi` → [snippets](snippets.md)

ソート済み配列から、条件を満たす要素のインデックスや個数を二分探索で求める。

探索1回の計算量：O(log N)（ソートを除く）

## テンプレート

常設テンプレートに以下の関数を置いている。

```cpp
int lower(const auto& a, const auto& x) { return ranges::lower_bound(a, x) - a.begin(); }
int upper(const auto& a, const auto& x) { return ranges::upper_bound(a, x) - a.begin(); }
```

- `lower(a, x)`：x以上の最初の位置
- `upper(a, x)`：xより大きい最初の位置

昇順ソート済みの `vector`、`std::array` など、イテレータの差を取れる配列に使用する。
要素数を `n = ssize(a)` とし、`int` に収まることを前提とする。該当する要素がなければ `n` を返す。空配列では両方とも0を返す。

`vector<int>`、`vector<ll>` など、異なる型の配列にも使用できる。

配列は参照渡しなのでコピーされない。

Pythonとの対応。

| Python | C++ |
| --- | --- |
| `bisect_left(a, x)` | `lower(a, x)` |
| `bisect_right(a, x)` | `upper(a, x)` |

## インデックス取得

### 早見表

| 欲しい値 | 条件 | インデックス |
| --- | --- | --- |
| x以上の最小値 | `a[i] >= x` | `lower(a, x)` |
| xより大きい最小値 | `a[i] > x` | `upper(a, x)` |
| x未満の最大値 | `a[i] < x` | `lower(a, x) - 1` |
| x以下の最大値 | `a[i] <= x` | `upper(a, x) - 1` |

```cpp
// x以上の最小値
int idx = lower(a, x);

// xより大きい最小値
int idx = upper(a, x);

// x未満の最大値
int idx = lower(a, x) - 1;

// x以下の最大値
int idx = upper(a, x) - 1;
```

※それぞれ独立した使用例。

最小値を求める場合は境界をそのまま使う。
最大値を求める場合は境界から1を引く。

取得しているのは値ではなくインデックス。
値が必要なら `a[idx]` で取得する。

該当する要素が存在しない場合は、インデックスが `-1` または `n` になるため注意する。

## 境界としての理解

`lower` と `upper` は、配列を分割する境界として考える。

例えば、以下の配列で x = 4 の場合。

```text
index    0  1   2  3  4   5  6
a        1  2 | 4  4  4 | 6  8
              ^         ^
            lower     upper
```

```cpp
lower(a, 4);  // 2
upper(a, 4);  // 5
```

| 関数 | 分割する境界 |
| --- | --- |
| `lower(a, x)` | x未満とx以上 |
| `upper(a, x)` | x以下とxより大きい |

各条件を満たすインデックスの範囲は以下の通り。

| 条件 | インデックスの範囲 |
| --- | --- |
| x未満 | `[0, lower(a, x))` |
| x以下 | `[0, upper(a, x))` |
| x以上 | `[lower(a, x), n)` |
| xより大きい | `[upper(a, x), n)` |
| xと等しい | `[lower(a, x), upper(a, x))` |

## 個数計算

### 1つの値を基準に数える

| 条件 | 個数 |
| --- | --- |
| x未満 | `lower(a, x)` |
| x以下 | `upper(a, x)` |
| x以上 | `n - lower(a, x)` |
| xより大きい | `n - upper(a, x)` |
| xと等しい | `upper(a, x) - lower(a, x)` |

```cpp
int n = ssize(a);

int lt = lower(a, x);                 // x未満
int le = upper(a, x);                 // x以下
int ge = n - lower(a, x);             // x以上
int gt = n - upper(a, x);             // xより大きい
int eq = upper(a, x) - lower(a, x);    // xと等しい
```

`lower(a, x)` はx未満の要素数でもある。
`upper(a, x)` はx以下の要素数でもある。

この2つを覚えておけば、残りは引き算で求められる。

### 値の範囲を指定して数える

以下の表は `L < R` が前提。

| 条件 | 値の範囲 | 個数 |
| --- | --- | --- |
| L以上R以下 | `[L, R]` | `upper(a, R) - lower(a, L)` |
| L以上R未満 | `[L, R)` | `lower(a, R) - lower(a, L)` |
| Lより大きくR以下 | `(L, R]` | `upper(a, R) - upper(a, L)` |
| Lより大きくR未満 | `(L, R)` | `lower(a, R) - upper(a, L)` |

```cpp
// L以上R以下
int cnt = upper(a, R) - lower(a, L);

// L以上R未満
int cnt = lower(a, R) - lower(a, L);

// Lより大きくR以下
int cnt = upper(a, R) - upper(a, L);

// Lより大きくR未満
int cnt = L < R ? lower(a, R) - upper(a, L) : 0;
```

※それぞれ独立した使用例。

`L == R` では閉区間だけがその値の出現回数を返す。半開区間の式はそのまま0になる。
開区間の差はその値の出現回数だけ負になるため、上の例のように0を返す。
`L > R` も入力される場合は、どの区間も計算前に0として扱う。

### 覚え方

| 端点 | 条件 | 使用する関数 |
| --- | --- | --- |
| 左端 | L以上 | `lower(a, L)` |
| 左端 | Lより大きい | `upper(a, L)` |
| 右端 | R以下 | `upper(a, R)` |
| 右端 | R未満 | `lower(a, R)` |

左端と右端の境界を取得し、右端から左端を引く。

インデックスの範囲は半開区間になるため、個数計算では `+1` や `-1` は不要。

### 使用例

```cpp
vector<int> a = {1, 2, 2, 3, 4, 4, 5};
int L = 2;
int R = 4;
```

| 条件 | 該当する要素 | 個数 |
| --- | --- | --- |
| L以上R以下 | 2, 2, 3, 4, 4 | 5 |
| L以上R未満 | 2, 2, 3 | 3 |
| Lより大きくR以下 | 3, 4, 4 | 3 |
| Lより大きくR未満 | 3 | 1 |

## xと等しい要素

xと等しい要素は半開区間 `[lower(a, x), upper(a, x))` に存在する。

| 欲しい情報 | 計算式 |
| --- | --- |
| 最初のインデックス | `lower(a, x)` |
| 最後のインデックス | `upper(a, x) - 1` |
| 個数 | `upper(a, x) - lower(a, x)` |
| 存在するか | `lower(a, x) < upper(a, x)` |

最初・最後のインデックスは、xと等しい要素が存在する場合のみ有効。

存在判定だけなら `ranges::binary_search` も使用できる。

```cpp
bool ok = ranges::binary_search(a, x);
```

## 境界条件

`n = ssize(a)` とする。

| 条件 | 意味 |
| --- | --- |
| `lower(a, x) == n` | x以上の値が存在しない |
| `upper(a, x) == n` | xより大きい値が存在しない |
| `lower(a, x) == 0` | x未満の値が存在しない |
| `upper(a, x) == 0` | x以下の値が存在しない |
| `lower(a, x) == upper(a, x)` | xと等しい値が存在しない |

### 安全な値の取得

x以下の最大値。

```cpp
int idx = upper(a, x) - 1;

if (idx >= 0) {
    ll val = a[idx];
}
```

x以上の最小値。

```cpp
int idx = lower(a, x);

if (idx < ssize(a)) {
    ll val = a[idx];
}
```

問題の制約や配列の性質から存在が保証されている場合、境界チェックは省略できる。

## 複数の配列で使用する

`lower` / `upper` は探索対象を引数で指定できる。

```cpp
ranges::sort(a);
ranges::sort(b);

int i = lower(a, x);
int j = upper(b, y);
```

配列ごとにラムダ式を定義する必要はない。

### 応用：重ならない区間の個数

`l < r`、`s < e` とする。予約区間 `[l, r)` と希望区間 `[s, e)` が重ならない条件は、

- `r <= s`
- `l >= e`

のどちらか。

予約区間の左端と右端をそれぞれ別の配列に保存する。

```cpp
vector<ll> ls(n), rs(n);

for (int i = 0; i < n; i++) {
    cin >> ls[i] >> rs[i];
}

ranges::sort(ls);
ranges::sort(rs);
```

希望区間と重ならない予約区間の個数。

```cpp
int cnt = upper(rs, s) + (n - lower(ls, e));
```

- `upper(rs, s)`：s以下に終了する予約区間の個数
- `n - lower(ls, e)`：e以上から開始する予約区間の個数

各区間の長さが正なら、これらの条件は同時に成立しないため、単純に足せる。

重なる区間の個数が欲しいなら、全体から引く。

```cpp
int cnt = lower(ls, e) - upper(rs, s);
```

例題：Meeting Room Reservation

## 応用：Ghost Ants

右向きの蟻の座標をx、左向きの蟻の座標をyとする。

すれ違う条件は、

`x < y <= x + 2 * t`

左向きの蟻の座標を `zeros` にまとめて一度だけソートする。
右向きの蟻ごとに個数を加算する。`x + 2 * t` は最大で30億になるため、計算途中から `ll` を使う。

```cpp
ranges::sort(zeros);

ll ans = 0;
for (ll x : ones) {  // ones は右向きの蟻の座標
    ans += upper(zeros, x + 2LL * t) - upper(zeros, x);
}
```

xより大きく、x + 2 * t 以下の要素を数えるため、両方とも `upper` を使用する。

例題：[ABC360 D - Ghost Ants](https://atcoder.jp/contests/abc360/tasks/abc360_d)

## 応用：条件を満たす最大のインデックス

値そのものではなく、条件を満たす最大のインデックスを求めたい場合にも使える。

例えば、ブロックごとの累積要素数が以下の場合。

```cpp
vector<ll> len = {0, 1, 3, 6, 10};
```

先頭x要素に完全に含まれるブロック数を求めたい。`0 <= x <= len.back()` とし、累積要素数と `x` は `ll` で扱う。

欲しいインデックスの条件は、

`len[idx] <= x` を満たす最大の `idx`。

```cpp
int idx = upper(len, x) - 1;
```

例えば x = 6 の場合。

```text
index   0  1  2  3   4
len     0  1  3  6  10
                 ^   ^
                idx  upper
```

`idx = 3` となり、完全に含まれるブロック数は3。

残りの要素数。

```cpp
ll rem = x - len[idx];
```

`len[0] == 0` かつ `x >= 0` なら、条件を満たす要素が必ず存在するため `idx` は負にならない。

例題：[ABC480 D - Concatenation of Prefixes](https://atcoder.jp/contests/abc480/tasks/abc480_d)

## STL本来のlower_bound / upper_bound

常設テンプレートの `lower` / `upper` は、STLの関数が返したイテレータをインデックスへ変換したもの。

### 通常のSTL

```cpp
auto it1 = lower_bound(a.begin(), a.end(), x);
auto it2 = upper_bound(a.begin(), a.end(), x);
```

### ranges（C++20以降）

```cpp
auto it1 = ranges::lower_bound(a, x);
auto it2 = ranges::upper_bound(a, x);
```

該当する値が存在しない場合は `a.end()` を返す。

イテレータ自体が必要なら、STLの関数を直接使用する。

## 一部分だけ探索

`0 <= l <= r <= n` とする。半開区間 `[l, r)` の中から探索する場合は、STLの関数を直接使用する。

```cpp
auto it = lower_bound(a.begin() + l, a.begin() + r, x);
int idx = it - a.begin();
```

区間内にx以上の値が存在しなければ `idx` は `r` になる。

元の配列におけるインデックスが返る。

区間内での相対的なインデックスが欲しい場合。

```cpp
int relative_idx = it - (a.begin() + l);
```

## 降順配列

常設テンプレートの `lower` / `upper` は昇順配列用。

降順配列では比較関数に `greater<>()` を指定する。

```cpp
ranges::sort(a, greater<>());

int lo = ranges::lower_bound(a, x, greater<>()) - a.begin();
int hi = ranges::upper_bound(a, x, greater<>()) - a.begin();
```

降順では不等号の向きが反対になる。

| 欲しい値 | 条件 | インデックス |
| --- | --- | --- |
| x以下の最大値 | `a[i] <= x` | `lo` |
| x未満の最大値 | `a[i] < x` | `hi` |
| xより大きい最小値 | `a[i] > x` | `lo - 1` |
| x以上の最小値 | `a[i] >= x` | `hi - 1` |

## set / multisetでの使用

`set` / `multiset` では常設テンプレートの `lower` / `upper` ではなく、メンバ関数を使用する。

```cpp
auto it1 = st.lower_bound(x);
auto it2 = st.upper_bound(x);
```

| 欲しい値 | イテレータ |
| --- | --- |
| x以上の最小値 | `st.lower_bound(x)` |
| xより大きい最小値 | `st.upper_bound(x)` |
| x未満の最大値 | `prev(st.lower_bound(x))` |
| x以下の最大値 | `prev(st.upper_bound(x))` |

昇順の集合を前提とする。直接参照する前に `it != st.end()` を、`prev(it)` を使う前に `it != st.begin()` を確認する。

x以下の最大値を安全に取得する場合。

```cpp
auto it = st.upper_bound(x);

if (it != st.begin()) {
    ll val = *prev(it);
}
```

`set` / `multiset` のメンバ関数による探索はO(log N)。

通常の `lower_bound` を使用すると、イテレータの移動にO(N)かかるため注意する。

また、イテレータ同士の引き算はできない。

## 注意点

- 基本的に昇順ソート済み配列で使う。
- `lower` / `upper` はインデックスを返す。
- STL本来の関数はイテレータを返す。
- インデックスが `-1` または `n` の場合は参照しない。
- x未満とx以下を区別する。
- 探索対象の値域に応じて `int` / `ll` を選ぶ。
- 配列の要素数が `int` の範囲に収まることを前提とする。
- ペアなどの総数を数える場合、答えは `ll` で管理する。
- `set` / `multiset` ではメンバ関数を使用する。
- 感覚で `lower` / `upper` や `+1` / `-1` を切り替えない。

## 覚え方

```cpp
lower(a, x)  // x未満の個数、x以上の最初の位置
upper(a, x)  // x以下の個数、xより大きい最初の位置
```

**インデックス取得**

```cpp
lower(a, x)      // x以上の最小値
upper(a, x)      // xより大きい最小値
lower(a, x) - 1  // x未満の最大値
upper(a, x) - 1  // x以下の最大値
```

**個数計算**

```cpp
lower(a, x)               // x未満
upper(a, x)               // x以下
n - lower(a, x)           // x以上
n - upper(a, x)           // xより大きい
upper(a, x) - lower(a, x) // xと等しい
```

最小値が欲しい → 境界そのまま。
最大値が欲しい → 境界から1を引く。
個数が欲しい → 境界の差を取る。

実装前に、欲しい要素の条件を不等式で書く。

## 関連

- [sort-search](sort-search.md)
- [set-map](set-map.md)
- [multiset](multiset.md)
- [ranges](ranges.md)
- [二分探索（答えを探すタイプ）](../分野/探索/二分探索（答えを探すタイプ）.md)
- [座標圧縮](../分野/配列・区間/座標圧縮.md)
- [ペアの数え上げ](../分野/テクニック/ペアの数え上げ.md)
