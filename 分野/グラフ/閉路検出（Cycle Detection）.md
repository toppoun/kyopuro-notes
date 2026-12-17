
グラフ内に閉路（サイクル）が存在するかを判定する。

有向グラフと無向グラフでは判定方法が異なる。

## 判別

- グラフ内に閉路が存在するか。
- ある頂点から出発して元の頂点に戻れるか。
- グラフが木・森であるか。
- 依存関係が循環していないか。
- 辺を追加すると閉路が発生するか。
- 閉路を構成する頂点を取得したい。

## 使い分け

| グラフ | 目的 | 使用する方法 |
|---|---|---|
| 有向 | 閉路の有無 | トポロジカルソート |
| 有向 | 閉路の復元 | DFS |
| 無向 | 閉路の有無 | Union-Find・DFS |
| 無向 | 辺追加時の閉路判定 | Union-Find |
| 無向 | 閉路の復元 | DFS |
| 関数グラフ | 閉路上の頂点の取得 | 入次数による削除 |
| 関数グラフ | 閉路の長さ・所属情報 | 関数グラフの分解 |

## 有向グラフ

### トポロジカルソートによる判定

すべての頂点をトポロジカル順序に並べられなければ、
閉路が存在する。

```cpp
TopologicalSort ts(g);

bool has_cycle = !ts.is_dag;
```

詳細な実装はトポロジカルソートを参照。

計算量：O(N + M)

閉路の有無だけを判定したい場合は、
この方法で十分。

### DFSによる判定

各頂点の探索状態を3種類に分ける。

| color[v] | 状態 |
|---|---|
| 0 | 未訪問 |
| 1 | 探索中 |
| 2 | 探索完了 |

探索中の頂点に再び到達した場合、
現在の探索経路上に閉路が存在する。

```text
1 → 2 → 3 → 4
    ↑       │
    └───────┘
```

1 → 2 → 3 → 4 と探索したとき、
4から探索中の2に戻るため閉路が存在する。

一方、探索完了した頂点に到達しても、
閉路が存在するとは限らない。

```text
1 → 2 → 4
    3 → 4
```

同じ頂点4に複数の経路から到達するが、
閉路は存在しない。

### 基本テンプレート：再帰DFS

`g[v]` は頂点vからの移動先一覧。

```cpp
vector<int> color(n);

auto dfs = [&](auto&& self, int v) -> bool {
    color[v] = 1;

    for (int u : g[v]) {
        if (color[u] == 1) {
            return true;
        }

        if (color[u] == 0 && self(self, u)) {
            return true;
        }
    }

    color[v] = 2;
    return false;
};

bool has_cycle = false;

for (int v = 0; v < n; v++) {
    if (color[v] != 0) continue;

    if (dfs(dfs, v)) {
        has_cycle = true;
        break;
    }
}
```

時間計算量：O(N + M)

追加空間計算量：O(N)

再帰が深くなるグラフでは、
スタックオーバーフローに注意する。

## 有向グラフの閉路復元

DFSで探索元の頂点を記録しておく。

探索中の頂点uに頂点vから到達した場合、
parentを使ってvからuまで戻ることで、
閉路を構成する頂点を取得できる。

```text
     parent[4] = 3
     parent[3] = 2

1 → 2 → 3 → 4
    ↑       │
    └───────┘

復元結果：2 → 3 → 4 → 2
```

### 汎用テンプレート：非再帰DFS

再帰を使用せず、スタックで探索状態を管理する。

```cpp
vector<int> directed_cycle(
    const vector<vector<int>>& g
) {
    int n = ssize(g);

    vector<int> color(n);
    vector<int> parent(n, -1);
    vector<int> idx(n);

    vector<int> st;

    for (int s = 0; s < n; s++) {
        if (color[s] != 0) continue;

        color[s] = 1;
        st.push_back(s);

        while (!st.empty()) {
            int v = st.back();

            // すべての辺を探索した
            if (idx[v] == ssize(g[v])) {
                color[v] = 2;
                st.pop_back();
                continue;
            }

            int u = g[v][idx[v]++];

            if (color[u] == 0) {
                parent[u] = v;
                color[u] = 1;
                st.push_back(u);

            } else if (color[u] == 1) {
                // 閉路を復元
                vector<int> cycle;

                for (int x = v; x != u; x = parent[x]) {
                    cycle.push_back(x);
                }

                cycle.push_back(u);
                reverse(cycle.begin(), cycle.end());
                cycle.push_back(u);

                return cycle;
            }
        }
    }

    return {};
}
```

