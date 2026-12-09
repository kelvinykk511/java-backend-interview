# Java 泛型：類型擦除、橋接方法、通配符 PECS

## 面試問題

Java 泛型係「偽泛型」係咩意思？類型擦除會帶嚟咩限制？`List<? extends Number>` 同 `List<? super Integer>` 點揀？

## 答法

- **類型擦除**：泛型只喺編譯期檢查，編譯後 `List<String>` 同 `List<Integer>` 都係 `List`，類型參數擦成上界（冇寫就係 `Object`，`<T extends Comparable<T>>` 擦成 `Comparable`），讀取時編譯器自動插 cast。目的係兼容 Java 5 之前嘅舊字節碼。
- **由此而嚟嘅限制**：
  - 唔可以 `new T()`、`new T[]`、`instanceof List<String>`。
  - 基本類型唔可以做類型參數（`List<int>` 唔得）→ 要裝箱，有性能成本。
  - `List<String>` 同 `List<Integer>` 嘅 `getClass()` 相等；唔可以靠泛型參數重載（`void f(List<String>)` 同 `void f(List<Integer>)` 擦除後簽名衝突）。
  - 靜態字段 / 靜態方法唔可以用類嘅類型參數 `T`。
- **橋接方法（bridge method）**：`class A implements Comparable<A> { int compareTo(A o) }` 擦除後接口方法係 `compareTo(Object)`，編譯器自動生成 `compareTo(Object)` 去 cast 再調 `compareTo(A)`，維持多態。反射 `getDeclaredMethods()` 會見到佢（`isBridge()`）。
- **PECS（Producer Extends, Consumer Super）**：
  - `? extends Number`：只讀（生產者），可以攞出 `Number`，唔可以 add（除咗 null）。
  - `? super Integer`：可寫入 `Integer`（消費者），讀出嚟只係 `Object`。
  - 例：`Collections.copy(List<? super T> dest, List<? extends T> src)`。

## 常見追問 / 陷阱

- 「擦除咗，點解 Jackson / Gson 仲可以反序列化 `List<Order>`？」→ 類、字段、方法簽名上嘅泛型信息會保留喺 class 文件嘅 `Signature` 屬性；用匿名子類 `new TypeReference<List<Order>>(){}` 將類型寫入父類簽名，再用 `getGenericSuperclass()` 讀返。運行時對象本身冇泛型信息，但聲明有。
- **堆污染**：用原始類型 `List raw = new ArrayList<String>(); raw.add(1);` 編譯只有警告，到讀取時先喺插入嘅 cast 位爆 `ClassCastException` —— 離真正出錯嘅位好遠，難查。
- `List<Object>` 唔係 `List<String>` 嘅父類（泛型唔協變），但數組係協變（`Object[] a = new String[1]; a[0]=1;` 運行時 `ArrayStoreException`）。


---

## 深入（2026-12-09）：`List<?>` 寫唔入、通配符捕獲、Comparator 用 super

### 面試問題

想寫一個通用 `swap(List<?> list, int i, int j)` 交換兩個位置。`list.set(i, list.get(j))` 編譯唔過，但 `list.set(0, null)` 同 `Object o = list.get(0)` 又得。點解？點修？另外 `Collections.sort(List<T>, Comparator<? super T>)` 點解 Comparator 用 `super`？

### 答法

- **`List<?>` 嘅 `?` 係「某個未知類型」**：
  - `get` 出嚟只可以當 `Object` 用（已知至少係 Object）→ `Object o = list.get(0)` 得。
  - `set` 要放入嗰個未知類型嘅元素。編譯器唔知未知類型係咩，除咗 `null`，乜都放唔入 → `list.set(i, list.get(j))` 報錯（大意：`Object cannot be converted to capture#1 of ?`）。
- **通配符捕獲（wildcard capture）**：加一個泛型 helper，令編譯器將 `?` 捕獲成一個具名類型參數 `T`，咁 get 同 set 就係同一個 `T`：

```java
static void swap(List<?> list, int i, int j) { swapHelper(list, i, j); }

private static <T> void swapHelper(List<T> list, int i, int j) {
    T tmp = list.get(i);
    list.set(i, list.get(j));
    list.set(j, tmp);
}
```

  JDK 嘅 `Collections.swap` 就係咁做。
- **Comparator 用 `? super T`**：Comparator 係攞元素入嚟**消費**（比較），按 PECS 用 super。例如 `Comparator<Object>` 識比較任何對象，所以可以用嚟排 `List<String>`；如果寫死 `Comparator<T>`，就冇咁靈活。
- **對照 `Collections.copy(List<? super T> dest, List<? extends T> src)`**：src 係生產者 → `extends`；dest 係消費者 → `super`。

### 常見追問／陷阱

- 「`List<?>` 同 `List<Object>` 一樣？」→ 唔同。`List<Object>` 可以 add 任何 Object；`List<?>` 乜都 add 唔到（除 null），只可以讀做 Object。`List<?>` 係所有 `List<X>` 嘅共同父類型。
- 「直接用原始類型 `List` 咪得？」→ 原始類型冇編譯檢查，會堆污染，錯喺讀取時先爆 `ClassCastException`。
- 反射場景：`getGenericParameterTypes()` 可能返回 `WildcardType`，要用 Spring `ResolvableType` 之類工具解析，唔好自己硬 cast 做 `Class`。
