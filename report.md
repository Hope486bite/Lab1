# 复旦大学《计算机系统基础》Lab1：Data Lab 实验报告

| 项目 | 内容 |
|---|---|
| 实验标题 | Lab1：Data Lab（32 位整数位运算与 IEEE 754 单精度浮点） |
| 姓名 | 叶汝鸿 |
| 学号 | 25300740007 |
| 仓库 | <https://github.com/Hope486bite/Lab1> |
| 完成日期 | 2026-12-21 |

## 1. 实验环境与运行方式

- 环境：WSL2 Ubuntu 24.04（x86_64），`gcc 13.3.0`，`GNU Make 4.3`，`Python 3.12.3`；已安装 `gcc-multilib` 与 `libc6-dev-i386`。
- 构建：`make clean && make all`，实际编译参数为 `-O -Wall -fwrapv -m32`。
- 仅修改 `bits.c` 中 P1–P19 的函数体，未改动函数签名、测试程序、`.github`、`dlc` 与 `check_ops.py` 等文件。
- 报告中的两张运行截图，是把 WSL 中**真实运行输出**（2026-12-21 20:35 CST 捕获）用 Pillow 按终端样式渲染成的 PNG，不是手绘或编造的输出；原始输出同时以代码块附在图片下方。

运行命令：

```bash
cd 作业任务/Lab1-submit
make clean
make all
./check_ops.py bits.c
./btest
```

## 2. 运行结果

### 2.1 运算符与操作数检查

![check_ops.py bits.c 运行结果](images/check_ops.png)

```text
$ ./check_ops.py bits.c
signMask: 1/2 operators
bitXor: 7/8 operators
negativePart: 4/6 operators
copyByteWithin: 9/12 operators
logicalShift: 6/20 operators
swapNibblePairs: 9/18 operators
secondLowestZeroBit: 7/8 operators
oddParity: 12/56 operators
rotateRightBits: 12/16 operators
roundEvenPow2: 12/24 operators
midpointTowardFirst: 15/32 operators
isBetweenEitherOrder: 27/48 operators
mul5Sat: 28/30 operators
classifyAdd3: 42/52 operators
floatScaleThreeHalves: 51/60 operators
floatRoundEven: 37/65 operators
float_i2f: 33/40 operators
bitCount: 26/40 operators
bitReverse: 34/34 operators
All 19 functions passed operator checks.
```

### 2.2 正确性测试

![btest 运行结果](images/btest.png)

```text
$ ./btest
Score	Rating	Errors	Function
 1	1	0	signMask
 2	2	0	bitXor
 3	3	0	negativePart
 4	4	0	copyByteWithin
 4	4	0	logicalShift
 4	4	0	swapNibblePairs
 4	4	0	secondLowestZeroBit
 5	5	0	oddParity
 5	5	0	rotateRightBits
 5	5	0	roundEvenPow2
 5	5	0	midpointTowardFirst
 7	7	0	isBetweenEitherOrder
 7	7	0	mul5Sat
 7	7	0	classifyAdd3
 7	7	0	floatScaleThreeHalves
 10	10	0	floatRoundEven
 10	10	0	float_i2f
 10	10	0	bitCount
 10	10	0	bitReverse
Total points: 110/110
```

### 2.3 补充验证

