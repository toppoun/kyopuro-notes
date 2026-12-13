
すべての頂点の出次数が1である有向グラフ。

各頂点の移動先が必ず1つに定まる。

## 判別

以下のような問題で関数グラフを考える。

- 各頂点からの移動先が1つに定まる。
- 各人・各物体が決められた場所に移動する。
- 配列の値を次のインデックスとして参照する。
- 同じ操作を何度も繰り返す。
- 状態から次の状態が一意に定まる。

## 性質

- 頂点数と辺数が等しい。
- 入次数に制限はない。
- 各弱連結成分には閉路が1つだけ存在する。
- すべての頂点は最終的に閉路に到達する。
- 一度閉路に入ると抜け出せない。
- 同じ時刻に同じ頂点に到達したものは、その後も同じ経路を進む。
- N回移動すると、すべての頂点が閉路上に到達する。

例：

```text
1 → 2 → 3 → 4
        ↑   ↓
        6 ← 5
        ↑
        7
```

閉路：3 → 4 → 5 → 6 → 3

閉路長：4

頂点1、2、7は閉路に流れ込む。

## 問題パターン

| 求めたいもの | 方針 |
|---|---|
| 1つの始点から到達できる頂点 | 訪問済みになるまで移動 |
| 1つの始点から閉路を検出 | 訪問順序を記録 |
| K回移動後の位置 | 閉路の周期性・ダブリング |
| 全頂点のK回移動後の位置 | ダブリング |
| 閉路に含まれる頂点 | 入次数による削除 |
| 閉路の個数・長さ | 閉路検出 |
| 閉路までの距離 | 逆向きBFS |
| 閉路上の到達地点 | 逆向きBFS |
| 到達可能な頂点の個数 | 閉路までの距離＋閉路長 |
| 同じ閉路に到達するか | 連結成分IDの比較 |
| 同時刻に同じ頂点に到達するか | 閉路上の位相を比較 |
| 合流するペアの個数 | 位相ごとに人数を集計 |

詳しくは [ダブリング](../テクニック/ダブリング（Doubling）.md) を参照。

## グラフの表現

各頂点の移動先を配列で管理する。

```cpp
vector<int> p(n);

for (auto& x : p) {
    cin >> x;
    --x;
}
```

`p[i]`：頂点iから1回移動した先。

通常の隣接リストを作る必要はない。

以下、すべて0-indexedとする。

## 1つの始点からの探索

### 訪問順序と閉路の検出

```cpp
vector<int> order;
vector<int> seen(n, -1);

int cur = s;

while (seen[cur] == -1) {
    seen[cur] = ssize(order);
    order.push_back(cur);
    cur = p[cur];
}

int start = seen[cur];
int len = ssize(order) - start;
```

| 変数 | 意味 |
|---|---|
| `order[i]` | i回移動した後の頂点 |
| `seen[v]` | 頂点vに初めて到達した時刻 |
| `cur` | 最初に再訪問した頂点 |
| `start` | 閉路に入るまでの移動回数 |
| `len` | 閉路の長さ |

計算量：O(N)

### 経路の分割

```text
order = [1, 2, 3, 4, 5, 6]

         └─┘  └─────────┘
         経路      閉路
```

start = 2

len = 4

```cpp
vector<int> path(
    order.begin(),
    order.begin() + start
);

vector<int> cycle(
    order.begin() + start,
    order.end()
);
```

### 到達できる頂点の個数

```cpp
int cnt = ssize(order);
```

同じ頂点を再訪問するまでに通った頂点数が答えになる。

### K回移動した後の位置

Kが非負の場合。

```cpp
int ans;

if (k < start) {
    ans = order[k];
} else {
    ans = order[start + (k - start) % len];
}
```

閉路に入る前はそのまま参照する。

閉路に入った後は、閉路の長さで余りを取る。

kが非常に大きい場合でも計算できる。

前計算：O(N)
クエリ：O(1)

## 逆向きグラフ

ある頂点からの移動先ではなく、
ある頂点に移動してくる頂点を管理する。

```cpp
vector<vector<int>> rg(n);

for (int i = 0; i < n; i++) {
    rg[p[i]].push_back(i);
}
```

例：

```text
元のグラフ

1 → 3 ← 2
    ↓
    4

逆向きグラフ

1 ← 3 → 2
    ↑
    4
```

各頂点から目的地まで個別に探索する代わりに、
目的地から逆向きに探索することで情報を一括取得できる。

### 基準点までの距離

```cpp
vector<int> d(n, -1);
queue<int> q;

d[s] = 0;
q.push(s);

while (!q.empty()) {
    int v = q.front();
    q.pop();

    for (int u : rg[v]) {
        if (d[u] != -1) continue;

        d[u] = d[v] + 1;
        q.push(u);
    }
}
```

`d[v]`：元のグラフで頂点vからsまでの最短距離。

到達できない頂点は-1。

sが閉路上の頂点なら、同じ弱連結成分に属する
すべての頂点の距離を取得できる。

計算量：O(N)

## 閉路に含まれる頂点の検出

入次数が0の頂点を順番に削除する。

