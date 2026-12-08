> スニペット：`os` → [snippets](STL/snippets.md)

## 基本
atc-rsの `<atc/debug.hpp>` は、`operator<<` を定義することで自作構造体も表示できる。

## 実装

構造体の定義直後に `operator<<` を追加する。

```cpp
struct state {
    ll level;
    ll hp;
    bool did;
};

ostream& operator<<(ostream& os, const state& s) {
    return os << "(" << s.level << ", "
              << s.hp << ", " << s.did << ")";
}
```

## 使用例

```cpp
state s = {1, 100, true};
debug(s);

vector<state> a = {
    {1, 100, true},
    {2, 200, false}
};
debug(a);
```

出力例（行番号省略）。

```text
s = (1, 100, 1)
a = {(1, 100, 1), (2, 200, 0)}
```

`vector<state>` や `vector<vector<state>>` でも再帰的に表示できる。

通常の `cout` でも使用可能。

```cpp
cout << s << endl;
```

## 注意点

- 戻り値は `ostream&`
- 引数は `const state&`
- `cout` ではなく引数の `os` に出力する
- 改行は入れない
- 未定義の場合、debugでは `<unprintable>` と表示される

## 覚え方

自作構造体を表示したい → `operator<<` を定義する。