# Домашнє завдання. Знайти обернену матрицю $A^{-1}$

Формула: $A^{-1}=\dfrac{1}{\det A}\,\tilde A^{T}$, де $\tilde A^{T}$ — приєднана матриця (транспонована матриця алгебраїчних доповнень $A_{ij}=(-1)^{i+j}M_{ij}$). Обернена матриця існує лише тоді, коли $\det A\neq0$.

---

## 1) $A=\begin{pmatrix}-3&1\\15&-5\end{pmatrix}$

$$
\det A=(-3)\cdot(-5)-1\cdot15=15-15=0
$$

Матриця вироджена: **$A^{-1}$ не існує**.

---

## 2) $A=\begin{pmatrix}0&3\\-5&4\end{pmatrix}$

$$
\det A=0\cdot4-3\cdot(-5)=15\neq0
$$

Алгебраїчні доповнення: $A_{11}=4,\; A_{12}=5,\; A_{21}=-3,\; A_{22}=0$.

$$
A^{-1}=\frac{1}{15}\begin{pmatrix}4&-3\\5&0\end{pmatrix}=\begin{pmatrix}\frac{4}{15}&-\frac{1}{5}\\[2pt]\frac{1}{3}&0\end{pmatrix}
$$

**Перевірка:** $A\cdot A^{-1}=\frac{1}{15}\begin{pmatrix}0\cdot4+3\cdot5&0\cdot(-3)+3\cdot0\\-5\cdot4+4\cdot5&(-5)(-3)+4\cdot0\end{pmatrix}=\frac{1}{15}\begin{pmatrix}15&0\\0&15\end{pmatrix}=E$ ✓

---

## 3) $A=\begin{pmatrix}1&2&2\\2&1&-2\\2&-2&1\end{pmatrix}$

$$
\det A=1\cdot(1-4)-2\cdot(2+4)+2\cdot(-4-2)=-3-12-12=-27\neq0
$$

Алгебраїчні доповнення:

$$
\begin{aligned}
A_{11}&=\begin{vmatrix}1&-2\\-2&1\end{vmatrix}=-3, &
A_{12}&=-\begin{vmatrix}2&-2\\2&1\end{vmatrix}=-6, &
A_{13}&=\begin{vmatrix}2&1\\2&-2\end{vmatrix}=-6,\\
A_{21}&=-\begin{vmatrix}2&2\\-2&1\end{vmatrix}=-6, &
A_{22}&=\begin{vmatrix}1&2\\2&1\end{vmatrix}=-3, &
A_{23}&=-\begin{vmatrix}1&2\\2&-2\end{vmatrix}=6,\\
A_{31}&=\begin{vmatrix}2&2\\1&-2\end{vmatrix}=-6, &
A_{32}&=-\begin{vmatrix}1&2\\2&-2\end{vmatrix}=6, &
A_{33}&=\begin{vmatrix}1&2\\2&1\end{vmatrix}=-3.
\end{aligned}
$$

$$
A^{-1}=-\frac{1}{27}\begin{pmatrix}-3&-6&-6\\-6&-3&6\\-6&6&-3\end{pmatrix}
=\frac{1}{9}\begin{pmatrix}1&2&2\\2&1&-2\\2&-2&1\end{pmatrix}
$$

**Перевірка:** $A\cdot A^{-1}=\frac{1}{9}A^2=\frac{1}{9}\begin{pmatrix}9&0&0\\0&9&0\\0&0&9\end{pmatrix}=E$ ✓
