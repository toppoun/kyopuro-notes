> スニペット：`rep` / `rrep` → [snippets](../../STL/snippets.md)

## 概要

配列の左側・右側からそれぞれ値を集計しておく。

ある要素や区間を除いた残りの集計や、配列を左右に分割して処理したい場合に使う。

- 前計算：O(N)
- 各クエリ：O(1)

※ max・minなど、1回の結合がO(1)の場合。

## 添字の定義

すべて0-indexed、半開区間で管理する。

```cpp
prefix[i]  // [0, i)
suffix[i]  // [i, n)
```

- `prefix[i]`：i番目より前の集計
- `suffix[i]`：i番目以降の集計

添字 i を要素の位置ではなく、区間の境界として考える。

```text
         prefix[i]       suffix[i]
      <-------------> <------------->
       a[0] ... a[i-1] | a[i] ... a[n-1]
                       ^
                     境界 i
```

同じ添字を指定すると、重複も欠落もなく配列を二分できる。

## 実装

### 最大値の前計算

```cpp
vector<ll> prefix(n + 1, -LINF);
vector<ll> suffix(n + 1, -LINF);

for (int i = 0; i < n; i++) {
    prefix[i + 1] = max(prefix[i], a[i]);
}

for (int i = n - 1; i >= 0; i--) {
    suffix[i] = max(suffix[i + 1], a[i]);
}
```

- `prefix[0]`：空区間
- `prefix[n]`：全区間
- `suffix[0]`：全区間
- `suffix[n]`：空区間

### 具体例

A = {3, 1, 5, 2, 4} の場合。

| i | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| a[i] | 3 | 1 | 5 | 2 | 4 | - |
| prefix[i] | -LINF | 3 | 3 | 5 | 5 | 5 |
| suffix[i] | 5 | 5 | 5 | 4 | 4 | -LINF |

prefixはi番目を含まない。
suffixはi番目を含む。

## 添字の早見表

### 左右の範囲を取得する

| 求めたい範囲 | 取得方法 |
|---|---|
| i番目より左 `[0, i)` | `prefix[i]` |
| i番目まで `[0, i+1)` | `prefix[i+1]` |
| i番目より右 `[i+1, n)` | `suffix[i+1]` |
| i番目以降 `[i, n)` | `suffix[i]` |

### 区間を除外する

| 除外する範囲 | 左側 | 右側 |
|---|---|---|
| 半開区間 `[l, r)` | `prefix[l]` | `suffix[r]` |
| 閉区間 `[l, r]` | `prefix[l]` | `suffix[r+1]` |
| i番目のみ | `prefix[i]` | `suffix[i+1]` |

### 配列を分割する

| 分割位置 | 左側 | 右側 |
|---|---|---|
| i番目の手前 | `prefix[i]` | `suffix[i]` |
| i番目の直後 | `prefix[i+1]` | `suffix[i+1]` |

除外する場合は左右の添字が異なることがある。
単に分割する場合は左右の添字が同じになる。

## 使用例

### 半開区間 [l, r) を除外

```text
    残す          除外          残す
[0 ... l-1] | [l ... r-1] | [r ... n-1]
 prefix[l]                 suffix[r]
```

```cpp
ll ans = max(prefix[l], suffix[r]);
```

### 閉区間 [l, r] を除外

```cpp
ll ans = max(prefix[l], suffix[r + 1]);
```

### i番目の要素だけを除外

```cpp
ll ans = max(prefix[i], suffix[i + 1]);
```

### i番目以降の値を一律にx増加

```cpp
ll ans = max(prefix[i], suffix[i] + x);
```

後ろ側の全要素が同じ量だけ変化するなら、
最大値・最小値を再計算する必要はない。

※ 左右とも空でない場合。空区間の場合は別途処理する。

## 累積和に対するPrefix / Suffix

元の配列ではなく、累積和に対して
最大値・最小値などを前計算することもできる。

### 累積和の添字

累積和は先頭に0を入れる形式で統一する。

