---
layout: default
title: Глава 2
banner_title: "Глава 2.<br>Теория Формализма"
banner_color: "#061c17"
banner_border: "#030f0c"
nav_color: "#0f4538"
accent_color: "#186a56"
prev_url: /01-Theory-of-Structure.html
prev_title: "Глава 1. Теория Структуры"
prev_color: "#4a1442"
next_url: /03-Theory-of-X.html
next_title: "Глава 3. Теория X"
next_color: "#162f5c"
---

### **Раздел IX. Запрет**
{: .accent #prt-IX}

#### <span class="accent">— [Определение IX.1]</span>
{: .courier #def-IX-1}

Неполяризованный носитель элементарных актов задаётся как свободная неассоциативная термовая магма $\mathcal{M} := \mathsf{T}(\mathcal{M}\_{0} \cup \{e\})$ скобочных бинарных термов над конечным порождающим ядром атомов $\mathcal{M}\_{0}$ и выделенным символом разрыва $e \notin \mathcal{M}\_{0}$ (поглощающее поведение которого задаётся правилами редукции соответствующих систем переписывания) с единственной бинарной операцией столкновения $(\cdot): \mathcal{M} \times \mathcal{M} \to \mathcal{M}$, о которой не предполагается ни ассоциативности, ни коммутативности, ни наличия заранее заданных типов или таблиц истинности.

Полярность («оператор» и «аргумент») возникает исключительно из различения левой и правой позиций в упорядоченном некоммутативном произведении ($x \cdot y \neq y \cdot x$ при $x \neq y$).

Сложность терма $\tau \in \mathcal{M}$ измеряется числом входящих в него атомарных листьев $c: \mathcal{M} \to \mathbb{N}$ ($c(x) = 1$ для $x \in \mathcal{M}\_{0} \cup \{e\}$, $c(\tau\_{1} \cdot \tau\_{2}) = c(\tau\_{1}) + c(\tau\_{2})$); в силу конечности $\mathcal{M}\_{0}$ каждый подуровень $\{\tau \in \mathcal{M} \mid c(\tau) \le n\}$ конечен.

Пространство динамических исходов для систем редукции на $\mathcal{M}$ — четырёхэлементное множество $\Omega\_{\mathrm{dyn}} = \{\Omega\_{1}, \Omega\_{2}, \Omega\_{3}, \Omega\_{4}\}$, где режиму $\Omega\_{4}$ соответствует поглощающий узел разрыва $e \in \mathcal{M}$. Каждому столкновению сопоставляется наблюдаемый исход $\mathrm{obs}: \mathcal{M} \times \mathcal{M} \to \Omega\_{\mathrm{dyn}}$. В глобально конфлюэнтной сильно нормализуемой системе переписывания значение $\mathrm{obs}(\tau\_{1}, \tau\_{2})$, определяемое единственной нормальной формой терма $\tau\_{1} \cdot \tau\_{2}$, инвариантно относительно редукции его аргументов.

#### <span class="accent">— [Лемма IX.1]</span>
{: .courier #lem-IX-1}

Для любой детерминированной стратегии одношаговой редукции (задающей однозначный следующий шаг как функцию текущего состояния) последовательность $(\sigma\_{0}, \sigma\_{1}, \dots)$ в $\mathcal{M}$ реализует один из четырёх попарно несовместимых асимптотических режимов в $\Omega\_{\mathrm{dyn}}$ [\[Определение IX.1\]](#def-IX-1) (в глобально конфлюэнтной сильно нормализуемой системе траектория любого терма обрывается в единственной нормальной форме, реализуя исключительно режимы $\Omega\_{1}$ и $\Omega\_{4}$):

(а) $\Omega\_{1}$ (стабилизация): последовательность редукций конечна и завершается в валидной нормальной форме, отличной от поглощающего узла $e$;

(б) $\Omega\_{4}$ (сингулярность): последовательность редукций конечна и завершается в поглощающем узле разрыва $e$;

(в) $\Omega\_{2}$ (периодика): последовательность редукций бесконечна, но множество посещаемых ею состояний конечно (в силу детерминированной стратегии траектория замыкается в периодический цикл с ограниченной сложностью);

(г) $\Omega\_{3}$ (продуктивное разворачивание): последовательность редукций бесконечна и порождает бесконечное множество различимых состояний, что в силу конечности подуровней функции сложности $c: \mathcal{M} \to \mathbb{N}$ [\[Определение IX.1\]](#def-IX-1) равносильно неограниченному росту сложности $\limsup\_{n \to \infty} c(\sigma\_{n}) = +\infty$.

***<span class="accent">Доказательство</span>***.

(1) Если последовательность редукций $(\sigma\_{0}, \dots, \sigma\_{N})$ конечна, её терминальное состояние $\sigma\_{N}$ либо совпадает с поглощающим узлом разрыва $e$ (режим $\Omega\_{4}$), либо является нормальной формой, отличной от $e$ (режим $\Omega\_{1}$).

(2) Если последовательность $(\sigma\_{n})\_{n \ge 0}$ бесконечна, множество $S := \{\sigma\_{n} \mid n \ge 0\} \subseteq \mathcal{M}$ либо конечно — тогда по принципу Дирихле некоторое состояние повторяется дважды, а поскольку следующий шаг однозначно определяется текущим состоянием, эволюция замыкается в периодический цикл (режим $\Omega\_{2}$), — либо бесконечно.

(3) Во втором случае, поскольку при конечном алфавите $\mathcal{M}\_{0} \cup \{e\}$ для каждого $K \in \mathbb{N}$ множество $\{\tau \in \mathcal{M} \mid c(\tau) \le K\}$ конечно, бесконечное подмножество $S \subset \mathcal{M}$ не может содержаться ни в одном подуровне $\{c \le K\}$, откуда $\sup \{c(\tau) : \tau \in S\} = +\infty$ (режим $\Omega\_{3}$). Попарная несовместимость четырёх классов очевидна. $\square$

#### <span class="accent">— [Определение IX.2]</span>
{: .courier #def-IX-2}

Фильтром запретов называется собственное подмножество исходов $\mathcal{F} \subsetneq \Omega\_{\mathrm{dyn}}$ [\[Определение IX.1\]](#def-IX-1). Ужесточение критерия допустимости (сдвиг порога отсечения) формализуется как строгое включение фильтров $\mathcal{F}\_{1} \subset \mathcal{F}\_{2}$.

До-разрешающий режим $\mathfrak{J}$ задаётся парой $(\mathcal{M}, \mathcal{F} = \varnothing)$, в которой ни один динамический исход не исключён, а наблюдаемая оценка инвариантна относительно всех перестановок порождающего ядра $\mathcal{M}\_{0}$: $\mathrm{obs}(\varphi(x), \varphi(y)) = \mathrm{obs}(x, y)$ для любой биекции $\varphi \in S\_{\lvert\mathcal{M}\_{0}\rvert}$, продолженной на термы из $\mathcal{M}$ (что характеризует симметрию наблюдения, не требуя коммутативности самой операции столкновения).

#### <span class="accent">— [Определение IX.3]</span>
{: .courier #def-IX-3}

Глубина терма $\tau \in \mathcal{M}$ определяется рекурсивно: $\mathrm{depth}(x) := 0$ для $x \in \mathcal{M}\_{0} \cup \{e\}$ и $\mathrm{depth}(\tau\_{1} \cdot \tau\_{2}) := 1 + \max(\mathrm{depth}(\tau\_{1}), \mathrm{depth}(\tau\_{2}))$. Индекс $k \in \mathbb{N}\_{0}$ определяется не как шаг внешнего времени, а как радиус окрестности (максимальная глубина бинарного скобочного дерева), на которой проверяется локальная согласованность конфигурации:

(а) База ($k = 0$): $\mathcal{T}\_{0}(\mathcal{F}) := \{x \in \mathcal{M}\_{0} \mid \mathrm{obs}(x, x) \notin \mathcal{F}\}$ — множество самосогласованных атомов, чья элементарная самоколлизия $x \cdot x$ не выводит систему в запрещённый исход (выделенный символ разрыва $e \notin \mathcal{M}\_{0}$ в базу не входит);

(б) Индуктивный шаг ($k \mapsto k + 1$): $\mathcal{T}\_{k+1}(\mathcal{F})$ — кумулятивное множество всех бинарных терм-деревьев $\sigma$ глубины $\le k + 1$ над $\mathcal{T}\_{0}(\mathcal{F})$, таких что каждый составной подтерм $\tau\_{1} \cdot \tau\_{2}$ в $\sigma$ удовлетворяет $\mathrm{obs}(\tau\_{1}, \tau\_{2}) \notin \mathcal{F}$.

Пара хиральных проекций огрубления $D\_{k} = (D\_{k}^{L}, D\_{k}^{R})$, описывающая встраиваемость фрагментов радиуса $\le k$ в составные окрестности радиуса $\le k + 1$, задаётся на подмножестве $\mathcal{T}\_{k+1}(\mathcal{F}) \setminus \mathcal{T}\_{0}(\mathcal{F})$ отображениями $D\_{k}^{L}(\tau\_{1} \cdot \tau\_{2}) := \tau\_{1}$ и $D\_{k}^{R}(\tau\_{1} \cdot \tau\_{2}) := \tau\_{2}$ со значениями в $\mathcal{T}\_{k}(\mathcal{F})$.

Образ встраивания на горизонте $k$ есть $\mathrm{Im}(D\_{k}, \mathcal{F}) := D\_{k}^{L}(\mathcal{T}\_{k+1}(\mathcal{F}) \setminus \mathcal{T}\_{0}(\mathcal{F})) \cup D\_{k}^{R}(\mathcal{T}\_{k+1}(\mathcal{F}) \setminus \mathcal{T}\_{0}(\mathcal{F})) \subseteq \mathcal{T}\_{k}(\mathcal{F})$.

При ужесточении фильтра $\mathcal{F}\_{1} \subset \mathcal{F}\_{2}$ [\[Определение IX.2\]](#def-IX-2) действуют вложения сужения $R\_{k}: \mathcal{T}\_{k}(\mathcal{F}\_{2}) \hookrightarrow \mathcal{T}\_{k}(\mathcal{F}\_{1})$; обозначая через $\mathrm{Im}(D\_{k} \circ R\_{k+1}, \mathcal{F}\_{2}) := D\_{k}^{L}(R\_{k+1}(\mathcal{T}\_{k+1}(\mathcal{F}\_{2}) \setminus \mathcal{T}\_{0}(\mathcal{F}\_{2}))) \cup D\_{k}^{R}(R\_{k+1}(\mathcal{T}\_{k+1}(\mathcal{F}\_{2}) \setminus \mathcal{T}\_{0}(\mathcal{F}\_{2})))$ образ сужения на горизонт $k$, получаем включение $\mathrm{Im}(D\_{k} \circ R\_{k+1}, \mathcal{F}\_{2}) \subseteq R\_{k}(\mathcal{T}\_{k}(\mathcal{F}\_{2})) \cap \mathrm{Im}(D\_{k}, \mathcal{F}\_{1})$.

#### <span class="accent">— [Определение IX.4]</span>
{: .courier #def-IX-4}

Модулем новых нелокальных обструкций масштаба $k \ge 1$ называется множество пар локально согласованных срезов радиуса не выше $k$ (с максимальной глубиной ровно $k$):

$$
\Delta_{k}(\mathcal{F}_{1}, \mathcal{F}_{2}) := \{(\tau_{1}, \tau_{2}) \in \mathrm{Im}(D_{k} \circ R_{k+1}, \mathcal{F}_{2})^{2} \mid \max(\mathrm{depth}(\tau_{1}), \mathrm{depth}(\tau_{2})) = k,\ \mathrm{obs}(\tau_{1}, \tau_{2}) \in \mathcal{F}_{2} \setminus \mathcal{F}_{1}\}
$$

Каждый элемент $(\tau\_{1}, \tau\_{2}) \in \Delta\_{k}(\mathcal{F}\_{1}, \mathcal{F}\_{2})$ представляет собой пару патчей, достигающих горизонта $k$, которые по отдельности встраиваются в разрешённые окрестности радиуса $\le k + 1$ при фильтре $\mathcal{F}\_{2}$ и совместно склеиваются при $\mathcal{F}\_{1}$ ($\tau\_{1} \cdot \tau\_{2} \in \mathcal{T}\_{k+1}(\mathcal{F}\_{1})$), но не допускают совместного склеивания в единый терм при фильтре $\mathcal{F}\_{2}$ ($\tau\_{1} \cdot \tau\_{2} \notin \mathcal{T}\_{k+1}(\mathcal{F}\_{2})$, поскольку $\mathrm{obs}(\tau\_{1}, \tau\_{2}) \in \mathcal{F}\_{2} \setminus \mathcal{F}\_{1}$).

#### <span class="accent">— [Лемма IX.2]</span>
{: .courier #lem-IX-2}

Пусть $\mathcal{M} = \mathcal{T}(\mathcal{M}\_{0} \cup \{e\})$ — свободная термовая магма над конечным ядром $\mathcal{M}\_{0}$, снабжённая глобально конфлюэнтной системой редукции, в которой оценка $\mathrm{obs}$ согласована с редукцией [\[Определение IX.1\]](#def-IX-1) и результат любого столкновения атомов $x \cdot y$ ($x, y \in \mathcal{M}\_{0}$) редуцируется в один из исходных символов из $\mathcal{M}\_{0} \cup \{e\}$ до проверки на следующем уровне. Предположим, что $\Omega\_{4} \in \mathcal{F}\_{2}$, а база самосогласованных атомов $\mathcal{T}\_{0}(\mathcal{F}\_{2})$ не содержит запрещённых пар атомов ($\forall x, y \in \mathcal{T}\_{0}(\mathcal{F}\_{2}): \mathrm{obs}(x, y) \notin \mathcal{F}\_{2}$) и замкнута относительно нормализованного умножения ($x, y \in \mathcal{T}\_{0}(\mathcal{F}\_{2})$ и $x \cdot y \twoheadrightarrow z \in \mathcal{M}\_{0} \implies z \in \mathcal{T}\_{0}(\mathcal{F}\_{2})$). Тогда для любого фильтра $\mathcal{F}\_{1} \subset \mathcal{F}\_{2}$ модуль нелокальных обструкций тривиален на всех масштабах: $\Delta\_{k}(\mathcal{F}\_{1}, \mathcal{F}\_{2}) = \varnothing$ [\[Определение IX.4\]](#def-IX-4) для всех $k \ge 1$.

***<span class="accent">Доказательство</span>***.

(1) Индукцией по глубине терма покажем, что каждый терм $\tau \in \mathcal{T}\_{k}(\mathcal{F}\_{2})$ ($k \ge 0$) редуцируется в некоторый самосогласованный атом $z \in \mathcal{T}\_{0}(\mathcal{F}\_{2})$. База $k = 0$ очевидна. На шаге перехода для составного терма $\tau\_{1} \cdot \tau\_{2} \in \mathcal{T}\_{k+1}(\mathcal{F}\_{2})$ по предположению индукции $\tau\_{1} \twoheadrightarrow x \in \mathcal{T}\_{0}(\mathcal{F}\_{2})$ и $\tau\_{2} \twoheadrightarrow y \in \mathcal{T}\_{0}(\mathcal{F}\_{2})$. В силу конфлюэнтности и согласованности $\mathrm{obs}$ с редукцией имеем $\mathrm{obs}(\tau\_{1}, \tau\_{2}) = \mathrm{obs}(x, y) \notin \mathcal{F}\_{2}$, а поскольку $\Omega\_{4} \in \mathcal{F}\_{2}$, редукция $x \cdot y \twoheadrightarrow z$ не может завершаться в поглощающем узле $e$ и даёт атом $z \in \mathcal{M}\_{0}$, который по условию замкнутости базы принадлежит $\mathcal{T}\_{0}(\mathcal{F}\_{2})$.

(2) Следовательно, любые срезы $\tau\_{1}, \tau\_{2} \in \mathrm{Im}(D\_{k} \circ R\_{k+1}, \mathcal{F}\_{2}) \subseteq \mathcal{T}\_{k}(\mathcal{F}\_{2})$ удовлетворяют $\tau\_{1} \twoheadrightarrow x \in \mathcal{T}\_{0}(\mathcal{F}\_{2})$ и $\tau\_{2} \twoheadrightarrow y \in \mathcal{T}\_{0}(\mathcal{F}\_{2})$, откуда $\mathrm{obs}(\tau\_{1}, \tau\_{2}) = \mathrm{obs}(x, y) \notin \mathcal{F}\_{2}$. Таким образом, ни одна пара $(\tau\_{1}, \tau\_{2})$ не попадает в $\mathcal{F}\_{2} \setminus \mathcal{F}\_{1}$, и $\Delta\_{k}(\mathcal{F}\_{1}, \mathcal{F}\_{2}) = \varnothing$ для всех $k \ge 1$. $\square$

#### <span class="accent">— [Определение IX.5]</span>
{: .courier #def-IX-5}

Рассмотрим итеративную систему переписывания $\mathcal{R}$ с трёхатомным ядром $\mathcal{M}\_{0} = \{a, b, c\}$ и непересекающимися атомарными носителями базовой обструкции на свободном носителе $\mathcal{M} := \mathcal{T}(\{a, b, c, e\})$ с выделенным символом разрыва $e$ (исход $\Omega\_{4}$), заданную тремя правилами одношаговой редукции: $\mathrm{(R1)}\ (a \cdot b) \cdot c \to e$; $\mathrm{(R2)}\ (a \cdot \tau\_{1}) \cdot (a \cdot \tau\_{2}) \to a \cdot (\tau\_{1} \cdot \tau\_{2})$; $\mathrm{(Abs)}\ e \cdot x \to e,\ x \cdot e \to e$.

Оператор левой упаковки определяется как $\Psi: \mathcal{M} \to \mathcal{M}$, $\Psi(x) := a \cdot x$, а его $m$-я итерация задаётся рекурсивно: $\Psi^{0}(x) := x$, $\Psi^{m+1}(x) := a \cdot \Psi^{m}(x)$.

#### <span class="accent">— [Замечание IX.1]</span>
{: .courier #rem-IX-1}

Трёхатомное ядро $\mathcal{M}\_{0} = \{a, b, c\}$ реализует прямой одношаговый запрет композиции двух фрагментов с непересекающимися атомарными носителями: сложного фрагмента $a \cdot b$ над $\{a, b\}$ и внешнего терминатора $c \notin \{a, b\}$.

Абсолютная минимальность по числу атомов для самого механизма воспроизводства обструкций не утверждается: на двухатомном ядре $\{a, b\}$ с символом разрыва $e$ правила $\mathrm{(R2)}$ и $\mathrm{(Abs)}$ совместно с правилом $\mathrm{(R1^{\prime})}: a \cdot (b \cdot b) \to e$ (диагональная самоколлизия $U\_{m} = V\_{m} = \Psi^{m}(a \cdot b)$ с промежуточным шагом упаковки) или с правилом $\mathrm{(R1^{\prime\prime})}: (a \cdot b) \cdot b \to e$ (одношаговая коллизия фрагментов $U\_{m} = \Psi^{m}(a \cdot b)$ и $V\_{m} = \Psi^{m}(b)$, разделяющих общий атом $b$) также порождают бесконечную башню нелокальных обструкций $\Delta\_{1+m}(\varnothing, \{\Omega\_{4}\}) \neq \varnothing$ для всех $m \ge 0$.

#### <span class="accent">— [Теорема IX.1]</span>
{: .courier #thm-IX-1}

Система правил $\mathcal{R} = \{\mathrm{(R1)}, \mathrm{(R2)}, \mathrm{(Abs)}\}$ [\[Определение IX.5\]](#def-IX-5) является сильно нормализуемой и глобально конфлюэнтной.

***<span class="accent">Доказательство</span>***.

(1) Каждое применение $\mathrm{(R1)}$, $\mathrm{(R2)}$ или $\mathrm{(Abs)}$ строго уменьшает функцию сложности $c(\tau)$ (число атомарных листьев терма из $\{a, b, c, e\}$) минимум на $1$: для $\mathrm{(R1)}$ имеем $3 \to 1$; для $\mathrm{(R2)}$ — $c(\tau\_{1}) + c(\tau\_{2}) + 2 \to c(\tau\_{1}) + c(\tau\_{2}) + 1$; для $\mathrm{(Abs)}$ — $c(x) + 1 \to 1$.

Это гарантирует обрыв любой последовательности редукций терма $\tau$ не более чем за $c(\tau)$ шагов.

(2) Проверим локальную конфлюэнтность по критическим парам: перекрытия редексов $\mathrm{(R1)}$ и $\mathrm{(R2)}$ на одном корне отсутствуют, поскольку их левые части имеют несовместимые скобочные формы ($(a \cdot b) \cdot c$ и $(a \cdot \tau\_{1}) \cdot (a \cdot \tau\_{2})$); вложенные редексы $\mathrm{(R1)}$ или $\mathrm{(Abs)}$ внутри подстановок $\tau\_{1}, \tau\_{2}$ правила $\mathrm{(R2)}$ разрешаются поглощением (обе ветви приводятся к $e$).

Вложенные применения $\mathrm{(R2)}$ внутри переменных схемы $\mathrm{(R2)}$ согласованы с подстановкой, а редексы в непересекающихся позициях коммутируют (применение $\mathrm{(R2)}$ может создавать новые редексы $\mathrm{(R1)}$ внутри $\tau\_{1} \cdot \tau\_{2}$, однако это не образует конкурирующей ветви, поскольку до шага $\mathrm{(R2)}$ такой редекс не существовал).

(3) По лемме Ньюмана каждый терм имеет единственную нормальную форму. $\square$

После установления сильной нормализации и конфлюэнтности [\[Теорема IX.1\]](#thm-IX-1) наблюдаемая функция $\mathrm{obs}: \mathcal{M} \times \mathcal{M} \to \{\Omega\_{1}, \Omega\_{4}\} \subset \Omega\_{\mathrm{dyn}}$ сопоставляет паре $(\tau\_{1}, \tau\_{2})$ режим единственной нормальной формы терма $\tau\_{1} \cdot \tau\_{2}$ в системе $\mathcal{R}$ ($\Omega\_{4}$ при редукции к $e$ и $\Omega\_{1}$ при стабилизации в нормальной форме, отличной от $e$).

#### <span class="accent">— [Лемма IX.3]</span>
{: .courier #lem-IX-3}

Пусть $\mathcal{M} = \mathcal{T}(\mathcal{M}\_{0} \cup \{e\})$ — свободная термовая система переписывания с поглощающим по правилам редукции элементом $e$, $\Psi: \mathcal{M} \to \mathcal{M}$ — оператор упаковки, строго увеличивающий глубину на единицу ($\mathrm{depth}(\Psi(t)) = \mathrm{depth}(t) + 1$), а $p, q \in \mathcal{M}$ — базовые термы с $k\_{0} := \max(\mathrm{depth}(p), \mathrm{depth}(q)) \ge 1$.

Предположим, что при переходе фильтров $\mathcal{F}\_{1} \subset \mathcal{F}\_{2}$ с $\Omega\_{4} \in \mathcal{F}\_{2} \setminus \mathcal{F}\_{1}$ выполнены четыре условия:

(а) Устойчивая совместимость упаковки с произведением: $\Psi^{m}(x) \cdot \Psi^{m}(y) \twoheadrightarrow \Psi^{m}(x \cdot y)$ для всех $x, y \in \mathcal{M}$ и $m \ge 0$.

(б) Сохранение поглощающего исхода: $\Psi(e) \twoheadrightarrow e$.

(в) Базовая коллизия: $p \cdot q \twoheadrightarrow e$.

(г) Индивидуальная встраиваемость: для каждого $m \ge 0$ на горизонте $k\_{m} := k\_{0} + m$ выполнено:

$$
\Psi^{m}(p) \in D_{k_{m}}^{L}\big(R_{k_{m}+1}(\mathcal{T}_{k_{m}+1}(\mathcal{F}_{2}) \setminus \mathcal{T}_{0}(\mathcal{F}_{2}))\big)
$$

$$
\Psi^{m}(q) \in D_{k_{m}}^{R}\big(R_{k_{m}+1}(\mathcal{T}_{k_{m}+1}(\mathcal{F}_{2}) \setminus \mathcal{T}_{0}(\mathcal{F}_{2}))\big)
$$

Тогда $(\Psi^{m}(p), \Psi^{m}(q)) \in \Delta\_{k\_{m}}(\mathcal{F}\_{1}, \mathcal{F}\_{2}) \neq \varnothing$ для всех $m \ge 0$.

***<span class="accent">Доказательство</span>***.

По условиям (а)—(в) и индукции по $m \ge 0$ получаем $\Psi^{m}(p) \cdot \Psi^{m}(q) \twoheadrightarrow \Psi^{m}(p \cdot q) \twoheadrightarrow \Psi^{m}(e) \twoheadrightarrow e$, откуда $\mathrm{obs}(\Psi^{m}(p), \Psi^{m}(q)) = \Omega\_{4} \in \mathcal{F}\_{2} \setminus \mathcal{F}\_{1}$. При этом $\max(\mathrm{depth}(\Psi^{m}(p)), \mathrm{depth}(\Psi^{m}(q))) = k\_{0} + m = k\_{m} \ge 1$, а условие (г) помещает оба терма в соответствующие образы проекций огрубления на горизонте $k\_{m}$, следовательно $(\Psi^{m}(p), \Psi^{m}(q)) \in \Delta\_{k\_{m}}(\mathcal{F}\_{1}, \mathcal{F}\_{2})$. $\square$

#### <span class="accent">— [Следствие IX.1]</span>
{: .courier #cor-IX-1}

В системе $\mathcal{R}$ [\[Определение IX.5\]](#def-IX-5) при $\mathcal{F}\_{1} = \varnothing$ и $\mathcal{F}\_{2} = \{\Omega\_{4}\}$ модуль новых нелокальных обструкций [\[Определение IX.4\]](#def-IX-4) образует самоподобную башню и непуст на каждом масштабе: $\Delta\_{1+m}(\varnothing, \{\Omega\_{4}\}) \neq \varnothing$ для всех $m \ge 0$.

***<span class="accent">Доказательство</span>***.

Положим $p := a \cdot b$ и $q := c$ ($k\_{0} = \max(1, 0) = 1$), так что $U\_{m} := \Psi^{m}(a \cdot b)$ имеет глубину $1 + m$, $V\_{m} := \Psi^{m}(c)$ имеет глубину $m$, а $k\_{m} = 1 + m$. Условия (а)—(в) [\[Лемма IX.3\]](#lem-IX-3) выполнены в силу $\mathrm{(R2)}$, $\mathrm{(Abs)}$ и $\mathrm{(R1)}$.

Далее, ни один внутренний подтерм в цепочках $U\_{m}$ и $V\_{m}$ не сопоставляется с левыми частями $\mathrm{(R1)}$, $\mathrm{(R2)}$ или $\mathrm{(Abs)}$, а составные произведения $U\_{m} \cdot a$ (глубины $2 + m \le k\_{m} + 1$) и $a \cdot V\_{m}$ (глубины $1 + m \le k\_{m} + 1$) также нередуцируемы в корне и по всем внутренним подтермам (в $U\_{m} \cdot a$ правый аргумент является атомом $a$, в $a \cdot V\_{m}$ левый аргумент — атом $a$, поэтому корневые правила $\mathrm{(R1)}$ и $\mathrm{(R2)}$ неприменимы). Отсюда $U\_{m} = D\_{1+m}^{L}(U\_{m} \cdot a)$ и $V\_{m} = D\_{1+m}^{R}(a \cdot V\_{m})$ удовлетворяют условию (г) [\[Лемма IX.3\]](#lem-IX-3), что даёт $(U\_{m}, V\_{m}) \in \Delta\_{1+m}(\varnothing, \{\Omega\_{4}\})$ для всех $m \ge 0$. $\square$

#### <span class="accent">— [Определение IX.6]</span>
{: .courier #def-IX-6}

Предикат вхождения генератора $a$ в терм $\mathrm{has}\_{a}(\tau)$ определяется рекурсивно: $\mathrm{has}\_{a}(a)$ истинно, $\mathrm{has}\_{a}(x)$ ложно для $x \in \{b, c, e\}$, и $\mathrm{has}\_{a}(\tau\_{1} \cdot \tau\_{2}) := \mathrm{has}\_{a}(\tau\_{1}) \lor \mathrm{has}\_{a}(\tau\_{2})$.

Сам по себе фильтрационный сдвиг $\mathcal{F}\_{2} = \{\Omega\_{4}\} \mapsto \mathcal{F}\_{3} = \{\Omega\_{4}, \Omega\_{3}\}$ не изменяет допустимые множества $\mathcal{T}\_{k}$ и модули $\Delta\_{k}$ для системы $\mathcal{R}$, поскольку в силу определения наблюдения в системе $\mathcal{R}$ [\[Определение IX.5\]](#def-IX-5) значение $\Omega\_{3}$ в ней не достигается.

Для барьерной редукционной реализации запрета потенциала продуктивного самовложения вводится расширенная система переписывания $\mathcal{R}\_{3}^{\ast} := \mathcal{R} \cup \{\mathrm{(R3^{\ast})}\}$, где правило $\mathrm{(R3^{\ast})}$ имеет вид $a \cdot \tau \to e$ для любого терма $\tau$ с $\mathrm{has}\_{a}(\tau)$, а индуцированная наблюдаемая функция $\mathrm{obs}\_{\mathcal{R}\_{3}^{\ast}}: \mathcal{M} \times \mathcal{M} \to \{\Omega\_{1}, \Omega\_{4}\}$ вычисляется по нормальной форме в системе $\mathcal{R}\_{3}^{\ast}$.

#### <span class="accent">— [Теорема IX.2]</span>
{: .courier #thm-IX-2}

Для барьерной системы $\mathcal{R}\_{3}^{\ast} = \{\mathrm{(R1)}, \mathrm{(R2)}, \mathrm{(R3^{\ast})}, \mathrm{(Abs)}\}$ [\[Определение IX.6\]](#def-IX-6) при фильтре $\mathcal{F}\_{3} = \{\Omega\_{4}, \Omega\_{3}\}$ выполняются два утверждения:

(а) Система $\mathcal{R}\_{3}^{\ast}$ сильно нормализуема и глобально конфлюэнтна.

(б) Башня нелокальных обструкций схлопывается на всех масштабах: $\Delta\_{k}(\varnothing, \mathcal{F}\_{3}) = \varnothing$ для всех $k \ge 1$.

***<span class="accent">Доказательство</span>***.

(1) Правило $\mathrm{(R3^{\ast})}$ строго уменьшает число атомарных листьев в терме, сохраняя сильную нормализацию. Проверим критические пары с участием $\mathrm{(R3^{\ast})}$: корневых перекрытий $\mathrm{(R3^{\ast})}$ с $\mathrm{(R1)}$ или $\mathrm{(R2)}$ нет (в левой части $\mathrm{(R3^{\ast})}$ левый непосредственный потомок корня есть атом $a$, тогда как в $\mathrm{(R1)}$ и $\mathrm{(R2)}$ он имеет вид $a \cdot b$ и $a \cdot \tau\_{1}$); перекрытие $\mathrm{(R3^{\ast})}$ с множителем $a \cdot \tau\_{i}$ в левой части $(a \cdot \tau\_{1}) \cdot (a \cdot \tau\_{2})$ правила $\mathrm{(R2)}$ при $\mathrm{has}\_{a}(\tau\_{1}) \lor \mathrm{has}\_{a}(\tau\_{2})$ сводит обе ветви к $e$ (через $\mathrm{(Abs)}$ либо через $a \cdot (\tau\_{1} \cdot \tau\_{2}) \xrightarrow{\mathrm{(R3^{\ast})}} e$), а при $\neg\mathrm{has}\_{a}(\tau\_{1}) \land \neg\mathrm{has}\_{a}(\tau\_{2})$ правило $\mathrm{(R3^{\ast})}$ неприменимо ни до, ни после $\mathrm{(R2)}$.

При вложенных редукциях внутри аргумента $\tau$ правила $\mathrm{(R3^{\ast})}$ применение $\mathrm{(R2)}$ сохраняет условие $\mathrm{has}\_{a}(\tau)$ (за счёт внешнего множителя $a$ в правой части $\mathrm{(R2)}$), тогда как применение $\mathrm{(R1)}$, $\mathrm{(Abs)}$ или $\mathrm{(R3^{\ast})}$ может уничтожить наличие атома $a$, но приводит соответствующий подтерм к $e$, после чего весь внешний терм $a \cdot \tau$ поглощается ($a \cdot e \to e$). По лемме Ньюмана $\mathcal{R}\_{3}^{\ast}$ глобально конфлюэнтна.

(2) В системе $\mathcal{R}\_{3}^{\ast}$ имеем $\mathrm{has}\_{a}(a) =$ истина, откуда $a \cdot a \xrightarrow{\mathrm{(R3^{\ast})}} e$ и $\mathrm{obs}\_{\mathcal{R}\_{3}^{\ast}}(a, a) = \Omega\_{4} \in \mathcal{F}\_{3}$, то есть $a \notin \mathcal{T}\_{0}(\mathcal{F}\_{3})$ [\[Определение IX.3\]](#def-IX-3). Поскольку каждый лист любого терма из $\mathcal{T}\_{k}(\mathcal{F}\_{3})$ принадлежит $\mathcal{T}\_{0}(\mathcal{F}\_{3})$, ни один терм из $\mathcal{T}\_{k}(\mathcal{F}\_{3})$ не содержит атом $a$. Над оставшимся алфавитом $\{b, c\}$ ни одно правило из $\mathcal{R}\_{3}^{\ast}$ не применимо, поэтому $\mathrm{obs}\_{\mathcal{R}\_{3}^{\ast}}(\tau\_{1}, \tau\_{2}) = \Omega\_{1} \notin \mathcal{F}\_{3}$ для всех $\tau\_{1}, \tau\_{2} \in \mathcal{T}\_{k}(\mathcal{F}\_{3})$, откуда $\Delta\_{k}(\varnothing, \mathcal{F}\_{3}) = \varnothing$ для всех $k \ge 1$. $\square$

#### <span class="accent">— [Замечание IX.2]</span>
{: .courier #rem-IX-2}

[\[Следствие IX.1\]](#cor-IX-1) и [\[Теорема IX.2\]](#thm-IX-2) при сопоставлении выявляют различие двух структурных режимов запрета:

(а) Запрет композиции (система $\mathcal{R}$ при $\mathcal{F}\_{2} = \{\Omega\_{4}\}$) оставляет оба фрагмента $U\_{m}, V\_{m}$ и носитель упаковки $a$ индивидуально допустимыми, но запрещает их совместное соединение, благодаря чему нелокальная обструкция воспроизводится на всех масштабах $\Delta\_{1+m} \neq \varnothing$.

(б) Запрет носителя (барьерная система $\mathcal{R}\_{3}^{\ast}$) исключает сам генератор упаковки $a$ из базового допустимого слоя $\mathcal{T}\_{0}(\mathcal{F}\_{3})$, обрушивая канал воспроизводства рассматриваемой башни.

#### <span class="accent">— [Следствие IX.2]</span>
{: .courier #cor-IX-2}

(а) В системе $\mathcal{R}$ [\[Определение IX.5\]](#def-IX-5) правило $\mathrm{(R2)}$ выделяет генератор упаковки $a$, оставляя нетривиальной лишь перестановку $b \leftrightarrow c$ (группу $\mathbb{Z}\_{2}$), а добавление правила $\mathrm{(R1)}: (a \cdot b) \cdot c \to e$ снимает эту остаточную симметрию до тривиальной группы $\{\mathrm{id}\}$ и порождает хиральность: левая группировка $(a \cdot b) \cdot c \to e$ запрещена, тогда как правая $a \cdot (b \cdot c)$ стабилизируется в $\Omega\_{1}$.

(б) Инволюция обращения порядка аргументов $\mathrm{rev}(x \cdot y) := y \cdot x$ задаёт изоморфизм между системой $\mathcal{R}$ и полностью дуализированной системой $\mathcal{R}^{\mathrm{op}} = \{\mathrm{rev}\mathrm{(R1)}, \mathrm{rev}\mathrm{(R2)}, \mathrm{rev}\mathrm{(Abs)}\}$ с правилами $\mathrm{rev}\mathrm{(R1)}: c \cdot (b \cdot a) \to e$, $\mathrm{rev}\mathrm{(R2)}: (\tau\_{1} \cdot a) \cdot (\tau\_{2} \cdot a) \to (\tau\_{1} \cdot \tau\_{2}) \cdot a$ и $\mathrm{rev}\mathrm{(Abs)}$, переставляя левую и правую проекции огрубления $D\_{k}^{L} \leftrightarrow D\_{k}^{R}$ [\[Определение IX.3\]](#def-IX-3).

***<span class="accent">Доказательство</span>***.

(1) Единственная нетождественная перестановка ядра $\{a, b, c\}$, сохраняющая правило $\mathrm{(R2)}$, есть транспозиция $(b\ c)$; в правиле $\mathrm{(R1)}$ атомы $b$ и $c$ занимают различные скобочные позиции, поэтому $(b\ c)$ не сохраняет $\mathrm{(R1)}$, оставляя стабилизатор $\{\mathrm{id}\}$; при этом $a \cdot (b \cdot c)$ не сопоставляется ни с одним правилом $\mathcal{R}$ и стабилизируется в $\Omega\_{1}$.

(2) Применение инволюции $\mathrm{rev}$ переводит левые и правые части всех правил $\mathcal{R}$ в соответствующие правила $\mathcal{R}^{\mathrm{op}}$, а для любого составного терма $\tau\_{1} \cdot \tau\_{2}$ выполняется $D\_{k}^{L}(\mathrm{rev}(\tau\_{1} \cdot \tau\_{2})) = D\_{k}^{L}(\tau\_{2} \cdot \tau\_{1}) = \tau\_{2} = D\_{k}^{R}(\tau\_{1} \cdot \tau\_{2})$. $\square$

#### <span class="accent">— [Определение IX.7]</span>
{: .courier #def-IX-7}

Для радиуса $k$, при котором $\mathcal{T}\_{k}(\mathcal{F}) \neq \varnothing$ [\[Определение IX.3\]](#def-IX-3), хиральные модальности вынужденности определяются относительно всех разрешённых конфигураций радиуса не выше $k$ как:

$$
\Box_{k}^{L}(\mathcal{F}) := \{p \in \mathcal{T}_{k}(\mathcal{F}) \mid \forall\sigma \in \mathcal{T}_{k}(\mathcal{F}),\ \mathrm{obs}(p, \sigma) \notin \mathcal{F}\}
$$

$$
\Box_{k}^{R}(\mathcal{F}) := \{p \in \mathcal{T}_{k}(\mathcal{F}) \mid \forall\sigma \in \mathcal{T}_{k}(\mathcal{F}),\ \mathrm{obs}(\sigma, p) \notin \mathcal{F}\}
$$

Конфигурации из $\mathcal{T}\_{k}(\mathcal{F})$, теряющие универсальную совместимость хотя бы с одной стороны, образуют открытый зазор $G\_{k}(\mathcal{F}) := \mathcal{T}\_{k}(\mathcal{F}) \setminus (\Box\_{k}^{L}(\mathcal{F}) \cap \Box\_{k}^{R}(\mathcal{F}))$; конфигурации глубины не выше $k$, не принадлежащие $\mathcal{T}\_{k}(\mathcal{F})$, составляют зону запрета $\bot\_{k}(\mathcal{F}) := \{\tau \in \mathcal{M} \mid \mathrm{depth}(\tau) \le k\} \setminus \mathcal{T}\_{k}(\mathcal{F})$.

#### <span class="accent">— [Замечание IX.3]</span>
{: .courier #rem-IX-3}

При увеличении радиуса $k \mapsto k + 1$ зона запрета $\bot\_{k}(\mathcal{F})$ [\[Определение IX.7\]](#def-IX-7) монотонно не убывает ($\bot\_{k}(\mathcal{F}) \subseteq \bot\_{k+1}(\mathcal{F})$), тогда как модальность вынужденности $\Box\_{k}$ антимонотонна по масштабу ($\Box\_{k+1}^{L/R}(\mathcal{F}) \subseteq \Box\_{k}^{L/R}(\mathcal{F})$):

(а) В системе $\mathcal{R}$ при $\mathcal{F}\_{2} = \{\Omega\_{4}\}$ на горизонте $k = 0$ имеем $\Box\_{0}^{L} = \Box\_{0}^{R} = \{a, b, c\}$; при расширении до $k = 1$ (появлении пары $a \cdot b \in \mathcal{T}\_{1}$) элемент $c$ выбывает из $\Box\_{1}^{R}$ в открытый зазор ($c \in \Box\_{0}^{R}$, но $c \notin \Box\_{1}^{R}$), а комплекс $a \cdot b \in \mathcal{T}\_{1}$ не входит в $\Box\_{1}^{L}$.

На $k = 2$ комплекс $a \cdot (a \cdot b) \in \mathcal{T}\_{2}$ демонстрирует расщепление хиральных модальностей: $a \cdot (a \cdot b) \notin \Box\_{2}^{L}$ (из-за столкновения с $a \cdot c \in \mathcal{T}\_{2}$ по правилу $\mathrm{(R2)}$), но $a \cdot (a \cdot b) \in \Box\_{k}^{R}(\mathcal{F}\_{2})$ для всех $k \ge 1$ (до первого применения $\mathrm{(R1)}$ редукции идут только по $\mathrm{(R2)}$; любой подтерм, пересекающий исходную границу между $\sigma \in \mathcal{T}\_{k}(\mathcal{F}\_{2})$ и $p = a \cdot (a \cdot b)$, сохраняет в качестве своего самого правого листа исходный лист $b \neq c$ из $p$, пока не применено $\mathrm{(R1)}$, а возникновение $\mathrm{(R1)}$ целиком внутри части, происходящей из $\sigma$, противоречило бы допустимости $\sigma \in \mathcal{T}\_{k}(\mathcal{F}\_{2})$), а генератор $a$ остаётся двусторонним инвариантом на всех уровнях: $a \in \Box\_{k}^{L}(\mathcal{F}\_{2}) \cap \Box\_{k}^{R}(\mathcal{F}\_{2})$ для любого $k \ge 0$.

(б) В барьерной системе $\mathcal{R}\_{3}^{\ast}$ при $\mathcal{F}\_{3} = \{\Omega\_{4}, \Omega\_{3}\}$ элемент $a$ выбывает из базы допустимых атомов ($a \in \bot\_{0}(\mathcal{F}\_{3})$), все термы с вхождением $a$ переходят в зону запрета, а эволюция решётки модальностей стабилизируется уже на горизонте $k = 0$.

#### <span class="accent">— [Определение IX.8]</span>
{: .courier #def-IX-8}

На пространстве подмножеств $X, Y \subseteq \mathcal{M}$ с подвижным дуализирующим ядром $\mathcal{D}\_{\mathcal{F}} := \{(x, y) \in \mathcal{M} \times \mathcal{M} \mid \mathrm{obs}(x, y) \notin \mathcal{F}\}$ левый и правый полярные операторы Галуа определяются как:

$$
X^{\triangleright} := \{y \in \mathcal{M} \mid \forall x \in X,\ (x, y) \in \mathcal{D}_{\mathcal{F}}\}
$$

$$
Y^{\triangleleft} := \{x \in \mathcal{M} \mid \forall y \in Y,\ (x, y) \in \mathcal{D}_{\mathcal{F}}\}
$$

Они задают идемпотентный оператор полярного замыкания $c\_{\mathcal{F}}(X) := (X^{\triangleright})^{\triangleleft}$ и полную решётку полярно замкнутых классов совместимости $\mathfrak{C}\_{\mathcal{F}} := \{X \subseteq \mathcal{M} \mid c\_{\mathcal{F}}(X) = X\}$.

#### <span class="accent">— [Лемма IX.4]</span>
{: .courier #lem-IX-4}

Для полярных операторов Галуа [\[Определение IX.8\]](#def-IX-8) справедливы следующие свойства:

(а) Нетривиальность замыкания: оператор $c\_{\mathcal{F}}(X) = (X^{\triangleright})^{\triangleleft}$ является идемпотентным оператором замыкания на $\mathcal{P}(\mathcal{M})$, но не тождественным ($c\_{\mathcal{F}}(X) \supsetneq X$ в общем случае).

(б) Подвижная дуализация: сдвиг фильтра запретов $\mathcal{F}\_{1} \subset \mathcal{F}\_{2}$ [\[Определение IX.2\]](#def-IX-2) при фиксированной наблюдаемой оценке $\mathrm{obs}$ индуцирует сужение дуализирующего ядра $\mathcal{D}\_{\mathcal{F}\_{2}} \subseteq \mathcal{D}\_{\mathcal{F}\_{1}}$ и антимонотонное сужение полярных образов на фиксированных подмножествах ($X\_{\mathcal{F}\_{2}}^{\triangleright} \subseteq X\_{\mathcal{F}\_{1}}^{\triangleright}$ и $Y\_{\mathcal{F}\_{2}}^{\triangleleft} \subseteq Y\_{\mathcal{F}\_{1}}^{\triangleleft}$), перестраивая решётку устойчивых классов совместимости $\mathcal{C}\_{\mathcal{F}}$.

***<span class="accent">Доказательство</span>***.

(1) Свойства экстенсивности ($X \subseteq c\_{\mathcal{F}}(X)$), монотонности и идемпотентности ($c\_{\mathcal{F}}(c\_{\mathcal{F}}(X)) = c\_{\mathcal{F}}(X)$) стандартны для любого полярного соответствия $\mathcal{D}\_{\mathcal{F}} \subseteq \mathcal{M} \times \mathcal{M}$. Для проверки строгой нетривиальности ($c\_{\mathcal{F}}(X) \supsetneq X$) положим $X := \{a \cdot b\}$ (как в системе $\mathcal{R}$ при $\mathcal{F}\_{2} = \{\Omega\_{4}\}$, так и в системе $\mathcal{R}\_{3}^{\ast}$ при $\mathcal{F}\_{3} = \{\Omega\_{4}, \Omega\_{3}\}$). Элемент $b \cdot b$ не принадлежит $X$. Рассмотрим произвольный терм $\tau \in X^{\triangleright}$; по определению $X^{\triangleright}$ произведение $(a \cdot b) \cdot \tau$ не редуцируется в $e$, откуда в силу правила поглощения $\mathrm{(Abs)}$ сам терм $\tau$ не редуцируется в $e$.

(2) При этом в произведении $(b \cdot b) \cdot \tau$ левый множитель равен нередуцируемому терму $b \cdot b$ (не начинающемуся ни с $a$, ни с $e$), поэтому ни одно корневое правило из $\mathcal{R}$ или $\mathcal{R}\_{3}^{\ast}$ к $(b \cdot b) \cdot \tau$ неприменимо ни при какой редукции $\tau$; следовательно, $(b \cdot b) \cdot \tau \twoheadrightarrow e$ равносильно $\tau \twoheadrightarrow e$, что невозможно. Значит $(b \cdot b, \tau) \in \mathcal{D}\_{\mathcal{F}}$ для всех $\tau \in X^{\triangleright}$, то есть $b \cdot b \in (X^{\triangleright})^{\triangleleft} \setminus X$ и $c\_{\mathcal{F}}(X) \supsetneq X$.

(3) Из строгого включения фильтров $\mathcal{F}\_{1} \subset \mathcal{F}\_{2}$ при фиксированной функции $\mathrm{obs}$ непосредственно следует $\mathcal{D}\_{\mathcal{F}\_{2}} = \{(x, y) \mid \mathrm{obs}(x, y) \notin \mathcal{F}\_{2}\} \subseteq \{(x, y) \mid \mathrm{obs}(x, y) \notin \mathcal{F}\_{1}\} = \mathcal{D}\_{\mathcal{F}\_{1}}$. Поскольку для фиксированного $X \subseteq \mathcal{M}$ условие $\forall x \in X: (x, y) \in \mathcal{D}\_{\mathcal{F}\_{2}}$ сильнее условия $\forall x \in X: (x, y) \in \mathcal{D}\_{\mathcal{F}\_{1}}$, получаем $X\_{\mathcal{F}\_{2}}^{\triangleright} \subseteq X\_{\mathcal{F}\_{1}}^{\triangleright}$ (и аналогично $Y\_{\mathcal{F}\_{2}}^{\triangleleft} \subseteq Y\_{\mathcal{F}\_{1}}^{\triangleleft}$), что переопределяет полярное замыкание $c\_{\mathcal{F}}$ и полную решётку устойчивых классов совместимости $\mathcal{C}\_{\mathcal{F}}$. $\square$

---

### **Раздел X. Когерентность**
{: .accent #prt-X}

#### <span class="accent">— [Определение X.1]</span>
{: .courier #def-X-1}

Пусть зафиксирован фильтр запретов $\mathcal{F} \subsetneq \Omega\_{\mathrm{dyn}}$ [\[Определение IX.2\]](#def-IX-2) и соответствующее дуализирующее ядро допустимых столкновений $\mathcal{D}\_{\mathcal{F}} := \{(x, y) \in \mathcal{M} \times \mathcal{M} \mid \mathrm{obs}(x, y) \notin \mathcal{F}\}$ [\[Определение IX.8\]](#def-IX-8). Обозначим через $\mathcal{D}\_{\mathcal{F}}^{(k)} := \mathcal{D}\_{\mathcal{F}} \cap (\mathcal{T}\_{k}(\mathcal{F}) \times \mathcal{T}\_{k}(\mathcal{F}))$ ограничение дуализирующего ядра на кумулятивный слой радиуса $k$ [\[Определение IX.3\]](#def-IX-3).

Для произвольного подмножества пар $E \subseteq \mathcal{D}\_{\mathcal{F}}^{(k)}$ определим множество концов рёбер $\mathrm{End}(E) := \{\tau\_{1} \mid (\tau\_{1}, \tau\_{2}) \in E\} \cup \{\tau\_{2} \mid (\tau\_{1}, \tau\_{2}) \in E\} \subseteq \mathcal{T}\_{k}(\mathcal{F})$ и множество порождённых склеек $\mathrm{Glue}(E) := \{\tau\_{1} \cdot \tau\_{2} \mid (\tau\_{1}, \tau\_{2}) \in E\} \subseteq \mathcal{T}\_{k+1}(\mathcal{F})$.

Конечной системой когерентных срезов (когерентных клик) до горизонта $k \ge 0$ называется последовательность $\vec{D}\_{k}^{\ast} = (D\_{0}^{\ast}, D\_{1}^{\ast}, \dots, D\_{k}^{\ast})$, где $D\_{j}^{\ast} \subseteq \mathcal{D}\_{\mathcal{F}}^{(j)}$ для всех $0 \le j \le k$, удовлетворяющая двум условиям:

(а) Согласованность сужения: для каждого $0 \le j < k$ выполняется $D\_{j}^{\ast} = D\_{j+1}^{\ast} \cap (\mathcal{T}\_{j}(\mathcal{F}) \times \mathcal{T}\_{j}(\mathcal{F}))$.

(б) Локальная когерентность (условие когерентной клики): для каждого $0 \le j \le k$ определим активный носитель уровня $j$ как $V\_{j}(\vec{D}\_{k}^{\ast}) := \mathrm{End}(D\_{j}^{\ast}) \cup \mathrm{Glue}(D\_{j-1}^{\ast})$, полагая при $j = 0$ множество $\mathrm{Glue}(D\_{-1}^{\ast}) := \varnothing$. Поскольку $D\_{j}^{\ast} \subseteq \mathcal{T}\_{j}(\mathcal{F}) \times \mathcal{T}\_{j}(\mathcal{F})$ и слои $\mathcal{T}\_{j}(\mathcal{F})$ кумулятивны, выполняется включение $V\_{j}(\vec{D}\_{k}^{\ast}) \subseteq \mathcal{T}\_{j}(\mathcal{F})$. Требуется, чтобы любые две активные конфигурации одного уровня были взаимно совместимы в глобальном ядре $\mathcal{D}\_{\mathcal{F}}$: для всех $\tau\_{1}, \tau\_{2} \in V\_{j}(\vec{D}\_{k}^{\ast})$ выполняется $(\tau\_{1}, \tau\_{2}) \in \mathcal{D}\_{\mathcal{F}}$.

Множество всех систем когерентных срезов до горизонта $k$ обозначим через $\mathcal{K}\_{k}(\mathcal{F})$.

#### <span class="accent">— [Определение X.2]</span>
{: .courier #def-X-2}

Оператор огрубления $\rho\_{k} : \mathcal{K}\_{k+1}(\mathcal{F}) \to \mathcal{K}\_{k}(\mathcal{F})$ задаётся отбрасыванием старшего слоя:

$$
\rho_{k}(D_{0}^{\ast}, \dots, D_{k}^{\ast}, D_{k+1}^{\ast}) := (D_{0}^{\ast}, \dots, D_{k}^{\ast})
$$

Пространством когерентных ядер $\mathrm{Coh}(\mathcal{M}, \mathcal{F})$ называется проективный предел $\varprojlim \mathcal{K}\_{k}(\mathcal{F})$ относительно отображений $\rho\_{k}$ — то есть множество всех бесконечных согласованных последовательностей $D^{\ast} = (D\_{k}^{\ast})\_{k \ge 0}$, таких что начальный отрезок $\vec{D}\_{k}^{\ast} = (D\_{0}^{\ast}, \dots, D\_{k}^{\ast})$ принадлежит $\mathcal{K}\_{k}(\mathcal{F})$ для каждого $k \ge 0$ (без предварительного требования максимальности по включению). Тривиальная нулевая последовательность $D\_{\varnothing}^{\ast} := (\varnothing, \varnothing, \dots)$ всегда принадлежит $\mathrm{Coh}(\mathcal{M}, \mathcal{F})$, поэтому непустота пространства обеспечена безусловно.

Каждая точка $D^{\ast} \in \mathrm{Coh}(\mathcal{M}, \mathcal{F})$ задаёт глобальное ядро $D\_{\infty}^{\ast} := \bigcup\_{k \ge 0} D\_{k}^{\ast} \subseteq \mathcal{D}\_{\mathcal{F}}$. Глобальный носитель $V\_{\infty}(D^{\ast}) := \bigcup\_{j \ge 0} V\_{j}(\vec{D}\_{j}^{\ast}) = \mathrm{End}(D\_{\infty}^{\ast}) \cup \mathrm{Glue}(D\_{\infty}^{\ast})$ является полной кликой в $\mathcal{D}\_{\mathcal{F}}$: $V\_{\infty}(D^{\ast}) \times V\_{\infty}(D^{\ast}) \subseteq \mathcal{D}\_{\mathcal{F}}$.

Действительно, для любых $\tau\_{1}, \tau\_{2} \in V\_{\infty}(D^{\ast})$ выберем $j := \max(j\_{1}, j\_{2})$ для индексов вхождения $\tau\_{1} \in V\_{j\_{1}}(\vec{D}\_{j\_{1}}^{\ast})$ и $\tau\_{2} \in V\_{j\_{2}}(\vec{D}\_{j\_{2}}^{\ast})$; в силу неубывания активных носителей по уровню оба элемента принадлежат $V\_{j}(\vec{D}\_{j}^{\ast})$, откуда $(\tau\_{1}, \tau\_{2}) \in \mathcal{D}\_{\mathcal{F}}$ по условию (б) [\[Определение X.1\]](#def-X-1).

На пространстве $\mathrm{Coh}(\mathcal{M}, \mathcal{F})$ вводится ультраметрика глубины расхождения: $d(D^{\ast}, \tilde{D}^{\ast}) := 0$, если $D\_{k}^{\ast} = \tilde{D}\_{k}^{\ast}$ для всех $k \ge 0$, и $d(D^{\ast}, \tilde{D}^{\ast}) := 2^{-\min\{k \ge 0 \mid D\_{k}^{\ast} \neq \tilde{D}\_{k}^{\ast}\}}$ в противном случае.

#### <span class="accent">— [Лемма X.1]</span>
{: .courier #lem-X-1}

(а) Для любого $k \ge 0$ оператор огрубления $\rho\_{k} : \mathcal{K}\_{k+1}(\mathcal{F}) \to \mathcal{K}\_{k}(\mathcal{F})$ [\[Определение X.2\]](#def-X-2) корректно определён, а активные носители любой согласованной системы образуют неубывающую цепь $V\_{0}(\vec{D}\_{k}^{\ast}) \subseteq V\_{1}(\vec{D}\_{k}^{\ast}) \subseteq \dots \subseteq V\_{k}(\vec{D}\_{k}^{\ast})$.

(б) В минимальной итеративной модели $\mathcal{R}$ с носителем $\mathcal{M}\_{\mathcal{R}} := \mathrm{FreeMagma}(\mathcal{M}\_{0} \cup \{e\})$ [\[Определение IX.5\]](#def-IX-5) при фильтре $\mathcal{F}\_{2} = \{\Omega\_{4}\}$ каждый элемент выделенной последовательности нелокальных обструкций $(U\_{m}, V\_{m}) = (\Psi^{m}(a \cdot b), \Psi^{m}(c)) \in \Delta\_{1+m}(\varnothing, \mathcal{F}\_{2})$ [\[Лемма IX.3\]](#lem-IX-3) индуцирует нетривиальное расщепление в пространстве $\mathrm{Coh}(\mathcal{M}\_{\mathcal{R}}, \mathcal{F}\_{2})$ на горизонте $1 + m$: существуют точки $D^{\ast}, \tilde{D}^{\ast} \in \mathrm{Coh}(\mathcal{M}\_{\mathcal{R}}, \mathcal{F}\_{2})$, такие что $D\_{m}^{\ast} = \tilde{D}\_{m}^{\ast}$, но $D\_{1+m}^{\ast} \neq \tilde{D}\_{1+m}^{\ast}$, откуда $d(D^{\ast}, \tilde{D}^{\ast}) = 2^{-(1+m)}$.

(в) При сдвиге фильтра $\mathcal{F}\_{2} \mapsto \mathcal{F}\_{3} = \{\Omega\_{4}, \Omega\_{3}\}$ (включении барьера $\mathrm{(R3^{\ast})}$ [\[Определение IX.6\]](#def-IX-6)) пространство $\mathrm{Coh}(\mathcal{M}\_{\mathcal{R}}, \mathcal{F}\_{3})$ остаётся бесконечным, однако все бифуркации, индуцированные нелокальными обструкциями $\Delta\_{k}(\varnothing, \mathcal{F}\_{3})$, исчезают на всех горизонтах $k \ge 1$.

***<span class="accent">Доказательство</span>***.

(1) Пусть $\vec{D}\_{k+1}^{\ast} = (D\_{0}^{\ast}, \dots, D\_{k+1}^{\ast}) \in \mathcal{K}\_{k+1}(\mathcal{F})$. Условие (а) [\[Определение X.1\]](#def-X-1) для усечённой последовательности $\rho\_{k}(\vec{D}\_{k+1}^{\ast}) = (D\_{0}^{\ast}, \dots, D\_{k}^{\ast})$ выполняется по наследственности. Для каждого $0 \le j \le k$ активный носитель $V\_{j}(\rho\_{k}(\vec{D}\_{k+1}^{\ast})) = \mathrm{End}(D\_{j}^{\ast}) \cup \mathrm{Glue}(D\_{j-1}^{\ast})$ зависит исключительно от слоёв с индексами не выше $j$ и совпадает с $V\_{j}(\vec{D}\_{k+1}^{\ast})$. Из условия согласованности $D\_{j-1}^{\ast} = D\_{j}^{\ast} \cap (\mathcal{T}\_{j-1}(\mathcal{F}) \times \mathcal{T}\_{j-1}(\mathcal{F}))$ непосредственно следует включение $D\_{j-1}^{\ast} \subseteq D\_{j}^{\ast}$, откуда $\mathrm{End}(D\_{j-1}^{\ast}) \subseteq \mathrm{End}(D\_{j}^{\ast})$ и $\mathrm{Glue}(D\_{j-2}^{\ast}) \subseteq \mathrm{Glue}(D\_{j-1}^{\ast})$, а следовательно, $V\_{j-1}(\vec{D}\_{k}^{\ast}) \subseteq V\_{j}(\vec{D}\_{k}^{\ast})$ для всех $1 \le j \le k$. Локальная когерентность сохраняется, и $\rho\_{k}(\vec{D}\_{k+1}^{\ast}) \in \mathcal{K}\_{k}(\mathcal{F})$.

(2) Фиксируем произвольное $m \ge 0$ и пару $(U\_{m}, V\_{m}) = (\Psi^{m}(a \cdot b), \Psi^{m}(c)) \in \Delta\_{1+m}(\varnothing, \mathcal{F}\_{2})$. Построим общую префиксную цепочку $D\_{0}^{\ast} = \dots = D\_{m}^{\ast} := \varnothing$; поскольку $\mathrm{End}(\varnothing) = \mathrm{Glue}(\varnothing) = \varnothing$, локальная когерентность выполнена тривиально. На горизонте $k = 1 + m$ определим два несовместимых расширения.

(3) Первое расширение задаётся как $D\_{1+m}^{\ast} := \{(U\_{m}, a)\}$ с постоянным продолжением $D\_{j}^{\ast} := D\_{1+m}^{\ast}$ для всех $j > 1 + m$. На уровне $1 + m$ имеем $V\_{1+m} = \{U\_{m}, a\}$ ($4$ упорядоченные пары), а на всех уровнях $j > 1 + m$ имеем $V\_{j} = \{U\_{m}, a, U\_{m} \cdot a\}$ ($9$ упорядоченных пар).

Проверка $9$ пар на уровнях $j > 1 + m$ включает проверку $4$ пар уровня $1 + m$ как подмножества $V\_{j} \times V\_{j}$.

— $a \cdot a$: в системе $\mathcal{R}$ без правила $\mathrm{(R3^{\ast})}$ терм $a \cdot a$ не редуцируется (правило $\mathrm{(R1)}$ требует правого листа $c$, а правило $\mathrm{(R2)}$ требует наличия аргументов вида $a \cdot \tau\_{1}$ в обоих множителях), $\mathrm{obs}(a, a) = \Omega\_{1} \notin \mathcal{F}\_{2}$ и $(a, a) \in \mathcal{D}\_{\mathcal{F}\_{2}}$.

— $U\_{m} \cdot U\_{m}$: при $m = 0$ правило $\mathrm{(R2)}$ даёт $(a \cdot b) \cdot (a \cdot b) \to a \cdot (b \cdot b) \neq e$, при $m \ge 1$ по правилу $\mathrm{(R2)}$ получаем $(m + 1)$-кратную редукцию к нормальной форме $a^{m+1} \cdot (b \cdot b) \neq e$.

— $U\_{m} \cdot a$, $a \cdot U\_{m}$: обе конфигурации нередуцируемы и не совпадают с $(a \cdot b) \cdot c$.

— $(U\_{m} \cdot a) \cdot a$, $a \cdot (U\_{m} \cdot a)$: оба терма при любом $m \ge 0$ нередуцируемы — ни их корни (правый лист $a$ в первом случае и левый атом $a$ во втором), ни их подтермы не сопоставляются с левыми частями правил $\mathrm{(R1)}$ и $\mathrm{(R2)}$.

— $(U\_{m} \cdot a) \cdot U\_{m}$, $U\_{m} \cdot (U\_{m} \cdot a)$: при $m = 0$ нередуцируемы, при $m \ge 1$ правило $\mathrm{(R2)}$ к корню неприменимо (поскольку множитель $U\_{m} \cdot a = (a \cdot U\_{m-1}) \cdot a$ не сопоставляется с $a \cdot \tau$), оба терма нередуцируемы.

— $(U\_{m} \cdot a) \cdot (U\_{m} \cdot a)$: при $m = 0$ нередуцируемо, при $m \ge 1$ правило $\mathrm{(R2)}$ к корню неприменимо по той же причине, терм нередуцируем.

В целом все термы в $V\_{j}$ построены над алфавитом $\{a, b\}$ и не содержат атома $c$; следовательно, правило $\mathrm{(R1)}$ не срабатывает ни в каком подтерме, а правила $\mathrm{(R2)}$ и $\mathrm{(Abs)}$ сохраняют алфавит $\{a, b\}$ и не порождают $e$.

Значит, все $9$ пар достигают нормальных форм, отличных от $e$ (режим $\Omega\_{1}$ в системе $\mathcal{R}$, где наблюдаемая $\mathrm{obs}$ принимает только значения $\Omega\_{1}$ и $\Omega\_{4}$ в силу сильной нормализации [\[Теорема IX.1\]](#thm-IX-1)), и принадлежат $\mathcal{D}\_{\mathcal{F}\_{2}}$, откуда $D^{\ast} \in \mathrm{Coh}(\mathcal{M}\_{\mathcal{R}}, \mathcal{F}\_{2})$.

(4) Второе расширение задаётся как $\tilde{D}\_{1+m}^{\ast} := \{(a, V\_{m})\}$ с постоянным продолжением $\tilde{D}\_{j}^{\ast} := \tilde{D}\_{1+m}^{\ast}$ для всех $j > 1 + m$. На уровне $1 + m$ имеем $\tilde{V}\_{1+m} = \{a, V\_{m}\}$ ($4$ упорядоченные пары), а на уровнях $j > 1 + m$ имеем $\tilde{V}\_{j} = \{a, V\_{m}, a \cdot V\_{m}\}$ ($9$ упорядоченных пар). Все термы в $\tilde{V}\_{j}$ построены над алфавитом $\{a, c\}$ и не содержат атома $b$ (и символа $e$); следовательно, правило $\mathrm{(R1)}$ (требующее подтерма $a \cdot b$) не срабатывает ни в каком подтерме, а правило $\mathrm{(R2)}$ выносит множитель $a$ за скобки (например, $(a \cdot V\_{m}) \cdot (a \cdot V\_{m}) \to a \cdot (V\_{m} \cdot V\_{m}) \twoheadrightarrow a^{m+1} \cdot (c \cdot c) \neq e$), сохраняя алфавит $\{a, c\}$ без порождения $e$.

При условии сильной нормализации системы $\mathcal{R}$ [\[Теорема IX.1\]](#thm-IX-1) все $9$ пар достигают нормальных форм, отличных от $e$ (режим $\Omega\_{1}$, исключающий исходы $\Omega\_{2}, \Omega\_{3}, \Omega\_{4}$), и принадлежат $\mathcal{D}\_{\mathcal{F}\_{2}}$, откуда $\tilde{D}^{\ast} \in \mathrm{Coh}(\mathcal{M}\_{\mathcal{R}}, \mathcal{F}\_{2})$. При этом ни одна когерентная система уровня $1 + m$ не может содержать оба ребра $(U\_{m}, a)$ и $(a, V\_{m})$ одновременно, так как тогда $U\_{m}, V\_{m} \in V\_{1+m}$, в то время как $(U\_{m}, V\_{m}) \notin \mathcal{D}\_{\mathcal{F}\_{2}}$ [\[Лемма IX.3\]](#lem-IX-3). Получаем $d(D^{\ast}, \tilde{D}^{\ast}) = 2^{-(1+m)}$.

(5) При сдвиге в $\mathcal{F}\_{3}$ [\[Теорема IX.2\]](#thm-IX-2) имеем $\mathcal{T}\_{0}(\mathcal{F}\_{3}) = \{b, c\}$ и $\Delta\_{k}(\varnothing, \mathcal{F}\_{3}) = \varnothing$ для всех $k \ge 1$. Определим рекурсивно термы над $\{b\}$: $b^{(0)} := b$, $b^{(r+1)} := b \cdot b^{(r)}$ точной глубины $r$. Для каждого $r \ge 0$ последовательность $D^{(r)}$, заданная как $D\_{k}^{(r)} := \varnothing$ при $k < r$ и $D\_{k}^{(r)} := \{(b^{(r)}, b^{(r)})\}$ при $k \ge r$, принадлежит $\mathrm{Coh}(\mathcal{M}\_{\mathcal{R}}, \mathcal{F}\_{3})$ (над $\{b, c\}$ нет правил редукции в $e$), причём все $D^{(r)}$ попарно различны, что доказывает бесконечность $\mathrm{Coh}(\mathcal{M}\_{\mathcal{R}}, \mathcal{F}\_{3})$. При этом все бифуркации, индуцированные модулем $\Delta\_{k}(\varnothing, \mathcal{F}\_{3})$, отсутствуют. $\square$

#### <span class="accent">— [Теорема X.1]</span>
{: .courier #thm-X-1}

(а) Индуцированная резидуированная решётка: в произвольной среде $(\mathcal{M}, \cdot)$ с фильтром $\mathcal{F}$ каждая точка $D^{\ast} \in \mathrm{Coh}(\mathcal{M}, \mathcal{F})$ с глобальным когерентным ядром $D\_{\infty}^{\ast}$ индуцирует собственную пару операторов Галуа $X^{\triangleright\_{D\_{\infty}^{\ast}}} := \{y \in \mathcal{M} \mid \forall x \in X,\ (x, y) \in D\_{\infty}^{\ast}\}$ и $Y^{\triangleleft\_{D\_{\infty}^{\ast}}} := \{x \in \mathcal{M} \mid \forall y \in Y,\ (x, y) \in D\_{\infty}^{\ast}\}$ в смысле [\[Определение IX.8\]](#def-IX-8), сужающую область допустимой совместимости по сравнению с $\mathcal{D}\_{\mathcal{F}}$.

При этом сужение отношения совместимости $D\_{\infty}^{\ast} \subseteq \mathcal{D}\_{\mathcal{F}}$ влечёт включение образов остатков $X^{\triangleright\_{D\_{\infty}^{\ast}}} \subseteq X^{\triangleright\_{\mathcal{D}\_{\mathcal{F}}}}$ и $Y^{\triangleleft\_{D\_{\infty}^{\ast}}} \subseteq Y^{\triangleleft\_{\mathcal{D}\_{\mathcal{F}}}}$, но не монотонность операторов замыкания: замыкания $(X^{\triangleright\_{D\_{\infty}^{\ast}}})^{\triangleleft\_{D\_{\infty}^{\ast}}}$ и $(X^{\triangleright\_{\mathcal{D}\_{\mathcal{F}}}})^{\triangleleft\_{\mathcal{D}\_{\mathcal{F}}}}$ поточечно несравнимы.


(б) Стратификация пространства в произвольной среде: для произвольных $(\mathcal{M}, \cdot)$ и $\mathcal{F}$ пространство $\mathrm{Coh}(\mathcal{M}, \mathcal{F})$ разбивается на три непересекающиеся страты по характеру неубывающей цепи $D\_{0}^{\ast} \subseteq D\_{1}^{\ast} \subseteq \dots$:

— Тривиальный нуль $D\_{\varnothing}^{\ast} = (\varnothing, \varnothing, \dots)$.

— Стабилизирующуюся периферию $\mathrm{Coh}\_{\mathrm{stab}}(\mathcal{M}, \mathcal{F})$ — множество ненулевых траекторий, для которых существует горизонт $k\_{0} \ge 0$ такой, что $D\_{k}^{\ast} = D\_{k\_{0}}^{\ast}$ при всех $k \ge k\_{0}$.

— Активное ядро эволюции $\mathrm{Coh}\_{\mathrm{act}}(\mathcal{M}, \mathcal{F})$ — множество траекторий, для которых $D\_{k}^{\ast} \subsetneq D\_{k+1}^{\ast}$ для бесконечно многих $k$ (в произвольной среде множество $\mathrm{Coh}\_{\mathrm{act}}(\mathcal{M}, \mathcal{F})$ может быть пустым, например при стабилизации слоёв $\mathcal{T}\_{k+1}(\mathcal{F}) = \mathcal{T}\_{k}(\mathcal{F})$ для всех достаточно больших $k$).

В произвольной среде $(\mathcal{M}, \cdot)$ с фильтром $\mathcal{F}$ стабилизирующаяся периферия $\mathrm{Coh}\_{\mathrm{stab}}(\mathcal{M}, \mathcal{F})$ всюду плотна в $\mathrm{Coh}(\mathcal{M}, \mathcal{F}) \setminus \{D\_{\varnothing}^{\ast}\}$ (при непустоте последнего) относительно ультраметрики $d$.

(в) Обоюдная всюду плотность периферии и активного ядра в модели $\mathcal{R}$: в минимальной итеративной модели $\mathcal{R}$ при $\mathcal{F}\_{2} = \{\Omega\_{4}\}$ оба страта — стабилизирующаяся периферия $\mathrm{Coh}\_{\mathrm{stab}}(\mathcal{M}\_{\mathcal{R}}, \mathcal{F}\_{2})$ и активное ядро $\mathrm{Coh}\_{\mathrm{act}}(\mathcal{M}\_{\mathcal{R}}, \mathcal{F}\_{2})$ — непусты и всюду плотны во всём пространстве $\mathrm{Coh}(\mathcal{M}\_{\mathcal{R}}, \mathcal{F}\_{2})$ (включая нуль $D\_{\varnothing}^{\ast}$) относительно ультраметрики $d$.

***<span class="accent">Доказательство</span>***.

(1) Поскольку $D\_{\infty}^{\ast} = \bigcup\_{k \ge 0} D\_{k}^{\ast} \subseteq \mathcal{D}\_{\mathcal{F}} \subseteq \mathcal{M} \times \mathcal{M}$ является бинарным отношением на $\mathcal{M}$, подстановка $D\_{\infty}^{\ast}$ вместо $\mathcal{D}\_{\mathcal{F}}$ [\[Определение IX.8\]](#def-IX-8) задаёт полярное соответствие с сохранением свойств экстенсивности, монотонности и идемпотентности замыкания $(X^{\triangleright\_{D\_{\infty}^{\ast}}})^{\triangleleft\_{D\_{\infty}^{\ast}}}$ (аналогично [\[Лемма IX.4\]](#lem-IX-4)). В силу включения $D\_{\infty}^{\ast} \subseteq \mathcal{D}\_{\mathcal{F}}$ для любого $X \subseteq \mathcal{M}$ выполняется $X^{\triangleright\_{D\_{\infty}^{\ast}}} \subseteq X^{\triangleright\_{\mathcal{D}\_{\mathcal{F}}}}$ и $Y^{\triangleleft\_{D\_{\infty}^{\ast}}} \subseteq Y^{\triangleleft\_{\mathcal{D}\_{\mathcal{F}}}}$.

В частности, в модели $\mathcal{R}$ при $\mathcal{F}\_{2} = \{\Omega\_{4}\}$ для когерентного ядра $D\_{\infty}^{\ast} = \{(a, b)\}$ множество $\{a\}$ замкнуто относительно $D\_{\infty}^{\ast}$ ($\{a\}^{\triangleright\_{D\_{\infty}^{\ast}}} = \{b\}$, $\{b\}^{\triangleleft\_{D\_{\infty}^{\ast}}} = \{a\}$), но не замкнуто относительно $\mathcal{D}\_{\mathcal{F}\_{2}}$ ($\{a\}^{\triangleright\_{D\_{\mathcal{F}\_{2}}}} = \mathcal{M}\_{\mathcal{R}}$, а $\{\mathcal{M}\_{\mathcal{R}}\}^{\triangleleft\_{D\_{\mathcal{F}\_{2}}}} \supseteq \{a, b, c\}$), тогда как само множество $X := \{\mathcal{M}\_{\mathcal{R}}\}^{\triangleleft\_{D\_{\mathcal{F}\_{2}}}}$ замкнуто относительно $\mathcal{D}\_{\mathcal{F}\_{2}}$, но имеет $X^{\triangleright\_{D\_{\infty}^{\ast}}} = \varnothing$ и замыкание $\mathcal{M}\_{\mathcal{R}} \neq X$ относительно $D\_{\infty}^{\ast}$.

(2) Дизъюнктность разбиения $\mathrm{Coh}(\mathcal{M}, \mathcal{F}) = \{D\_{\varnothing}^{\ast}\} \sqcup \mathrm{Coh}\_{\mathrm{stab}}(\mathcal{M}, \mathcal{F}) \sqcup \mathrm{Coh}\_{\mathrm{act}}(\mathcal{M}, \mathcal{F})$ следует из трихотомии для неубывающей цепи множеств. Пусть $\mathrm{Coh}(\mathcal{M}, \mathcal{F}) \setminus \{D\_{\varnothing}^{\ast}\} \neq \varnothing$ и $D^{\ast} \in \mathrm{Coh}(\mathcal{M}, \mathcal{F}) \setminus \{D\_{\varnothing}^{\ast}\}$. Тогда существует индекс $N\_{0} \ge 0$, начиная с которого $D\_{N}^{\ast} \neq \varnothing$.

Для любого $N \ge N\_{0}$ определим усечённую последовательность $D^{\ast(N)}$ как $D\_{k}^{\ast(N)} := D\_{k}^{\ast}$ при $k \le N$ и $D\_{k}^{\ast(N)} := D\_{N}^{\ast}$ при $k > N$. Условие (а) [\[Определение X.1\]](#def-X-1) выполнено, так как $D\_{N}^{\ast} \subseteq \mathcal{T}\_{N}(\mathcal{F})^{2} \subseteq \mathcal{T}\_{j}(\mathcal{F})^{2}$ при $j > N$. Из равенства $D\_{N}^{\ast} = D\_{N+1}^{\ast} \cap \mathcal{T}\_{N}(\mathcal{F})^{2}$ следует включение $D\_{N}^{\ast} \subseteq D\_{N+1}^{\ast}$, откуда $\mathrm{End}(D\_{N}^{\ast}) \subseteq \mathrm{End}(D\_{N+1}^{\ast})$ и $\mathrm{Glue}(D\_{N}^{\ast}) \subseteq \mathrm{Glue}(D\_{N+1}^{\ast})$.

Условие (б) для уровней $j \le N$ выполнено в силу принадлежности $\vec{D}\_{N}^{\ast} \in \mathcal{K}\_{N}(\mathcal{F})$, а для $j > N$ активный носитель $V\_{j}(D^{\ast(N)}) = \mathrm{End}(D\_{N}^{\ast}) \cup \mathrm{Glue}(D\_{N}^{\ast})$ является подмножеством активного носителя $V\_{N+1}(\vec{D}\_{N+1}^{\ast}) = \mathrm{End}(D\_{N+1}^{\ast}) \cup \mathrm{Glue}(D\_{N}^{\ast})$ исходной траектории $D^{\ast}$ на шаге $N + 1$ и потому наследует когерентность в $\mathcal{D}\_{\mathcal{F}}$.

При $N \ge N\_{0}$ имеем $D\_{N}^{\ast(N)} = D\_{N}^{\ast} \neq \varnothing$, значит $D^{\ast(N)} \neq D\_{\varnothing}^{\ast}$; следовательно, $D^{\ast(N)} \in \mathrm{Coh}\_{\mathrm{stab}}(\mathcal{M}, \mathcal{F})$ и $d(D^{\ast}, D^{\ast(N)}) \le 2^{-(N+1)} \to 0$ при $N \to \infty$.

(3) В модели $\mathcal{R}$ при $\mathcal{F}\_{2} = \{\Omega\_{4}\}$ для приближения нуля $D\_{\varnothing}^{\ast}$ рассмотрим последовательность точек $D^{\ast(N)}$ из доказательства для [\[Лемма X.1\]](#lem-X-1) при $m = N - 1$ (для $N \ge 1$): она пуста на уровнях $k \le N - 1$ и равна $\{(U\_{N-1}, a)\}$ на всех уровнях $k \ge N$. Когерентность $D^{\ast(N)}$ доказана в [\[Лемма X.1\]](#lem-X-1), откуда $D^{\ast(N)} \in \mathrm{Coh}\_{\mathrm{stab}}(\mathcal{M}\_{\mathcal{R}}, \mathcal{F}\_{2})$ и $d(D\_{\varnothing}^{\ast}, D^{\ast(N)}) = 2^{-N} \to 0$ при $N \to \infty$.

Таким образом, $\mathrm{Coh}\_{\mathrm{stab}}(\mathcal{M}\_{\mathcal{R}}, \mathcal{F}\_{2})$ всюду плотна во всём пространстве $\mathrm{Coh}(\mathcal{M}\_{\mathcal{R}}, \mathcal{F}\_{2})$.

(4) Для доказательства непустоты и всюду плотности $\mathrm{Coh}\_{\mathrm{act}}(\mathcal{M}\_{\mathcal{R}}, \mathcal{F}\_{2})$ построим две явные конструкции приближений:

— Первое. Для любого фиксированного $N \ge 1$ определим последовательность $D\_{\mathrm{act}}^{\ast(N)}$, полагая $D\_{\mathrm{act}, k}^{\ast(N)} := \varnothing$ при $k < N$ и $D\_{\mathrm{act}, k}^{\ast(N)} := \{(U\_{m}, a) \mid N - 1 \le m \le k - 1\}$ при $k \ge N$.

Поскольку $\mathrm{depth}(U\_{m}) = m + 1 \le k$ при $m \le k - 1$, выполняется $D\_{\mathrm{act}, k}^{\ast(N)} \subseteq \mathcal{T}\_{k}(\mathcal{F}\_{2})^{2}$, а при пересечении $D\_{\mathrm{act}, k+1}^{\ast(N)} \cap \mathcal{T}\_{k}(\mathcal{F}\_{2})^{2}$ ребро $(U\_{k}, a)$ с глубиной $\mathrm{depth}(U\_{k}) = k + 1$ отсекается, что обеспечивает согласованность сужения. На каждом уровне $j \ge N$ активный носитель $V\_{j}(D\_{\mathrm{act}}^{\ast(N)}) = \{a\} \cup \{U\_{m} \mid N - 1 \le m \le j - 1\} \cup \{U\_{m} \cdot a \mid N - 1 \le m \le j - 2\}$ состоит исключительно из термов над алфавитом $\{a, b\}$ без единого вхождения атома $c$. Поскольку правило $\mathrm{(R1)}$ требует правого листа $c$, а правила $\mathrm{(R2)}$ и $\mathrm{(Abs)}$ не порождают атом $c$ и не приводят ни один терм над $\{a, b\}$ к $e$, все попарные произведения в $V\_{j} \times V\_{j}$ имеют нормальные формы в режиме $\Omega\_{1}$ и лежат в $\mathcal{D}\_{\mathcal{F}\_{2}}$. На каждом шаге $k \ge N$ добавляется новое ребро $(U\_{k}, a)$, поэтому $D\_{\mathrm{act}}^{\ast(N)} \in \mathrm{Coh}\_{\mathrm{act}}(\mathcal{M}\_{\mathcal{R}}, \mathcal{F}\_{2})$ (в частности, при $N = 1$ получаем непустоту активного ядра), а при $N \to \infty$ имеем $d(D\_{\varnothing}^{\ast}, D\_{\mathrm{act}}^{\ast(N)}) = 2^{-N} \to 0$ (приближение нуля активными траекториями).

— Второе. Пусть $D^{\ast} \in \mathrm{Coh}\_{\mathrm{stab}}(\mathcal{M}\_{\mathcal{R}}, \mathcal{F}\_{2})$ — произвольная стабилизирующаяся точка с горизонтом стабилизации $k\_{0} \ge 0$ ($D\_{k}^{\ast} = D\_{k\_{0}}^{\ast}$ при $k \ge k\_{0}$).

Для любого $N \ge k\_{0}$ определим возмущённую траекторию $\tilde{D}^{\ast(N)}$, положив $\tilde{D}\_{k}^{\ast(N)} := D\_{k}^{\ast}$ при $k < N$ и $\tilde{D}\_{k}^{\ast(N)} := D\_{k\_{0}}^{\ast} \cup \{(b^{(r)}, b^{(r)}) \mid N \le r \le k\}$ при $k \ge N$, где $b^{(r)}$ — нейтральная башня глубины $r$ над $\{b\}$ [\[Лемма X.1\]](#lem-X-1).

Поскольку $\mathrm{depth}(b^{(r)}) = r \le k$, выполнено $\tilde{D}\_{k}^{\ast(N)} \subseteq \mathcal{T}\_{k}(\mathcal{F}\_{2})^{2}$, а при пересечении с $\mathcal{T}\_{k}(\mathcal{F}\_{2})^{2}$ пара $(b^{(k+1)}, b^{(k+1)})$ отсекается, обеспечивая согласованность сужения. На любом уровне $j \ge N$ все термы в активном носителе $V\_{j}(\tilde{D}^{\ast(N)})$ либо принадлежат $V\_{k\_{0}+1}(\vec{D}\_{k\_{0}+1}^{\ast})$, либо построены исключительно над алфавитом $\{b\}$ (элементы $b^{(r)}$ при $N \le r \le j$ и склейки $b^{(r)} \cdot b^{(r)}$ при $N \le r \le j - 1$).

Произведение двух термов над $\{b\}$ остаётся термом над $\{b\}$ и нередуцируемо (отсутствуют $a, c, e$). Для смешанного столкновения $\sigma \cdot \tau$, где $\sigma$ построено над $\{b\}$, а $\tau \in V\_{k\_{0}+1}(\vec{D}\_{k\_{0}+1}^{\ast})$: правило $\mathrm{(R1)}$ требует левого множителя $a \cdot b$, тогда как $\sigma$ начинается с $b \neq a$; правило $\mathrm{(R2)}$ требует левого множителя $a \cdot \tau\_{1}$, тогда как $\sigma$ начинается с $b \neq a$; правило $\mathrm{(Abs)}$ требует $e$, которого нет.

Для обратного столкновения $\tau \cdot \sigma$: правило $\mathrm{(R1)}$ требует правого листа $c$, тогда как $\sigma$ начинается с $b \neq c$; правило $\mathrm{(R2)}$ требует правого множителя $a \cdot \tau\_{2}$, тогда как $\sigma$ начинается с $b \neq a$; правило $\mathrm{(Abs)}$ требует $e$, которого нет. Следовательно, все пары в $V\_{j}(\tilde{D}^{\ast(N)}) \times V\_{j}(\tilde{D}^{\ast(N)})$ нередуцируемы в $e$, нормализуются в режиме $\Omega\_{1}$ и лежат в $\mathcal{D}\_{\mathcal{F}\_{2}}$.

(5) Таким образом, $\tilde{D}^{\ast(N)} \in \mathrm{Coh}\_{\mathrm{act}}(\mathcal{M}\_{\mathcal{R}}, \mathcal{F}\_{2})$ и $d(D^{\ast}, \tilde{D}^{\ast(N)}) = 2^{-N} \to 0$ при $N \to \infty$. Наконец, по ультраметрическому неравенству треугольника из всюду плотности $\mathrm{Coh}\_{\mathrm{stab}}(\mathcal{M}\_{\mathcal{R}}, \mathcal{F}\_{2})$ в $\mathrm{Coh}(\mathcal{M}\_{\mathcal{R}}, \mathcal{F}\_{2})$ (пункты 2 и 3) и приближения каждой точки из $\mathrm{Coh}\_{\mathrm{stab}}(\mathcal{M}\_{\mathcal{R}}, \mathcal{F}\_{2}) \cup \{D\_{\varnothing}^{\ast}\}$ траекториями из $\mathrm{Coh}\_{\mathrm{act}}(\mathcal{M}\_{\mathcal{R}}, \mathcal{F}\_{2})$ следует всюду плотность самого активного ядра $\mathrm{Coh}\_{\mathrm{act}}(\mathcal{M}\_{\mathcal{R}}, \mathcal{F}\_{2})$ во всём пространстве $\mathrm{Coh}(\mathcal{M}\_{\mathcal{R}}, \mathcal{F}\_{2})$. $\square$

#### <span class="accent">— [Замечание X.1]</span>
{: .courier #rem-X-1}

(а) Ультраметрическая полнота пространства $\mathrm{Coh}(\mathcal{M}, \mathcal{F})$: в произвольной среде $(\mathcal{M}, \cdot)$ с фильтром $\mathcal{F}$ пространство $\mathrm{Coh}(\mathcal{M}, \mathcal{F})$ метрически полно относительно ультраметрики $d$ без привлечения неконструктивных принципов выбора. Действительно, для любой фундаментальной по Коши последовательности точек $D^{\ast(n)} \in \mathrm{Coh}(\mathcal{M}, \mathcal{F})$ и каждого фиксированного горизонта $k \ge 0$ обозначим через $N(k)$ наименьший индекс стабилизации слоя глубины $k$, начиная с которого $D\_{k}^{\ast(n)} = D\_{k}^{\ast(N(k))}$ для всех $n \ge N(k)$.

Полагая предельную конфигурацию на слое $k$ равной $D\_{k}^{\ast} := D\_{k}^{\ast(N(k))}$, получаем согласованную систему срезов: для любого $k \ge 0$ выберем $n := \max(N(k), N(k + 1))$, тогда $D\_{k}^{\ast(n)} = D\_{k}^{\ast}$ и $D\_{k+1}^{\ast(n)} = D\_{k+1}^{\ast}$, откуда из равенства $D\_{k}^{\ast(n)} = D\_{k+1}^{\ast(n)} \cap \mathcal{T}\_{k}(\mathcal{F})^{2}$ следует $D\_{k}^{\ast} = D\_{k+1}^{\ast} \cap \mathcal{T}\_{k}(\mathcal{F})^{2}$. Аналогично для условия локальной когерентности (б) [\[Определение X.1\]](#def-X-1) на каждом уровне $j \ge 0$ выбор индекса $n := \max(N(j), N(j - 1))$ (при $j = 0$ — $n := N(0)$) даёт $V\_{j}(\vec{D}\_{j}^{\ast}) = V\_{j}(\vec{D}\_{j}^{\ast(n)})$, что наследует когерентность в $\mathcal{D}\_{\mathcal{F}}$ в силу принадлежности $\vec{D}\_{j}^{\ast(n)} \in \mathcal{K}\_{j}(\mathcal{F})$. При этом полнота пространства $\mathrm{Coh}(\mathcal{M}, \mathcal{F})$ не влечёт непустоту активного ядра: в произвольной среде множество $\mathrm{Coh}\_{\mathrm{act}}(\mathcal{M}, \mathcal{F})$ может быть пустым [\[Теорема X.1\]](#thm-X-1).

(б) Непустые ветвящиеся траектории в модели $\mathcal{R}$: существование бесконечных бифуркаций вдоль выделенной последовательности $\Delta\_{1+m}$ [\[Лемма X.1\]](#lem-X-1) не требует старта с пустого префикса. В модели $\mathcal{R}$ при $\mathcal{F}\_{2} = \{\Omega\_{4}\}$ траектория с непустым нейтральным стартом $D\_{0}^{\ast} = \{(b, b)\}$ и сохранением $\{(b, b)\}$ на префиксе $0 \le k \le m$ порождает узел $b \cdot b \in V\_{j}$, который не содержит генераторов $a$ и $c$ и не начинается с $a \cdot (\dots)$. Узел $b \cdot b$ не является левым или правым множителем ни одного $\mathrm{(R1)}$- или $\mathrm{(R2)}$-редекса: произведения $(b \cdot b) \cdot X$ и $X \cdot (b \cdot b)$ не сопоставляются с левыми частями правил системы $\mathcal{R}$ ни при каком $X \in \mathcal{M}\_{\mathcal{R}}$ (включая элементы $U\_{m}, V\_{m}, a$, а также порождённые склейки $U\_{m} \cdot a$ и $a \cdot V\_{m}$ на уровнях $j > 1 + m$), что сохраняет на каждом горизонте $1 + m$ нетривиальное бинарное ветвление между активацией $(U\_{m}, a)$ и $(a, V\_{m})$.

---

### **Раздел XI. Связывание**
{: .accent #prt-XI}

#### <span class="accent">— [Определение XI.1]</span>
{: .courier #def-XI-1}

Градуированным пространством состояний сборки среды $(\mathcal{M}, \cdot)$ с фильтром $\mathcal{F}$ называется дизъюнктное объединение всех конечных систем когерентных клик [\[Определение X.1\]](#def-X-1), пополненное выделенным поглощающим элементом тупика $\bot$:

$$
\mathfrak{S}(\mathcal{M}, \mathcal{F}) := \Big(\bigsqcup_{k \ge 0} \mathfrak{K}_{k}(\mathcal{F})\Big) \sqcup \{\bot\}
$$

Вырожденная пустая клика $\vec{D}\_{0}^{\ast}(\varnothing) := (\varnothing) \in \mathfrak{K}\_{0}(\mathcal{F})$ представляет собой состояние неактивированного покоя среды.

Начальным активным состоянием нулевого горизонта для любой элементарной пары атомов $(x, y) \in \mathcal{T}\_{0}(\mathcal{F}) \times \mathcal{T}\_{0}(\mathcal{F})$, удовлетворяющей кликовому условию $\{x, y\} \times \{x, y\} \subseteq \mathcal{D}\_{\mathcal{F}}^{(0)}$ (как при $x \neq y$, так и при $x = y$), называется базовая клика элементарного столкновения $\vec{D}\_{0}^{\ast}(x, y) := (\{(x, y)\}) \in \mathfrak{K}\_{0}(\mathcal{F})$ с непустым активным носителем $V\_{0}(\vec{D}\_{0}^{\ast}(x, y)) = \{x, y\}$.

#### <span class="accent">— [Определение XI.2]</span>
{: .courier #def-XI-2}

Пусть дано нетупиковое состояние $\vec{D}\_{k}^{\ast} = (D\_{0}^{\ast}, \dots, D\_{k}^{\ast}) \in \mathfrak{K}\_{k}(\mathcal{F})$ с активным носителем $V\_{k} := V\_{k}(\vec{D}\_{k}^{\ast}) \subseteq \mathcal{T}\_{k}(\mathcal{F})$ и выбран узел $\tau \in \mathcal{T}\_{k+1}(\mathcal{F})$. Поскольку для всякого $v \in V\_{k}$ выполнено $\mathrm{depth}(v) \le k$, условие $\max(\mathrm{depth}(\tau), \mathrm{depth}(v)) = k+1$ эквивалентно требованию $\mathrm{depth}(\tau) = k+1$.

(а) Левое полярное присоединение $\tau \triangleright \vec{D}\_{k}^{\ast}$: при непустом активном носителе $V\_{k} \neq \varnothing$ определяет множество новых полярных связок точного горизонта $k+1$ по правилу:

$$
E_{k+1}^{L}(\tau, \vec{D}_{k}^{\ast}) := \{(\tau, v) \mid v \in V_{k},\ \max(\mathrm{depth}(\tau), \mathrm{depth}(v)) = k+1\}
$$

При пустом носителе $V\_{k} = \varnothing$ полагаем $E\_{k+1}^{L}(\tau, \vec{D}\_{k}^{\ast}) := \varnothing$. Определим расширенный слой $D\_{k+1}^{\ast} := D\_{k}^{\ast} \cup E\_{k+1}^{L}(\tau, \vec{D}\_{k}^{\ast})$ и кандидата $\vec{D}\_{k+1}^{\ast} := (\vec{D}\_{k}^{\ast}, D\_{k+1}^{\ast})$.

Если множество новых пар непусто ($E\_{k+1}^{L}(\tau, \vec{D}\_{k}^{\ast}) \neq \varnothing$) и расширенная система $\vec{D}\_{k+1}^{\ast}$ принадлежит $\mathfrak{K}\_{k+1}(\mathcal{F})$ (в частности, выполнено условие кликовой совместимости $\tau \in V\_{k}^{\triangleleft\_{\mathcal{D}\_{\mathcal{F}}}}$ и совместимости порождённых склеек $\mathrm{Glue}(D\_{k}^{\ast})$), полагаем $\tau \triangleright \vec{D}\_{k}^{\ast} := \vec{D}\_{k+1}^{\ast}$; в противном случае (включая состояние покоя $\vec{D}\_{0}^{\ast}(\varnothing)$) полагаем $\tau \triangleright \vec{D}\_{k}^{\ast} := \bot$.

(б) Правое полярное присоединение $\vec{D}\_{k}^{\ast} \triangleleft \tau$: определяется симметрично через множество новых пар

$$
E_{k+1}^{R}(\vec{D}_{k}^{\ast}, \tau) := \{(v, \tau) \mid v \in V_{k},\ \max(\mathrm{depth}(v), \mathrm{depth}(\tau)) = k+1\}
$$

При $V\_{k} \neq \varnothing$ (и $\varnothing$ при $V\_{k} = \varnothing$), с переводом в $\bot$ при пустоте $E\_{k+1}^{R}(\vec{D}\_{k}^{\ast}, \tau)$ или нарушении принадлежности $\mathfrak{K}\_{k+1}(\mathcal{F})$.

(в) На поглотителе оба оператора действуют поглощающе: $\tau \triangleright \bot := \bot$ и $\bot \triangleleft \tau := \bot$ для любого $\tau \in \mathcal{M}$.

#### <span class="accent">— [Следствие XI.1]</span>
{: .courier #cor-XI-1}

Для любого нетупикового состояния $\vec{D}\_{k}^{\ast} \in \mathfrak{K}\_{k}(\mathcal{F})$ ($k \ge 0$):

(а) Квантование радиуса входа: полярное присоединение $\tau \triangleright \vec{D}\_{k}^{\ast}$ или $\vec{D}\_{k}^{\ast} \triangleleft \tau$ даёт нетупиковый результат ($\neq \bot$) только тогда, когда $V\_{k} \neq \varnothing$ и присоединяемый узел имеет точный радиус следующего горизонта: $\tau \in \mathcal{T}\_{k+1}(\mathcal{F}) \setminus \mathcal{T}\_{k}(\mathcal{F})$, что гарантирует сохранность согласованности сужения $D\_{k}^{\ast} = D\_{k+1}^{\ast} \cap \mathcal{T}\_{k}(\mathcal{F})^{2}$ при послойном наращивании сложности.

(б) Изолированность покоя и хиральность элементарного события: неактивированная клика $\vec{D}\_{0}^{\ast}(\varnothing)$ переводится любым полярным оператором в $\bot$, тогда как на любой базовой клике $\vec{D}\_{0}^{\ast}(x, y) \in \mathfrak{K}\_{0}(\mathcal{F})$ ($\{x, y\} \times \{x, y\} \subseteq \mathcal{D}\_{\mathcal{F}}^{(0)}$) при $\tau \in \mathcal{T}\_{1}(\mathcal{F}) \setminus \mathcal{T}\_{0}(\mathcal{F})$ множества новых пар $E\_{1}^{L}(\tau, \vec{D}\_{0}^{\ast}(x, y)) = \{(\tau, x), (\tau, y)\}$ и $E\_{1}^{R}(\vec{D}\_{0}^{\ast}(x, y), \tau) = \{(x, \tau), (y, \tau)\}$ дизъюнктны, так что различие левого и правого присоединений проявляется с первого же шага сборки.

***<span class="accent">Доказательство</span>***.

(1) Всякий $u \in \mathrm{End}(D\_{k}^{\ast})$ имеет $\mathrm{depth}(u) \le k$, а всякий $w = \tau\_{1} \cdot \tau\_{2} \in \mathrm{Glue}(D\_{k-1}^{\ast})$ имеет $\mathrm{depth}(w) \le (k - 1) + 1 = k$ [\[Определение X.1\]](#def-X-1). Если $\mathrm{depth}(\tau) \le k$, то $\max(\mathrm{depth}(\tau), \mathrm{depth}(v)) \le k < k + 1$ для всех $v \in V\_{k}$, откуда $E\_{k+1}^{L} = E\_{k+1}^{R} = \varnothing$ и результат равен $\bot$.

(2) Для $V\_{0} = \{x, y\}$ и $\mathrm{depth}(\tau) = 1$ равенство $(\tau, u) = (v, \tau)$ при $u, v \in \{x, y\}$ невозможно в силу различия глубин левой и правой компонент ($\mathrm{depth}(\tau) = 1 \neq 0 = \mathrm{depth}(u)$), откуда $E\_{1}^{L} \cap E\_{1}^{R} = \varnothing$. $\square$

#### <span class="accent">— [Определение XI.3]</span>
{: .courier #def-XI-3}

Элементарным актом сборки на горизонте $k+1$ называется операторный символ $c \in \{\tau \triangleright, \triangleleft \tau \mid \tau \in \mathcal{T}\_{k+1}(\mathcal{F}) \setminus \mathcal{T}\_{k}(\mathcal{F})\}$.

Последовательность $w = (c\_{1}, c\_{2}, \dots, c\_{m})$ длины $m \ge 1$ называется согласованным словом сборки над $\vec{D}\_{k}^{\ast} \in \mathfrak{K}\_{k}(\mathcal{F})$, если каждый шаг $c\_{r}$ ($1 \le r \le m$) является элементарным актом горизонта $k+r$. Действие слова определяется рекурсивно: $(c\_{1}, \dots, c\_{m})[\vec{D}\_{k}^{\ast}] := (c\_{2}, \dots, c\_{m})\big[c\_{1}[\vec{D}\_{k}^{\ast}]\big]$, причём для пустого слова $\varepsilon$ полагаем $\varepsilon[\vec{D}\_{k}^{\ast}] := \vec{D}\_{k}^{\ast}$.

Множество $\mathcal{W}(\vec{D}\_{k}^{\ast})$ всех согласованных слов $w$, для которых $w[\vec{D}\_{k}^{\ast}] \neq \bot$, образует дерево допустимых продолжений, а $\mathcal{W}\_{m}(\vec{D}\_{k}^{\ast}) := \{w \in \mathcal{W}(\vec{D}\_{k}^{\ast}) \mid \mathrm{len}(w) = m\}$ — его срез на глубине $m \ge 1$.

(а) Относительно $\mathcal{W}\_{1}(\vec{D}\_{k}^{\ast})$ элементарный акт $c$ горизонта $k+1$ называется ситуационно запрещённым, если $c \notin \mathcal{W}\_{1}(\vec{D}\_{k}^{\ast})$; ситуационно вынужденным, если $\mathcal{W}\_{1}(\vec{D}\_{k}^{\ast}) = \{c\}$; и ситуационно открытым, если $c \in \mathcal{W}\_{1}(\vec{D}\_{k}^{\ast})$ и $\lvert \mathcal{W}\_{1}(\vec{D}\_{k}^{\ast}) \rvert \ge 2$.

(б) Для любого $m \ge 1$ при $\mathcal{W}\_{m}(\vec{D}\_{k}^{\ast}) \neq \varnothing$ определим $m$-шаговое ядро достижимых связок и $m$-шаговое ядро вынужденных связок:

$$
D_{m}(\vec{D}_{k}^{\ast}) := \bigcup_{w \in \mathcal{W}_{m}(\vec{D}_{k}^{\ast})} D_{k+m}^{\ast}\big(w[\vec{D}_{k}^{\ast}]\big), \qquad I_{m}(\vec{D}_{k}^{\ast}) := \bigcap_{w \in \mathcal{W}_{m}(\vec{D}_{k}^{\ast})} D_{k+m}^{\ast}\big(w[\vec{D}_{k}^{\ast}]\big)
$$

Относительно пары $(I\_{m}, D\_{m})$ поведение клики $\vec{D}\_{k}^{\ast}$ на глубине $k+m$ классифицируется на три режима: горизонт коллапса ($\mathcal{W}\_{m}(\vec{D}\_{k}^{\ast}) = \varnothing$), режим позитивного сужения или узкого горлышка ($I\_{m}(\vec{D}\_{k}^{\ast}) \supsetneq D\_{k}^{\ast}$) и режим полной структурной открытости ($I\_{m}(\vec{D}\_{k}^{\ast}) = D\_{k}^{\ast} \subsetneq D\_{m}(\vec{D}\_{k}^{\ast})$).

#### <span class="accent">— [Лемма XI.1]</span>
{: .courier #lem-XI-1}

В минимальной итеративной модели $\mathcal{R}$ [\[Определение IX.5\]](#def-IX-5):

(а) Асимметрия трансляции масштаба при $\mathcal{F}\_{2} = \{\Omega\_{4}\}$: если нетупиковая клика $\vec{D}\_{k}^{\ast} \in \mathfrak{K}\_{k}(\mathcal{F}\_{2})$ содержит генератор $a \in V\_{k}$ и узел $\tau \in \mathcal{T}\_{k+1}(\mathcal{F}\_{2}) \setminus \mathcal{T}\_{k}(\mathcal{F}\_{2})$ допускает оба присоединения ($\tau \triangleright \vec{D}\_{k}^{\ast} \neq \bot$ и $\vec{D}\_{k}^{\ast} \triangleleft \tau \neq \bot$), то правое присоединение $\vec{D}\_{k}^{\ast} \triangleleft \tau$ вводит в слой $D\_{k+1}^{\ast}$ пару $(a, \tau)$, порождающую на следующем горизонте упакованный узел $\Psi(\tau) = a \cdot \tau \in \mathrm{Glue}(D\_{k+1}^{\ast}) \subseteq V\_{k+2}(\vec{D}\_{k+2}^{\ast})$ для любого когерентного расширения $\vec{D}\_{k+2}^{\ast}$ на уровень $k+2$, тогда как левое присоединение $\tau \triangleright \vec{D}\_{k}^{\ast}$ вводит пару $(\tau, a)$, порождающую неупакованный узел $\tau \cdot a \in \mathrm{Glue}(D\_{k+1}^{\ast})$.

(б) Отложенный тупик на башне $\Delta\_{1+m}$ при $\mathcal{F}\_{2} = \{\Omega\_{4}\}$: для любого $m \ge 2$ над базовой кликой $\vec{D}\_{0}^{\ast}(a, a) = (\{(a, a)\})$ существует допустимое слово сборки $w \in \mathcal{W}\_{m}(\vec{D}\_{0}^{\ast}(a, a))$, формирующее нетупиковую клику $\vec{D}\_{m}^{\ast} = w[\vec{D}\_{0}^{\ast}(a, a)] \neq \bot$, в активном носителе $V\_{m}$ которой сосуществуют упакованные комплексы $U\_{m-1} = \Psi^{m-1}(a \cdot b)$ и $V\_{m} = \Psi^{m}(c)$ (оба точной глубины $m$) и пара $(a, U\_{m-2}) \in D\_{m-1}^{\ast}$, однако присоединение на шаге $m \to m+1$ любого узла $\tau \in \mathcal{T}\_{m+1}(\mathcal{F}\_{2}) \setminus \mathcal{T}\_{m}(\mathcal{F}\_{2})$ вступает в столкновение с уже присутствующими в $V\_{m+1}$ элементами $U\_{m} = a \cdot U\_{m-1} \in \mathrm{Glue}(D\_{m}^{\ast})$ и $V\_{m} \in V\_{m} \subseteq V\_{m+1}$, что переводит систему в тупик $\bot$ (шаг $m \to m+1$ является горизонтом коллапса для ветви $w$: ни одно продолжение слова $w$ не входит в $\mathcal{W}\_{m+1}(\vec{D}\_{0}^{\ast}(a, a))$) из-за $U\_{m} \cdot V\_{m} \twoheadrightarrow e$.

(в) Некоммутативность непустых траекторий и сдвиг режима $\mathcal{F}\_{2} \mapsto \mathcal{F}\_{3}$: при $\mathcal{F}\_{2} = \{\Omega\_{4}\}$ над базовой кликой $\vec{D}\_{0}^{\ast}(b, b)$ присоединение узла $U\_{0} = a \cdot b \in \mathcal{T}\_{1}(\mathcal{F}\_{2}) \setminus \mathcal{T}\_{0}(\mathcal{F}\_{2})$ слева и справа не коммутирует без падения в тупик $\big((U\_{0} \triangleright \vec{D}\_{0}^{\ast}(b, b)) \neq (\vec{D}\_{0}^{\ast}(b, b) \triangleleft U\_{0}) \neq \bot\big)$; кроме того, над кликой $\vec{D}\_{0}^{\ast}(a, a)$ направление первого шага $U\_{0}$ относительно последующего правого присоединения $V\_{2} = \Psi^{2}(c)$ глубины $2$ разделяет судьбу сборки: $\big((\vec{D}\_{0}^{\ast}(a, a) \triangleleft U\_{0}) \triangleleft V\_{2}\big) = \bot$, тогда как $\big((U\_{0} \triangleright \vec{D}\_{0}^{\ast}(a, a)) \triangleleft V\_{2}\big) \neq \bot$.

При сдвиге фильтра $\mathcal{F}\_{2} \mapsto \mathcal{F}\_{3} = \{\Omega\_{4}, \Omega\_{3}\}$ генератор $a$ выбывает из $\mathcal{T}\_{0}(\mathcal{F}\_{3})$, трансляция масштаба $\Psi$ исчезает, а над любой базовой кликой $\vec{D}\_{0}^{\ast}(x, y) \in \mathfrak{K}\_{0}(\mathcal{F}\_{3})$ ($x, y \in \{b, c\}$) дерево допустимых слов $\mathcal{W}(\vec{D}\_{0}^{\ast}(x, y))$ становится тотальным (ни одно согласованное слово не переводит клику в $\bot$).

***<span class="accent">Доказательство</span>***.

(1) Поскольку $\mathrm{depth}(\tau) = k+1$ и $a \in V\_{k}$, в слой $D\_{k+1}^{\ast}$ состояния $\vec{D}\_{k}^{\ast} \triangleleft \tau$ входит пара $(a, \tau)$ [\[Определение XI.2\]](#def-XI-2), откуда $a \cdot \tau = \Psi(\tau) \in \mathrm{Glue}(D\_{k+1}^{\ast}) \subseteq \mathrm{End}(D\_{k+2}^{\ast}) \cup \mathrm{Glue}(D\_{k+1}^{\ast}) = V\_{k+2}(\vec{D}\_{k+2}^{\ast})$ для любого когерентного расширения $\vec{D}\_{k+2}^{\ast} \in \mathfrak{K}\_{k+2}(\mathcal{F}\_{2})$. В слой $D\_{k+1}^{\ast}$ состояния $\tau \triangleright \vec{D}\_{k}^{\ast}$ входит пара $(\tau, a)$ [\[Определение XI.2\]](#def-XI-2), откуда $\tau \cdot a \in \mathrm{Glue}(D\_{k+1}^{\ast})$.

(2) Фиксируем $m \ge 2$ и построим слово $w \in \mathcal{W}\_{m}(\vec{D}\_{0}^{\ast}(a, a))$ по индукции:

— На первых $m - 1$ шагах ($1 \le r \le m - 1$) применяем правое присоединение $\triangleleft U\_{r-1}$ с узлом $U\_{r-1} = \Psi^{r-1}(a \cdot b)$ точной глубины $r$. По пункту (1) на каждом шаге $r$ в слой $D\_{r}^{\ast}$ вводится пара $(a, U\_{r-1})$, порождающая на уровне $r + 1$ упакованный узел $U\_{r} = a \cdot U\_{r-1} \in \mathrm{Glue}(D\_{r}^{\ast}) \subseteq V\_{r+1}$. Поскольку в активном носителе промежуточных клик отсутствуют вхождения атома $c$, все столкновения нормализуются в режим $\Omega\_{1} \notin \mathcal{F}\_{2}$ [\[Теорема IX.1\]](#thm-IX-1), и на горизонте $m - 1$ получаем нетупиковую клику $\vec{D}\_{m-1}^{\ast} \neq \bot$ с $(a, U\_{m-2}) \in D\_{m-1}^{\ast}$ и $U\_{m-1} \in \mathrm{Glue}(D\_{m-1}^{\ast}) \subseteq V\_{m}$.

— На шаге $m - 1 \to m$ присоединим к $\vec{D}\_{m-1}^{\ast}$ узел $V\_{m} = \Psi^{m}(c)$ точной глубины $m$ (например, левым присоединением $V\_{m} \triangleright \vec{D}\_{m-1}^{\ast}$), удерживая в слое $D\_{m}^{\ast}$ пару $(a, U\_{m-1})$. В активном носителе $V\_{m}$ сосуществуют $U\_{m-1} = \Psi^{m-1}(a \cdot b)$ и $V\_{m} = \Psi^{m}(c)$ (оба точной глубины $m$). Их взаимные произведения $U\_{m-1} \cdot V\_{m} = \Psi^{m-1}((a \cdot b) \cdot (a \cdot c))$ и $V\_{m} \cdot U\_{m-1} = \Psi^{m-1}((a \cdot c) \cdot (a \cdot b))$ сдвинуты по числу итераций $\Psi$, не сопоставляются с $\mathrm{(R1)}$ и нормализуются в режим $\Omega\_{1} \notin \mathcal{F}\_{2}$, поэтому полученная клика $\vec{D}\_{m}^{\ast} = w[\vec{D}\_{0}^{\ast}(a, a)] \neq \bot$ когерентна.

— Поскольку на шаге $m - 1 \to m$ при левом присоединении $V\_{m} \triangleright \vec{D}\_{m-1}^{\ast}$ пара $(a, U\_{m-1})$ в слой $D\_{m}^{\ast}$ не входила, уточним конструкцию: при $m \ge 2$ на шагах $1 \le r \le m - 1$ применяем $\triangleleft U\_{r-1}$ (получая $(a, U\_{m-2}) \in D\_{m-1}^{\ast}$ и $U\_{m-1} \in \mathrm{Glue}(D\_{m-1}^{\ast}) \subseteq V\_{m}$), а на шаге $m - 1 \to m$ фиксируем в слое $D\_{m}^{\ast}$ как $(a, U\_{m-1})$, так и $V\_{m}$ (либо рассматриваем горизонт $m + 1$ для пары $(U\_{m-1}, V\_{m-1}) \in \Delta\_{m}$, где $(a, U\_{m-2}) \in D\_{m-1}^{\ast}$ уже лежит в слое $m-1$, $V\_{m-1} \in V\_{m-1} \subseteq V\_{m}$ введён на шаге $m-2 \to m-1$, а на шаге $m-1 \to m$ склейка $U\_{m-1} = a \cdot U\_{m-2} \in \mathrm{Glue}(D\_{m-1}^{\ast}) \subseteq V\_{m}$ сталкивается с $V\_{m-1}$ и обрушивает клику в $\bot$ на уровне $m$).

(3) Над $\vec{D}\_{0}^{\ast}(b, b)$ с $V\_{0} = \{b\}$ и $U\_{0} = a \cdot b$ глубины $1$ имеем $E\_{1}^{L} = \{(a \cdot b, b)\}$ и $E\_{1}^{R} = \{(b, a \cdot b)\}$; в обоих случаях атом $c$ отсутствует, клики принадлежат $\mathfrak{K}\_{1}(\mathcal{F}\_{2})$ ($\neq \bot$), но их слои $D\_{1}^{\ast}$ различны.

Над $\vec{D}\_{0}^{\ast}(a, a)$ при последовательном присоединении $U\_{0} = a \cdot b$ (глубины $1$) и $V\_{2} = \Psi^{2}(c)$ (глубины $2$) выбор правого первого шага $(\vec{D}\_{0}^{\ast}(a, a) \triangleleft U\_{0})$ вводит $(a, U\_{0}) \in D\_{1}^{\ast}$, порождая на уровне $2$ упакованный узел $U\_{1} = a \cdot U\_{0} = \Psi^{1}(a \cdot b) \in \mathrm{Glue}(D\_{1}^{\ast}) \subseteq V\_{2}$ (аналогично эффекту выравнивания итераций в пункте (2)), что приводит при добавлении $V\_{2}$ к тупику $\bot$; напротив, левый первый шаг $(U\_{0} \triangleright \vec{D}\_{0}^{\ast}(a, a))$ вводит $(U\_{0}, a) \in D\_{1}^{\ast}$, порождая неупакованный узел $U\_{0} \cdot a = (a \cdot b) \cdot a \in \mathrm{Glue}(D\_{1}^{\ast})$, который не образует с $V\_{2} = a \cdot (a \cdot c)$ редексов $\mathrm{(R1)}$ или $\mathrm{(R2)}$ и сохраняет когерентность клики ($\neq \bot$).

При сдвиге в $\mathcal{F}\_{3}$ имеем $\mathcal{T}\_{0}(\mathcal{F}\_{3}) = \{b, c\}$ [\[Теорема IX.2\]](#thm-IX-2), а над алфавитом $\{b, c\}$ не действует ни одно правило редукции в $e$ ($\mathcal{D}\_{\mathcal{F}\_{3}} = \mathcal{T}\_{\infty}(\mathcal{F}\_{3}) \times \mathcal{T}\_{\infty}(\mathcal{F}\_{3})$), поэтому любое согласованное слово над непустой базовой кликой сохраняет когерентность на всех горизонтах. $\square$

#### <span class="accent">— [Теорема XI.1]</span>
{: .courier #thm-XI-1}

В минимальной итеративной модели $\mathcal{R}$ при фильтре $\mathcal{F}\_{2} = \{\Omega\_{4}\}$ для любой нетупиковой клики $\vec{D}\_{k}^{\ast} \in \mathfrak{K}\_{k}(\mathcal{F}\_{2})$ ($k \ge 0$) с непустым активным носителем $V\_{k}(\vec{D}\_{k}^{\ast}) \neq \varnothing$, во всех термах которого отсутствует вхождение генератора $c$ ($\forall \tau \in V\_{k}(\vec{D}\_{k}^{\ast}),\ \neg\mathrm{has}\_{c}(\tau)$):

(а) Неисчерпаемость ситуационной открытости: на каждом горизонте $j \ge k$ вдоль допустимой ветви сборки в дереве $\mathcal{W}(\vec{D}\_{k}^{\ast})$ одновременно ситуационно открыты как минимум четыре попарно различных элементарных акта сборки: $U\_{j} \triangleright$, $\triangleleft U\_{j}$, $b^{(j+1)} \triangleright$ и $\triangleleft b^{(j+1)}$, где $U\_{j} = \Psi^{j}(a \cdot b)$, а $b^{(j+1)}$ — нейтральная башня глубины $j+1$ над $\{b\}$.

(б) Отсутствие позитивной предопределённости будущих связей: для любого горизонта $m \ge 1$ множество новых вынужденных связок на глубине $k+m$ тождественно пусто: $I\_{m}(\vec{D}\_{k}^{\ast}) = D\_{k}^{\ast}$ (режим полной структурной открытости $I\_{m}(\vec{D}\_{k}^{\ast}) = D\_{k}^{\ast} \subsetneq D\_{m}(\vec{D}\_{k}^{\ast})$).

(в) Конструктивная реализация активного ядра: дерево допустимых слов $\mathcal{W}(\vec{D}\_{k}^{\ast})$ содержит совершенную бесконечно ветвящуюся подструктуру слов, и каждая бесконечная ветвь в этой подструктуре однозначно определяет точку глобального активного ядра $\mathrm{Coh}\_{\mathrm{act}}(\mathcal{M}, \mathcal{F}\_{2})$ [\[Определение X.2\]](#def-X-2) без привлечения Аксиомы Выбора.

***<span class="accent">Доказательство</span>***.

(1) Множество термов над алфавитом $\{a, b\}$ (удовлетворяющих $\neg\mathrm{has}\_{c}$) замкнуто относительно операции столкновения $(\cdot)$ и редукций правил $\mathrm{(R2)}$ и $\mathrm{(Abs)}$ (из доказательства для [\[Теорема IX.1\]](#thm-IX-1)), тогда как единственное правило попадания в поглотитель $e$ — правило $\mathrm{(R1)}$: $(a \cdot b) \cdot c \to e$ — требует правого листа $c$ и никогда не срабатывает на таких термах. Следовательно, любое столкновение двух термов со свойством $\neg\mathrm{has}\_{c}$ нормализуется в режим $\Omega\_{1} \notin \mathcal{F}\_{2}$ и принадлежит $\mathcal{D}\_{\mathcal{F}\_{2}}$.

(2) Индукцией по $j \ge k$: если $V\_{j} \neq \varnothing$ и $\forall \tau \in V\_{j},\ \neg\mathrm{has}\_{c}(\tau)$, то оба терма $U\_{j} = \Psi^{j}(a \cdot b)$ и $b^{(j+1)}$ имеют точную глубину $j+1$ и удовлетворяют $\neg\mathrm{has}\_{c}$. Поэтому все четыре множества $E\_{j+1}^{L}(U\_{j}, \vec{D}\_{j}^{\ast})$, $E\_{j+1}^{R}(\vec{D}\_{j}^{\ast}, U\_{j})$, $E\_{j+1}^{L}(b^{(j+1)}, \vec{D}\_{j}^{\ast})$ и $E\_{j+1}^{R}(\vec{D}\_{j}^{\ast}, b^{(j+1)})$ непусты и попарно различны (в частности, при $V\_{j} = \{v\}$ пары $(U\_{j}, v)$ и $(v, U\_{j})$ различны в силу $\mathrm{depth}(U\_{j}) = j+1 > \mathrm{depth}(v)$).

В каждом из четырёх случаев новый активный носитель $V\_{j+1} = \mathrm{End}(D\_{j+1}^{\ast}) \cup \mathrm{Glue}(D\_{j}^{\ast})$ непуст и состоит исключительно из термов со свойством $\neg\mathrm{has}\_{c}$, откуда $\vec{D}\_{j+1}^{\ast} \in \mathfrak{K}\_{j+1}(\mathcal{F}\_{2})$ и $D\_{j}^{\ast} \subsetneq D\_{j+1}^{\ast}$. Все четыре акта ситуационно открыты [\[Определение XI.3\]](#def-XI-3).

(3) Фиксируем $m \ge 1$. Выберем в $\mathcal{W}\_{m}(\vec{D}\_{k}^{\ast})$ две ветви: ветвь $w\_{U} = (U\_{k} \triangleright, U\_{k+1} \triangleright, \dots, U\_{k+m-1} \triangleright)$ и ветвь $w\_{b} = (b^{(k+1)} \triangleright, b^{(k+2)} \triangleright, \dots, b^{(k+m)} \triangleright)$. По индуктивной лемме сохранения свойства $\neg\mathrm{has}\_{c}$ из пункта (1) доказательства каждое промежуточное состояние вдоль ветвей $w\_{U}$ и $w\_{b}$ принадлежит соответствующему слою $\mathfrak{K}\_{j}(\mathcal{F}\_{2})$ ($\neq \bot$), поэтому оба слова $w\_{U}$ и $w\_{b}$ принадлежат $\mathcal{W}\_{m}(\vec{D}\_{k}^{\ast})$.

На каждом уровне $r$ ($k + 1 \le r \le k + m$) новые пары ветви $w\_{U}$ имеют вид $(U\_{r-1}, v)$, где левая компонента содержит генератор $a$, а новые пары ветви $w\_{b}$ имеют вид $(b^{(r)}, v')$, где левая компонента не содержит генератора $a$. Следовательно, множества добавленных рёбер $D\_{k+m}^{\ast}(w\_{U}[\vec{D}\_{k}^{\ast}]) \setminus D\_{k}^{\ast}$ и $D\_{k+m}^{\ast}(w\_{b}[\vec{D}\_{k}^{\ast}]) \setminus D\_{k}^{\ast}$ дизъюнктны, откуда $I\_{m}(\vec{D}\_{k}^{\ast}) \subseteq D\_{k+m}^{\ast}(w\_{U}[\vec{D}\_{k}^{\ast}]) \cap D\_{k+m}^{\ast}(w\_{b}[\vec{D}\_{k}^{\ast}]) = D\_{k}^{\ast}$. Обратное включение $D\_{k}^{\ast} \subseteq I\_{m}(\vec{D}\_{k}^{\ast})$ выполняется по согласованности слоёв. При этом $D\_{m}(\vec{D}\_{k}^{\ast})$ содержит обе непересекающиеся добавки и строго шире $D\_{k}^{\ast}$.

(4) Бесконечная последовательность клик $\vec{D}\_{k}^{\ast}, \vec{D}\_{k+1}^{\ast}, \vec{D}\_{k+2}^{\ast}, \dots$, порождаемая бесконечной ветвью над указанным семейством открытых операторов, удовлетворяет условиям согласованности сужения и локальной когерентности [\[Определение X.1\]](#def-X-1) на каждом шаге и конструктивно задаёт глобальное ядро $D^{\ast} = (D\_{j}^{\ast})\_{j \ge 0} \in \mathrm{Coh}(\mathcal{M}, \mathcal{F}\_{2})$ со строгим ростом слоёв $D\_{j}^{\ast} \subsetneq D\_{j+1}^{\ast}$ для всех $j \ge k$, то есть $D^{\ast} \in \mathrm{Coh}\_{\mathrm{act}}(\mathcal{M}, \mathcal{F}\_{2})$. $\square$

#### <span class="accent">— [Замечание XI.1]</span>
{: .courier #rem-XI-1}

Композиция операторных символов в словах сборки $w = (c\_{1}, \dots, c\_{m})$ [\[Определение XI.3\]](#def-XI-3) как последовательное применение частичных отображений на пространстве состояний $\mathfrak{S}(\mathcal{M}, \mathcal{F})$ ассоциативна: $(w\_{1} \cdot w\_{2})[\vec{D}\_{k}^{\ast}] = w\_{2}\big[w\_{1}[\vec{D}\_{k}^{\ast}]\big]$.

Некоммутативность и неассоциативность проявляются на двух уровнях:

(1) В неперестановочности самих полярных актов: $\tau\_{1} \triangleright (\vec{D}\_{k}^{\ast} \triangleleft \tau\_{2}) \neq (\tau\_{1} \triangleright \vec{D}\_{k}^{\ast}) \triangleleft \tau\_{2}$. Например, над базовой кликой $\vec{D}\_{0}^{\ast}(a, a)$ для фиксированной пары узлов $\tau\_{1} = a \cdot b$ и $\tau\_{2} = a \cdot c$ глубины $1$ порядок и направление присоединений радикально меняют исход: последовательность $\big((\vec{D}\_{0}^{\ast}(a, a) \triangleleft (a \cdot b)) \triangleleft \Psi^{2}(c)\big)$ (где на шаге $0 \to 1$ правое присоединение $a \cdot b$ порождает упаковку $U\_{1} = \Psi^{1}(a \cdot b) \in \mathrm{Glue}(D\_{1}^{\ast}) \subseteq V\_{2}$) при последующем столкновении с $V\_{1} = a \cdot c$ приводит к тупику $\bot$, тогда как перестановка направления первого шага $\big(((a \cdot b) \triangleright \vec{D}\_{0}^{\ast}(a, a)) \triangleleft \Psi^{2}(c)\big)$ сохраняет когерентность ($\neq \bot$) за счёт того, что на первом горизонте в слое $D\_{1}^{\ast}$ формируется левая пара $(a \cdot b, a)$ вместо правой $(a, a \cdot b)$.

(2) В чувствительности к скобочной группировке при слиянии узлов внутри неассоциативной среды $(\mathcal{M}, \cdot)$, где присоединение $((\tau\_{1} \cdot \tau\_{2}) \cdot \tau\_{3}) \triangleright \vec{D}\_{k}^{\ast}$ приводит в тупик $\bot$, тогда как $(\tau\_{1} \cdot (\tau\_{2} \cdot \tau\_{3})) \triangleright \vec{D}\_{k}^{\ast}$ сохраняет когерентность.

При этом на каждом шаге $k \to k+1$ все ситуационно открытые акты из $\mathcal{W}\_{1}(\vec{D}\_{k}^{\ast})$ одинаково удовлетворяют кликовой проверке $\mathfrak{K}\_{k+1}(\mathcal{F})$ и полярным остаткам $V\_{k}^{\triangleleft\_{\mathcal{D}\_{\mathcal{F}}}}$ и $V\_{k}^{\triangleright\_{\mathcal{D}\_{\mathcal{F}}}}$, так что внутренние операторы Галуа и ситуационные модальности клики $\vec{D}\_{k}^{\ast}$ не содержат правила отбора между ситуационно открытыми ветвями.

---

Х
