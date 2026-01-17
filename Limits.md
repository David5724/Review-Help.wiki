# Limits 极限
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
  - $\lim_{x \to c}(f(x)-g(x))=L+M$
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

# Sandwich Theorem
> 若无法使用一般方法求得极限，可使用夹逼定理。
## Definition
If $g(x)\le f(x) \le h(x)$ for all $x\ne c$ about c, and\
$\lim_{x \to c} g(x)=\lim_{x \to c} h(x)=L$ \
then $\lim_{x \to c} f(x)=L$
> [!TIP]
> 即：若 $f(x)$ 与 $g(x)$ 在 c 周围的区间内满足 $g(x)\le f(x) \le h(x)$ for all $x\ne c$ ，\
> 且在 c 处 $f(x)$ 与 $g(x)$ 的极限均为 $L$ ，\
> 则 $f(x)$ 在 c 处极限为 $L$

e.g.
Find $\lim_{x \to 0} (x^{2}\sin\frac{1}{x})$ \
\
$\left | x^{2}\sin\frac{1}{x} \right | =\left | x^{2} \right | \cdot \left | \sin\frac{1}{x} \right |$ \
\
because $\sin \frac{1}{x}$ is between -1 and 1\
\
$\left | x^{2} \right | \cdot \left | \sin\frac{1}{x} \right | \le x^{2} \cdot 1 = x^{2}$ \
\
So\
$-x^{2} \le x^{2}\sin\frac{1}{x} \le x^{2}$ \
> 找原函数被哪两个函数夹在中间

Because\
$\lim_{x \to 0} (-x^{2})=\lim_{x \to 0} x^{2}=0$ \
> 因为原函数在0和0的中间，所以原函数极限也是0

Then\
$\lim_{x \to 0} (x^{2}\sin\frac{1}{x})=0$
