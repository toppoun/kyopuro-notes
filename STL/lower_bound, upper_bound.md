> スニペット：`lb` / `ub` / `lbi` / `ubi` / `bounds` → [snippets](snippets.md)

ソート済み配列から、条件を満たす要素の境界を二分探索で求める。

配列・vectorでの計算量：O(log N)

## 基本

```cpp
int n = (int)a.size();
int left = (int)(lower_bound(a.begin(), a.end(), x) - a.begin());
int right = (int)(upper_bound(a.begin(), a.end(), x) - a.begin());
```

- `lower_bound`：x以上の最小値の位置
- `upper_bound`：xより大きい最小値の位置

該当する値が存在しない場合は、末尾の境界 n を返す（添字に変換した場合）。

Pythonとの対応。

- `bisect_left(a, x)` → `lower_bound`
- `bisect_right(a, x)` → `upper_bound`

## インデックス取得

欲しい値を不等式で定義してから、使用する関数を決める。

### 早見表

| 欲しい値 | 条件 | インデックス |
|---|---|---|
| x以上の最小値 | `a[i] >= x` | `left` |
| xより大きい最小値 | `a[i] > x` | `right` |
| x未満の最大値 | `a[i] < x` | `left - 1` |
| x以下の最大値 | `a[i] <= x` | `right - 1` |

最小値を求める場合は境界をそのまま使う。
最大値を求める場合は境界から1を引く。

### 実装

```cpp
// x以上の最小値
int idx = lower_bound(a.begin(), a.end(), x) - a.begin();

// xより大きい最小値
int idx = upper_bound(a.begin(), a.end(), x) - a.begin();

// x未満の最大値
int idx = lower_bound(a.begin(), a.end(), x) - a.begin() - 1;

// x以下の最大値
int idx = upper_bound(a.begin(), a.end(), x) - a.begin() - 1;
```

※それぞれ独立した使用例。

取得しているのは値ではなくインデックス。
値が必要なら `a[idx]` で取得する。

該当する要素が存在しない場合、idxは-1またはnになるため注意する。

## 境界としての理解

lower_boundとupper_boundは、要素そのものではなく
配列を分割する境界として考えると分かりやすい。

例えば x = 4 の場合。

```text
index    0  1   2  3  4   5  6
a        1  2 | 4  4  4 | 6  8
              ^         ^
             left      right
```

- left = 2
- right = 5

半開区間で表すと、

```cpp
[0, left)      // x未満
[left, n)      // x以上

[0, right)     // x以下
[right, n)     // xより大きい

[left, right)  // xと等しい
```

左側の区間の最後の要素が欲しいなら、
境界から1を引けばよい。

```text
index    0  1   2  3  4   5  6
a        1  2 | 4  4  4 | 6  8
            ^   ^     ^   ^
         left-1 left right-1 right
```

| 欲しい値 | 値 | インデックス |
|---|---|---|
| x以上の最小値 | 4 | 2 |
| xより大きい最小値 | 6 | 5 |
| x未満の最大値 | 2 | 1 |
| x以下の最大値 | 4 | 4 |

## xと等しい要素

xと等しい要素は半開区間 `[left, right)` に存在する。

| 欲しい情報 | 計算式 |
|---|---|
| 最初のインデックス | `left` |
| 最後のインデックス | `right - 1` |
| 個数 | `right - left` |
| 存在するか | `left < right` |

最初・最後のインデックスは、xと等しい要素が存在する場合のみ有効。

## 個数計算

境界の位置から、条件を満たす要素の個数を求められる。

### 1つの値を基準に数える

| 条件 | インデックスの範囲 | 個数 |
|---|---|---|
| x未満 | `[0, left)` | `left` |
| x以下 | `[0, right)` | `right` |
| x以上 | `[left, n)` | `n - left` |
| xより大きい | `[right, n)` | `n - right` |
| xと等しい | `[left, right)` | `right - left` |

```cpp
int less_than_x = left;
int less_equal_x = right;
int greater_equal_x = n - left;
int greater_than_x = n - right;
int equal_x = right - left;
```

### 値の範囲を指定して数える

LとRの間に存在する要素の個数を求める。