- `./test.sh` 返回码为 0，末行输出 `all checks passed: 110/110`。
- 在临时目录按 GitHub Actions 相同的构建方式 `make all CFLAGS='-O -Wall -fwrapv'` 重新编译，`check_ops.py` 仍为 19/19，`btest` 仍为 `110/110`。
- 另写了不入库的临时测试程序，用 `tests.c` 的参考函数做对照：对 23 个边界值做两两/三三组合（含 `INT_MIN`、`INT_MAX`、溢出阈值附近的值），再随机测试 30 万个整数输入与 50 万个浮点位模式，全部通过。
- 提交后 GitHub Actions 逐题执行 `check_ops.py --function <题名>` 与 `btest -f <题名>`，19 项全部通过，总分 110/110；运行记录见仓库 [Actions 页面](https://github.com/Hope486bite/Lab1/actions)。

## 3. 逐题思路

以下括号内是 `check_ops.py` 报告的实际算子数/上限。

### P1 `signMask`（1/2）

`1 << 31` 直接把 1 移到最高位，得到 `0x80000000`。只用了 1 个移位。

### P2 `bitXor`（7/8）

只允许 `~` 和 `&`。利用恒等式
`x ^ y = (x | y) & ~(x & y) = ~(~x & ~y) & ~(x & y)`，
用德摩根律把 `|` 改写成 `~(~x & ~y)`，共 7 个算子；没有使用 `|`。

### P3 `negativePart`（4/6）

`x >> 31` 在算术右移下得到掩码：负数时为全 1，非负时为 0。结果取 `(~x + 1) & mask`：负数时是 `-x`，非负时被掩码清零。`INT_MIN` 时 `-x` 回绕到 `INT_MIN`，与测试参考行为一致。

### P4 `copyByteWithin`（9/12）

令 `s = src << 3`、`d = dst << 3`（字节序号乘 8 得到位移）。取出源字节 `byte = (x >> s) & 0xFF`；用 `x & ~(0xFF << d)` 清掉目标字节；最后 `cleared | (byte << d)`。`src == dst` 时先清后写回，结果仍正确。

### P5 `logicalShift`（6/20）

算术右移 `x >> n` 会在高 n 位补符号位，因此构造掩码
`mask = ~(((1 << 31) >> n) << 1)`，把高 n 位清零，再返回 `(x >> n) & mask`。
`n = 0` 时掩码为全 1；`n = 31` 时掩码为 1。先让 `0x80000000` 算术右移 n 位恰好产生高 n 个 1，再左移 1 位并取反，避免了 `1 << (32 - n)` 在 `n = 0` 时的越界移位。

### P6 `swapNibblePairs`（9/18）

构造掩码 `m = 0x0F0F0F0F`（由 `0x0F | (0x0F << 8)` 再与自身左移 16 位按位或得到）。每个字节内：
`((x & m) << 4) | ((x >> 4) & m)`，低半字节移到高半字节、高半字节移到低半字节。`>> 4` 为算术右移，但高位部分被 `m` 掩掉，不影响结果。

### P7 `secondLowestZeroBit`（7/8）

`~x & (x + 1)` 会隔离出 x 的最低位 0 的掩码（x 末尾连续的 1 在加 1 时变成 0，最低位的 0 变成 1，而 `~x` 在该位为 1）。令 `y = x | first` 把最低位 0 置 1，则 x 的次低位 0 就是 y 的最低位 0，于是返回 `~y & (y + 1)`。若只有 1 个 0，y 变成全 1，`y + 1 = 0`，结果自然为 0；若没有 0（如 `-1`），也会得到 0。

### P8 `oddParity`（12/56）

题目要求“1 的个数为偶数时返回 1，为奇数时返回 0”，与函数名“oddParity”字面相反，以注释和 `tests.c` 为准。将 x 依次与 `x >> 16`、`x >> 8`、`x >> 4`、`x >> 2`、`x >> 1` 异或，把 32 位的奇偶性折叠到最低位：最低位为 1 表示有奇数个 1。最后返回 `!(x & 1)`。算术右移在高位补的符号位不会影响最终的最低位。

### P9 `rotateRightBits`（12/16）

先把 `n` 归约到 `n & 31`（处理 `n ≥ 32` 甚至 `INT_MAX`）。右移部分 `(x >> n) & mask` 用 P5 的掩码把算术右移变成逻辑右移；左移部分为 `x << ((~n + 1) & 31)`，即左移 `(32 - n) mod 32` 位，`n = 0` 时左移 0 位，不会出现移位 32 的未定义行为。两部分按位或。

### P10 `roundEvenPow2`（12/24）

设 `block = 1 << n`，`half = block >> 1`，`q = x >> n`。直接实现“余数大于 half 或（等于 half 且 q 为奇数）则进位”需要较多比较；改用等价写法
`t = x + half + (q & 1) - 1`，再返回 `t & ~(block - 1)`。
验证：余数 < half 时不进位；余数 > half 时一定进位；余数 = half 时，若 q 为偶数，`t` 落在当前块内（取偶商），若 q 为奇数则进到下一个偶数商。因为 `0 ≤ x ≤ 0x3fffffff`、`1 ≤ n ≤ 16`，`t` 不会超过 `0x40007fff`，不会溢出。

### P11 `midpointTowardFirst`（15/32）

先算向下取整的精确平均值：`lower = (x & y) + ((x ^ y) >> 1)`。因为
`x + y = 2 * (x & y) + (x ^ y)`，算术右移即向下取整，所以 `lower = floor((x+y)/2)`，且中间量不会溢出。
`(x ^ y) & 1` 表示 x+y 是否为奇数。若为奇数且 `x > y`，中点恰好落在两个整数之间，按题意应向 x 取整，即 `lower + 1`。
有符号比较 `x > y` 不能直接用 `x - y` 的符号（可能溢出），采用比较公式：令 `d = y - x`、`b = x ^ y`，则 `x > y` 的掩码为 `(d ^ (b & (d ^ y))) >> 31`；当 `x > y` 时结果为 -1，与 `b & 1` 相与后即为 0/1 的进位量。

### P12 `isBetweenEitherOrder`（27/48）

不能简单地把“a ≤ x ≤ b”和“b ≤ x ≤ a”两段直接按位或，因为当 `a < b` 时，无符号意义下的 `x - b ≤ a - b` 会变成一个环绕区间，产生误判（例如 `x = INT_MIN, a = 0, b = 1`）。因此先求有序端点，再用无符号区间判定：

1. 用 P11 的有符号比较掩码 `m`（`a < b` 时为 -1）求 `hi = a ^ ((a ^ b) & m)`、`lo = b ^ ((a ^ b) & m)`；
2. 对任意有符号 x，`x ∈ [lo, hi]` 等价于无符号比较 `(unsigned)(x - lo) ≤ (unsigned)(hi - lo)`；
3. 无符号比较“p < q”可用 `((~p & q) | (~(p ^ q) & (p - q))) >> 31` 得到 -1/0（利用最高位，无需真的转成 unsigned）。代码中 `span = hi - lo`、`diff = x - lo`，返回 `!((t | u) >> 31)`。

### P13 `mul5Sat`（28/30）

精确判断 `5x` 是否溢出：`429496729 * 5 = 2147483645` 仍在 int 内，`429496730 * 5 = 2147483650 > INT_MAX`；负数一侧 `-429496729 * 5 = -2147483645` 仍在 int 内，`-429496730 * 5 < INT_MIN`。因此阈值是
`T = 429496730 = 0x1999999A`（`T - 1 = 0x19999999 = 429496729`）。
常数用 `0x66666666 >> 2` 得到 `0x19999999`，加 1 得 `0x1999999A`。正溢出条件为 `x ≥ T`；为避免负数做 `x - T` 时溢出，正溢出掩码再与 `~ (x >> 31)` 相与（只对非负 x 生效）。负溢出条件为 `x < 0` 且 `x + (T - 1) < 0`（等价于 `x ≤ -T`）。否则结果就是 `x + (x << 2)`。最后用掩码在 `x5`、`INT_MAX`、`INT_MIN` 之间选择。

### P14 `classifyAdd3`（42/52）

要求判断精确数学和 `x + y + z` 是否超出 int 范围，不能用更宽类型，也不能“先饱和再加”（例如 `INT_MAX + INT_MAX + INT_MIN = INT_MAX - 1`，先饱和会算错）。做法是用 32 位运算同时求出低 32 位和进位：

- `t = x + y`、`s = t + z`（32 位回绕后的低 32 位）；
- 用进位公式 `c = ((a & b) | ((a | b) & ~sum)) >> 31` 分别求 `x + y` 的进位 `c1` 和 `t + z` 的进位 `c2`；
- 设 `sx, sy, sz` 分别为 x、y、z 的符号掩码（负数 -1，非负 0），则精确和可写成
  `S = h * 2^32 + s`，其中 `h = c1 + c2 + sx + sy + sz`，`h` 的取值为 -2、-1、0、1。
- 分类：`h ≥ 1` 时 `S > INT_MAX`；`h ≤ -2` 时 `S < INT_MIN`；`h = 0` 时看 s 的符号位（为负则 > INT_MAX，否则在范围内）；`h = -1` 时 s 非负则 < INT_MIN，否则在范围内。用分支消除的掩码实现这四种情况。

### P15 `floatScaleThreeHalves`（51/60）

计算 `f * 1.5` 的单精度位表示，要求就近舍入到偶数、保留 ±0 的符号、NaN 原样返回。分三类处理：

- `exp == 255`：NaN 或无穷，直接返回 `uf`；
- `exp == 0`：若 `frac == 0` 则是 ±0，直接返回 `uf`；否则是非规格化数，值为 `frac * 2^-149`，乘 1.5 后为 `3*frac * 2^-150`。令 `t = 3*frac`、`k = t >> 1`，向偶数舍入的 2^-149 单位数为 `r = k + (k & (t & 1))`。若 `r < 2^23`，结果是仍为非规格化数 `r * 2^-149`；若 `r ≥ 2^23`，则跨入最小规格化区间，`exp = 1`、`frac = r - 2^23`（`r` 最大不会达到 `2^24`）；
- 规格化数：`M = 2^23 + frac`，`P = 3M`，`f * 1.5 = P * 2^(exp - 151)`。`P` 的范围是 `[3*2^23, 3*2^24)`，最高位可能在 bit 24 或 bit 25，故 `sh = 1 + (P >> 25)` 是要右移的位数，`e = exp + (P >> 25)`。把 `P` 右移 `sh` 位并对被移出的位做“就近舍入到偶数”，若 24 位有效数进位到 `2^24`，则有效数改为 `2^23`、`e` 加 1。`e ≥ 255` 时返回带符号的无穷大。

关键边界：`FLT_MAX * 1.5` 上溢为无穷；`0xAAAAAA`（最大有限数前一个附近的尾数）乘 1.5 恰好舍入到最大有限数；最小非规格化数乘 1.5 平局舍入到 `2 * 2^-149`。

### P16 `floatRoundEven`（37/65）

把浮点数舍入到最近整数（平局取偶数），结果仍用单精度浮点表示。

- `exp == 255`：NaN/无穷，原样返回；
- `exp == 0`：零或非规格化数，绝对值 < 2^-126 < 0.5，舍入为 0，返回输入符号（因此负数得到 -0）；
- `exp ≥ 150`：该浮点数本身已是整数（尾数最低位权 ≥ 2^0），原样返回；
- 否则 `exp ∈ [1, 149]`，值 `M / 2^k`，`M = 2^23 + frac`，`k = 150 - exp`。`k ≤ 23` 时，对 `M / 2^k` 做就近偶数舍入：`q = M >> k`，余数 `rem` 与 `half = 2^(k-1)` 比较，大于 half 或（等于 half 且 q 为奇数）则 q 加 1。`k == 24` 时值在 `[0.5, 1)`：恰为 0.5 舍入到 0，否则舍入到 1。`k ≥ 25` 时值小于 0.5，舍入为 0。
- 舍入结果 `n` 为 0 时返回原符号；否则把 `n`（1..2^23）规格化成浮点：循环求最高位 `p`，`frac = (n << (23 - p)) & 0x7FFFFF`，阶码为 `p + 127`，最后加上符号位。

关键边界：0.5→0、1.5→2、2.5→2、3.5→4；`-0.5` 与 `-0.3` 都得到 `-0`；`2^23 - 0.5` 平局舍入到 `2^23`。

### P17 `float_i2f`（33/40）

把 int 转成 float 位表示。

- `x == 0` 返回 0；
- 取符号位 `sign = x & 0x80000000`，绝对值 `mag = (x < 0) ? -x : x`（`INT_MIN` 取负后位模式仍是 `0x80000000`，按无符号解释恰为 `2^31`）；
- 循环求 `mag` 的最高位位置 `p`，阶码为 `p + 127`；
- 若 `p ≤ 23`，有效数恰好不超过 24 位，直接 `frac = (mag << (23 - p)) & 0x7FFFFF`；
- 若 `p > 23`，需右移 `shift = p - 23` 位并就近偶数舍入：`q = mag >> shift`，`rem` 为被移出的低位，`half = 2^(shift-1)`；`rem > half` 或（`rem == half` 且 q 为奇数）时 q 加 1；若 q 进位到 `2^24`，则 q 改为 `2^23`、阶码加 1。最后 `frac = q & 0x7FFFFF`。

关键边界：`INT_MIN → -2^31`；`INT_MAX` 因舍入进位变成 `2^31`；`2^24 + 1` 平局舍入到 `2^24`，`2^24 + 3` 舍入到 `2^24 + 4`。

### P18 `bitCount`（26/40）

用并行分治法统计 1 的个数。先用“异或移位”构造掩码链：
`0x0000FFFF → 0x00FF00FF → 0x0F0F0F0F → 0x33333333 → 0x55555555`，
例如 `0x0F0F0F0F ^ (0x0F0F0F0F << 2) = 0x33333333`，每步只需 2 个算子，比直接拼 32 位常数省算子。
然后：

1. 以 2 位为组统计，`x = (x & m1) + ((x >> 1) & m1)`；
2. 以 4 位为组统计，`x = (x & m2) + ((x >> 2) & m2)`；
3. 以 8 位为组：此时每 4 位组最大为 4，`x + (x >> 4)` 的每组和最大为 8，不会进位到下一组，所以可以先加后掩码：`x = (x + (x >> 4)) & m4`；
4. 同理 `x = x + (x >> 8)`，最后 `(x + (x >> 16)) & 0xFF` 得到总数。

由于每一步在移位后都有掩码，算术右移补进来的符号位不会污染计数。

### P19 `bitReverse`（34/34）

继续使用 P18 的掩码链。按“交换 16 位半字 → 交换字节 → 交换半字节 → 交换相邻两位 → 交换相邻一位”的顺序，每一步用
`((x & m) << s) | ((x >> s) & m)` 完成。交换 16 位半字时，`x << 16` 的低 16 位天然为 0，只需对右移部分用 `0x0000FFFF` 掩码：`(x << 16) | ((x >> 16) & m16)`，比通用写法少 1 个算子。最后一步右移后同样用 `m1` 屏蔽算术右移补入的符号位。
掩码链本身共 10 个算子，5 次交换共 24 个算子，合计正好 34/34。这个掩码链的构造思路参考了 Aryan Patel 的位运算笔记（见参考资料）。

## 4. 遇到的问题与处理

1. **旧版 `dlc` 对 C99 混合声明不友好。** 一开始在函数中间声明局部变量（如先赋值再 `int mask = ...`），`dlc` 会报 `parse error` 并把后面的代码当成未解析，导致报告的算子数被严重低估（例如 `mul5Sat` 只报 9 个、`floatScaleThreeHalves` 只报 31 个），而 `check_ops.py` 只检查 `Illegal` 行和计数，因此仍显示通过。后来把所有局部变量声明移到函数体（或代码块）开头，改为 C89 风格，`dlc` 才能完整解析，得到真实算子数（`mul5Sat` 28、`floatScaleThreeHalves` 51 等），且仍满足上限。
2. **代理函数名的旧上限警告。** 若直接看 `dlc` 的输出，`classifyAdd3` 会因代理到旧函数 `overflowCalc` 而提示“42 operators exceeds max of 30”，两个浮点题代理到 `float_half` 也会提示超过 32；但 `check_ops.py` 判定的是本题真实上限（52、60、65），且这些行只是 Warning，不是 Illegal。实际运行 `./check_ops.py bits.c` 时这些警告不会出现在标准输出中。
3. **`bitReverse` 的 34 算子上限很紧。** 直接拼 32 位掩码需要 16 个算子，加上 5 次交换 24 个算子，共 40 个，超限。改用异或移位掩码链（10 个算子）并把半字交换写成只需一个掩码的形式后，恰好 34 个算子。
4. **WSL 下 `make` 的时钟警告。** 由于 Windows 与 WSL 的时钟/文件时间差异，`make` 可能提示 `Clock skew detected` 或文件修改时间在未来；重建时先 `make clean` 再 `make all` 即可，不影响结果。

## 5. 参考资料

- 复旦大学《计算机系统基础》Lab1：Data Lab 官方页面：<https://ics-26fall-fdu.github.io/labs/lab1-data-lab/>
- 课程仓库 `README.md`、`bits.c` 注释、`tests.c`、`decl.c`（题意、输入范围与参考行为）
- CS:APP 3e 第 2 章（信息的表示和处理）；CMU Data Lab：<https://csapp.cs.cmu.edu/3e/labs.html>
- Henry S. Warren, *Hacker's Delight*（有符号/无符号比较、进位与位计数技巧）
- Sean Eron Anderson, *Bit Twiddling Hacks*：<https://graphics.stanford.edu/~seander/bithacks.html>
- Aryan Patel, *Bit Manipulation*（`bitCount`/`bitReverse` 的异或移位掩码链）：<https://aryanpatel.net/bit-manipulation/>
- 课程学习资料中的《课程任务总览与学习路线》（实验环境与提交流程）

## 6. AI 使用说明

本实验的代码实现、测试验证、报告初稿与学习笔记均由 AI 编程助手（DeepSeek Harness 中的编码 Agent）完成，具体说明如下：

- **AI 完成的部分**：阅读并整理题目规则、推导位运算与浮点舍入公式、编写 `bits.c` 中 P1–P19 的实现、在 WSL 中执行构建与测试、编写临时随机/边界验证脚本、把真实终端输出渲染成报告图片、整理报告与学习笔记、提交并推送仓库。
- **学生（叶汝鸿）尚需完成的核对**：截至本报告提交时，学生本人尚未逐题独立阅读、理解并复跑核对。提交前应由学生本人：① 逐题阅读 `bits.c` 与报告第 3 节，确认能解释每个公式与边界条件；② 在本地 WSL 重新执行 `make clean && make all`、`./check_ops.py bits.c`、`./btest`、`./test.sh` 并核对输出；③ 对代码与报告做最终确认。**在完成上述核对前，不应把本报告视为学生已独立验证的结论。**
- **外部资料**：`bitReverse` 与 `bitCount` 的掩码链构造参考了上列公开资料，报告中已注明；其余题目按题目语义推导，并在本地用随机与边界用例验证。
- **测试结果真实性**：报告与截图中的输出为 2026-12-21 20:35 CST 在 WSL 中实际运行得到的原始输出（截图由该输出渲染，未改动内容）；AI 没有编造测试结果。

## 7. 整理过程中的观察与建议（可选）

> 以下为整理本实验时的观察，供学生提交前参考；学生可在核对后补充或替换为自己的真实感受。

- 位运算题“写出来”不难，难在边界。`INT_MIN`、`INT_MAX`、移位 0/31、`n ≥ 32`、舍入平局、非规格化数与上溢，几乎每道题都有一个容易忽略的角落；把边界列成清单再逐条测，比盲目随机有效得多。
- 读测试代码和规则检查器本身也很重要：`oddParity` 的语义、`bitReverse` 的算子上限、旧 `dlc` 的解析行为，都是看 `README.md`、`tests.c`、`check_ops.py` 才确认的。
- 给助教的小建议：`check_ops.py` 目前只把 `Illegal` 行和超限算子判为失败，旧 `dlc` 的 `parse error` / `undeclared variable` 会被忽略，导致使用 C99 声明风格的实现算子数被低估却仍显示通过。若能在 `check_ops.py` 中把 `parse error`、`undeclared`、`Compilation Failed` 也判为失败，规则检查会更可靠。
