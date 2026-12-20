[English](README.md) | [简体中文](README.zh-CN.md)

# Pace：缩进敏感、内存可控的脚本语言（C++17）

> 当前版本：**v0.5.0**

**目录：** [Pace 是什么](#pace-是什么) · [快速开始](#快速开始) · [语言指南](#语言指南) · [参考](#参考) · [设计决策](#设计决策) · [未实现](#未实现) · [已知限制](#已知限制) · [项目结构](#项目结构) · [许可证](#许可证)

## Pace 是什么

Pace 是一门缩进敏感、语句无需括号包围的脚本语言。它结合显式强类型与 `automatic`，提供 1-based、自动扩容且不会因越界报错的多维数组。变量级内存预算与只读自省属性让资源占用清晰可见。本仓库包含用于 `.pace` 源文件的 C++17 解释器。

**特性速览**

- 缩进敏感、无括号语句，以及带位置的确定性诊断。
- 显式强类型与 `automatic` 自动类型并存。
- 多维数组支持自动扩容与深拷贝值语义。
- 变量级内存预算，超限操作原子回滚。
- 结构化控制流、函数、别名与跨轮次传值。
- 只读 `_size` / `_quantity` 自省，不触发隐式数组扩容。

### Hello World

[`examples/hello.pace`](examples/hello.pace) 中的完整程序为：

```pace
function main
  output "Hello, Pace!\n"
```

使用 `.\pace.exe run examples\hello.pace` 运行。输出：

```text
Hello, Pace!
```

## 快速开始

### 构建

```powershell
.\build.ps1            # 构建（-std=c++17 -Wall -Wextra -pedantic）
.\build.ps1 -Debug     # 调试构建（-g -O0）
.\build.ps1 -Sanitize  # 尝试 ASan（-fsanitize=address），不可用时自动回退 -Debug
```

产物为仓库根目录的 `pace.exe`。实现平台为 Windows，仅使用 C++17。

### 运行

```powershell
.\pace.exe run <file.pace>
```

| 退出码 | 含义 |
| --- | --- |
| `0` | 正常结束，或程序通过 `exit` 主动退出 |
| `1` | 词法、语法、解析期语义或运行期错误；诊断格式见[参考](#参考) |
| `2` | CLI 用法错误：缺子命令、子命令不是 `run`、缺文件、多余参数或文件不存在 |

示例：

```powershell
.\pace.exe run examples\hello.pace
.\pace.exe run examples\demo.pace
.\pace.exe run examples\loop_and_exit.pace
.\pace.exe run examples\memory_budget.pace
```

### 测试

```powershell
.\run_tests.ps1
# 或
python tests\run_tests.py
# 指定解释器 / 过滤用例
python tests\run_tests.py --exe .\pace.exe --filter input
```

用例位于 `tests/cases/<name>/`：

| 文件 | 含义 |
| --- | --- |
| `main.pace` | 必填，被测程序 |
| `input.txt` | 可选，stdin |
| `expected.out` | 可选，stdout 精确匹配，统一 CRLF/LF 并忽略 BOM |
| `expected.err_contains` | 可选，每一非空行都必须作为子串出现在 stderr 的某一行，不要求顺序 |
| `expected.exit` | 必填，期望退出码 |
| `expected.warning` | 可选，要求 stderr 至少一行匹配 `file:line:col: warning: ` |

- stdout 在上述规范化后精确比较，每个用例的超时时间为 10 秒。
- 错误用例（`expected.exit` = `1`）额外要求 stderr 至少一行匹配 `file:line:col: 错误: `。
- warning 用例要求满足 `expected.warning` 匹配、stdout 精确匹配且退出码为 `0`。
- 运行期内存超限告警通过 `expected.err_contains` 断言；其精确文案定义于[内存限制](#内存限制)。
- 当前共 **95** 个用例：**正例 45、错误例 48、warning 例 2**。

## 语言指南

### 程序结构

程序由 `function` 声明组成，执行从无参数的 `main` 函数开始。缩进使用空格且缩进单位必须一致，词法层生成 INDENT/DEDENT；tab 会报错。作用域以函数为界：`if` 与 `repeat` 不引入新作用域。控制语句后紧跟同列语句时，该控制语句视为具有空块。

### 注释

`\note ... \note` 用于开始和结束注释。注释可跨行，在字符串内不生效；未闭合注释会报错。包括字面 `\n` 换行在内的字符串转义见[值与类型](#值与类型)。

### 值与类型

Pace 提供 `integer`、`float`、`boolean`、`string` 与 `automatic`。布尔值写作 `true` 和 `false`；字符串支持转义，包括表示换行的 `\n`。浮点格式化采用最短可回读表示，整数值补 `.0`。

显式类型变量遵守其声明类型，`automatic` 则不要求固定标量类型。浮点转整数要求小数部分为 0 且位于 int64 范围内；不进行截断，`string → boolean` 会报错。

### 变量

变量状态机使用 `initialize`、`reassign`、`free`、`delete` 与 `automatic`。初值可省略：`initialize integer a` 与 `initialize automatic b` 都会声明处于无值状态的变量。此类变量使用前必须通过 `reassign` 或 `input` 赋值，否则报「尚未赋值」错误。`free` 使变量回到该状态，`delete` 则移除变量。

Pace 是强类型语言：多变量 `initialize` 中的每项声明都必须带自己的类型关键字。例如 `initialize integer a limit 1024, integer b limit 128` 合法；省略第二个 `integer` 会产生 `缺少类型声明` 解析错误。属性不能作为声明或修改目标，完整规则见[自省属性](#自省属性)。

### 表达式

从低到高的优先级如下：

| 优先级 | 运算符 | 规则 |
| --- | --- | --- |
| 1 | `and`、`or` | 同级、左结合、短路 |
| 2 | `not` | 作用于比较 |
| 3 | 比较 | 禁止链式比较 |
| 4 | `+`、`-` | 加减 |
| 5 | `*`、`/` | 乘除 |
| 6 | 一元 `-` | 数值取负 |
| 7 | 基本项 | 字面量、引用、调用、属性与括号表达式 |

整数 `+ - *` 进行溢出检查。`/` 恒返回 double，除零报错；浮点 `inf` 同样报错。比较时数值可以混合并提升为 double，但字符串只与字符串比较、布尔只与布尔比较，其它类型不匹配均报错。

字符串 `+` 支持 `string + string`，因此 `"a" + "b"` 得到 `"ab"`。`string + integer` 与 `integer + string` 报类型不匹配错误；`automatic` 变量当前保存字符串时同样适用。

### 控制流

`if` / `otherwise` 用于选择块，`repeat` 用于重复执行块。`exit N` 退出 `N` 层：函数体计为第 1 层，每个外层 `if` 或 `repeat` 增加 1 层。

`next expr1, expr2, ...` 求值一个或多个逗号分隔的表达式，丢弃当前 `repeat` 轮次的剩余语句，并将这些值传给下一轮，相当于携带值的 `continue`。它在词法上只允许位于 `repeat` 内，包括嵌套其中的 `if` / `otherwise` 块。

`obtain <索引>` 或 `obtain <索引> : <默认值>` 在最近的 `repeat` 中读取上一轮 `next` 传来的 1-based 值。索引必须求值为正整数且不做类型转换：`0`、负数与 `1.5` 均报错。对应位置无值时返回默认值；未提供默认值则报错。默认值采用惰性求值，仅在对应位置未传值时求值。第一轮没有任何值，某一轮自然结束会清空传入值。

### 函数

函数使用 `function`、`invoke` 与 `return`。参数以逗号分隔，例如 `function add a, b`。函数签名会预先扫描，因此支持前向引用；参数个数在解析期检查，包括前向引用。参数、变量与别名之间的名称冲突也会检查。

`invoke` 的实参是逗号分隔的基本项。实参内部若需 `+ -` 等运算，应使用括号分组，例如 `invoke fib (n - 1)`；裸写 `invoke fib n - 1` 会解析为 `(invoke fib n) - 1`。

别名语法为 `alias <原命令> <新名>`：第一个词是被替换的内建命令，第二个词是新别名。例如 `alias output say` 让 `say` 成为 `output` 的别名。`alias` 只允许出现在函数体顶层，且不允许链式：别名不能再被别名。

### 数组

数组字面量使用 `[expr, ...]`，`_` 用于引入维度或下标。`initialize integer a_2 []` 声明二维数组，`initialize float d_0 3.5` 声明标量，`reassign a_1_1 99` 写入一个单元。不写维度后缀时，按字面量最大嵌套深度推导维度；`_0` 表示标量。普通标识符严禁包含 `_`。

数组维度在 `initialize` 后固定，包括 `automatic` 变量。空 `[]` 可表示任意所需正整数维度的空壳，但改变维度或在标量与数组之间切换属于维度错误。非空分支的嵌套深度必须一致，各层长度可以不同。

下标为 1-based，必须求值为正整数或小数部分为 0 的正浮点数。`0`、负数、`1.5`、字符串、布尔值，以及超过对象声明维度的下标均报错。下标位允许裸标识符：`a_i` 完全等价于 `a_(i)`，`a_i_j` 等价于 `a_(i)_(j)`。每个 `_` 只取一个 token——标识符、整数/浮点字面量或括号表达式——因此 `a_i + 1` 解析为 `(a_i) + 1`。`_` 后出现其他关键字（`size` / `quantity` 除外）报 `'_' 后只允许下标或属性 size/quantity`。

数组不会因越界报错。读写 `a_5`、`a_(i+1)` 或 `b_1_2` 会物化缺失路径；跳过的位置保持 Pace 原生 `unassigned` 状态，而不会获得默认值。完整下标的叶元素未写入前读取会报无值错误，缺失中间路径与部分下标则生成空子数组。与内存预算的交互见[内存限制](#内存限制)。

数组在整体赋值、嵌套、函数传参、返回值及 `next` / `obtain` 时递归深拷贝，修改副本不会影响原数组。输出格式如 `[1, true, "hello"]` 与 `[1, [2, "p"], true]`，字符串带引号，无值洞显示为 `unassigned`。`input` 仅支持普通标量或完整叶元素（如 `input a_5`），不支持整数组或子数组。

### 内存限制

声明末尾可写 `limit <表达式>`，例如 `initialize integer a limit 1024` 或 `initialize integer a 5 limit 1024`。表达式在运行期求值，并按以下三段校验：

| 值 | 结果 |
| --- | --- |
| `<= 0`，或浮点小数部分非 0 | `limit 必须求值为正整数（或小数部分为 0 的正浮点数）` |
| 大于 `0` 且小于 `64` | `limit 不能小于 64 bit（变量本身占用 64 bit 槽位）` |
| 至少为 `64` | 接受 |

上限是以 bit 为单位的变量永久属性，不会共享。`automatic` 与 `free` 保留上限，`delete` 随变量一起移除。在同一帧内重新 `initialize` 同名变量会创建新变量，采用新的或省略的上限。省略 `limit` 表示不限制，通过内部 `0` 哨兵实现；该哨兵不是语言层可写取值。函数参数与未声明 `limit` 的变量不受限制；这是单变量逻辑预算，不是进程级内存上限。唯一的内存估算公式见[参考](#参考)。

在任何可能增大变量占用的操作之前——`initialize`、整体 `reassign`、`input`、数组写入与读取时的自动扩容——解释器都会计算操作后的预估值。若超过上限，操作被原子跳过：值不发生任何变化，也不会留下半建成的空壳。解释器向 stderr 打印以下一行，不带 `file:line:col` 前缀，然后继续执行下一条语句；告警不去重。

```text
Warning: 变量 '<变量名>' 超出内存限制 <limit> bit，操作被跳过。
```

`initialize` 的初值本身超限时不存储初值：能容纳维度空壳时保留空壳，否则降级为无值状态，并打印告警。深拷贝同样受目标上限约束，因此 `reassign b a` 若拷贝 `a` 会使 `b` 超限，整个赋值会被跳过。`input` 在检查前已消费文本行，因此被跳过的输入仍会推进输入流。

读取数组时也会物化缺失路径。若该扩容会超限，则跳过扩容并打印同样的告警：完整叶元素随后照常报无值错误，部分下标仍返回空子数组且不改变变量。

对每个带上限的变量，`a_size <= limit` 是不变量，因此 `a_size > limit` 恒假。需要预算判断时应与显式阈值比较，例如 `if a_size > 8192`。属性求值本身见[自省属性](#自省属性)。

### 自省属性

只读属性 `_size` 与 `_quantity` 可位于后缀链末尾，例如 `a_size`、`a_1_2_size`、`a_1_quantity`。属性最多出现一次且只能在末尾；`a_size_1`、`a_size_size`、`a_1_size_2` 报 `属性必须位于下标链末尾`。

`_size` 返回当前值的 `estimateValueBits`，单位为 **bit**，超过 `INT64_MAX` 时钳制；公式定义于[参考](#参考)。`_quantity` 对已赋值标量返回 `1`、对 `unassigned` 返回 `0`，对数组返回直接子元素中 quantity 大于 `0` 的个数：

| 值 | `_quantity` | `_size` |
| --- | --- | --- |
| `[1, 2]` | 2 | 192 |
| `[[1], []]` | 1 | 256 |
| `[[], []]` | 0 | 192 |
| `[[]]` | 0 | 128 |
| `[[[1,2],[3,4]], [[5,6]], []]` | 2 | 832 |

属性读取严格不修改变量。`a_5` 不存在时，`a_5_size` 返回 `64`、`a_5_quantity` 返回 `0`，且 `a` 完全不变，不触发自动扩容。[数组](#数组)中的常规维度检查仍然适用。

属性是右值，不能作为赋值或声明目标。全部六个目标位置——`reassign a_size 1`、`input a_size`、`free a_size`、`delete a_size`、`initialize integer a_size 1`、`automatic a_size`——均报 `属性 '_size' 是只读的，不能作为赋值或声明目标`；`_quantity` 使用相同文案并替换属性名。

单位是 **bit 不是字节**：`output a_size / 8` 输出字节数。3 个字符的字符串为 `64 + 3 × 16 = 112` bit（14 字节），`integer` 为 64 bit（8 字节）。

## 参考

**关键字与内建命令**

- 类型与值：`integer`、`float`、`boolean`、`string`、`automatic`、`true`、`false`。
- 变量：`initialize`、`reassign`、`free`、`delete`、`automatic`、`limit`。
- 语句与函数：`function`、`output`、`input`、`repeat`、`if`、`otherwise`、`exit`、`next`、`return`、`invoke`、`alias`。
- 表达式与属性：`and`、`or`、`not`、`obtain`、`size`、`quantity`。

`size` 与 `quantity` 是硬关键字，没有软保留或 warning 回退。它们不能作为变量名、函数名、参数名或别名新名，否则报 `关键字不能作为标识符`。

**诊断与退出状态**

语言错误写入 stderr，格式为 `file:line:col: 错误: message`，退出码为 `1`。一般 warning 写入 stderr，格式为 `file:line:col: warning: message`，不影响退出码。内存超限告警是不带位置前缀的例外，见[内存限制](#内存限制)。CLI 与正常退出码列于[运行](#运行)。

**内存估算公式**

| 项目 | 估算 bit |
| --- | --- |
| `integer`、`float`、`boolean` 或 `unassigned` 槽位 | `64` |
| 每一层的数组节点 | `64` |
| `string` 槽位 | `64 + 16 × 字符数`，字符按 UTF-8 码点计 |

数组估算递归累加节点开销与全部元素。自动扩容产生的无值洞因此按 64 bit 槽位计入，根变量的无值状态也按一个 64 bit 槽位计入。`_size` 与 limit 判定共享这个 `estimateValueBits` 计算。

## 设计决策

| 领域 | 决策 |
| --- | --- |
| 平台 | 支持的平台与构建选项见[构建](#构建)。 |
| 块与作用域 | 空块与仅函数作用域规则见[程序结构](#程序结构)。 |
| 数值语义 | 转换、溢出、比较与字符串规则见[表达式](#表达式)和[值与类型](#值与类型)。 |
| 调用 | 调用检查与前向引用行为见[函数](#函数)。 |
| CLI 与诊断 | 命令与退出码见[运行](#运行)，诊断格式见[参考](#参考)。 |
| 内存 | 预算模型与修改行为见[内存限制](#内存限制)。 |
| 自省 | 只读属性求值规则见[自省属性](#自省属性)。 |

## 未实现

REPL、格式化器、LSP、科学计数法、十六进制、`else if`、参数类型标注、链式别名。

## 已知限制

- 空 `repeat` 或没有退出路径的 `repeat` 会无限循环。没有运行期终止检测，程序员必须自行保证循环能够终止。

## 项目结构

| 路径 | 用途 |
| --- | --- |
| `src/` | C++17 词法器、解析器、AST、值、环境与解释器 |
| `tests/` | 测试运行器、内存模式驱动、冒烟测试与 `tests/cases/` 用例 |
| `examples/` | 可运行的 `.pace` 示例，包括 `hello.pace` 与 `memory_budget.pace` |
| `build.ps1` | 以普通、调试或 sanitizer 选项构建 `pace.exe` |
| `run_tests.ps1` | 将参数转发给 `tests/run_tests.py` |

## 许可证

Pace 以 MIT License 发布。详见 [`LICENSE`](LICENSE)。
