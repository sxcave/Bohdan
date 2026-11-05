# Домашнє завдання. Розв'язати матричні рівняння

Правила: якщо $AX=B$, то $X=A^{-1}B$; якщо $XA=B$, то $X=BA^{-1}$; якщо $AXB=C$, то $X=A^{-1}CB^{-1}$. Порядок множників змінювати не можна.

**Відповіді:**
$X_1=\begin{pmatrix}-1&2\\-2&1\end{pmatrix},\quad
X_2=\begin{pmatrix}2&-1&-1\\-2&-2&-2\\-1&1&0\end{pmatrix},\quad
X_3=\begin{pmatrix}1&2\\-1&0\\2&-3\end{pmatrix}$

---

## 1) $AXB=C$, де $A=\begin{pmatrix}1&3\\-1&2\end{pmatrix},\;B=\begin{pmatrix}2&3\\2&4\end{pmatrix},\;C=\begin{pmatrix}-4&-1\\-6&-9\end{pmatrix}$

$X=A^{-1}CB^{-1}$.

$$
\det A=2+3=5,\qquad A^{-1}=\frac15\begin{pmatrix}2&-3\\1&1\end{pmatrix}
$$

$$
\det B=8-6=2,\qquad B^{-1}=\frac12\begin{pmatrix}4&-3\\-2&2\end{pmatrix}=\begin{pmatrix}2&-\frac32\\-1&1\end{pmatrix}
$$

$$
A^{-1}C=\frac15\begin{pmatrix}2\cdot(-4)-3\cdot(-6)&2\cdot(-1)-3\cdot(-9)\\-4-6&-1-9\end{pmatrix}
=\frac15\begin{pmatrix}10&25\\-10&-10\end{pmatrix}=\begin{pmatrix}2&5\\-2&-2\end{pmatrix}
$$

$$
X=\begin{pmatrix}2&5\\-2&-2\end{pmatrix}\begin{pmatrix}2&-\frac32\\-1&1\end{pmatrix}
=\begin{pmatrix}4-5&-3+5\\-4+2&3-2\end{pmatrix}
=\boxed{\begin{pmatrix}-1&2\\-2&1\end{pmatrix}}
$$

**Перевірка:** $AX=\begin{pmatrix}-7&5\\-3&0\end{pmatrix}$, $\;AXB=\begin{pmatrix}-14+10&-21+20\\-6&-9\end{pmatrix}=\begin{pmatrix}-4&-1\\-6&-9\end{pmatrix}=C$ ✓

---

## 2) $XA=B$, де $A=\begin{pmatrix}-1&-2&-1\\2&-1&-2\\-2&1&1\end{pmatrix},\;B=\begin{pmatrix}-2&-4&-1\\2&4&4\\3&1&-1\end{pmatrix}$

$X=BA^{-1}$.

$$
\det A=-1\cdot(-1+2)+2\cdot(2-4)-1\cdot(2-2)=-1-4-0=-5
$$

Алгебраїчні доповнення:

$$
\begin{aligned}
A_{11}&=1, & A_{12}&=2, & A_{13}&=0,\\
A_{21}&=1, & A_{22}&=-3, & A_{23}&=5,\\
A_{31}&=3, & A_{32}&=-4, & A_{33}&=5.
\end{aligned}
\qquad
A^{-1}=-\frac15\begin{pmatrix}1&1&3\\2&-3&-4\\0&5&5\end{pmatrix}
$$

$$
B\cdot\begin{pmatrix}1&1&3\\2&-3&-4\\0&5&5\end{pmatrix}
=\begin{pmatrix}-2-8+0&-2+12-5&-6+16-5\\2+8+0&2-12+20&6-16+20\\3+2+0&3-3-5&9-4-5\end{pmatrix}
=\begin{pmatrix}-10&5&5\\10&10&10\\5&-5&0\end{pmatrix}
$$

$$
X=-\frac15\begin{pmatrix}-10&5&5\\10&10&10\\5&-5&0\end{pmatrix}
=\boxed{\begin{pmatrix}2&-1&-1\\-2&-2&-2\\-1&1&0\end{pmatrix}}
$$

**Перевірка (1-й рядок):** $(2,-1,-1)\cdot A=(-2-2+2,\;-4+1-1,\;-2+2-1)=(-2,-4,-1)$ ✓

---

## 3) $\begin{pmatrix}1&2&1\\0&1&2\\1&1&0\end{pmatrix}X-3\begin{pmatrix}2&1\\0&-2\\1&4\end{pmatrix}=\begin{pmatrix}-5&-4\\3&0\\-3&-10\end{pmatrix}$

Позначимо $A=\begin{pmatrix}1&2&1\\0&1&2\\1&1&0\end{pmatrix}$, $D=\begin{pmatrix}2&1\\0&-2\\1&4\end{pmatrix}$, $R=\begin{pmatrix}-5&-4\\3&0\\-3&-10\end{pmatrix}$.

$$
AX=R+3D=\begin{pmatrix}-5+6&-4+3\\3+0&0-6\\-3+3&-10+12\end{pmatrix}=\begin{pmatrix}1&-1\\3&-6\\0&2\end{pmatrix}=F,
\qquad X=A^{-1}F
$$

$$
\det A=1\cdot(0-2)-2\cdot(0-2)+1\cdot(0-1)=-2+4-1=1
$$

$$
\begin{aligned}
A_{11}&=-2, & A_{12}&=2, & A_{13}&=-1,\\
A_{21}&=1, & A_{22}&=-1, & A_{23}&=1,\\
A_{31}&=3, & A_{32}&=-2, & A_{33}&=1.
\end{aligned}
\qquad
A^{-1}=\begin{pmatrix}-2&1&3\\2&-1&-2\\-1&1&1\end{pmatrix}
$$

$$
X=\begin{pmatrix}-2&1&3\\2&-1&-2\\-1&1&1\end{pmatrix}\begin{pmatrix}1&-1\\3&-6\\0&2\end{pmatrix}
=\begin{pmatrix}-2+3+0&2-6+6\\2-3+0&-2+6-4\\-1+3+0&1-6+2\end{pmatrix}
=\boxed{\begin{pmatrix}1&2\\-1&0\\2&-3\end{pmatrix}}
$$

**Перевірка:** $AX=\begin{pmatrix}1-2+2&2+0-3\\0-1+4&0+0-6\\1-1&2+0\end{pmatrix}=\begin{pmatrix}1&-1\\3&-6\\0&2\end{pmatrix}=F$ ✓
