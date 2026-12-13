> スニペット：`inside` → [snippets](../../STL/snippets.md)

**重みなしグラフで最短距離を求める基本。
移動1回あたりのコストがすべて等しい場合に使える。

計算量：O(V + E)

## グラフBFS

```cpp
vector<int> dist(n, -1);
queue<int> q;

dist[s] = 0;
q.push(s);

while (!q.empty()) {
    int v = q.front();
    q.pop();

    for (int nv : g[v]) {
        if (dist[nv] != -1) continue;

        dist[nv] = dist[v] + 1;
        q.push(nv);
    }
}
```

- `dist[v]`：始点から頂点vまでの最短距離
- `dist[v] == -1`：未訪問・到達不可能

最初に訪問した時点で最短距離が確定するので、
後から `min` を取る必要はない。

訪問済みの記録はqueueに追加する時点で行う。

## グリッドBFS

H行W列のグリッド上を上下左右に移動する。

### 移動方向

```cpp
// 上下左右4方向
const vector<pair<int, int>> DIR4 = {
    {0, 1}, {0, -1},
    {1, 0}, {-1, 0}
};

// 上下左右・斜め8方向
const vector<pair<int, int>> DIR8 = {
    {0, 1}, {0, -1},
    {1, 0}, {-1, 0},
    {1, 1}, {1, -1},
    {-1, 1}, {-1, -1}
};
```

### 基本テンプレート

始点を `(sr, sc)` とする。

```cpp
vector<vector<int>> dist(h, vector<int>(w, -1));
queue<pair<int, int>> q;

dist[sr][sc] = 0;
q.push({sr, sc});

while (!q.empty()) {
    auto [r, c] = q.front();
    q.pop();

    for (auto [dr, dc] : DIR4) {
        int nr = r + dr;
        int nc = c + dc;

        // 範囲外
        if (nr < 0 || nr >= h || nc < 0 || nc >= w) continue;

        // 訪問済み
        if (dist[nr][nc] != -1) continue;

        // 移動条件
        if (s[nr][nc] == '#') continue;

        dist[nr][nc] = dist[r][c] + 1;
        q.push({nr, nc});
    }
}
```

- `r, c`：現在位置
- `nr, nc`：移動先
- `dr, dc`：移動方向
- `dist[r][c]`：始点からの最短移動回数

計算量：O(HW)
空間計算量：O(HW)

### 移動条件の変更

問題に応じて移動条件の部分だけ変更する。

```cpp
// 壁には移動できない
if (s[nr][nc] == '#') continue;

// 同じ値のマスにしか移動できない
if (a[nr][nc] != a[r][c]) continue;

// 現在より大きい値にしか移動できない
if (a[nr][nc] <= a[r][c]) continue;
```

※それぞれ独立した使用例。

次の移動回数を使って条件を判定する場合。

```cpp
int nd = dist[r][c] + 1;

// ndを使って移動条件を判定する

dist[nr][nc] = nd;
q.push({nr, nc});
```

### 始点の初期値

```cpp
dist[sr][sc] = 0;  // 移動回数
dist[sr][sc] = 1;  // 経路上のマス数
```

※どちらを求めるかによって選択する。

基本的には移動回数として0で初期化する。

## 多点BFS

始点が複数ある場合、最初にすべての始点を
距離0としてqueueに追加する。

### グラフ

```cpp
for (int s : starts) {
    if (dist[s] != -1) continue;
    dist[s] = 0;
    q.push(s);
}
```

### グリッド

```cpp
for (auto [r, c] : starts) {
    if (dist[r][c] != -1) continue;
    dist[r][c] = 0;
    q.push({r, c});
}
```

以降は通常のBFSと同じ。

各頂点・各マスについて、最も近い始点からの
最短距離を求められる。

## 注意点

- 範囲チェックは配列にアクセスする前に行う。
- queueに追加する時点で訪問済みにする。
- 始点の距離を初期化する。
- 移動条件を満たしてから距離を更新する。
- 重みが異なるグラフには通常のBFSを使えない。
- 同じ位置でも状態によって今後の移動条件が異なる場合は、
  位置だけでなく状態もdistで管理する必要がある。**
