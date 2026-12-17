同じ頂点・座標にいても、それまでの行動や所持情報によって今後可能な遷移が異なる場合に、位置に必要な情報を追加してBFSする。

BFSのアルゴリズム自体は通常と同じ。何を1つの頂点（状態）として扱うかが異なる。

すべての遷移のコストが1なら、状態を頂点とみなしたBFSで最短手数を求められる。

以下の実装は C++23（`#include <bits/stdc++.h>`、`using namespace std;`）を前提とする。各テンプレートは独立した使用例で、グリッドの例では後述の `DIR4` を共通で使う。

頂点・座標は0-indexed。頂点番号と始点・終点の座標は有効範囲内、グリッドは空でない長方形とする。配列の各次元と最短距離は `int` で表せる範囲とし、状態数はメモリ制限に収まることを確認する。各探索関数は到達不可能なら `-1` を返す。

## 判別

- 直前の移動方向・操作によって次の行動が制限される。
- 操作回数や残り回数に制限がある。
- 移動回数の偶奇・周期によって条件が変わる。
- 鍵・アイテム・スイッチの状態によって通行条件が異なる。
- 複数の人物・駒などが同時に移動する。
- 同じ座標でも、別の条件で再訪問する意味がある。

## 基本原理

例えば、同じ座標でも右向きに到達した場合と下向きに到達した場合で、次の移動先が異なるなら別々の頂点として扱う。

```text
通常のBFS：       (r, c)
状態拡張BFS：     (r, c, dir)
```

キュー、訪問管理、距離、経路復元のすべてで同じ状態を使用する。

例えばキューは `queue<tuple<int, int, int>>`、距離は `dist[r][c][dir]` で管理する。状態ごとに初回の発見で距離が確定するため、距離を更新してからキューに追加する。

### 状態の設計

| 管理する情報 | 状態 | 最大状態数 |
|---|---|---:|
| 直前の方向 | `(r, c, dir)` | 4HW |
| 残り使用回数 | `(r, c, k)` | HW(K+1) |
| 移動回数の偶奇 | `(v, parity)` | 2N |
| 時間の周期 | `(v, phase)` | NP |
| 所持状態 | `(v, mask)` | N × 2^K |
| モード | `(v, mode)` | NK |
| 複数の位置 | `(u, v)` | N² |
| 方向と残り回数 | `(r, c, dir, k)` | 4HW(K+1) |

Nは元のグラフの頂点数、H・Wはグリッドの大きさ、Pは周期、Kは回数・アイテム数・モード数など。

始点専用の方向を設ける場合などは、その分だけ状態数が増える。

### 状態を増やす基準

同じ状態から可能な遷移、遷移後の状態、ゴール判定が一致するなら、過去の経路そのものを保存する必要はない。

必要な情報だけを残す。例えば時刻に関する条件が周期Pで繰り返すなら、絶対時刻ではなく `t % P` を状態にできる（ゴール条件や他の遷移条件もその情報で判定できる場合）。

## 共通の実装構造

状態を `(r, c, k)` としたとき、現在の状態から有効な遷移先 `(nr, nc, nk)` を求める。

遷移先の訪問判定と距離更新は通常のBFSと同じ。

```cpp
if (dist[nr][nc][nk] != -1) continue;

dist[nr][nc][nk] = dist[r][c][k] + 1;
q.push({nr, nc, nk});
```

`nk` は問題ごとに決定する。位置だけを見て訪問済みと判断しない。

## 直前の移動方向を管理するBFS

例：グリッドで `#` は通行不可、`o` では直前と同じ方向、`x` では異なる方向へ移動する。それ以外のマスでは自由に移動できる。

方向は `0`～`3`、始点専用状態を `4` とする。

```cpp
const vector<pair<int, int>> DIR4 = {
    {0, 1}, {0, -1}, {1, 0}, {-1, 0}
};
```

```cpp
int bfs_direction(const vector<string>& s,
                  int sr, int sc, int gr, int gc) {
    int h = s.size(), w = s[0].size();
    const int START = 4;

    vector<vector<array<int, 5>>> dist(
        h, vector<array<int, 5>>(w, {-1, -1, -1, -1, -1})
    );
    queue<tuple<int, int, int>> q;

    dist[sr][sc][START] = 0;
    q.push({sr, sc, START});

    while (!q.empty()) {
        auto [r, c, d] = q.front();
        q.pop();
        if (r == gr && c == gc) return dist[r][c][d];

        for (int nd = 0; nd < 4; nd++) {
            auto [dr, dc] = DIR4[nd];
            int nr = r + dr, nc = c + dc;

            if (nr < 0 || nr >= h || nc < 0 || nc >= w) continue;
            if (s[nr][nc] == '#') continue;

            if (d != START) {
                if (s[r][c] == 'o' && nd != d) continue;
                if (s[r][c] == 'x' && nd == d) continue;
            }

            if (dist[nr][nc][nd] != -1) continue;
            dist[nr][nc][nd] = dist[r][c][d] + 1;
            q.push({nr, nc, nd});
        }
    }

    return -1;
}
```

