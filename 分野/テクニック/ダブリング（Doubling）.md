
同じ操作を繰り返す場合に、
2の累乗回分の操作結果を事前計算する手法。

## 判別

- 同じ操作を大量に繰り返す。
- 現在の状態から次の状態が一意に定まる。
- K回操作した後の状態を求める。
- Kが非常に大きい。
- 1回ずつ操作するとTLEする。
- グラフ上の移動をまとめて高速化したい。

## 基本原理

p[i]が頂点iから1回移動した先を表す。

```cpp
p[i]          // 1回移動
p[p[i]]       // 2回移動
p[p[p[i]]]    // 3回移動
```

2回移動した結果を別の配列に保存する。

```cpp
vector<int> q(n);

for (int i = 0; i < n; i++) {
    q[i] = p[p[i]];
}
```

q[i]は2回移動後の頂点。

さらにqを使えば、

```cpp
q[q[i]]
```

で4回移動後の頂点を取得できる。

操作結果を再利用することで、
移動回数を倍増させられる。

| 更新回数 | 移動回数 |
|---|---|
| 0 | 1 |
| 1 | 2 |
| 2 | 4 |
| 3 | 8 |
| 4 | 16 |
| 5 | 32 |

## 全頂点を十分な回数だけ移動させる

正確な移動回数が不要で、
ある回数以上移動できればよい場合。

### テンプレート

```cpp
vector<int> q(n);

for (int step = 1; step < n; step *= 2) {
    for (int i = 0; i < n; i++) {
        q[i] = p[p[i]];
    }

    p.swap(q);
}
```

p[i]がN回以上移動した後の頂点になる。

移動回数はN以上の最小の2の累乗。

n = 200000の場合：

- 更新回数：18回
- 移動回数：262144回

時間計算量：O(N log N)
追加空間計算量：O(N)

元のpは上書きされる。

### 使用例：最終的に合流するペアの個数

関数グラフではN回移動すれば全員が閉路に入る。

一度合流すると、その後も同じ場所に移動する。

```cpp
vector<int> q(n);

for (int step = 1; step < n; step *= 2) {
    for (int i = 0; i < n; i++) {
        q[i] = p[p[i]];
    }

    p.swap(q);
}

vector<ll> cnt(n);

for (int i = 0; i < n; i++) {
    cnt[p[i]]++;
}

ll ans = 0;

for (ll c : cnt) {
    ans += c * (c - 1) / 2;
}

cout << ans << '\n';
```

例題：D - Moving Rooms

## 任意のK回移動した後の位置

正確にK回移動した結果が必要な場合は、
2の累乗回分の移動先をすべて保存する。

### 状態の定義

```text
dp[b][v] = 頂点vから2^b回移動した先
```

初期状態：

```cpp
dp[0][v] = p[v];
```

遷移：

```cpp
dp[b + 1][v] = dp[b][dp[b][v]];
```

2^b回移動した先から、
さらに2^b回移動している。

## テンプレート

```cpp
int LOG = 60;

vector<vector<int>> dp(LOG, vector<int>(n));

dp[0] = p;

for (int b = 0; b + 1 < LOG; b++) {
    for (int v = 0; v < n; v++) {
        dp[b + 1][v] = dp[b][dp[b][v]];
    }
}
```

LOG = 60なら0 <= K < 2^60に対応する。

K <= 10^18なら十分。

前計算：O(N log K_max)
空間計算量：O(N log K_max)

### クエリ処理

```cpp
auto jump = [&](int v, ll k) -> int {
    for (int b = 0; b < LOG; b++) {
        if ((k >> b) & 1LL) {
            v = dp[b][v];
        }
    }

    return v;
};
```

使用例：

```cpp
int ans = jump(s, k);
```

頂点sからk回移動した先を取得する。

計算量：O(log K_max)

### なぜ任意の回数に対応できるのか

任意の非負整数は2の累乗の和で表現できる。

例えば13回移動する場合。

```text
13 = 8 + 4 + 1
   = 1101 (2進数)
```

1回、4回、8回分の移動を組み合わせればよい。

```cpp
v = dp[0][v];  // 1回
v = dp[2][v];  // 4回
v = dp[3][v];  // 8回
```

## 構造体テンプレート

```cpp
struct Doubling {
    int LOG;
    vector<vector<int>> dp;

    Doubling(const vector<int>& p, ll max_k) {
        int n = ssize(p);

        LOG = max(
            1,
            (int)bit_width(
                (unsigned long long)max_k
            )
        );

        dp.assign(LOG, vector<int>(n));
        dp[0] = p;

        for (int b = 0; b + 1 < LOG; b++) {
            for (int v = 0; v < n; v++) {
                dp[b + 1][v] =
                    dp[b][dp[b][v]];
            }
        }
    }

    int jump(int v, ll k) const {
        for (int b = 0; b < LOG; b++) {
            if ((k >> b) & 1LL) {
                v = dp[b][v];
            }
        }

        return v;
    }
};
```

max_kは非負とする。

jumpに渡すkは0以上max_k以下とする。

### 使用例

```cpp
Doubling db(p, 1000000000000000000LL);

int ans = db.jump(s, k);
```

## 操作方法の使い分け

| 目的 | 方法 | 空間計算量 |
|---|---|---|
| 十分な回数だけ移動 | 配列を繰り返し更新 | O(N) |
| 任意のK回移動 | ダブリングテーブル | O(N log K_max) |
| 1つの始点だけ調べる | 閉路検出と余り | O(N) |

## 考察時の着目点

同じ操作を何度も繰り返す場合、

- 2回分の操作を1回の参照で取得できないか。
- 2回分の結果から4回分の結果を作れないか。
- 正確な移動回数が必要か。
- 十分な回数だけ移動すれば答えが確定しないか。
- 2の累乗回分の操作結果を再利用できないか。

## 注意点

- 次の配列を別に作ってからまとめて更新する。
- ダブリングテーブルでは前の段の情報だけを参照する。
- LOGが扱いたい最大移動回数をカバーしていることを確認する。
- すべての移動先が有効なインデックスであることを前提とする。

## 関連

- [関数グラフ](../グラフ/関数グラフ（Functional%20Graph）.md)
- [bit操作](bit操作.md)