以下では、`lower(x)` と `upper(x)` をそれぞれ
lower_bound、upper_boundのインデックスとする。

```cpp
auto lower = [&](ll x) -> int {
    return lower_bound(a.begin(), a.end(), x) - a.begin();
};

auto upper = [&](ll x) -> int {
    return upper_bound(a.begin(), a.end(), x) - a.begin();
};
```

| 条件 | 値の範囲 | 個数 |
|---|---|---|
| L以上R以下 | `[L, R]` | `upper(R) - lower(L)` |
| L以上R未満 | `[L, R)` | `lower(R) - lower(L)` |
| Lより大きくR以下 | `(L, R]` | `upper(R) - upper(L)` |
| Lより大きくR未満 | `(L, R)` | `lower(R) - upper(L)` |

L < R を前提とする。

L == R の場合、閉区間以外の個数は0になる。

### 実装

```cpp
// L以上R以下
int cnt = upper(R) - lower(L);

// L以上R未満
int cnt = lower(R) - lower(L);

// Lより大きくR以下
int cnt = upper(R) - upper(L);

// Lより大きくR未満
int cnt = lower(R) - upper(L);
```

※それぞれ独立した使用例。

### 覚え方

左端の境界をl、右端の境界をrとする。

| 境界 | 条件 | 使用する関数 |
|---|---|---|
| 左端 | L以上 | `lower(L)` |
| 左端 | Lより大きい | `upper(L)` |
| 右端 | R以下 | `upper(R)` |
| 右端 | R未満 | `lower(R)` |

個数は常に `r - l` で求める。

インデックスの範囲を半開区間 `[l, r)` として取得するため、
個数計算では `+1` や `-1` をする必要はない。

### 使用例

```cpp
vector<int> a = {1, 2, 2, 3, 4, 4, 5};
int L = 2;
int R = 4;
```

| 条件 | 該当する要素 | 個数 |
|---|---|---|
| L以上R以下 | 2, 2, 3, 4, 4 | 5 |
| L以上R未満 | 2, 2, 3 | 3 |
| Lより大きくR以下 | 3, 4, 4 | 3 |
| Lより大きくR未満 | 3 | 1 |

### 応用：Ghost Ants

右向きの蟻の座標をx、左向きの蟻の座標をyとする。

すれ違う条件は、

`x < y <= x + 2 * t`

左向きの蟻の座標をzerosにまとめてソートしておく。

```cpp
sort(zeros.begin(), zeros.end());

int l = upper_bound(zeros.begin(), zeros.end(), x)
        - zeros.begin();

int r = upper_bound(zeros.begin(), zeros.end(), x + 2 * t)
        - zeros.begin();

ans += r - l;
```

xより大きく、x + 2 * t 以下の要素を数えるため、
両方ともupper_boundを使用する。