| 変数 | 意味 |
|---|---|
| `color[v]` | 頂点vの探索状態 |
| `parent[v]` | 頂点vの探索元 |
| `idx[v]` | 次に調べる隣接頂点の添字 |
| `st` | 現在のDFSの探索経路 |
| `cycle` | 復元した閉路 |

### 使用例

```cpp
auto cycle = directed_cycle(g);

bool has_cycle = !cycle.empty();
```

閉路が存在しない場合は空の配列を返す。

閉路が複数存在する場合は、
最初に発見した閉路を1つ返す。

### 閉路の長さ

始点と終点が同じ頂点になるため、
最後の頂点は重複している。

```text
cycle = [2, 3, 4, 2]
```

閉路長は3。

```cpp
int len = cycle.empty() ? 0 : ssize(cycle) - 1;
```

### 閉路を構成する頂点一覧

最後の重複頂点を除く。

```cpp
if (!cycle.empty()) {
    cycle.pop_back();
}
```

時間計算量：O(N + M)

追加空間計算量：O(N)

## 無向グラフ

無向グラフでは、頂点uから頂点vに移動すると、
vの隣接リストにもuが存在する。

```text
1 ── 2 ── 3
```

1 → 2 と探索したとき、
2から1に戻れるが、これは閉路ではない。

同じ辺を逆向きにたどっているだけである。

そのため、探索に使用した辺を除外する必要がある。

## Union-Findによる閉路検出

無向グラフの閉路の有無だけを調べたい場合は、
Union-Findが簡単。

辺を追加するとき、
両端の頂点がすでに同じ連結成分に属していれば、
その辺を追加することで閉路が発生する。

```text
1 ── 2 ── 3

1と3はすでに連結している。

ここに辺1-3を追加すると、

1 ── 2
 \   /
   3

閉路が発生する。
```

### テンプレート（ACL）

```cpp
#include <atcoder/dsu>
```

```cpp
atcoder::dsu uf(n);

bool has_cycle = false;

for (int i = 0; i < m; i++) {
    int u, v;
    cin >> u >> v;
    --u;
    --v;

    if (uf.same(u, v)) {
        has_cycle = true;
    } else {
        uf.merge(u, v);
    }
}
```

自己ループや多重辺にも対応できる。

時間計算量：O(N + Mα(N))

空間計算量：O(N)

α(N)は逆アッカーマン関数で、
競技プログラミングではほぼ定数と考えてよい。

### 閉路を作らない辺の選択

閉路を作る辺を除外し、
森を構成する辺だけを取得する。

```cpp
atcoder::dsu uf(n);

vector<pair<int, int>> edges;

for (auto [u, v] : input_edges) {
    if (uf.same(u, v)) continue;

    uf.merge(u, v);
    edges.push_back({u, v});
}
```

この考え方は最小全域木を求める
クラスカル法にも利用される。

## 無向グラフの閉路復元

### 辺ID付きグラフの構築

単に親頂点を除外する方法では、
多重辺による閉路を検出できない。

各辺に固有のIDを付けて管理する。

```cpp
vector<vector<pair<int, int>>> g(n);

for (int id = 0; id < m; id++) {
    int u, v;
    cin >> u >> v;
    --u;
    --v;

    g[u].push_back({v, id});
    g[v].push_back({u, id});
}
```

`g[v]` の各要素は `{移動先, 辺ID}`。

同じ無向辺の両方向には同じIDを付ける。

### 汎用テンプレート：非再帰DFS