```cpp
vector<int> indeg(n);

for (int i = 0; i < n; i++) {
    indeg[p[i]]++;
}

queue<int> q;

for (int i = 0; i < n; i++) {
    if (indeg[i] == 0) {
        q.push(i);
    }
}

while (!q.empty()) {
    int v = q.front();
    q.pop();

    int u = p[v];

    if (--indeg[u] == 0) {
        q.push(u);
    }
}
```

削除後に残った頂点はすべて閉路上にある。

```cpp
vector<bool> in_cycle(n);

for (int i = 0; i < n; i++) {
    in_cycle[i] = indeg[i] > 0;
}
```

### 閉路上の頂点数

```cpp
int cnt = 0;

for (int i = 0; i < n; i++) {
    if (indeg[i] > 0) {
        cnt++;
    }
}
```

計算量：O(N)

トポロジカルソートと同様の考え方。

## 汎用テンプレート：関数グラフの分解

全頂点について以下の情報を取得する。

- 所属する閉路のID
- 閉路に最初に到達する頂点
- 閉路までの距離
- 閉路上の位置
- 各閉路の頂点一覧
- 閉路の長さ

### テンプレート

```cpp
struct FunctionalGraph {
    vector<int> cid;
    vector<int> entry;
    vector<int> depth;
    vector<int> pos;

    vector<vector<int>> cycles;

    FunctionalGraph(const vector<int>& p) {
        int n = ssize(p);

        vector<vector<int>> rg(n);
        vector<int> indeg(n);

        for (int i = 0; i < n; i++) {
            rg[p[i]].push_back(i);
            indeg[p[i]]++;
        }

        queue<int> q;

        // 入次数0の頂点を削除
        for (int i = 0; i < n; i++) {
            if (indeg[i] == 0) {
                q.push(i);
            }
        }

        while (!q.empty()) {
            int v = q.front();
            q.pop();

            if (--indeg[p[v]] == 0) {
                q.push(p[v]);
            }
        }

        cid.assign(n, -1);
        entry.assign(n, -1);
        depth.assign(n, -1);
        pos.assign(n, -1);

        // 閉路ごとに情報を設定
        for (int i = 0; i < n; i++) {
            if (indeg[i] == 0 || cid[i] != -1) {
                continue;
            }

            int id = ssize(cycles);
            cycles.push_back({});

            int v = i;

            do {
                cid[v] = id;
                entry[v] = v;
                depth[v] = 0;
                pos[v] = ssize(cycles[id]);

                cycles[id].push_back(v);
                q.push(v);

                v = p[v];
            } while (v != i);
        }

        // 全閉路を始点とする逆向きBFS
        while (!q.empty()) {
            int v = q.front();
            q.pop();

            for (int u : rg[v]) {
                if (cid[u] != -1) continue;

                cid[u] = cid[v];
                entry[u] = entry[v];
                depth[u] = depth[v] + 1;

                q.push(u);
            }
        }
    }

    int len(int v) const {
        return ssize(cycles[cid[v]]);
    }

    int phase(int v) const {
        int l = len(v);

        return (pos[entry[v]]
                - depth[v] % l + l) % l;
    }
};
```

### 初期化

```cpp
FunctionalGraph fg(p);
```

### 取得できる情報

| コード                | 意味            |
| ------------------ | ------------- |
| `fg.cid[v]`        | 所属する閉路ID      |
| `fg.entry[v]`      | 最初に到達する閉路上の頂点 |
| `fg.depth[v]`      | 閉路までの移動回数     |
| `fg.pos[v]`        | 閉路上の位置        |
| `fg.cycles[id]`    | 閉路の頂点一覧       |
| `fg.cycles.size()` | 閉路の個数         |
| `fg.len(v)`        | 所属する閉路の長さ     |
| `fg.phase(v)`      | 閉路上の位相        |

posは閉路上の頂点についてのみ設定される。
閉路外では-1。

閉路外の頂点の到達位置は
`fg.pos[fg.entry[v]]` で取得する。

前計算：O(N)
空間計算量：O(N)

各情報の取得：O(1)

## 汎用テンプレートの使用例

### 閉路上に存在するか

```cpp
bool ok = fg.depth[v] == 0;
```

### 同じ閉路に到達するか

```cpp
bool ok = fg.cid[x] == fg.cid[y];
```

### 閉路の個数

```cpp
int cnt = ssize(fg.cycles);
```

### 閉路に含まれる頂点の総数

```cpp
int cnt = 0;

for (const auto& cycle : fg.cycles) {
    cnt += ssize(cycle);
}
```

### 頂点vから到達可能な頂点数

```cpp
int cnt = fg.depth[v] + fg.len(v);
```

閉路に入るまでに通る頂点数と、
閉路上の頂点数を合計する。

出発地点自身も含む。

### 全頂点からの到達可能頂点数の総和

```cpp
ll ans = 0;

for (int v = 0; v < n; v++) {
    ans += fg.depth[v] + fg.len(v);
}
```

### 頂点vがk回移動した後の位置

すでに閉路に到達するだけの回数を移動する場合。

