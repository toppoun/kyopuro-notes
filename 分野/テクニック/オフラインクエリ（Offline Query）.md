
すべてのクエリを事前に取得し、
処理しやすい順序に並べ替えてから答えを求める手法。

入力順に処理する必要がない場合、
クエリをソートすることで前回までの計算結果を再利用できる。

## オンラインとオフライン

| 方法 | 処理方法 |
|---|---|
| オンライン | クエリを受け取った順に処理する |
| オフライン | 全クエリを取得してから処理順序を決める |

オフライン処理では、クエリの処理順序と
答えの出力順序を分離する。

## 判別

- クエリがすべて事前に与えられる。
- 各クエリが独立している。
- クエリごとに同じような探索を繰り返している。
- 閾値以下・以上の要素について調べたい。
- クエリを並べ替えると処理対象が単調に増減する。
- 前回のクエリで計算した情報を再利用できそう。
- ある時点までに追加された要素について調べたい。

## 基本原理

例えば、各クエリについて
値が `x` 以下の要素の個数を求める。

```text
a = [1, 3, 4, 7, 9]

クエリの入力順：
7, 2, 5

処理順：
2, 5, 7
```

クエリを昇順に処理すれば、
条件を満たす要素は増えるだけになる。

```text
x = 2
[1] 3 4 7 9

x = 5
[1 3 4] 7 9

x = 7
[1 3 4 7] 9
```

以前に処理した要素を調べ直す必要がない。

## クエリの保存

### pairを使用する場合

クエリの値と元のインデックスを保存する。

```cpp
vector<pair<ll, int>> queries(q);

for (int i = 0; i < q; i++) {
    ll x;
    cin >> x;

    queries[i] = {x, i};
}

sort(queries.begin(), queries.end());
```

- `x`：クエリの処理条件
- `i`：元の入力順序

### 構造体を使用する場合

クエリに複数の情報がある場合。

```cpp
struct Query {
    ll x;
    int l, r;
    int id;
};

vector<Query> queries(q);

for (int i = 0; i < q; i++) {
    auto& [x, l, r, id] = queries[i];

    cin >> x >> l >> r;

    id = i;
}

sort(queries.begin(), queries.end(),
    [](const Query& a, const Query& b) {
        return a.x < b.x;
    }
);
```

処理順序を決める値を基準にソートする。

## 答えを元の順序に戻す

```cpp
vector<ll> ans(q);

for (auto [x, id] : queries) {
    // クエリの答えを計算する

    ans[id] = result;
}
```

`result` は各クエリについて計算した答え。

最後に入力順で出力する。

```cpp
for (ll x : ans) {
    cout << x << '\n';
}
```

クエリを処理した順番で出力しないようにする。

## 基本テンプレート：閾値による処理

各クエリについて、
値が `x` 以下の要素数を求める。

### 前計算

```cpp
sort(a.begin(), a.end());
sort(queries.begin(), queries.end());
```

`queries` の各要素は `{x, id}` とする。

### クエリ処理

```cpp
vector<ll> ans(q);

int p = 0;

for (auto [x, id] : queries) {
    while (p < n && a[p] <= x) {
        p++;
    }

    ans[id] = p;
}
```

`p` は条件を満たす要素数であり、
次に調べる要素の位置でもある。

クエリが昇順なので、
`p` が減少することはない。

各要素は最大1回しか処理されない。

時間計算量：

O(N log N + Q log Q + N + Q)

追加空間計算量：O(Q)

## 境界条件と処理順序

| 条件 | 配列の順序 | クエリの順序 | 追加条件 |
|---|---|---|---|
| x以下 | 昇順 | 昇順 | `a[p] <= x` |
| x未満 | 昇順 | 昇順 | `a[p] < x` |
| x以上 | 降順 | 降順 | `a[p] >= x` |
| xより大きい | 降順 | 降順 | `a[p] > x` |

例えば、値が `x` 以上の要素数を求める場合。

```cpp
sort(a.rbegin(), a.rend());
sort(queries.rbegin(), queries.rend());

vector<ll> ans(q);

int p = 0;

for (auto [x, id] : queries) {
    while (p < n && a[p] >= x) {
        p++;
    }

    ans[id] = p;
}
```

処理対象が増える方向にソートする。

## 条件を満たす要素の合計

個数だけでなく、合計も管理できる。

各クエリについて、
値が `x` 以下の要素の合計を求める。

```cpp
sort(a.begin(), a.end());
sort(queries.begin(), queries.end());

vector<ll> ans(q);

int p = 0;
ll sum = 0;

for (auto [x, id] : queries) {
    while (p < n && a[p] <= x) {
        sum += a[p];
        p++;
    }

    ans[id] = sum;
}
```

`while` 内で新しい要素の寄与を追加する。

同様に、条件を満たす要素について、

