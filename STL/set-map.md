# set

常にソートされた重複なし集合。

挿入・削除・検索の計算量：O(log N)

## 基本操作

```cpp
set<int> st;

st.insert(3);
st.insert(1);
st.insert(3);

st.erase(3);
```

| 操作 | コード | 計算量 |
|---|---|---|
| 挿入 | `st.insert(x)` | O(log N) |
| 値を指定して削除 | `st.erase(x)` | O(log N) |
| イテレータを指定して削除 | `st.erase(it)` | 償却O(1) |
| 存在判定 | `st.contains(x)` | O(log N) |
| 検索 | `st.find(x)` | O(log N) |
| 要素数 | `st.size()` | O(1) |
| 空判定 | `st.empty()` | O(1) |
| 全削除 | `st.clear()` | O(N) |

同じ値を複数回挿入しても、要素は1つだけ保持される。

重複を許可したい場合は `multiset` を使用する。

## 最小値・最大値

```cpp
int mn = *st.begin();
int mx = *st.rbegin();
```

計算量：O(1)

空の場合は参照できないため注意する。

```cpp
if (!st.empty()) {
    int mn = *st.begin();
    int mx = *st.rbegin();
}
```

### 最小値・最大値の削除

```cpp
st.erase(st.begin());      // 最小値を削除
st.erase(prev(st.end()));  // 最大値を削除
```

空でないことが前提。

最大値の削除には通常のイテレータである
`prev(st.end())` を使用する。

## 存在判定・検索

存在するかどうかだけ知りたい場合。

```cpp
bool ok = st.contains(x);
```

イテレータが必要な場合は `find` を使用する。

```cpp
auto it = st.find(x);

if (it != st.end()) {
    st.erase(it);
}
```

存在しない場合、`find` は `st.end()` を返す。

## 二分探索

set自身のメンバ関数を使用する。

```cpp
auto left = st.lower_bound(x);
auto right = st.upper_bound(x);
```

| 欲しい値 | 条件 | イテレータ |
|---|---|---|
| x以上の最小値 | `v >= x` | `left` |
| xより大きい最小値 | `v > x` | `right` |
| x未満の最大値 | `v < x` | `prev(left)` |
| x以下の最大値 | `v <= x` | `prev(right)` |

### x以上の最小値

```cpp
auto it = st.lower_bound(x);

if (it != st.end()) {
    int val = *it;
}
```

### xより大きい最小値

```cpp
auto it = st.upper_bound(x);

if (it != st.end()) {
    int val = *it;
}
```

### x未満の最大値

```cpp
auto it = st.lower_bound(x);

if (it != st.begin()) {
    int val = *prev(it);
}
```

### x以下の最大値

```cpp
auto it = st.upper_bound(x);

if (it != st.begin()) {
    int val = *prev(it);
}
```

計算量：O(log N)

vectorと異なり、イテレータ同士の引き算や
`it - 1` は使用できない。

1つ前のイテレータは `prev(it)`、
1つ後ろのイテレータは `next(it)` で取得する。

## 走査

### 昇順

```cpp
for (int x : st) {
    cout << x << '\n';
}
```

### 降順

```cpp
for (auto it = st.rbegin(); it != st.rend(); ++it) {
    cout << *it << '\n';
}
```

## 走査しながら削除

`erase(it)` は削除した要素の次のイテレータを返す。

これを利用することで、安全に走査しながら削除できる。

### 基本テンプレート

```cpp
for (auto it = st.begin(); it != st.end();) {
    if (/* 削除条件 */) {
        it = st.erase(it);
    } else {
        ++it;
    }
}
```

- 削除する場合：`it = st.erase(it)`
- 削除しない場合：`++it`

for文の更新式には何も書かない。

### 使用例：偶数をすべて削除

```cpp
set<int> st = {1, 2, 3, 4, 5, 6};

for (auto it = st.begin(); it != st.end();) {
    if (*it % 2 == 0) {
        it = st.erase(it);
    } else {
        ++it;
    }
}
```

結果：`{1, 3, 5}`

計算量：O(N)

### erase_if（C++20以降）

条件を満たす要素をまとめて削除する。

```cpp
erase_if(st, [](int x) {
    return x % 2 == 0;
});
```

判定関数がtrueを返した要素が削除される。

外側の変数を使用する場合は `[&]` を使う。

```cpp
erase_if(st, [&](int x) {
    return x <= k;
});
```

戻り値は削除した要素の個数。

```cpp
int cnt = erase_if(st, [&](int x) {
    return x <= k;
});
```

計算量：O(N)

全要素を走査するため、クエリごとに実行すると
O(NQ)になる可能性がある。

### 削除方法の使い分け

| 目的 | 使用する関数 |
|---|---|
| 指定した値を削除 | `st.erase(x)` |
| 指定した位置を削除 | `st.erase(it)` |
| 条件を満たす要素を一括削除 | `erase_if(st, 判定関数)` |
| 走査しながら削除・その他の処理 | `it = st.erase(it)` |
| 連続した範囲を削除 | `st.erase(first, last)` |

## 値の範囲を指定して削除