始点・終点が通行可能、最初の移動には方向制約がないことを前提とする。戻る方向も異なる方向として許可する。問題に応じて遷移条件を変更する。

- `d`：現在のマスへの進入方向
- `nd`：次の移動方向（遷移先への進入方向）
- `dist[r][c][d]`：その方向で到達する最短距離

時間・空間計算量：O(HW)。経路が必要なら親も状態単位で保存する。

## 残り使用回数を管理するBFS

例：壁 `#` のマスへ入るたびに使用回数を1消費する。最大K回使用できる。

状態 `(r, c, k)` の `k` は残り使用回数。始点・終点は通行可能とする。`DIR4` は上の定義を使用する。

```cpp
int bfs_budget(const vector<string>& s, int K,
               int sr, int sc, int gr, int gc) {
    int h = s.size(), w = s[0].size();
    vector<vector<vector<int>>> dist(
        h, vector<vector<int>>(w, vector<int>(K + 1, -1))
    );
    queue<tuple<int, int, int>> q;

    dist[sr][sc][K] = 0;
    q.push({sr, sc, K});

    while (!q.empty()) {
        auto [r, c, k] = q.front();
        q.pop();
        if (r == gr && c == gc) return dist[r][c][k];

        for (auto [dr, dc] : DIR4) {
            int nr = r + dr, nc = c + dc;
            if (nr < 0 || nr >= h || nc < 0 || nc >= w) continue;

            int nk = k - (s[nr][nc] == '#');
            if (nk < 0) continue;
            if (dist[nr][nc][nk] != -1) continue;

            dist[nr][nc][nk] = dist[r][c][k] + 1;
            q.push({nr, nc, nk});
        }
    }

    return -1;
}
```

Kは非負で、`K + 1` が `int` の範囲内に収まるものとする。時間・追加空間計算量：O(HW(K+1))。

壁が永久に消えること自体を記録する必要がある問題では、残り回数だけで状態が十分かを別途確認する。

## 移動回数の偶奇・周期を管理するBFS

例：始点 `s` から頂点 `t` に、移動回数をPで割った余りが `target_phase` となるように到達する最短距離。

`g[v]` は移動先一覧。Pは正、`target_phase` は `0` 以上 `P` 未満。
移動1回ごとに位相を1進め、初期位相は0とする。終点への到達後も位相が条件を満たさなければ探索を続ける。

```cpp
int bfs_phase(const vector<vector<int>>& g,
              int s, int t, int P, int target_phase) {
    int n = g.size();
    vector<vector<int>> dist(n, vector<int>(P, -1));
    queue<pair<int, int>> q;

    dist[s][0] = 0;
    q.push({s, 0});

    while (!q.empty()) {
        auto [v, p] = q.front();
        q.pop();
        if (v == t && p == target_phase) return dist[v][p];

        int np = (p + 1) % P;
        for (int nv : g[v]) {
            if (dist[nv][np] != -1) continue;

            dist[nv][np] = dist[v][p] + 1;
            q.push({nv, np});
        }
    }

    return -1;
}
```

使用例：

```cpp
int even = bfs_phase(g, s, t, 2, 0);
int odd  = bfs_phase(g, s, t, 2, 1);
```

時間によって辺の通行可否が変わる問題でも、周期内の位相 `p`（出発時）または `np`（到着時）で遷移条件を判定できる。

時間計算量：O(P(N+M))。空間計算量：O(NP)。Mは元のグラフの辺数（隣接リストの要素数）。

## 所持状態をbitmaskで管理するBFS

例：頂点を訪れるとアイテムを取得する。各辺には通行に必要なアイテムが設定されている。必要なアイテムをすべて所持してゴールに到達する最短距離を求める。

- `g[v]` の要素：`{移動先, 必要アイテムのmask}`
- `items[v]`：頂点vで入手するアイテムのmask
- `required`：ゴール時に必要なアイテムのmask

