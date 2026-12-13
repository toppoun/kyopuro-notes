
有向グラフの頂点を、すべての辺が前から後ろに向かうように並べる手法。

有向非巡回グラフ（DAG）に対して実行できる。

## 判別

- 作業間に前後関係・依存関係がある。
- ある作業を終えないと次の作業を開始できない。
- 条件を満たす頂点の並び順を求めたい。
- 有向グラフに閉路が存在するか判定したい。
- DAG上でDPを行いたい。
- 前提条件がすべてそろった頂点から処理したい。

## 基本原理

辺 `u → v` がある場合、uをvより先に処理する。

```text
1 → 3 → 5
    ↑   ↑
2 ──┘   │
└──→ 4 ─┘
```

可能な処理順序：

```text
1, 2, 3, 4, 5
2, 1, 4, 3, 5
```

条件を満たす順序は複数存在することがある。

### 入次数による管理

各頂点に入ってくる辺の本数を管理する。

1. 入次数が0の頂点をqueueに追加する。
2. queueから頂点を取り出す。
3. 取り出した頂点から出る辺を削除する。
4. 移動先の入次数を1減らす。
5. 入次数が0になった頂点をqueueに追加する。
6. queueが空になるまで繰り返す。

この方法をKahnのアルゴリズムという。

## グラフの構築

```cpp
vector<vector<int>> g(n);
vector<int> indeg(n);

for (int i = 0; i < m; i++) {
    int u, v;
    cin >> u >> v;
    --u;
    --v;

    g[u].push_back(v);
    indeg[v]++;
}
```

- `g[v]`：頂点vから出る辺の移動先
- `indeg[v]`：頂点vの入次数

辺は先に処理する頂点から後に処理する頂点へ張る。

## 基本テンプレート

```cpp
queue<int> q;
vector<int> order;

for (int v = 0; v < n; v++) {
    if (indeg[v] == 0) {
        q.push(v);
    }
}

while (!q.empty()) {
    int v = q.front();
    q.pop();

    order.push_back(v);

    for (int u : g[v]) {
        if (--indeg[u] == 0) {
            q.push(u);
        }
    }
}
```

`order`：トポロジカル順序。

すべての頂点を処理できた場合、
orderが条件を満たす並び順になる。

時間計算量：O(N + M)

## 汎用テンプレート

```cpp
struct TopologicalSort {
    vector<int> order;
    bool unique = true;
    bool is_dag;

    TopologicalSort(const vector<vector<int>>& g) {
        int n = ssize(g);
        vector<int> indeg(n);

        for (int v = 0; v < n; v++) {
            for (int u : g[v]) {
                indeg[u]++;
            }
        }

        queue<int> q;

        for (int v = 0; v < n; v++) {
            if (indeg[v] == 0) {
                q.push(v);
            }
        }

        while (!q.empty()) {
            if (q.size() > 1) {
                unique = false;
            }

            int v = q.front();
            q.pop();

            order.push_back(v);

            for (int u : g[v]) {
                if (--indeg[u] == 0) {
                    q.push(u);
                }
            }
        }

        is_dag = ssize(order) == n;

        if (!is_dag) {
            unique = false;
        }
    }
};
```

### 初期化

```cpp
TopologicalSort ts(g);
```

### 取得できる情報

| コード | 意味 |
|---|---|
| `ts.order` | 処理できた頂点の順序 |
| `ts.is_dag` | DAGであるか |
| `ts.unique` | トポロジカル順序が一意であるか |

閉路が存在する場合、orderには閉路の影響を受けずに処理できた頂点だけが含まれる。

元のグラフは変更されない。

前計算：O(N + M)

追加空間計算量：O(N)

## 閉路検出

すべての頂点を処理できなかった場合、
有向グラフに閉路が存在する。

```cpp
bool has_cycle = !ts.is_dag;
```

または基本テンプレートを使用した場合。

```cpp
bool has_cycle = ssize(order) != n;
```

閉路内の頂点は互いに依存しているため、
入次数が0にならない。

### 注意

一般の有向グラフでは、
処理されなかった頂点がすべて閉路上にあるとは限らない。

```text
1 → 2 → 3 → 4
    ↑   │
    └───┘
```

閉路上にあるのは2と3。

4は閉路上にないが、閉路から辺が伸びているため処理できない。

関数グラフの場合は、入次数0の頂点を削除した後に残る頂点が、ちょうど閉路上の頂点になる。

## トポロジカル順序が一意か判定

```cpp
bool ok = ts.unique;
```

各時点で入次数0の未処理頂点が1つだけなら、
次に処理する頂点が必ず決まる。

候補が2つ以上ある場合は複数の順序が存在する。

ただし、閉路が存在する場合は有効な順序自体が存在しない。

## 辞書順最小のトポロジカルソート

通常のqueueの代わりに最小ヒープを使用する。

処理可能な頂点のうち、
常に頂点番号が最小のものを選択する。

```cpp
vector<int> indeg(n);

for (int v = 0; v < n; v++) {
    for (int u : g[v]) {
        indeg[u]++;
    }
}

priority_queue<
    int,
    vector<int>,
    greater<int>
> pq;

vector<int> order;

for (int v = 0; v < n; v++) {
    if (indeg[v] == 0) {
        pq.push(v);
    }
}

while (!pq.empty()) {
    int v = pq.top();
    pq.pop();

    order.push_back(v);

    for (int u : g[v]) {
        if (--indeg[u] == 0) {
            pq.push(u);
        }
    }
}
```