削除範囲はイテレータの半開区間 `[first, last)`。

| 条件 | コード |
|---|---|
| x未満 | `st.erase(st.begin(), st.lower_bound(x))` |
| x以下 | `st.erase(st.begin(), st.upper_bound(x))` |
| x以上 | `st.erase(st.lower_bound(x), st.end())` |
| xより大きい | `st.erase(st.upper_bound(x), st.end())` |

### L以上R以下

```cpp
st.erase(st.lower_bound(L), st.upper_bound(R));
```

### L以上R未満

```cpp
st.erase(st.lower_bound(L), st.lower_bound(R));
```

L <= R を前提とする。

計算量：O(log N + K)

Kは削除する要素数。

ソート順を利用できる場合は、全要素を走査する
erase_ifより範囲削除の方が効率的。

## set<pair<int, int>>

2つの値の組を集合として管理する。

```cpp
set<pair<int, int>> st;

st.insert({1, 3});
st.insert({2, 5});
st.insert({1, 3});
```

pairは第1要素を優先して比較する。
第1要素が等しい場合は第2要素で比較する。

### 存在判定・削除

```cpp
bool ok = st.contains({1, 3});

st.erase({1, 3});
```

### 走査

構造化束縛を使用する。

```cpp
for (auto [x, y] : st) {
    cout << x << ' ' << y << '\n';
}
```

### minmaxによるペアの正規化

順序を区別しない2要素の組を管理する場合に使う。

`minmax(a, b)` は最小値・最大値をpairとして返す。

```cpp
pair<int, int> p = minmax(a, b);
```

次の処理と同じ。

```cpp
pair<int, int> p = {min(a, b), max(a, b)};
```

常に小さい値が第1要素、大きい値が第2要素になる。

計算量：O(1)

#### 順序を区別しないペアの重複除去

```cpp
set<pair<int, int>> st;

st.insert(minmax(3, 1));
st.insert(minmax(1, 3));
```

結果：`{{1, 3}}`

挿入・検索・削除の際に同じ正規化を行う。

```cpp
st.insert(minmax(a, b));

bool ok = st.contains(minmax(a, b));

st.erase(minmax(a, b));
```

主な用途。

- 順序を区別しない2要素の組
- 無向グラフの辺
- 2人組の数え上げ
- ペアの重複除去

異なる2要素の組だけを管理したい場合。

```cpp
if (a != b) {
    st.insert(minmax(a, b));
}
```

2引数版のminmaxは参照のpairを返す。
戻り値を変数として保存する場合は、値としてコピーする
`pair<int, int>` などの型を明示する。

setに直接insertする場合は問題ない。

### pairに対するerase_if

第2要素がk以上のペアをすべて削除する。

```cpp
erase_if(st, [&](const auto& p) {
    return p.second >= k;
});
```

構造化束縛を使用する場合。

```cpp
erase_if(st, [&](const auto& p) {
    auto [x, y] = p;
    return x >= a && y >= b;
});
```

### 指定した値を含まないペアを削除

aもbも含まないペアを削除する。

```cpp
erase_if(st, [&](const auto& p) {
    auto [x, y] = p;
    return x != a && y != a &&
           x != b && y != b;
});
```

aまたはbを含むペアだけが残る。

### 第1要素による範囲削除

第1要素がx以下のペアをすべて削除する。

```cpp
st.erase(st.begin(), st.upper_bound({x, INT_MAX}));
```

第1要素がL以上R以下のペアをすべて削除する。

```cpp
st.erase(
    st.lower_bound({L, INT_MIN}),
    st.upper_bound({R, INT_MAX})
);
```

L <= R を前提とする。

pair<int, int>を使用する場合の例。
pair<ll, ll>の場合はLLONG_MIN、LLONG_MAXを使用する。

計算量：O(log N + K)

第1要素のソート順を利用できる場合は範囲削除、
第2要素や複数の条件を使用する場合はerase_ifが候補。

## 使用例：受付待ちの管理

呼ばれたが、まだ受付に行っていない人をsetで管理する。

```cpp
int next = 1;
set<int> st;

while (q--) {
    int typ;
    cin >> typ;

    if (typ == 1) {
        st.insert(next++);
    } else if (typ == 2) {
        int x;
        cin >> x;
        st.erase(x);
    } else {
        cout << *st.begin() << '\n';
    }
}
```

- 新しい人を追加する。
- 指定された人を削除する。
- 残っている人の最小番号を取得する。

イベント3では集合が空でないことが保証されている。