`items` の要素数は頂点数と等しい。始点でもアイテムを取得する。辺の通行条件は出発時のmaskで判定し、到着後に移動先のアイテムを取得する。

```cpp
int bfs_mask(const vector<vector<pair<int, int>>>& g,
             const vector<int>& items, int K,
             int s, int t, int required) {
    int n = g.size();
    int S = 1 << K;
    vector<vector<int>> dist(n, vector<int>(S, -1));
    queue<pair<int, int>> q;

    int start_mask = items[s];
    dist[s][start_mask] = 0;
    q.push({s, start_mask});

    while (!q.empty()) {
        auto [v, mask] = q.front();
        q.pop();
        if (v == t && (mask & required) == required) {
            return dist[v][mask];
        }

        for (auto [nv, need] : g[v]) {
            if ((mask & need) != need) continue;
            int nm = mask | items[nv];
            if (dist[nv][nm] != -1) continue;

            dist[nv][nm] = dist[v][mask] + 1;
            q.push({nv, nm});
        }
    }

    return -1;
}
```

`0 <= K < 31`（32bit int）で、すべてのmaskは `0` 以上 `2^K` 未満とする。実際には状態数・メモリ制限からKはさらに小さくなければならない。

時間計算量：O(2^K(N+M))。空間計算量：O(N × 2^K)。

## モードを管理するBFS

例：辺はモード0または1のときだけ通行できる。スイッチのある頂点では1回の操作でモードを反転できる。移動・切り替えともにコスト1。

- `g[v]` の要素：`{移動先, 通行可能モード}`
- `sw[v]`：モード切り替えが可能か

`sw` の要素数は頂点数と等しい。通行可能モードと `start_mode` は0または1。

```cpp
int bfs_mode(const vector<vector<pair<int, int>>>& g,
             const vector<bool>& sw, int s, int t,
             int start_mode) {
    int n = g.size();
    vector<array<int, 2>> dist(n, {-1, -1});
    queue<pair<int, int>> q;

    dist[s][start_mode] = 0;
    q.push({s, start_mode});

    while (!q.empty()) {
        auto [v, mode] = q.front();
        q.pop();
        if (v == t) return dist[v][mode];

        int nd = dist[v][mode] + 1;

        for (auto [nv, need] : g[v]) {
            if (need != mode) continue;
            if (dist[nv][mode] != -1) continue;
            dist[nv][mode] = nd;
            q.push({nv, mode});
        }

        int nm = mode ^ 1;
        if (sw[v] && dist[v][nm] == -1) {
            dist[v][nm] = nd;
            q.push({v, nm});
        }
    }

    return -1;
}
```

時間計算量：O(N+M)。空間計算量：O(N)。

切り替えがコスト0、移動がコスト1なら通常のBFSではなく0-1 BFSを使用する。

## 複数の頂点を同時に管理するBFS

例：2人が同時に1辺ずつ移動する。移動後に同じ頂点にいることはできない。指定した2つの位置に到達するまでの最短手数を求める。

状態 `(u, v)` は2人の位置を表す。始点・終点の各組は互いに異なる頂点とする。

```cpp
int bfs_pair(const vector<vector<int>>& g,
             int su, int sv, int tu, int tv) {
    int n = g.size();
    vector<vector<int>> dist(n, vector<int>(n, -1));
    queue<pair<int, int>> q;

    dist[su][sv] = 0;
    q.push({su, sv});

    while (!q.empty()) {
        auto [u, v] = q.front();
        q.pop();
        if (u == tu && v == tv) return dist[u][v];

        for (int nu : g[u]) {
            for (int nv : g[v]) {
                if (nu == nv) continue;
                if (dist[nu][nv] != -1) continue;

                dist[nu][nv] = dist[u][v] + 1;
                q.push({nu, nv});
            }
        }
    }

    return -1;
}
```

この例では位置の交換を許可する。交換を禁止するなら遷移条件に `if (nu == v && nv == u) continue;` を追加する。待機を許可する場合は各頂点の移動先に自身を含める。

状態数：O(N²)。各状態の遷移候補数は2人の出次数の積で、その総和は最大M²。外側のループには最大NMの処理もかかるが、NM ≤ (N²+M²)/2 なので時間計算量はO(N²+M²)。追加空間計算量：O(N²)。Mは隣接リストの要素数。

## 初期状態の扱い

### 初期状態が一意

残り使用回数K、初期モード0、初期時刻0など、その状態だけを距離0にしてキューに追加する。

