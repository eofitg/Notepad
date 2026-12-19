### 文本大小调整

从小到大的顺序

- `\tiny` $\tiny It's\ a\ brave\ new\ world\ you're\ heading\ to.$
- `\scriptsize` $\scriptsize It's\ a\ brave\ new\ world\ you're\ heading\ to.$
- `\small` $\small It's\ a\ brave\ new\ world\ you're\ heading\ to.$
- `\normalsize` $\normalsize It's\ a\ brave\ new\ world\ you're\ heading\ to.$
- $\normalsize It's\ a\ brave\ new\ world\ you're\ heading\ to.$
- `\large` $\large It's\ a\ brave\ new\ world\ you're\ heading\ to.$
- `\Large` $\Large It's\ a\ brave\ new\ world\ you're\ heading\ to.$
- `\LARGE` $\LARGE It's\ a\ brave\ new\ world\ you're\ heading\ to.$
- `\huge` $\huge It's\ a\ brave\ new\ world\ you're\ heading\ to.$
- `\Huge` $\Huge It's\ a\ brave\ new\ world\ you're\ heading\ to.$

### 特殊头

尖头 `\hat{}`：$\hat{\beta_0}$

飘号头 `\tilde{}` `\widetilde{}`：$\tilde{e_t}$ $\widetilde{e_{t-1}}$

### 加粗 `\textbf{}`

`\bold{}` 或许能用，但不是适配性最好的方案

对数学公式应使用 `\mathbf{}`

$\textbf{ABCD}$

### 无限 `\infty` $\infty$

### 约等于 `\approx` $\approx$

### 绝对值 `\lvert` `\rvert` $\lvert x \rvert$

### 向下/上取整数 `\lfloor\rfloor \lceil\rceil` $\lfloor\rfloor$ $\lceil\rceil$

### 被圈的文本 `\textcircled{}`

```markdown
{\large{\textcircled{\small{1}}}} {\LARGE{\textcircled{\small{999}}}}
```

$\textcircled{\small 1}$

通过 `\footnotesize`、`\scriptsize`、`\tiny`，`\Large`、`\LARGE`、`\huge` 等关键字可以修改圆圈和文本大小

但这种方法许多渲染器都不支持，大多数情况还是用 `unicode` 好了

```text
① ② ③ ④ ⑤ ⑥ ⑦ ⑧ ⑨ ⓪
```

### 多行公式

#### 等号居中对齐

```markdown
\begin{align*}
2x + 3 &= 7\\ 
2x &= 4\\ 
x &= 2
\end{align*}
```

$$
\begin{align*}
2x + 3 &= 7\\ 
2x &= 4\\ 
x &= 2
\end{align*}
$$

#### 每行居中对齐

```markdown
\begin{gather*}
x + y = 5\\
x - y = 1
\end{gather*}
```

$$
\begin{gather*}
x + y = 5\\
x - y = 1
\end{gather*}
$$

#### 不带星号的 `align` 会给每一行编号

```markdown
\begin{align}
E &= mc^2\\
F &= ma
\end{align}
```

$$
\begin{align}
E &= mc^2\\ 
F &= ma
\end{align}
$$

> 有的渲染器不支持，可以在行前加 `\tag{i}` 实现类似效果

### 左向大括号

```markdown
X=
\left\{\begin{matrix}
Line 1\\
Line 2 
\end{matrix}\right.
```

$$
X=
\left\{\begin{matrix}
Line 1\\
Line 2
\end{matrix}\right.
$$

### 左向大括号，但是更标准的分情况方式

```markdown
\bigoplus_0^n a_i= 
\begin{cases} 
n, & n\bmod 4=0\\
1, & n\bmod 4=1\\
x+1, & n\bmod 4=2\\
0, & n\bmod 4=3 
\end{cases}
```

$$
\bigoplus_0^n a_i=
\begin{cases}
n, & n\bmod 4=0\\
1, & n\bmod 4=1\\
x+1, & n\bmod 4=2\\
0, & n\bmod 4=3
\end{cases}
$$

### 双括号包裹矩阵

```markdown
\begin{pmatrix}
Line 1\\
Line 2
\end{pmatrix}
```

$$
\begin{pmatrix}
Line 1\\
Line 2
\end{pmatrix}
$$

### 文本上下加文本

上加 `\overset{上面的内容}{目标文本}`

`\overset{\alpha}{\sim}` $\overset{\alpha}{\sim}$

下加 `\underset{下面的内容}{目标文本}`

```markdown
\underset{downtext}{\overset{overtext}{TEXT}}
```

$$
\underset{downtext}{\overset{overtext}{TEXT}}
$$