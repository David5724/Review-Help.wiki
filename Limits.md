# Limits
## Definition of limits
  - Function $f$ has limit $L$ as $x$ approaches $c$
  - $0<\left | x-c \right | <\delta \Rightarrow \left | f(x)-L \right | <\varepsilon $
  - $\delta$ and $\varepsilon$ are very small values
  - It means that when $x$ is infinitely close to $c$, $f(x)$ will be infinitely close to $L$.
  - This can be written as: $\lim_{x \to c} f(x)=L$
## Properties of limits
  - $\lim_{x \to c}k= k$
  - $\lim_{x \to c} x=c$

  - Given $\lim_{x \to c}f(x) = L$ and $\lim_{x \to c}g(x) = M$
### Sum rule
  - $\lim_{x \to c}(f(x)+g(x))=L+M$
### Difference rule
  - $\lim_{x \to c}(f(x)+g(x))=L+M$
### Product rule
  - $\lim_{x \to c}(f(x)\cdot g(x))=L\cdot M$
### Constant multiple rule
  - $\lim_{x \to c}(K\cdot f(x))=k\cdot L$
### Quuotient rule
  - $\lim_{x \to c} \frac{f(x)}{g(x)} =\frac{L}{M} $
### Power rule
  - $\lim_{x \to c} (f(x))^{\frac{r}{s}}=L^{\frac{r}{s}}$

# Two-sided Limits 左/右极限
## Right
  - $\lim_{x \to c^{+}}f(x)$
  - 当 x **从**右侧趋近 c 时的极限
## Left
  - $\lim_{x \to c^{-}}f(x)$
  - 当 x **从**左侧趋近 c 时的极限

## 举例：
![graph](https://s3.bmp.ovh/imgs/2026/01/17/d11c89f9c5ca7e88.png) \
$\lim_{x \to 1^{-}}f(x) = 2$ \
$\lim_{x \to 1^{+}}f(x) = 1$

## 判断极限存在
$\lim_{x \to c} f(x)=L \Leftrightarrow \lim_{x \to c^{+}} f(x)=L\space and\lim_{x \to c^{-}} f(x)=L$
> [!TIP]
> 即：若 $f(x)$ 的极限为 $L$ ，则 $f(x)$ 也同时存在左右极限为 $L$ ，反之亦然\
> 如果左右极限不相等，则 $f(x)$ 在 $c$ 处不存在极限 $\lim_{x \to c} f(x)$