```cpp
vector<int> undirected_cycle(
    const vector<vector<pair<int, int>>>& g
) {
    int n = ssize(g);

    vector<int> color(n);
    vector<int> parent(n, -1);
    vector<int> pe(n, -1);
    vector<int> idx(n);

    vector<int> st;

    for (int s = 0; s < n; s++) {
        if (color[s] != 0) continue;

        color[s] = 1;
        st.push_back(s);

        while (!st.empty()) {
            int v = st.back();

            if (idx[v] == ssize(g[v])) {
                color[v] = 2;
                st.pop_back();
                continue;
            }

            auto [u, id] = g[v][idx[v]++];

            // 探索に使用した辺は除外する
            if (id == pe[v]) continue;

            if (color[u] == 0) {
                parent[u] = v;
                pe[u] = id;
                color[u] = 1;
                st.push_back(u);

            } else if (color[u] == 1) {
                vector<int> cycle;

                for (int x = v; x != u; x = parent[x]) {
                    cycle.push_back(x);
                }

                cycle.push_back(u);
                reverse(cycle.begin(), cycle.end());
                cycle.push_back(u);

                return cycle;
            }
        }
    }

    return {};
}
```

`pe[v]`：頂点vへの探索に使用した辺のID。

有向グラフのDFSと異なり、
探索に使用した無向辺を除外する。

### 使用例

```cpp
auto cycle = undirected_cycle(g);

bool has_cycle = !cycle.empty();
int len = has_cycle ? ssize(cycle) - 1 : 0;
```

自己ループの場合：

```text
cycle = [1, 1]
閉路長 = 1
```

多重辺の場合：

```text
cycle = [1, 2, 1]
閉路長 = 2
```

自己ループ・多重辺を閉路として扱うかは、
問題の定義に従う。

時間計算量：O(N + M)

追加空間計算量：O(N)

## 木・森と閉路の関係

無向グラフについて以下が成立する。

| 条件 | グラフの性質 |
|---|---|
| 閉路が存在しない | 森 |
| 連結かつ閉路が存在しない | 木 |
| 連結かつ M = N - 1 | 木 |
| 閉路がなく連結成分数がC | M = N - C |

Nは頂点数、Mは辺数。

### 木であるかの判定

N >= 1の無向グラフを前提とする。

Union-Findで連結成分を管理した後、

```cpp
bool is_tree = m == n - 1 && uf.size(0) == n;
```

辺数がN-1で、すべての頂点が連結していれば木。

### 閉路をなくすために削除する最小辺数

連結成分数をCとすると、
各連結成分を木にするために必要な辺の総数はN-C。

したがって、削除すべき辺の最小本数は、

```cpp
ll ans = (ll)m - n + c;
```

ACLのUnion-Findから連結成分数を取得する場合。

```cpp
int c = 0;

for (int v = 0; v < n; v++) {
    if (uf.leader(v) == v) {
        c++;
    }
}
```

Union-Findで辺を追加しようとしたとき、
すでに連結しているため追加できなかった辺の本数とも一致する。

## 関数グラフの閉路検出

すべての頂点の出次数が1の場合は、
通常の閉路検出よりも関数グラフ専用の方法が便利。

- 訪問順序による閉路検出
- 入次数0の頂点の削除
- 閉路の長さの取得
- 閉路までの距離
- 所属する閉路のID

詳細は関数グラフを参照。

## 計算量

Nを頂点数、Mを辺数とする。

| 方法 | 時間計算量 | 追加空間計算量 |
|---|---|---|
| トポロジカルソート | O(N + M) | O(N) |
| 再帰DFS | O(N + M) | O(N) |
| 非再帰DFS | O(N + M) | O(N) |
| Union-Find | O(N + Mα(N)) | O(N) |
| 関数グラフの分解 | O(N) | O(N) |

隣接リストの保持に必要な空間は含めない。

## 注意点

- 有向グラフと無向グラフを区別する。
- 有向グラフでは訪問済みと探索中を区別する。
- 無向グラフでは探索に使用した辺を除外する。
- 多重辺が存在する場合は辺IDで管理する。
- 非連結グラフでは未訪問の全頂点を始点候補にする。
- 再帰DFSではスタックオーバーフローに注意する。
- 閉路の有無だけが必要なら復元する必要はない。
- Union-Findは一般の有向グラフの閉路検出には使用できない。
- 復元テンプレートは閉路を1つだけ取得する。
- 最短の閉路やすべての閉路を求める場合は別の方法が必要。

## 関連

- [グラフの実装一覧](グラフの実装一覧.md)
- [DFS](DFS.md)
- [経路復元](経路復元.md)
- [トポロジカルソート](トポロジカルソート（Topological%20Sort）.md)
- [関数グラフ](関数グラフ（Functional%20Graph）.md)
- [Union-Find](../データ構造/Union-Find.md)
- [木の基本](../木/木の基本.md)