例題：
[ABC360 D - Ghost Ants](https://atcoder.jp/contests/abc360/tasks/abc360_d)

### 注意点

- 二分探索の前にソートされていることを確認する。
- 数えたい値の範囲を不等式で書く。
- 左右それぞれの端点を含むか確認する。
- 個数計算では境界の差を取るため、±1は不要。
- 組み合わせの総数を数える場合はオーバーフローに注意する。
## 境界条件

lower_bound / upper_boundは、該当する値が存在しなければ
a.end()を返す。

インデックスに変換した場合はnになる。

| 条件 | 意味 |
|---|---|
| `left == n` | x以上の値が存在しない |
| `right == n` | xより大きい値が存在しない |
| `left == 0` | x未満の値が存在しない |
| `right == 0` | x以下の値が存在しない |
| `left == right` | xと等しい値が存在しない |

### 安全な値の取得

x以下の最大値を取得する場合。

```cpp
int idx = upper_bound(a.begin(), a.end(), x)
          - a.begin() - 1;

if (idx >= 0) {
    ll val = a[idx];
}
```

x以上の最小値を取得する場合。

```cpp
int idx = lower_bound(a.begin(), a.end(), x)
          - a.begin();

if (idx < n) {
    ll val = a[idx];
}
```

問題の制約や配列の性質から存在が保証されている場合、
境界チェックは省略できる。

## 一部分だけ探索

半開区間 `[l, r)` の中から探索する。

```cpp
auto it = lower_bound(a.begin() + l, a.begin() + r, x);
int idx = (int)(it - a.begin());
```

区間内にx以上の値が存在しなければidxはrになる。

元の配列におけるインデックスが返る。

区間内での相対的なインデックスが欲しい場合は、

```cpp
int idx = (int)(it - (a.begin() + l));
```

とする。

## 降順配列

降順ソートした配列では `greater<>()` を指定する。

```cpp
sort(a.begin(), a.end(), greater<>());

int left = lower_bound(a.begin(), a.end(), x, greater<>())
           - a.begin();

int right = upper_bound(a.begin(), a.end(), x, greater<>())
            - a.begin();
```

降順では不等号の向きが反対になる。

| 欲しい値 | 条件 | インデックス |
|---|---|---|
| x以下の最大値 | `a[i] <= x` | `left` |
| x未満の最大値 | `a[i] < x` | `right` |
| xより大きい最小値 | `a[i] > x` | `left - 1` |
| x以上の最小値 | `a[i] >= x` | `right - 1` |

## set / multisetでの使用

set / multisetではメンバ関数を使用する。

```cpp
auto it = st.lower_bound(x);  // x以上の最小値
auto it = st.upper_bound(x);  // xより大きい最小値
```

※それぞれ独立した使用例。

x以下の最大値を取得する場合。

```cpp
auto it = st.upper_bound(x);

if (it != st.begin()) {
    --it;
    ll val = *it;
}
```

x未満の最大値を取得する場合。

```cpp
auto it = st.lower_bound(x);

if (it != st.begin()) {
    --it;
    ll val = *it;
}
```

set / multisetのメンバ関数による探索はO(log N)。

通常のlower_boundを使うと、イテレータの移動に
O(N)かかる可能性があるため注意する。

また、vectorとは異なりイテレータ同士の引き算はできない。

## 応用：条件を満たす最大のインデックス

値そのものではなく、条件を満たす最大のインデックスを
求めたい場合にも使える。

例えば、ブロックごとの累積要素数が以下の場合。

```cpp
vector<ll> len = {0, 1, 3, 6, 10};
```

先頭x要素に完全に含まれるブロックの個数を求めたい。

欲しいidxの条件は、

`len[idx] <= x` を満たす最大のidx。

つまり、x以下の最大値のインデックスを取得すればよい。

```cpp
int idx = upper_bound(len.begin(), len.end(), x)
          - len.begin() - 1;
```

例えば x = 6 の場合。

```text
index   0  1  2  3   4
len     0  1  3  6  10
                 ^   ^
                idx  upper_bound
```

idx = 3 となり、完全に含まれるブロック数は3。

残りの要素数は、

```cpp
ll rem = x - len[idx];
```

で求められる。

len[0] = 0 かつ x >= 0 なら、
条件を満たす要素が必ず存在するためidxは負にならない。

例題：
[ABC480 D - Concatenation of Prefixes](https://atcoder.jp/contests/abc480/tasks/abc480_d)

## 注意点

- 基本的に昇順ソート済み配列で使う
- 戻り値はインデックスではなくイテレータ
- a.end()を参照しない
- -1した結果が負にならないか確認する
- x未満とx以下を区別する
- 探索対象の値域に応じてint / llを選ぶ
- set / multisetではメンバ関数を使用する
- 感覚でlower / upperや+1 / -1を切り替えない

## 覚え方

まず欲しい値を定義する。

```cpp
a[i] >= x  // 最小値 → lower_bound
a[i] >  x  // 最小値 → upper_bound
a[i] <  x  // 最大値 → lower_bound - 1
a[i] <= x  // 最大値 → upper_bound - 1
```

lower_boundは「x未満」と「x以上」の境界。
upper_boundは「x以下」と「xより大きい」の境界。

右側の最小値が欲しい → 境界そのまま。
左側の最大値が欲しい → 境界から1を引く。

実装前に、欲しいインデックスを不等式で書く。

## 関連

- STL/sort-search
- 二分探索（答えを探すタイプ）
- STL/set-map
- STL/multiset
- [座標圧縮](../分野/配列・区間/座標圧縮.md)