```cpp
int id = fg.cid[v];
int l = fg.len(v);

ll rem = (k - fg.depth[v]) % l;

int idx = (fg.pos[fg.entry[v]] + rem) % l;

int ans = fg.cycles[id][idx];
```

`k >= fg.depth[v]` が前提。

閉路に到達する前の位置も高速に取得したい場合は、
ダブリングを使用する。

## 閉路の周期性と位相

閉路長をLとすると、閉路上ではL回移動するたびに
同じ頂点に戻る。

各頂点について以下を考える。

- depth：閉路に入るまでの移動回数
- pos：最初に到達する閉路上の位置

時刻tで閉路上の位置は、

```text
(pos + t - depth) % L
```

となる。

tが共通なら、以下の値が等しい頂点は
最終的に同じ時刻に同じ場所に到達する。

```text
phase = (pos - depth) mod L
```

C++では余りを非負に正規化する。

```cpp
int phase = (pos - depth % L + L) % L;
```

### 同時刻に合流するか

同じ閉路に到達し、位相が等しければよい。

```cpp
bool ok =
    fg.cid[x] == fg.cid[y] &&
    fg.phase(x) == fg.phase(y);
```

計算量：O(1)

### 合流するペアの個数

連結成分IDと位相の組ごとに人数を集計する。

```cpp
vector<vector<ll>> cnt(fg.cycles.size());

for (int id = 0; id < ssize(fg.cycles); id++) {
    cnt[id].resize(fg.cycles[id].size());
}

for (int v = 0; v < n; v++) {
    cnt[fg.cid[v]][fg.phase(v)]++;
}

ll ans = 0;

for (const auto& row : cnt) {
    for (ll c : row) {
        ans += c * (c - 1) / 2;
    }
}
```

計算量：O(N)

## 別解：閉路上の基準点から逆向きBFS

位相や閉路上の位置を個別に管理する必要がない場合、
閉路上の頂点sを1つ選び、そこまでの距離だけを管理する。

```text
d[v] = 頂点vから基準点sまでの最短距離
```

閉路の長さは、

```cpp
int l = d[p[s]] + 1;
```

で求められる。

sからp[s]に1回移動し、
そこからsに戻るまでの距離を加えている。

### 同時刻に合流する条件

同じ連結成分内で、

```cpp
d[x] % l == d[y] % l
```

なら合流する。

基準点に到達する時刻が閉路長の整数倍だけ
異なっているため。

### 合流するペアの個数を求めるテンプレート

```cpp
vector<vector<int>> rg(n);

for (int i = 0; i < n; i++) {
    rg[p[i]].push_back(i);
}

vector<int> d(n, -1);
vector<bool> seen(n);

ll ans = 0;

for (int r = 0; r < n; r++) {
    if (d[r] != -1) continue;

    // 閉路上の基準点を取得
    int s = r;

    while (!seen[s]) {
        seen[s] = true;
        s = p[s];
    }

    // 逆向きBFS
    queue<int> q;
    vector<int> vs;

    d[s] = 0;
    q.push(s);

    while (!q.empty()) {
        int v = q.front();
        q.pop();

        vs.push_back(v);

        for (int u : rg[v]) {
            if (d[u] != -1) continue;

            d[u] = d[v] + 1;
            q.push(u);
        }
    }

    // 閉路長
    int l = d[p[s]] + 1;

    // 同じ余りを持つ頂点を集約
    vector<ll> cnt(l);

    for (int v : vs) {
        cnt[d[v] % l]++;
    }

    // ペア数を計算
    for (ll c : cnt) {
        ans += c * (c - 1) / 2;
    }
}

cout << ans << '\n';
```

各連結成分を1回ずつ処理する。

時間計算量：O(N)
空間計算量：O(N)

例題：D - Moving Rooms

## テンプレートの使い分け

| 必要な情報 | 使用する方法 |
|---|---|
| 1つの始点の経路・閉路 | 訪問順序の記録 |
| 閉路上の頂点だけ | 入次数0の頂点を削除 |
| 全頂点の閉路情報 | FunctionalGraph |
| 全頂点の基準点までの距離 | 逆向きBFS |
| 合流ペアの数 | 位相または基準点までの距離 |
| 任意の回数の移動 | ダブリング |

必要な情報だけを求める。

関数グラフだからといって、
必ず閉路の分解や逆向きBFSが必要なわけではない。

## 考察時の着目点

- 次の状態が一意に定まっていないか。
- 十分な回数操作すると閉路に入らないか。
- 閉路の長さで余りを取れないか。
- 同じ場所への到達と同じ時刻への到達を区別しているか。
- 目的地から逆向きに探索できないか。
- 複数の情報を基準点までの距離にまとめられないか。
- ダブリングだけで十分な計算量にならないか。

## 関連

- [BFS](BFS.md)
- [DFS](DFS.md)
- [トポロジカルソート](トポロジカルソート（Topological%20Sort）.md)
- [ダブリング](../テクニック/ダブリング（Doubling）.md)
- [逆向きグラフ](逆向きグラフ（Reverse%20Graph）.md)