- 個数
- 合計
- 最大値・最小値
- 種類数
- 同じ値を持つペア数

などを管理できる。

## 汎用テンプレート

要素とクエリをキーでソートし、
条件を満たした要素を順番に追加する。

```cpp
template<class Add, class Get>
void offline_le(
    vector<pair<ll, int>> elements,
    vector<pair<ll, int>> queries,
    Add add,
    Get get
) {
    sort(elements.begin(), elements.end());
    sort(queries.begin(), queries.end());

    int p = 0;

    for (auto [x, id] : queries) {
        while (
            p < ssize(elements) &&
            elements[p].first <= x
        ) {
            add(elements[p].second);
            p++;
        }

        get(id);
    }
}
```

### 引数

| 引数 | 意味 |
|---|---|
| `elements` | `{要素のキー, 要素ID}` |
| `queries` | `{閾値, クエリID}` |
| `add(id)` | 条件を満たした要素の追加処理 |
| `get(id)` | クエリの答えを記録する処理 |

`add()` と `get()` の内容を変更することで、
さまざまなクエリに対応できる。

元の `elements` と `queries` は変更しない。

### 使用例：閾値以下の要素の合計

```cpp
vector<pair<ll, int>> elements;

for (int i = 0; i < n; i++) {
    elements.emplace_back(a[i], i);
}

vector<ll> ans(q);

ll sum = 0;

offline_le(
    elements,
    queries,
    [&](int i) {
        sum += a[i];
    },
    [&](int id) {
        ans[id] = sum;
    }
);
```

`add()` と `get()` がO(1)の場合、

時間計算量：O(N log N + Q log Q)

追加空間計算量：O(N + Q)

## Fenwick Treeとの組み合わせ

値に関する条件と、
元の配列の位置に関する条件を同時に扱う。

例えば、各クエリについて、

- 半開区間 `[l, r)`
- 値が `x` 以下

の両方を満たす要素数を求める。

通常のソートだけでは、
元の配列の位置情報を失ってしまう。

そこで、元のインデックスを保持し、
条件を満たした要素の位置をFenwick Treeに登録する。

## 区間内の閾値以下の要素数

### 要素の保存

```cpp
vector<pair<ll, int>> elements(n);

for (int i = 0; i < n; i++) {
    elements[i] = {a[i], i};
}

sort(elements.begin(), elements.end());
```

`{値, 元のインデックス}` の順に保存する。

### クエリの保存

```cpp
struct Query {
    ll x;
    int l, r;
    int id;
};

vector<Query> queries(q);

for (int i = 0; i < q; i++) {
    auto& [x, l, r, id] = queries[i];

    cin >> l >> r >> x;

    id = i;
}

sort(queries.begin(), queries.end(),
    [](const Query& a, const Query& b) {
        return a.x < b.x;
    }
);
```

入力は `0-indexed` の半開区間 `[l, r)` とする。

`0 <= l <= r <= n` を前提とする。

### クエリ処理

ACLのFenwick Treeを使用する。

```cpp
#include <atcoder/fenwicktree>
```

```cpp
atcoder::fenwick_tree<ll> fw(n);

vector<ll> ans(q);

int p = 0;

for (auto [x, l, r, id] : queries) {
    while (
        p < n &&
        elements[p].first <= x
    ) {
        int idx = elements[p].second;

        fw.add(idx, 1);

        p++;
    }

    ans[id] = fw.sum(l, r);
}
```

Fenwick Treeには、
現在のクエリの閾値以下である要素の位置だけが登録される。

### イメージ

```text
a = [5, 2, 8, 1, 4]

x = 3 のとき

a:     5 2 8 1 4
登録:  0 1 0 1 0

x = 5 のとき

a:     5 2 8 1 4
登録:  1 1 0 1 1
```

登録された値の区間和を取得すれば、
条件を満たす要素数になる。

時間計算量：

O(N log N + Q log Q + (N + Q) log N)

空間計算量：O(N + Q)

### 区間内の閾値以下の要素の合計

登録する値を1から元の要素の値に変更する。

```cpp
fw.add(idx, a[idx]);
```

クエリ処理は同じ。

```cpp
ans[id] = fw.sum(l, r);
```

## Union-Findとの組み合わせ

辺の重みがあるグラフについて、
重みが `x` 以下の辺だけを使用できるとする。

各クエリで、
頂点 `u` と頂点 `v` が連結しているか判定する。

クエリを閾値の昇順に処理すれば、
使用可能な辺は増えるだけになる。

### 辺の保存

```cpp
struct Edge {
    ll w;
    int u, v;
};

vector<Edge> edges(m);

for (auto& [w, u, v] : edges) {
    cin >> u >> v >> w;

    --u;
    --v;
}

sort(edges.begin(), edges.end(),
    [](const Edge& a, const Edge& b) {
        return a.w < b.w;
    }
);
```