### 初期状態が複数

最初から複数の状態が合法な場合は多点BFSとしてすべて距離0にする。

```cpp
for (int k : starts) {
    if (dist[sr][sc][k] != -1) continue;
    dist[sr][sc][k] = 0;
    q.push({sr, sc, k});
}
```

### 初期状態だけ特殊

進入方向がないなど、通常の状態で表現できない場合は追加状態を1種類用意する。

```cpp
const int START = 4;
```

4方向に始点専用状態を追加するなら、距離配列の方向数は5にする。

初期状態に `-1` を使用する場合、配列の添字に使用しないよう分岐が必要。

## ゴール判定・答えの取得

### 追加状態に関係なく到達すればよい

BFS中、位置がゴールと一致した最初の状態で終了できる（すべての遷移コストが1の場合）。

全状態の距離を計算済みなら、到達可能な状態の最小距離を取る。

```cpp
int ans = -1;
for (int k = 0; k < K; k++) {
    int d = dist[gr][gc][k];
    if (d == -1) continue;
    if (ans == -1 || d < ans) ans = d;
}
```

Kは追加状態の種類数（有効な添字は `0`～`K-1`）。始点専用状態を含めて判定する。経路も必要なら最小距離を取った追加状態を保存する。到達不可能なら `-1`。

### 特定の状態で到達する必要がある

```cpp
int ans = dist[gr][gc][target_state];
```

探索中に終了する場合は、座標だけでなく追加状態のゴール条件も確認する。

## 配列の管理・メモリ効率

追加状態数が固定なら `array` を使うと、多重vectorの個別確保を避けられる。

```cpp
vector<vector<array<int, 4>>> dist(
    h, vector<array<int, 4>>(w, {-1, -1, -1, -1})
);
```

追加状態数が実行時に決まるなら、一次元配列に平坦化する方法もある。

```cpp
vector<int> dist((size_t)h * w * K, -1);

auto id = [&](int r, int c, int k) -> size_t {
    return ((size_t)r * w + c) * K + k;
};
```

使用例：

```cpp
dist[id(sr, sc, sk)] = 0;
```

状態IDから元の値を取得する場合：

```cpp
auto decode = [&](size_t x) -> tuple<int, int, int> {
    int k = x % K;
    x /= K;
    int c = x % w;
    int r = x / w;
    return {r, c, k};
};
```

H・W・Kは正で、積が `size_t` とメモリ制限に収まることを前提とする。`id` の引数は各次元の有効範囲内、`decode` の引数は `0` 以上 `H × W × K` 未満とする。

## 経路復元

追加状態を含めて親を保存する。例えば状態 `(r, c, k)` で `parent[nr][nc][nk] = {r, c, k}` を距離更新と同時に行う。

到達可能なら採用したゴール状態から親を始点までたどる。位置だけを親に保存すると追加状態を復元できない場合がある。多点BFSの場合は、いずれかの初期状態にたどり着いたら終了する。

実装・移動文字列の生成・親情報の圧縮については[経路復元](経路復元.md)を参照。

## 計算量・注意点

状態拡張後に確保する状態数をV、調べる遷移候補の総数をCとする。各状態でO(1 + 遷移候補数)の時間で候補を列挙・判定できる場合、時間計算量はO(V+C)、追加空間計算量はO(V)。有効な辺だけを同様に列挙できる場合は通常のBFSと同じO(V+E)（Eは拡張後の辺数）。元のグラフやグリッドの保持に必要な空間は含めない。

- キュー、距離配列、訪問管理、経路復元で同じ状態を使う。
- 未訪問判定は次の状態 `nk` を決定した後で行う。
- 距離は現在の状態の距離から更新する。別の追加状態の距離と混ぜない。
- 同じ座標に戻ることと、同じ状態を再訪問することは異なる。
- 初期状態の番兵を配列の範囲外の添字に使用しない。
- 状態数だけでなく、状態ごとの遷移候補数も確認する。
- 状態を増やす前に不要な情報を削減できないか考える。
- 遷移コストが異なる場合は、0-1 BFSやダイクストラ法などを選ぶ。

## 関連

- [グラフの実装一覧](グラフの実装一覧.md)
- [BFS](BFS.md)
- [経路復元](経路復元.md)
- [逆向きグラフ](逆向きグラフ（Reverse%20Graph）.md)
- [ダイクストラ法](ダイクストラ法.md)
- [bit操作](../テクニック/bit操作.md)
