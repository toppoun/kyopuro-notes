
有向グラフのすべての辺の向きを逆にしたグラフ。

通常は始点から到達できる頂点を探索するが、
逆向きグラフでは目的地に到達できる頂点を探索できる。

## 判別

- ある頂点に到達できる頂点をすべて求めたい。
- 全頂点から特定の目的地までの最短距離を求めたい。
- 各頂点に入ってくる辺を管理したい。
- 遷移先から遷移元を調べたい。
- 各頂点から個別に探索すると計算量が間に合わない。

## 基本原理

元のグラフ

```text
1 → 3 ← 2
    ↓
    4 → 5
```

逆向きグラフ

```text
1 ← 3 → 2
    ↑
    4 ← 5
```

元のグラフで頂点vから頂点tに到達できることと、
逆向きグラフで頂点tから頂点vに到達できることは同値。

## グラフの構築

### 入力時に両方作成する

```cpp
vector<vector<int>> g(n), rg(n);

for (int i = 0; i < m; i++) {
    int u, v;
    cin >> u >> v;
    --u;
    --v;

    g[u].push_back(v);
    rg[v].push_back(u);
}
```

- `g[v]`：頂点vから移動できる頂点一覧
- `rg[v]`：頂点vに移動してくる頂点一覧

### 既存のグラフから作成する

```cpp
vector<vector<int>> rg(n);

for (int v = 0; v < n; v++) {
    for (int u : g[v]) {
        rg[u].push_back(v);
    }
}
```

### 関数グラフの場合

`p[v]` が頂点vからの移動先を表す。

```cpp
vector<vector<int>> rg(n);

for (int v = 0; v < n; v++) {
    rg[p[v]].push_back(v);
}
```

## 汎用テンプレート

```cpp
vector<vector<int>> reverse_graph(
    const vector<vector<int>>& g
) {
    int n = ssize(g);
    vector<vector<int>> rg(n);

    for (int v = 0; v < n; v++) {
        for (int u : g[v]) {
            rg[u].push_back(v);
        }
    }

    return rg;
}
```

使用例。

```cpp
auto rg = reverse_graph(g);
```

## 目的地までの最短距離

重みなし有向グラフで、
全頂点から目的地tまでの最短距離を求める。

逆向きグラフ上でtを始点としてBFSする。

```cpp
vector<int> dist(n, -1);
queue<int> q;

dist[t] = 0;
q.push(t);

while (!q.empty()) {
    int v = q.front();
    q.pop();

    for (int u : rg[v]) {
        if (dist[u] != -1) continue;

        dist[u] = dist[v] + 1;
        q.push(u);
    }
}
```

- `dist[v]`：元のグラフでvからtまでの最短距離
- `dist[v] == -1`：tに到達できない

### 目的地に到達可能か

```cpp
bool ok = dist[v] != -1;
```

### 目的地に到達できる頂点数

```cpp
int cnt = 0;

for (int d : dist) {
    if (d != -1) cnt++;
}
```

目的地自身も含む。

### 最短経路の復元

BFSで各頂点の距離を求めておけば、
元のグラフ上で距離が1減少する辺をたどることで
最短経路を復元できる。

```cpp
vector<int> path;

if (dist[s] != -1) {
    int v = s;
    path.push_back(v);

    while (v != t) {
        for (int u : g[v]) {
            if (dist[u] == dist[v] - 1) {
                v = u;
                break;
            }
        }

        path.push_back(v);
    }
}
```

到達不可能な場合は空の配列になる。

逆向きBFSで `parent` を `-1` で初期化し、距離更新と同時に `parent[u] = v` を記録する。`dist[s] != -1` なら、始点から目的地まで `parent` を順にたどれる。`parent` の保存には追加空間O(N)が必要だが、復元時は隣接リストを調べず経路の長さに比例する時間でたどれる。`dist` を使う方法は距離を1減らす有効な辺を選び直せる。

通常の始点からのBFSで親を記録する方法は [経路復元](経路復元.md) を参照。

## 複数の目的地までの最短距離

複数の目的地が存在するとき、
最も近い目的地までの距離を求める。

逆向きグラフ上で多点BFSを行う。

```cpp
vector<int> dist(n, -1);
queue<int> q;

for (int t : targets) {
    if (dist[t] != -1) continue;

    dist[t] = 0;
    q.push(t);
}

while (!q.empty()) {
    int v = q.front();
    q.pop();

    for (int u : rg[v]) {
        if (dist[u] != -1) continue;

        dist[u] = dist[v] + 1;
        q.push(u);
    }
}
```

`dist[v]`：頂点vからいずれかの目的地までの最短距離。

## 重み付きグラフ

辺の重みも保持したまま向きを逆にする。

```cpp
vector<vector<pair<int, ll>>> g(n), rg(n);

for (int i = 0; i < m; i++) {
    int u, v;
    ll w;
    cin >> u >> v >> w;
    --u;
    --v;

    g[u].push_back({v, w});
    rg[v].push_back({u, w});
}
```

すべての辺の重みが非負なら、
逆向きグラフ上で目的地を始点として
ダイクストラ法を実行する。

各頂点から目的地までの最短距離を取得できる。

## 頂点の入次数・出次数

元のグラフと逆向きグラフを持っている場合。

```cpp
int indeg = ssize(rg[v]);
int outdeg = ssize(g[v]);
```

- 入次数：頂点vに入る辺の本数
- 出次数：頂点vから出る辺の本数

## 行きと帰りの最短距離

頂点sを基準として、各頂点への往復距離を求める。

```text
元のグラフでsから探索
    from[v] = sからvまでの最短距離

逆向きグラフでsから探索
    to[v] = vからsまでの最短距離
```

両方向とも到達可能であれば、

```cpp
ll round_trip = from[v] + to[v];
```

で往復の最短距離を求められる。

到達不可能な頂点は事前に除外する。

## 使い分け

| 求めたい情報 | 使用するグラフ |
|---|---|
| 始点から到達できる頂点 | 元のグラフ |
| 目的地に到達できる頂点 | 逆向きグラフ |
| 始点から各頂点までの距離 | 元のグラフ |
| 各頂点から目的地までの距離 | 逆向きグラフ |
| 各頂点から最も近い目的地 | 逆向きグラフ＋多点探索 |
| 往復の最短距離 | 両方 |
| 遷移元の一覧 | 逆向きグラフ |

## 計算量

頂点数をN、辺数をMとする。

| 処理 | 時間計算量 |
|---|---|
| 逆向きグラフの構築 | O(N + M) |
| BFS | O(N + M) |
| DFS | O(N + M) |
| ダイクストラ法 | O((N + M) log N) |

ダイクストラ法は単純グラフにおける
二分ヒープを使用した場合。

逆向きグラフの空間計算量：O(N + M)

## 注意点

- 辺の向きだけを反転し、重みは変更しない。
- 無向グラフでは逆向きグラフを別に作る必要はない。
- 逆向き探索の結果は、元のグラフでは目的地までの情報になる。
- 重み付きグラフでは辺の重みに応じた最短路アルゴリズムを選ぶ。
- 元のグラフと逆向きグラフの両方が必要かを考える。

## 考察時の着目点

各頂点から目的地まで個別に探索する必要があるか。

目的地が共通なら、辺の向きを逆にして
目的地から1回探索することで情報を一括取得できないか。

## 関連

- [グラフの実装一覧](グラフの実装一覧.md)
- [BFS](BFS.md)
- [DFS](DFS.md)
- [ダイクストラ法](ダイクストラ法.md)
- [関数グラフ](関数グラフ（Functional%20Graph）.md)