### クエリの保存

```cpp
struct Query {
    ll x;
    int u, v;
    int id;
};

vector<Query> queries(q);

for (int i = 0; i < q; i++) {
    auto& [x, u, v, id] = queries[i];

    cin >> u >> v >> x;

    --u;
    --v;

    id = i;
}

sort(queries.begin(), queries.end(),
    [](const Query& a, const Query& b) {
        return a.x < b.x;
    }
);
```

### クエリ処理

```cpp
#include <atcoder/dsu>
```

```cpp
atcoder::dsu uf(n);

vector<bool> ans(q);

int p = 0;

for (auto [x, u, v, id] : queries) {
    while (
        p < m &&
        edges[p].w <= x
    ) {
        uf.merge(
            edges[p].u,
            edges[p].v
        );

        p++;
    }

    ans[id] = uf.same(u, v);
}
```

各クエリについてUnion-Findを
最初から構築する必要がない。

### 取得する情報を変更する

| 目的 | 使用する処理 |
|---|---|
| uとvが連結しているか | `uf.same(u, v)` |
| uの連結成分のサイズ | `uf.size(u)` |
| uの所属する代表元 | `uf.leader(u)` |

辺の追加時に連結成分数などを
差分更新することもできる。

### 連結成分数を管理する

初期状態では辺が存在しない。

```cpp
int components = n;
```

辺を追加する際に、

```cpp
if (!uf.same(u, v)) {
    uf.merge(u, v);
    components--;
}
```

異なる連結成分が結合した場合だけ減少する。

前計算と全クエリの時間計算量：

O(N + M log M + Q log Q + (M + Q)α(N))

## イベントソート

要素の追加とクエリを、
同じイベントとして並べて処理する方法。

スイープラインとも呼ばれる考え方の1つ。

各イベントについて、
処理する座標・時刻・種類を保持する。

```cpp
struct Event {
    ll x;
    int type;
    int id;
};
```

例えば、

- `type == 0`：要素の追加
- `type == 1`：クエリ

とする。

### イベントの構築

```cpp
vector<Event> events;

for (int i = 0; i < n; i++) {
    events.push_back({a[i], 0, i});
}

for (auto [x, id] : queries) {
    events.push_back({x, 1, id});
}
```

ここでは `queries` の各要素を
`{閾値, クエリID}` とする。

### ソート

```cpp
sort(events.begin(), events.end(),
    [](const Event& a, const Event& b) {
        return tie(a.x, a.type)
             < tie(b.x, b.type);
    }
);
```

座標が同じ場合は、
`type` が小さいイベントを先に処理する。

### イベント処理

```cpp
vector<ll> ans(q);

ll cnt = 0;

for (auto [x, type, id] : events) {
    if (type == 0) {
        cnt++;
    } else {
        ans[id] = cnt;
    }
}
```

追加を先に処理しているため、
値が `x` 以下の要素数を取得できる。

## 同じ座標のイベントの処理順序

イベントソートでは、
同じ座標に複数のイベントが存在する場合の
処理順序が重要になる。

### 閾値による数え上げ

| 求める条件 | 同じ座標での処理順序 |
|---|---|
| 値がx以下 | 追加 → クエリ |
| 値がx未満 | クエリ → 追加 |

### 区間の重複数

半開区間 `[l, r)` の場合、
位置 `r` では区間が終了している。

ある座標での正確な重複数を取得する場合、

```text
終了 → 開始 → クエリ
```

の順に処理する。

閉区間 `[l, r]` の場合は、
両端を含むため、

```text
開始 → クエリ → 終了
```

の順に処理する。

イベントの意味に応じて、
同じ座標での優先順位を決定する。

## 削除操作を逆順に処理する

削除が繰り返される問題では、
クエリを逆順に処理することで、
削除を追加に置き換えられる場合がある。

特にUnion-Findは辺の追加に対応できるが、
通常の実装では辺の削除に対応できない。

```text
順方向：

辺Aを削除
辺Bを削除
辺Cを削除

逆方向：

辺Cを追加
辺Bを追加
辺Aを追加
```

### 辺削除クエリの逆順処理

最初に無向グラフが与えられ、
以下のクエリが存在するとする。

- 辺を1本削除する。
- 2頂点が連結しているか判定する。

各辺は高々1回だけ削除されることを前提とする。

### クエリの表現

```cpp
struct Query {
    int type;
    int x, y;
};

vector<Query> queries(q);
```

- `type == 0`：辺ID `x` を削除
- `type == 1`：頂点 `x` と頂点 `y` の連結判定

`edges[id]` は辺の両端を格納した
`pair<int, int>` とする。

### 最終状態を構築

