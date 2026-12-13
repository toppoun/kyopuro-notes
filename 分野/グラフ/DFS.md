> スニペット：`inside` → [snippets](../../STL/snippets.md)

深さ優先探索（Depth First Search）。
連結成分、到達可能性、グリッド探索、木の探索などで使う。

計算量：O(V + E)

## グラフDFS

```cpp
vector<vector<int>> g(n);
vector<bool> seen(n);

auto dfs = [&](auto&& self, int v) -> void {
    seen[v] = true;

    for (int nv : g[v]) {
        if (seen[nv]) continue;
        self(self, nv);
    }
};

dfs(dfs, s);
```

- `v`：現在の頂点
- `nv`：隣接する頂点
- `seen[v]`：訪問済みかどうか

再帰呼び出しを行う前に訪問済みか確認する。

## グリッドDFS

### 移動方向

```cpp
const vector<pair<int, int>> DIR4 = {
    {0, 1}, {0, -1},
    {1, 0}, {-1, 0}
};

const vector<pair<int, int>> DIR8 = {
    {0, 1}, {0, -1},
    {1, 0}, {-1, 0},
    {1, 1}, {1, -1},
    {-1, 1}, {-1, -1}
};
```

- `DIR4`：上下左右
- `DIR8`：上下左右・斜め

### 基本テンプレート

H行W列のグリッドを探索する。

```cpp
vector<vector<bool>> seen(h, vector<bool>(w));

auto dfs = [&](auto&& self, int r, int c) -> void {
    seen[r][c] = true;

    for (auto [dr, dc] : DIR4) {
        int nr = r + dr;
        int nc = c + dc;

        // 範囲外
        if (nr < 0 || nr >= h || nc < 0 || nc >= w) continue;

        // 訪問済み
        if (seen[nr][nc]) continue;

        // 移動条件
        if (s[nr][nc] == '#') continue;

        self(self, nr, nc);
    }
};

dfs(dfs, sr, sc);
```

- `r, c`：現在位置
- `nr, nc`：移動先
- `dr, dc`：移動方向
- `sr, sc`：始点

8近傍の場合は `DIR4` を `DIR8` に変更する。

計算量：O(HW)

### グリッドを直接書き換える場合

例：`#` の連結成分を探索し、訪問済みのマスを `.` に書き換える。

```cpp
auto dfs = [&](auto&& self, int r, int c) -> void {
    s[r][c] = '.';

    for (auto [dr, dc] : DIR4) {
        int nr = r + dr;
        int nc = c + dc;

        if (nr < 0 || nr >= h || nc < 0 || nc >= w) continue;
        if (s[nr][nc] != '#') continue;

        self(self, nr, nc);
    }
};
```

元のグリッドを保持する必要がなければ、書き換えることで
`seen` を別に管理する必要がなくなる。

## 連結成分の個数

### グラフ

```cpp
int cnt = 0;

for (int v = 0; v < n; v++) {
    if (seen[v]) continue;

    dfs(dfs, v);
    cnt++;
}
```

未訪問の頂点からDFSを開始するたびに、
新しい連結成分を1つ発見したことになる。

無向グラフの連結成分を数える場合に使う。

### グリッド

`#` の連結成分を数える。
訪問済みを `.` に書き換えるDFSを使用する。

```cpp
int cnt = 0;

for (int r = 0; r < h; r++) {
    for (int c = 0; c < w; c++) {
        if (s[r][c] != '#') continue;

        dfs(dfs, r, c);
        cnt++;
    }
}
```

4近傍・8近傍によって連結成分の定義が異なるため注意する。

## 反復DFS

再帰を使わず、stackで探索する。

```cpp
vector<bool> seen(n);
stack<int> st;

seen[s] = true;
st.push(s);

while (!st.empty()) {
    int v = st.top();
    st.pop();

    for (int nv : g[v]) {
        if (seen[nv]) continue;

        seen[nv] = true;
        st.push(nv);
    }
}
```

頂点数が多く、再帰が深くなる場合に使用する。

到達可能性や連結成分の探索に使えるが、
再帰DFSと完全に同じ探索順序になるとは限らない。

## BFSとの使い分け

| 目的 | 使用する探索 |
|---|---|
| 到達可能性 | DFS / BFS |
| 連結成分 | DFS / BFS |
| 重みなし最短距離 | BFS |
| 木の探索 | DFS / BFS |
| バックトラック | DFS |
| 帰りがけ順の処理 | 再帰DFS |

DFSでは最初に到達した経路が最短とは限らない。

## 注意点

- 訪問済みの管理を忘れない。
- グリッドの範囲チェックは配列へのアクセス前に行う。
- 4近傍と8近傍を区別する。
- 始点が探索可能な頂点・マスであることを確認する。
- 再帰が深くなる場合はスタックオーバーフローに注意する。
- グリッドを書き換える場合は元の情報が失われる。
- 同じ位置でも状態が異なる場合は、状態ごとに訪問済みを管理する。

## 関連

- [BFS](BFS.md)
- [木の基本](../木/木の基本.md)
- [閉路検出](閉路検出（Cycle%20Detection）.md)