例題：
[ABC294 D - Bank](https://atcoder.jp/contests/abc294/tasks/abc294_d)

# map

キー順に管理される連想配列。

挿入・削除・検索の計算量：O(log N)

## 基本操作

```cpp
map<string, int> mp;

mp["apple"]++;
mp["banana"] = 5;

mp.erase("apple");
```

| 操作 | コード |
|---|---|
| 値の設定 | `mp[key] = val` |
| 加算 | `mp[key] += val` |
| 削除 | `mp.erase(key)` |
| 存在判定 | `mp.contains(key)` |
| 検索 | `mp.find(key)` |
| 要素数 | `mp.size()` |
| 空判定 | `mp.empty()` |
| 全削除 | `mp.clear()` |

## 存在しないキーへのアクセス

`mp[key]` はキーが存在しない場合、新しい要素を作成する。

```cpp
map<int, int> mp;

cout << mp[10] << '\n';     // 0
cout << mp.size() << '\n';  // 1
```

int型の値は0で初期化されるため、頻度集計に便利。

```cpp
map<int, int> freq;

for (int x : a) {
    freq[x]++;
}
```

存在判定や値の確認だけをしたい場合は、
containsやfindを使用する。

## 存在判定・検索

```cpp
if (mp.contains("apple")) {
    // 存在する
}
```

値を取得したい場合。

```cpp
auto it = mp.find("banana");

if (it != mp.end()) {
    cout << it->first << ' ' << it->second << '\n';
}
```

- `it->first`：キー
- `it->second`：値

## 最小キー・最大キー

```cpp
auto mn = mp.begin();
auto mx = prev(mp.end());

cout << mn->first << ' ' << mn->second << '\n';
cout << mx->first << ' ' << mx->second << '\n';
```

空でないことが前提。

キーの大小で管理されるため、値の最小・最大ではない。

## 二分探索

キーに対して二分探索する。

```cpp
auto it = mp.lower_bound(x);

if (it != mp.end()) {
    cout << it->first << ' ' << it->second << '\n';
}
```

xはmapのキーと対応する型とする。

upper_boundやprevの使い方はsetと同じ。

## 走査

キーの昇順に走査する。

```cpp
for (const auto& [key, value] : mp) {
    cout << key << ' ' << value << '\n';
}
```

値を書き換える場合。

```cpp
for (auto& [key, value] : mp) {
    value++;
}
```

キー自体は書き換えられない。

## 走査しながら削除

setと同様に、erase(it)の戻り値を使用する。

例：値が0の要素をすべて削除する。

```cpp
for (auto it = mp.begin(); it != mp.end();) {
    if (it->second == 0) {
        it = mp.erase(it);
    } else {
        ++it;
    }
}
```

C++20以降ならerase_ifも使用できる。

```cpp
erase_if(mp, [](const auto& p) {
    return p.second == 0;
});
```

## map<pair<int, int>, int>

2つの値の組をキーとして管理する。

```cpp
map<pair<int, int>, int> mp;

mp[{1, 3}]++;
mp[{2, 5}]++;
```

順序を区別しないペアの頻度集計。

```cpp
mp[minmax(a, b)]++;
```

minmaxによって、(a, b)と(b, a)を同じキーとして扱える。

# unordered_map

ハッシュテーブルによる連想配列。

キーの順序は保証されない。

挿入・削除・検索の計算量：平均O(1)、最悪O(N)

## 基本操作

```cpp
unordered_map<int, int> freq;

freq[10]++;
freq[20] += 3;

freq.erase(10);
```

基本的な操作方法はmapと同じ。

## 頻度集計

```cpp
unordered_map<int, int> freq;

for (int x : a) {
    freq[x]++;
}
```

## 走査

```cpp
for (const auto& [key, value] : freq) {
    cout << key << ' ' << value << '\n';
}
```

キー順に走査される保証はない。

走査しながら削除する場合も、
set・mapと同様に `it = freq.erase(it)` を使用する。

erase_ifも使用できる。

```cpp
erase_if(freq, [](const auto& p) {
    return p.second == 0;
});
```

## mapとの違い

| 操作・性質 | map | unordered_map |
|---|---|---|
| 挿入・削除・検索 | O(log N) | 平均O(1) |
| キーの順序 | 昇順 | 保証なし |
| 最小・最大キー | 取得可能 | 直接取得不可 |
| lower_bound | 使用可能 | 使用不可 |
| upper_bound | 使用可能 | 使用不可 |

キー順の管理が必要ならmapを使用する。

単純な頻度集計や存在判定ならunordered_mapも候補。

unordered_mapでは挿入によってrehashが発生すると、
既存のイテレータが無効になる場合があるため注意する。

# 使い分け

| データ構造 | 用途 |
|---|---|
| set | 重複なし・順序付き集合 |
| multiset | 重複あり・順序付き集合 |
| map | 順序付きのキーと値の管理 |
| unordered_set | 順序不要の集合 |
| unordered_map | 順序不要のキーと値の管理 |

# 注意点

- set・mapの二分探索にはメンバ関数を使用する。
- 空の集合に対してbegin()・rbegin()を参照しない。
- end()を参照しない。
- begin()より前にイテレータを移動しない。
- 削除した要素のイテレータは使用しない。
- 走査しながら削除する場合はeraseの戻り値を利用する。
- 走査中に要素を追加すると、新しい要素も走査される場合がある。
- erase_ifは全要素を走査する。
- 順序を区別しないペアはminmaxで正規化する。
- mapのoperator[]は存在しないキーを作成する。
- multisetのerase(x)はxと等しい要素をすべて削除する。

## 関連

- STL/sort-search
- STL/pair-tuple
- STL/multiset
- [lower_bound, upper_bound](lower_bound,%20upper_bound.md)
- STL/ラムダ式