```cpp
vector<bool> removed(m);

for (auto [type, x, y] : queries) {
    if (type == 0) {
        removed[x] = true;
    }
}

atcoder::dsu uf(n);

for (int i = 0; i < m; i++) {
    if (removed[i]) continue;

    auto [u, v] = edges[i];

    uf.merge(u, v);
}
```

最終的に削除されていない辺だけを追加する。

### 逆順に処理

```cpp
vector<bool> ans(q);

for (int i = q - 1; i >= 0; i--) {
    auto [type, x, y] = queries[i];

    if (type == 0) {
        auto [u, v] = edges[x];

        uf.merge(u, v);
    } else {
        ans[i] = uf.same(x, y);
    }
}
```

削除操作を逆順にたどることで、
削除された辺を復元する。

### 答えの出力

```cpp
for (int i = 0; i < q; i++) {
    if (queries[i].type == 1) {
        cout << (ans[i] ? "Yes" : "No")
             << '\n';
    }
}
```

時間計算量：O(N + (M + Q)α(N))

追加空間計算量：O(N + M + Q)

辺の追加と削除が任意に混在する場合は、
この方法だけでは対応できない。

## オンライン処理との使い分け

| 条件 | 使用する方法 |
|---|---|
| 全クエリが事前に分かる | オフライン処理を検討 |
| クエリが独立している | ソートによる並べ替え |
| 閾値によって対象が単調に増える | ソート＋二点走査 |
| 値と位置の条件がある | Fenwick Treeとの組み合わせ |
| 使用可能な辺が単調に増える | Union-Findとの組み合わせ |
| 座標・時刻によって状態が変化する | イベントソート |
| 削除を追加に変換できる | 逆順処理 |
| 前の答えによって次の入力が決まる | オンライン処理 |

すべてのクエリが与えられるからといって、
自由に並べ替えられるとは限らない。

操作順序が結果に影響する場合は、
元の時系列を保存する必要がある。

## 二分探索との使い分け

静的な配列について、
閾値以下の要素数を求めるだけなら、
通常の二分探索でも解ける。

```cpp
sort(a.begin(), a.end());

for (ll x : xs) {
    ll ans =
        upper_bound(a.begin(), a.end(), x)
        - a.begin();

    cout << ans << '\n';
}
```

時間計算量：O(N log N + Q log N)

一方、オフライン処理では、
要素を追加するたびに状態を更新できる。

単純な個数・合計だけでなく、
連結成分や位置情報などを管理する場合に
特に有効になる。

## 計算量

Nを要素数、Qをクエリ数とする。

| 方法 | 時間計算量 |
|---|---|
| 毎回全要素を探索 | O(NQ) |
| ソート＋二分探索 | O(N log N + Q log N) |
| ソート＋二点走査 | O(N log N + Q log Q) |
| ソート後の単純なクエリ処理 | O(N + Q) |
| イベントソート | O((N + Q) log(N + Q)) |
| Fenwick Treeとの組み合わせ | O(N log N + Q log Q + (N + Q) log N) |

ソートとクエリ処理の計算量を分けて考える。

## 注意点

- クエリを並べ替えても答えが変わらないか確認する。
- 元のクエリIDを保持する。
- 答えは元の入力順で出力する。
- 処理対象が単調に増減する方向にソートする。
- 以前に追加した要素を重複して追加しない。
- `while` 内の範囲チェックを先に行う。
- 以上・以下と、より大きい・より小さいを区別する。
- 同じ座標のイベントの処理順序に注意する。
- 元のインデックスが必要ならソート前に保持する。
- 逆順処理では最終状態から開始する。
- 更新操作の順序に依存する問題では安易にソートしない。
- 状態の更新・取得自体の計算量も確認する。

## 考察時の着目点

- クエリを入力順に処理する必要があるか。
- クエリを昇順・降順に並べ替えられないか。
- 処理対象が増えるだけの状態にできないか。
- 前回のクエリの情報を再利用できないか。
- 2つの条件のうち片方をソートで処理できないか。
- 残りの条件をFenwick Treeなどで管理できないか。
- 操作とクエリをイベントとして統一できないか。
- 逆順に処理すれば削除を追加に変換できないか。

## 関連

- [テクニックの実装一覧](テクニックの実装一覧.md)
- [lower_bound, upper_bound](../../STL/lower_bound,%20upper_bound.md)
- [sort-search](../../STL/sort-search.md)
- [尺取り法](../配列・区間/尺取り法.md)
- [差分更新](差分更新.md)
- [区間マージ](../配列・区間/区間マージ（Interval%20Merge）.md)
- [座標圧縮](../配列・区間/座標圧縮.md)
- [imos法](../配列・区間/imos法.md)
- [Fenwick Tree（BIT）](../データ構造/Fenwick%20Tree（BIT%29.md)
- [Segtree（セグメント木）](../データ構造/Segtree（セグメント木）.md)
- [Union-Find](../データ構造/Union-Find.md)