`ssize(order) == n` の場合、
orderは辞書順最小のトポロジカル順序。

時間計算量：O(M + N log N)

追加空間計算量：O(N)

辞書順最大の場合は通常のpriority_queueを使用する。

## 各頂点の処理順序を取得

DAGであることを確認してから使用する。

```cpp
vector<int> pos(n);

for (int i = 0; i < n; i++) {
    pos[ts.order[i]] = i;
}
```

- `ts.order[i]`：i番目に処理する頂点
- `pos[v]`：頂点vを何番目に処理するか

すべての辺 `u → v` について、

```text
pos[u] < pos[v]
```

が成立する。

## DAG上のDP

DAGではトポロジカル順序に従って処理することで、
すべての遷移元を処理してから遷移先を処理できる。

以下の使用例はts.is_dagがtrueであることを前提とする。

### 最長経路

すべての頂点を始点候補とした、
辺の本数で数える最長経路。

```cpp
vector<int> dp(n);

for (int v : ts.order) {
    for (int u : g[v]) {
        dp[u] = max(dp[u], dp[v] + 1);
    }
}

int ans = *max_element(dp.begin(), dp.end());
```

`dp[v]`：頂点vを終点とする最長経路の辺数。

N >= 1を前提とする。

計算量：O(N + M)

### 特定の始点からの最長経路

始点をsに固定する。

```cpp
vector<int> dp(n, -1);

dp[s] = 0;

for (int v : ts.order) {
    if (dp[v] == -1) continue;

    for (int u : g[v]) {
        dp[u] = max(dp[u], dp[v] + 1);
    }
}
```

- `dp[v]`：sからvまでの最長経路の辺数
- `dp[v] == -1`：到達不可能

計算量：O(N + M)

### 経路数の数え上げ

始点sから各頂点までの経路数を求める。

```cpp
const ll MOD = 998244353;
vector<ll> dp(n);

dp[s] = 1;

for (int v : ts.order) {
    for (int u : g[v]) {
        dp[u] = (dp[u] + dp[v]) % MOD;
    }
}
```

`dp[v]`：sからvまでの経路数をMODで割った余り。

始点自身への長さ0の経路を1通りとする。

多重辺がある場合は、異なる辺を通る経路を
別の経路として数える。

計算量：O(N + M)

### DAG上のDPの更新方法

| 目的 | 遷移 |
|---|---|
| 最長経路 | `dp[u] = max(dp[u], dp[v] + cost)` |
| 最短経路 | `dp[u] = min(dp[u], dp[v] + cost)` |
| 経路数 | `dp[u] += dp[v]` |
| 到達可能性 | `dp[u] = dp[u] \|\| dp[v]` |

最長・最短経路では到達不可能な状態からの遷移を除外する。

初期値は目的に合わせて設定する。

## 依存関係の管理

トポロジカルソートは、
必要な条件がすべてそろった対象を処理する方法としても使える。

```cpp
for (int u : g[v]) {
    if (--indeg[u] == 0) {
        q.push(u);
    }
}
```

indegを辺の本数ではなく、
未達成の前提条件の個数と考える。

ある条件を満たしたら、
その条件を必要とする対象の残数を減らす。

残数が0になれば処理可能になる。

## 使い分け

| 求めたい情報 | 使用する方法 |
|---|---|
| 条件を満たす順序 | 通常のトポロジカルソート |
| 有向グラフの閉路の有無 | 処理できた頂点数 |
| 順序が一意か | queue内の候補数 |
| 辞書順最小の順序 | 最小ヒープ |
| 各頂点の処理順序 | orderから逆引き配列を作成 |
| DAG上の最長・最短経路 | トポロジカル順序＋DP |
| DAG上の経路数 | トポロジカル順序＋DP |
| 前提条件がそろった対象 | 残数管理 |

## 計算量

頂点数をN、辺数をMとする。

| 処理 | 時間計算量 | 追加空間計算量 |
|---|---|---|
| 通常のトポロジカルソート | O(N + M) | O(N) |
| 閉路検出 | O(N + M) | O(N) |
| 一意性判定 | O(N + M) | O(N) |
| 辞書順最小 | O(M + N log N) | O(N) |
| DAG上のDP | O(N + M) | O(N) |

隣接リスト自体の空間計算量はO(N + M)。

DAG上のDPは各頂点・各辺を定数時間で処理する場合。

## 注意点

- 有向グラフに対して使用する。
- 辺の向きは処理の前後関係に合わせる。
- 入次数は辺の本数で数える。
- 多重辺もそれぞれ処理する。
- 基本テンプレートはindegを書き換える。
- 閉路がある場合は完全なトポロジカル順序を取得できない。
- 一般の有向グラフでは未処理頂点と閉路上の頂点は一致しない。
- DAG上のDPはトポロジカルソートの成功を確認してから行う。

## 考察時の着目点

- 頂点間に処理の前後関係がないか。
- 前提条件を有向辺として表現できないか。
- 未達成の条件数を管理できないか。
- 処理可能になった頂点から順に確定できないか。
- グラフ上のDPを適切な順序で更新できないか。

## 関連

- [グラフの実装一覧](グラフの実装一覧.md)
- [BFS](BFS.md)
- [DFS](DFS.md)
- [逆向きグラフ](逆向きグラフ（Reverse%20Graph）.md)
- [関数グラフ](関数グラフ（Functional%20Graph）.md)
- [閉路検出](閉路検出（Cycle%20Detection）.md)
- [DP](../DP/DP.md)