```cpp
vector<ll> accu(n + 1, 0);

for (int i = 0; i < n; i++) {
    accu[i + 1] = accu[i] + a[i];
}
```

```cpp
accu[i]  // 元の配列の [0, i) の合計
```

例：

```text
a    =    3  -2   4  -1
accu = 0   3   1   5   4
```

- aの長さ：N
- accuの長さ：N+1

### 前計算

対象となる配列の長さをmとして管理する。

n+1、n+2などを直接書くと混乱しやすいため、
対象配列のsize()から求める。

```cpp
int m = accu.size();

vector<ll> premax(m + 1, -LINF);
vector<ll> sufmax(m + 1, -LINF);
vector<ll> premin(m + 1, LINF);
vector<ll> sufmin(m + 1, LINF);

for (int i = 0; i < m; i++) {
    premax[i + 1] = max(premax[i], accu[i]);
    premin[i + 1] = min(premin[i], accu[i]);
}

for (int i = m - 1; i >= 0; i--) {
    sufmax[i] = max(sufmax[i + 1], accu[i]);
    sufmin[i] = min(sufmin[i + 1], accu[i]);
}
```

### 元の配列を1要素変更した場合

a[i] を x 増加させると、

- `accu[0] ... accu[i]`：変化なし
- `accu[i+1] ... accu[n]`：すべて x 増加

累積和を i+1 を境界として分割する。

```text
             a[i] を変更
                 |
a:       ...   a[i]   a[i+1]   ...
accu:    ... S[i] | S[i+1] S[i+2] ...
                  ^
                i+1

          変化なし | 一律に x 増加
```

変更後の累積和の最大値・最小値。

```cpp
ll mx = max(premax[i + 1], sufmax[i + 1] + x);
ll mn = min(premin[i + 1], sufmin[i + 1] + x);
```

### 符号反転の場合

a[i] を -a[i] に変更する場合、変化量は -2*a[i]。

```cpp
ll mx = max(premax[i + 1], sufmax[i + 1] - 2 * a[i]);
ll mn = min(premin[i + 1], sufmin[i + 1] - 2 * a[i]);
```

元の配列のi番目を変更しても、
累積和で変化が始まるのはi+1番目から。

累積和の要素を除外するのではなく、
変化する側と変化しない側に分割している。

例題：
[ABC483 D - Glitchy Robot](https://atcoder.jp/contests/abc483/tasks/abc483_d)

## min・gcdなどへの応用

左右を独立に集計し、最後に結合できる処理なら
同じ方法が使える。

| 集計する値 | 結合方法 | 初期値 |
|---|---|---|
| 最大値 | max | -LINF |
| 最小値 | min | LINF |
| 最大公約数 | gcd | 0 |
| 合計 | + | 0 |
| ビットOR | OR | 0 |
| ビットXOR | XOR | 0 |

### 自分自身を除いた全要素のGCD

```cpp
vector<ll> prefix(n + 1, 0);
vector<ll> suffix(n + 1, 0);

for (int i = 0; i < n; i++) {
    prefix[i + 1] = gcd(prefix[i], a[i]);
}

for (int i = n - 1; i >= 0; i--) {
    suffix[i] = gcd(suffix[i + 1], a[i]);
}

for (int i = 0; i < n; i++) {
    ll ans = gcd(prefix[i], suffix[i + 1]);
}
```

## 注意点

- 対象配列の長さ+1要素で確保する
- 累積和に適用する場合、配列の長さは元のNより1大きい
- 全要素を除外する場合は別途考える
- INF・LINFは要素の値域に応じて選ぶ
- prefix・suffixだけでは任意の区間内の最大値は求められない
- 元の配列と前計算の対象配列を混同しない

## 覚え方

```cpp
prefix[i]  // [0, i)
suffix[i]  // [i, n)
accu[i]    // [0, i) の合計
```

- 添字は区間の境界
- 分割するなら左右で同じ添字
- i番目を除外するなら prefix[i] と suffix[i+1]
- 元の配列のi番目を変更すると、累積和はi+1番目から変化する
- 何を集計するかと、どこまで集計するかを区別する