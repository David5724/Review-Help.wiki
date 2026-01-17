# Horizontal Aaymptote 水平渐近线
  - $\lim_{x \to \infty} f(x)=b\space\space or \lim_{x \to -\infty} f(x)=b$

# Properties of Limits as $x\to \infty$
## Basic Properties
  - $\lim_{x \to \infty} x=\infty $
  - $\lim_{x \to -\infty} x=-\infty $
  - $\lim_{x \to \infty} x^{2}=\infty$ 
  - $\lim_{x \to -\infty} x^{2}=\infty$ 
  - $\lim_{x \to \infty} \frac{1}{x} =0$
  > [!TIP]
  > 即：偶函数 $x\to \pm\infty$ 时两侧同号，奇函数两侧异号

  - Given $\lim_{x \to \pm\infty}f(x) = L$ and $\lim_{x \to \pm\infty}g(x) = M$
### Sum rule
  - $\lim_{x \to \pm\infty}(f(x)+g(x))=L+M$
### Difference rule
  - $\lim_{x \to \pm\infty}(f(x)-g(x))=L+M$
### Product rule
  - $\lim_{x \to \pm\infty}(f(x)\cdot g(x))=L\cdot M$
### Constant multiple rule
  - $\lim_{x \to \pm\infty}(K\cdot f(x))=k\cdot L$
### Quuotient rule
  - $\lim_{x \to \pm\infty} \frac{f(x)}{g(x)} =\frac{L}{M} $
### Power rule
  - $\lim_{x \to \pm\infty} (f(x))^{\frac{r}{s}}=L^{\frac{r}{s}}$
# Significant Term
  - The term with highest power is the significant term.
  - **在 $x\to -\infty$ 时，significant term 可直接代表整个多项式**
  - > e.g.\
    > $\lim_{x \to -\infty} (x^{2}+3x+1)$\
    > $=\lim_{x \to -\infty} (x^{2})$\
    > $=+\infty $
  - 在此例子中当 $x\to -\infty$ 时，除最高次项外都不重要
# End Behavior Model (EBM) 
  > 描述一个函数趋近于无穷时的变化情况
## Definition
$g(x)$ is
### A rignt end behavior model if
$\lim_{x \to \infty} \frac{f(x)}{g(x)} =1$
### A left end behavior model if
$\lim_{x \to -\infty} \frac{f(x)}{g(x)} =1$
> [!TIP]
> 即若 $g(x)$ 在 $x\to \infty$ 或 $x\to -\infty$ 时与 $f(x)$ 相等，则 $g(x)$ 为 $f(x)$ 的EBM
## Using EBM
> e.g.\
> $f(x)=\frac{2x^{5}+x^{4}-x^{2}+1}{3x^{2}-5x+7} $ \
> 则根据*Significant Terms*其EBM为\
> $g(x)=\frac{2x^{5}}{3x^{2}} =\frac{2}{3} x^{3}$
> 所以 $\lim_{x \to \infty} f(x) = \lim_{x \to \infty} g(x) = \infty $

> [!TIP]
> 即：$g(x)$ 与 $f(x)$ 在 $x \to \infty$ 时被视为等价

# Rational Functions
> [!TIP]
> 处理分式的极限时可以灵活运用 $\lim_{x \to \infty} \frac{1}{x} =0$ 以简化分式

If power of the denominator is greater than the power of the numerator, the function is **Bottom Heavy**. (仅在最简时)

> [!NOTE]
> A bottom Heavy function always has limit of 0 as $x \to \pm \infty$

> e.g.\
> $\lim_{x \to \infty} \frac{5x+2}{7x-x^{2}}$ \
> \
> $= \lim_{x \to \infty} \frac{\frac{5}{x}+\frac{2}{x^{2}}}{\frac{7}{x} -1}$ \
> \
> $= \frac{0+0}{0-1}$ \
> $= 0$

> [!TIP]
> 简便方法：在上述例子中，分母整体次项高于分子，则整个分式为bottom heavy，所以整个分式 $x \to \infty$ 时极限为0\
> 注意：此方法没有计算过程，因此不适用于简答题