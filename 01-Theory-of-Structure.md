---
layout: default
title: Глава 1
banner_title: "Глава 1.<br>Теория Структуры"
banner_color: "#1e0722"
banner_border: "#120414"
nav_color: "#4a1442"
accent_color: "#741b47"
next_url: /02-Theory-of-Formalism.html
next_title: "Глава 2. Теория Формализма"
next_color: "#0f4538"
---

### **Раздел I. Искусственная артикуляция**
{: .accent #prt-I}

#### <span class="accent">— [Определение I.1]</span>
{: .courier #def-I-1}

Пусть $\Sigma = \{1,2,3,4,5,6\}$ — конечный алфавит сортов в теории множеств Цермело-Френкеля (ZF).

#### <span class="accent">— [Определение I.2]</span>
{: .courier #def-I-2}

Пусть $\mathcal{G} = (\Sigma,\mathcal{F})$ — полиадическая сигнатура, где $\mathcal{F}$ — множество из шести генераторов (1-ячеек). Каждый генератор имеет профиль сортов $\alpha\_{i}: i \to j\_{i} \otimes k\_{i} \otimes l\_{i}$, $i, j\_{i}, k\_{i}, l\_{i} \in \Sigma$, где индексы $j\_{i}, k\_{i}, l\_{i}$ зависят от $i$ согласно таблице:

$$
\mathcal{F} = \{\, 1 \xrightarrow{\alpha_{1}} 2\otimes 3\otimes 4,\quad 2 \xrightarrow{\alpha_{2}} 1\otimes 3\otimes 5,\quad 3 \xrightarrow{\alpha_{3}} 1\otimes 2\otimes 6,\quad 4 \xrightarrow{\alpha_{4}} 5\otimes 6\otimes 1,\quad 5 \xrightarrow{\alpha_{5}} 4\otimes 6\otimes 2,\quad 6 \xrightarrow{\alpha_{6}} 4\otimes 5\otimes 3 \,\}
$$

#### <span class="accent">— [Определение I.3]</span>
{: .courier #def-I-3}

Оператор искусственной инициализации $\mathcal{I}\_{art}$ сопоставляет сигнатуре $\mathcal{G} = (\Sigma, \mathcal{F})$ свободный строгий $\Sigma$-цветный симметричный моноидальный PROP $\mathbf{C} = \mathrm{FreePROP}\_{\Sigma}(\mathcal{G})$, порождённый множеством сортов $\Sigma$ и множеством порождающих $1$-ячеек $\mathcal{F}$ [\[Определение I.2\]](#def-I-2) без дополнительных соотношений на генераторы $\mathcal{F}$ сверх аксиом строгого симметричного моноидального PROP.

#### <span class="accent">— [Лемма I.1]</span>
{: .courier #lem-I-1}

Множество объектов ($0$-ячеек) категории $\mathbf{C}$ совпадает со свободным строгим моноидом $\Sigma^{\ast}$ всех конечных слов над алфавитом $\Sigma$ с единицей $\varepsilon$ и операцией конкатенации $\otimes$.

***<span class="accent">Доказательство</span>***.

По аксиомам строгого $\Sigma$-цветного симметричного моноидального PROP [\[Определение I.3\]](#def-I-3) множество $0$-ячеек порождается множеством сортов $\Sigma$ и бинарной операцией $\otimes$, удовлетворяющей строгой ассоциативности $(A \otimes B) \otimes C = A \otimes (B \otimes C)$ и строгой унитальности $A \otimes \varepsilon = \varepsilon \otimes A = A$ без иных отождествлений на словах. Следовательно, $0$-ячейки находятся во взаимно однозначном соответствии с конечными словами над $\Sigma$. $\square$

#### <span class="accent">— [Лемма I.2]</span>
{: .courier #lem-I-2}

Для любых сортов $i, j \in \Sigma$ структурные изоморфизмы симметрии $\sigma\_{i, j}: i \otimes j \to j \otimes i$ являются каноническими $1$-ячейками строгого симметричного моноидального PROP $\mathbf{C}$, не зависящими от выбора порождающей таблицы $\mathcal{F}$.

***<span class="accent">Доказательство</span>***.

В определении строгого $\Sigma$-цветного симметричного моноидального PROP $\mathbf{C}$ [\[Определение I.3\]](#def-I-3) симметрии $\sigma\_{A, B}: A \otimes B \to B \otimes A$ входят в состав структурных морфизмов самой симметричной моноидальной категории, подчиняющихся аксиомам когерентности ($\sigma\_{B, A} \circ \sigma\_{A, B} = \mathrm{id}\_{A \otimes B}$, гексагональным тождествам и естественности), и однозначно порождаются элементарными транспозициями $\sigma\_{i, j}$ для $i, j \in \Sigma$ независимо от множества свободных генераторов $\mathcal{F}$. $\square$

#### <span class="accent">— [Замечание I.1]</span>
{: .courier #rem-I-1}

Конкретный порядок множителей в кодомене $\alpha\_{i}$ — часть выбранной презентации $\mathcal{F}$. Симметрии $\sigma$ дают канонические изоморфизмы между разными порядками, но $\sigma \circ \alpha\_{i} \neq \alpha\_{i}$: перестановка меняет сам морфизм. Разные порядки дают канонически изоморфные PROP, но не равные морфизмы. Порядок — часть выбора презентации, не канонический инвариант.

#### <span class="accent">— [Замечание I.2]</span>
{: .courier #rem-I-2}

Неориентированный граф инцидентности сигнатуры $\mathcal{F}$ (с множеством вершин $\Sigma$ и рёбрами $\{i, j\}$ при $j \in \{j\_{i}, k\_{i}, l\_{i}\}$) изоморфен графу треугольной призмы $P\_{3}$; в силу $3$-регулярности $P\_{3}$ и попарной различности выходных сортов каждого $\alpha\_{i}$ сигнатура $\mathcal{G}$ восстанавливается по графу $P\_{3}$ однозначно с точностью до изоморфизма неупорядоченных ориентированных $3$-гиперграфов (с группой автоморфизмов $D\_{3} \times \mathbb{Z}\_{2}$ порядка $12$).

***<span class="accent">Доказательство</span>***.

(1) Из таблицы [\[Определение I.2\]](#def-I-2) непосредственно проверяется симметричность отношения инцидентности ($j \in \{j\_{i}, k\_{i}, l\_{i}\} \iff i \in \{j\_{j}, k\_{j}, l\_{j}\}$): вершины $\{1, 2, 3\}$ образуют $3$-цикл, вершины $\{4, 5, 6\}$ образуют непересекающийся с ним $3$-цикл, а пары $\{1, 4\}$, $\{2, 5\}$, $\{3, 6\}$ задают совершенное паросочетание между ними, что в точности определяет граф треугольной призмы $P\_{3}$.

(2) Так как $P\_{3}$ является $3$-регулярным графом без петель и кратных рёбер ($\lvert N(i) \rvert = 3$ для каждого $i \in \Sigma$), а каждый генератор $\alpha\_{i}$ имеет ровно три попарно различных выходных сорта, неупорядоченное множество выходов $\{j\_{i}, k\_{i}, l\_{i}\}$ однозначно совпадает с окрестностью $N(i)$ в $P\_{3}$, а группа автоморфизмов гиперграфа $\mathcal{G}$ совпадает с $\mathrm{Aut}(P\_{3}) \cong D\_{3} \times \mathbb{Z}\_{2}$. $\square$

#### <span class="accent">— [Теорема I.1]</span>
{: .courier #thm-I-1}

Категория $\mathbf{C}$ обладает универсальным свойством инициальности: для любого $\mathcal{G}$-размеченного $\Sigma$-цветного строгого симметричного моноидального PROP $\mathbf{D}$ (оснащённого выделенным набором $1$-ячеек $\{\alpha'\_{i}: i \to j\_{i} \otimes k\_{i} \otimes l\_{i}\}\_{i \in \Sigma}$) существует единственный строгий симметричный моноидальный функтор $F: \mathbf{C} \to \mathbf{D}$, тождественный на множестве сортов ($F(i) = i$ для всех $i \in \Sigma$) и переводящий $\alpha\_{i} \mapsto \alpha'\_{i}$ для каждого $i \in \Sigma$.

***<span class="accent">Доказательство</span>***.

(1) Поскольку $F$ является строгим моноидальным функтором и $F(i) = i$ на всех порождающих $0$-ячейках $i \in \Sigma$, его действие на все объекты $\Sigma^{\ast}$ однозначно задаётся формулой $F(i\_{1} \otimes \dots \otimes i\_{m}) = i\_{1} \otimes \dots \otimes i\_{m}$ [\[Лемма I.1\]](#lem-I-1). Каждый морфизм в $\mathbf{C}$ представляется в виде композиции по $\circ$ и $\otimes$ из тождественных морфизмов $\mathrm{id}\_{i}$, структурных симметрий $\sigma\_{i, j}^{\mathbf{C}}$ и порождающих генераторов $\alpha\_{i}$.

(2) На порождающих образ однозначно фиксирован условиями $F(\mathrm{id}\_{i}) = \mathrm{id}\_{i}$, $F(\sigma\_{i, j}^{\mathbf{C}}) = \sigma\_{i, j}^{\mathbf{D}}$ и $F(\alpha\_{i}) = \alpha'\_{i}$. Так как $\mathbf{D}$ само является строгим симметричным моноидальным PROP и в нём выполняются все соотношения конгруэнции, определяющей $\mathbf{C}$, продолжение отображения на составные термы по правилам $F(g \circ f) = F(g) \circ F(f)$ и $F(f \otimes g) = F(f) \otimes F(g)$ корректно определено на классах эквивалентности морфизмов и единственно. $\square$

#### <span class="accent">— [Следствие I.1]</span>
{: .courier #cor-I-1}

$\mathbf{C}$ — свободный синтаксический PROP. Его модели в произвольной симметричной моноидальной категории $\mathbf{V}$ — симметричные моноидальные функторы $\mathbf{C} \to \mathbf{V}$. На данном этапе ни $\mathbf{V}$, ни конкретный функтор не зафиксированы.

***<span class="accent">Доказательство</span>***.

Соотношения не задаются [\[Определение I.3\]](#def-I-3); $\mathbf{C}$ инициальный в категории $\mathcal{G}$-размеченных PROP [\[Теорема I.1\]](#thm-I-1), но универсальное свойство не фиксирует целевую категорию $\mathbf{V}$.

Следовательно, ни модель $\mathbf{C} \to \mathbf{V}$, ни $\mathbf{V}$ не входят в определение $\mathbf{C}$. $\square$

---

#### <span class="accent">— [Интуитивное описание I]</span>
{: .courier}

**1. <span class="accent">С чего начали и почему</span>?**

Начали с чистого синтаксиса: конечный алфавит $\Sigma$ и шесть генераторов $\alpha\_{i}: i \to j\_{i}\otimes k\_{i}\otimes l\_{i}$. Никакой семантики, никакой модели, никакой категории алгебр. Причина: если начать с семантики, она войдёт в определение $\mathbf{C}$, чего мы избегаем. Формализм не запрещает ввести семантику позже.

**2. <span class="accent">Какие шаги выполнили</span>?**

(а) Построили свободный $\Sigma$-цветной PROP $\mathbf{C} = \mathrm{FreePROP}\_{\Sigma}(\mathcal{G})$.

(б) Установили: объекты $\mathbf{C}$ — слова над $\Sigma$ [\[Лемма I.1\]](#lem-I-1);

симметрии $\sigma\_{i,j}$ каноничны, порядок множителей — часть презентации [\[Лемма I.2\]](#lem-I-2), [\[Замечание I.1\]](#rem-I-1);

$\mathbf{C}$ инициальный в категории $\mathcal{G}$-размеченных $\Sigma$-цветных PROP [\[Теорема I.1\]](#thm-I-1);

модели $\mathbf{C}$ в произвольной $\mathbf{V}$ — симметричные моноидальные функторы, ни $\mathbf{V}$, ни функтор не зафиксированы [\[Следствие I.1\]](#cor-I-1).

**3. <span class="accent">К чему пришли</span>?**

Получили чисто синтаксический объект $\mathbf{C}$, который:

(а) Определён конечными данными $(\Sigma,\mathcal{F})$.

(б) Инициальный в категории $\mathcal{G}$-размеченных PROP.

(в) Не содержит семантики.

(г) Имеет модели в любой SMC $\mathbf{V}$, но конкретная модель не зафиксирована.

**4. <span class="accent">Что это значит сейчас</span>?**

$\mathbf{C}$ не содержит ни булевой алгебры, ни идеала, ни коалгебры, ни топологии, ни динамики. Сейчас $\mathbf{C}$ полон как свободный PROP.

---

### **Раздел II. Брунновость**
{: .accent #prt-II}

#### <span class="accent">— [Определение II.1]</span>
{: .courier #def-II-1}

Семантический функтор $\mathrm{Sem}: \mathbf{C} \to \mathbf{BoolAlg}$ — симметричный моноидальный функтор из свободного $\Sigma$-цветного PROP $\mathbf{C}$ ([Раздел I](#prt-I)) в категорию $\mathbf{BoolAlg}$ коммутативных идемпотентных $\mathbb{F}\_{2}$-алгебр с единицей (тензор $\otimes\_{\mathbb{F}\_{2}}$ — копроизведение в $\mathbf{BoolAlg}$):

(а) На объектах: $\mathrm{Sem}(i) = \mathbb{F}\_{2}[x\_{i}]/(x\_{i}^{2} - x\_{i})$ для $i \in \Sigma$; $\mathrm{Sem}(i\_{1} \otimes \dots \otimes i\_{n}) = \mathrm{Sem}(i\_{1}) \otimes\_{\mathbb{F}\_{2}} \dots \otimes\_{\mathbb{F}\_{2}} \mathrm{Sem}(i\_{n})$;

(б) На морфизмах: $\mathrm{Sem}(\alpha\_{i}): \mathrm{Sem}(i) \to \mathrm{Sem}(j\_{i}) \otimes \mathrm{Sem}(k\_{i}) \otimes \mathrm{Sem}(l\_{i})$ — гомоморфизм $\mathbb{F}\_{2}$-алгебр, заданный $x\_{i} \mapsto x\_{j\_{i}} \otimes x\_{k\_{i}} \otimes x\_{l\_{i}}$.

Корректность: $\mathrm{Sem}(i)$ — свободная идемпотентная $\mathbb{F}\_{2}$-алгебра на одной образующей $x\_{i}$; гомоморфизм из свободной алгебры однозначно определяется значением на образующей.

#### <span class="accent">— [Определение II.2]</span>
{: .courier #def-II-2}

Булево кольцо $B\_{6} := \mathrm{Sem}(1 \otimes 2 \otimes 3 \otimes 4 \otimes 5 \otimes 6) = \mathbb{F}\_{2}[x\_{1},\dots,x\_{6}]/\langle x\_{i}^{2} - x\_{i}\rangle\_{i=1}^{6}$.

Элементы $B\_{6}$ — функции $\mathbb{F}\_{2}^{6} \to \mathbb{F}\_{2}$, то есть $B\_{6} \cong \mathbb{F}\_{2}^{64}$.

#### <span class="accent">— [Определение II.3]</span>
{: .courier #def-II-3}

Для каждого $r \in \Sigma$ обозначим через $\iota\_{r}: \mathrm{Sem}(r) \hookrightarrow B\_{6}$ каноническое вложение $r$-го тензорного множителя в копроизведение $B\_{6} = \bigotimes\_{m=1}^{6} \mathrm{Sem}(m)$, а через $\iota\_{j\_{i}, k\_{i}, l\_{i}}: \mathrm{Sem}(j\_{i}) \otimes \mathrm{Sem}(k\_{i}) \otimes \mathrm{Sem}(l\_{i}) \hookrightarrow B\_{6}$ — индуцированное универсальным свойством копроизведения вложение тройки множителей. Идеалом ограничений $I \subset B\_{6}$ называется идеал, порождённый элементами $\iota\_{j\_{i}, k\_{i}, l\_{i}}\big(\mathrm{Sem}(\alpha\_{i})(x\_{i})\big) - \iota\_{i}(x\_{i}) = x\_{j\_{i}} x\_{k\_{i}} x\_{l\_{i}} - x\_{i}, \quad i \in \Sigma$.

#### <span class="accent">— [Определение II.4]</span>
{: .courier #def-II-4}

Оператор состояния $T\_{\mathcal{G}}: \mathbb{F}\_{2}^{6} \to \mathbb{F}\_{2}^{6}$, $T\_{\mathcal{G}}(v)\_{i} = v\_{j\_{i}}v\_{k\_{i}}v\_{l\_{i}}$. Тогда $\mathrm{Fix}(T\_{\mathcal{G}}) = \{v \in \mathbb{F}\_{2}^{6} : T\_{\mathcal{G}}(v) = v\} = V(I)$ — точное равенство.

#### <span class="accent">— [Замечание II.1]</span>
{: .courier #rem-II-1}

В кольце многочленов $\mathbb{F}\_{2}[x\_{1}, \dots, x\_{6}]$ идеал $J$, порождённый теми же шестью многочленами $x\_{i} + x\_{j\_{i}} x\_{k\_{i}} x\_{l\_{i}}$, не радикален: например, $x\_{1} + x\_{4} \in \sqrt{J} \setminus J$ (на многообразии $V(J) = \{\mathbf{0}, \mathbf{1}\}$ выполнено $x\_{1} + x\_{4} = 0$, однако $x\_{1} + x\_{4} \notin J$, так как над квадратичным расширением $\mathbb{F}\_{4} = \mathbb{F}\_{2}[\omega]$ ($\omega^{2} + \omega + 1 = 0$) точка $(\omega, \omega, \omega, \omega^{2}, \omega^{2}, \omega^{2}) \in \mathbb{F}\_{4}^{6}$ обнуляет все шесть образующих $J$, но даёт $x\_{1} + x\_{4} = \omega + \omega^{2} = 1 \neq 0$). В булевом кольце $B\_{6}$ всякий идеал $I = J B\_{6}$ радикален, поскольку $a^{2} = a$ для всех $a \in B\_{6}$.

#### <span class="accent">— [Теорема II.1]</span>
{: .courier #thm-II-1}

$V(I) = \{\mathbf{0}, \mathbf{1}\}$.

***<span class="accent">Доказательство</span>***.

По определению $T\_{\mathcal{G}}(v)\_{i} = v\_{j\_{i}} v\_{k\_{i}} v\_{l\_{i}}$ единица распространяется вдоль направления исходящих гипердуг ($v\_{i} = 1 \implies v\_{j\_{i}} = v\_{k\_{i}} = v\_{l\_{i}} = 1$), а нуль — против направления дуг ($v\_{j\_{i}} = 0 \implies v\_{i} = 0$). Если $v \in \mathrm{Fix}(T\_{\mathcal{G}})$ и $v \neq \mathbf{0}$, то существует вершина $s \in \Sigma$ с $v\_{s} = 1$; в силу сильной связности орграфа выходов $\mathcal{G}$ (из $s$ достижима любая вершина $\Sigma$) единица распространяется на все координаты, откуда $v = \mathbf{1}$. Следовательно, $\mathrm{Fix}(T\_{\mathcal{G}}) = \{\mathbf{0}, \mathbf{1}\}$. $\square$

#### <span class="accent">— [Замечание II.2]</span>
{: .courier #rem-II-2}

Доказательство [Теоремы II.1](#thm-II-1) использует только сильную связность $\mathcal{G}$ и конъюнктивную форму уравнений. Самоссылки не исключаются. Для конкретной таблицы $\mathcal{F}$ самоссылок нет, но это частное комбинаторное свойство, не необходимое для теоремы.

#### <span class="accent">— [Следствие II.1]</span>
{: .courier #cor-II-1}

В $B\_{6}$:

$$
I = \langle x_{1} + x_{6},\; x_{2} + x_{6},\; x_{3} + x_{6},\; x_{4} + x_{6},\; x_{5} + x_{6} \rangle
$$

***<span class="accent">Доказательство</span>***.

(1) $B\_{6} \cong \mathbb{F}\_{2}^{64}$ (произведение копий $\mathbb{F}\_{2}$ по точкам $\mathbb{F}\_{2}^{6}$).

(2) Всякий идеал в $B\_{6}$ радикален [\[Замечание II.1\]](#rem-II-1); $V(I) = \{\mathbf{0}, \mathbf{1}\}$ [\[Теорема II.1\]](#thm-II-1).

(3) Многочлен $x\_{i} + x\_{6}$ обращается в нуль на обеих точках, по радикальности $I = I(V(I)) = \langle x\_{i} + x\_{6}\rangle\_{i=1}^{5}$. $\square$

#### <span class="accent">— [Определение II.5]</span>
{: .courier #def-II-5}

Комбинаторной $3$-сетью называется конечный функциональный ориентированный $3$-гиперграф $\mathcal{H}$ на множестве вершин $\Sigma$ (в котором из каждой вершины $i \in \Sigma$ исходит ровно одно гиперребро с упорядоченной тройкой целей $(j\_{i}, k\_{i}, l\_{i})$), оснащённый конъюнктивным оператором состояния $T\_{\mathcal{H}}: \mathbb{F}\_{2}^{\Sigma} \to \mathbb{F}\_{2}^{\Sigma}$, $T\_{\mathcal{H}}(v)\_{i} := v\_{j\_{i}} v\_{k\_{i}} v\_{l\_{i}}$. Комбинаторная $3$-сеть называется брунновой, если множество её неподвижных точек состоит ровно из двух полюсов: $\mathrm{Fix}(T\_{\mathcal{H}}) = \{\mathbf{0}, \mathbf{1}\}$.

#### <span class="accent">— [Теорема II.2]</span>
{: .courier #thm-II-2}

Сигнатура $\mathcal{G}$ из [Раздела I](#prt-I) является брунновой 3-сетью.

***<span class="accent">Доказательство</span>***.

(1) Функциональность и сильная связность $\mathcal{G}$ — [\[Определение I.2\]](#def-I-2) и [\[Замечание I.2\]](#rem-I-2) (граф инцидентности $P\_{3}$ связен, а отношение инцидентности симметрично).

(2) Конъюнктивная форма оператора $T\_{\mathcal{G}}$ — по построению [\[Определение II.3\]](#def-II-3) и [\[Определение II.4\]](#def-II-4).

(3) $\mathrm{Fix}(T\_{\mathcal{G}}) = \{\mathbf{0}, \mathbf{1}\}$ — [\[Теорема II.1\]](#thm-II-1). $\square$

#### <span class="accent">— [Следствие II.2]</span>
{: .courier #cor-II-2}

Для любого $i \in \Sigma$ присоединение одного нуля $I + \langle x\_{i} \rangle = \mathfrak{m}\_{\mathbf{0}}$ даёт максимальный идеал с $V(I + \langle x\_{i} \rangle) = \{\mathbf{0}\}$, а симметричное присоединение одной единицы $I + \langle x\_{i} + 1 \rangle = \mathfrak{m}\_{\mathbf{1}}$ даёт максимальный идеал с $V(I + \langle x\_{i} + 1 \rangle) = \{\mathbf{1}\}$. В обоих случаях фиксация одной координаты однозначно стягивает многообразие решений в один из двух полюсов.

#### <span class="accent">— [Следствие II.3]</span>
{: .courier #cor-II-3}

$$
B_{6}/I \cong \mathbb{F}_{2} \times \mathbb{F}_{2}, \qquad B_{6}/(I + \langle x_{i}\rangle) \cong \mathbb{F}_{2} \quad (i \in \Sigma)
$$

***<span class="accent">Доказательство</span>***.

$V(I) = \{\mathbf{0}, \mathbf{1}\}$ и $B\_{6}$ — произведение копий $\mathbb{F}\_{2}$ по точкам. (2) $B\_{6}/(I + \langle x\_{i}\rangle) \cong \mathbb{F}\_{2}$ [\[Следствие II.2\]](#cor-II-2). $\square$

#### <span class="accent">— [Замечание II.3]</span>
{: .courier #rem-II-3}

Многообразие $V(I + \langle x\_{i}\rangle) = \{\mathbf{0}\}$ — статическое множество общих нулей в смысле алгебраической геометрии, не результат пошагового вычисления.

---

#### <span class="accent">— [Интуитивное описание II]</span>
{: .courier}

**1. <span class="accent">С чего начали и почему</span>?**

Начали с чисто синтаксического $\mathbf{C}$ ([Раздел I](#prt-I)). $\mathbf{C}$ полон как свободный PROP — дефекта нет. Но $\mathbf{C}$ не содержит семантики: ни идемпотентности, ни идеала, ни многообразия. Формализм не запрещает ввести семантизацию — это делается функтором $\mathrm{Sem}$ [\[Определение II.1\]](#def-II-1).

**2. <span class="accent">Какие шаги выполнили</span>?**

(а) Задали функтор $\mathrm{Sem}: \mathbf{C} \to \mathbf{BoolAlg}$ [\[Определение II.1\]](#def-II-1).

(б) Определили $B\_{6} = \mathrm{Sem}(1 \otimes \dots \otimes 6)$ [\[Определение II.2\]](#def-II-2) и идеал $I$ [\[Определение II.3\]](#def-II-3);

определили $T$ с $\mathrm{Fix}(T) = V(I)$ [\[Определение II.4\]](#def-II-4);

установили нерадикальность $I$ в $\mathbb{F}\_{2}[x]$ и радикальность в $B\_{6}$ [\[Замечание II.1\]](#rem-II-1).

(в) Вывели $I = \langle x\_{i} + x\_{6}\rangle$ [\[Следствие II.1\]](#cor-II-1);

установили брунновость $\mathcal{G}$ [\[Теорема II.2\]](#thm-II-2);

коллапс $I + \langle x\_{i}\rangle = \mathfrak{m}$ [\[Следствие II.2\]](#cor-II-2);

фактор $B\_{6}/I \cong \mathbb{F}\_{2}\times\mathbb{F}\_{2}$ [\[Следствие II.3\]](#cor-II-3);

доказали $V(I) = \{\mathbf{0}, \mathbf{1}\}$ [\[Теорема II.1\]](#thm-II-1).

**3. <span class="accent">К чему пришли</span>?**

Получили брунновость: $V(I) = \{\mathbf{0}, \mathbf{1}\}$ («всё или ничего»), $I + \langle x\_{i}\rangle = \mathfrak{m}$ (любой нуль стягивает всё), $B\_{6}/I \cong \mathbb{F}\_{2}\times\mathbb{F}\_{2}$ (два атома). Это точная алгебраическая структура.

**4. <span class="accent">Что это значит сейчас</span>?**

Брунновость — фундамент всей дальнейшей цепи: два полюса $\mathbf{0}, \mathbf{1}$, запрет третьего, коллапс при любом нуле. Статика $B\_{6}$ не даёт коалгебры, вводится копредел.

---

### **Раздел III. Рекурсия**
{: .accent #prt-III}

#### <span class="accent">— [Определение III.1]</span>
{: .courier #def-III-1}

Тензорный эндофунктор $F: \mathbf{BoolAlg} \to \mathbf{BoolAlg}$, $F(X) = X \otimes\_{\mathbb{F}\_{2}} X \otimes\_{\mathbb{F}\_{2}} X$. В $\mathbf{BoolAlg}$ тензор есть копроизведение; $F$ сохраняет фильтрованные копределы.

#### <span class="accent">— [Определение III.2]</span>
{: .courier #def-III-2}

Структурное отображение $\alpha: B\_{6} \to F(B\_{6}) = B\_{6}^{\otimes 3}$ — гомоморфизм $\mathbb{F}\_{2}$-алгебр, заданный на образующих $x\_{i} \mapsto x\_{j\_{i}} \otimes x\_{k\_{i}} \otimes x\_{l\_{i}}$.

Корректность: $\alpha(x\_{i}^{2}) = x\_{j\_{i}}^{2} \otimes x\_{k\_{i}}^{2} \otimes x\_{l\_{i}}^{2} = x\_{j\_{i}} \otimes x\_{k\_{i}} \otimes x\_{l\_{i}} = \alpha(x\_{i})$ в силу идемпотентности $x^{2} = x$ в $B\_{6}$; $\alpha$ продолжается до гомоморфизма на $B\_{6}$.

#### <span class="accent">— [Определение III.3]</span>
{: .courier #def-III-3}

Для $A \in \mathbf{BoolAlg}$ и идеала $J \subset A$:

$$
J^{[n]} := \ker(A^{\otimes n} \twoheadrightarrow (A/J)^{\otimes n}) = \sum_{s=1}^{n} A^{\otimes(s-1)} \otimes J \otimes A^{\otimes(n-s)} \subset A^{\otimes n}.
$$

Канонический изоморфизм $A^{\otimes n}/J^{[n]} \cong (A/J)^{\otimes n}$. В частности, $I^{[3]} = I \otimes B\_{6} \otimes B\_{6} + B\_{6} \otimes I \otimes B\_{6} + B\_{6} \otimes B\_{6} \otimes I$.

#### <span class="accent">— [Лемма III.1]</span>
{: .courier #lem-III-1}

$\alpha$ инъективно.

***<span class="accent">Доказательство</span>***.

(1) Кольцо $B\_{6} \cong \mathbb{F}\_{2}^{64}$ — конечное булево (редуцированное, без нильпотентов); элемент $B\_{6}$ однозначно определяется значениями на $\mathbb{F}\_{2}$-точках (гомоморфизмах алгебр $\chi\_{v}: B\_{6} \to \mathbb{F}\_{2}$, заданных на образующих $\chi\_{v}(x\_{i}) = v\_{i}$ для $v \in \mathbb{F}\_{2}^{6}$). Следовательно, $\alpha$ инъективно тогда и только тогда, когда двойственное отображение $\alpha^{\ast}: (\mathbb{F}\_{2}^{6})^{3} \to \mathbb{F}\_{2}^{6}$, сопоставляющее тройке $(v^{1}, v^{2}, v^{3})$ характер $(\chi\_{v^{1}} \otimes \chi\_{v^{2}} \otimes \chi\_{v^{3}}) \circ \alpha$, сюръективно.

(2) Вычислим $\alpha^{\ast}$ на образующих: $\big((\chi\_{v^{1}} \otimes \chi\_{v^{2}} \otimes \chi\_{v^{3}}) \circ \alpha\big)(x\_{i}) = \chi\_{v^{1}}(x\_{j\_{i}})\chi\_{v^{2}}(x\_{k\_{i}})\chi\_{v^{3}}(x\_{l\_{i}}) = v^{1}\_{j\_{i}} v^{2}\_{k\_{i}} v^{3}\_{l\_{i}} =: T(v^{1}, v^{2}, v^{3})\_{i}$.

Для $w \in \mathbb{F}\_{2}^{6}$ с носителем $S = \{i : w\_{i} = 1\}$ зададим: $v^{1}\_{j} = 1 \iff j \in \{j\_{i} : i \in S\}$, $v^{2}\_{k} = 1 \iff k \in \{k\_{i} : i \in S\}$, $v^{3}\_{l} = 1 \iff l \in \{l\_{i} : i \in S\}$.

(3) Проверим $T\_{i} = 1 \iff i \in S$.

($\Rightarrow$) Пусть $i \in S$. По определению $j\_{i} \in \{j\_{i'} : i' \in S\}$ (при $i' = i$), значит $v^{1}\_{j\_{i}} = 1$; аналогично $v^{2}\_{k\_{i}} = 1$, $v^{3}\_{l\_{i}} = 1$. Следовательно $T\_{i} = 1$.

($\Leftarrow$) Пусть $i \notin S$. По таблице $\mathcal{F}$ для каждого $i$ существует координата $c(i) \in \{j, k, l\}$, значение которой у $\alpha\_{i}$ не встречается у $\alpha\_{i'}$ при $i' \neq i$: $c(1) = j$ (значение 2), $c(2) = l$ (5), $c(3) = k$ (2), $c(4) = j$ (5), $c(5) = l$ (2), $c(6) = k$ (5). Так как $i \notin S$, координата $c(i)$ не входит в соответствующее множество (уникальность), значит соответствующая $v$-компонента равна $0$, и $T\_{i} = 0$. $\square$

#### <span class="accent">— [Лемма III.2]</span>
{: .courier #lem-III-2}

$\alpha(I) \subset I^{[3]}$.

***<span class="accent">Доказательство</span>***.

В $B\_{6}/I \cong \mathbb{F}\_{2} \times \mathbb{F}\_{2}$ — две точки $\mathbf{0}, \mathbf{1}$; в $(B\_{6}/I)^{\otimes 3}$ — 8 точек. Для $x \in I$ и $u = (u^{1}, u^{2}, u^{3}) \in \{(\mathbf{0},\mathbf{0},\mathbf{0}), \ldots, (\mathbf{1},\mathbf{1},\mathbf{1})\}$: если хотя бы один $u^{k} = \mathbf{0}$, то оба слагаемых $= 0$; если $u^{1} = u^{2} = u^{3} = \mathbf{1}$, то оба $= 1$, сумма $1 + 1 = 0$ в $\mathbb{F}\_{2}$. Во всех 8 случаях $= 0$, значит $\alpha(x\_{i} + x\_{j\_{i}}x\_{k\_{i}}x\_{l\_{i}}) \in \ker(\pi^{\otimes 3}) = I^{[3]}$. $\square$

#### <span class="accent">— [Определение III.4]</span>
{: .courier #def-III-4}

Итерационная цепь: $\mathcal{L}\_{0} = B\_{6}$, $\mathcal{L}\_{k+1} = F(\mathcal{L}\_{k})$, $\alpha\_{k} = F^{k}(\alpha): \mathcal{L}\_{k} \to \mathcal{L}\_{k+1}$. Идеалы: $I\_{0} = I \subset \mathcal{L}\_{0}$; $I\_{k+1} := \ker(\mathcal{L}\_{k+1} \twoheadrightarrow (B\_{6}/I)^{\otimes 3^{k+1}})$. Канонические вложения копредела: $\iota\_{k}: \mathcal{L}\_{k} \to \mathbb{H}\_{core}$, согласованные с $\alpha\_{k}$ ($\iota\_{k+1} \circ \alpha\_{k} = \iota\_{k}$).

#### <span class="accent">— [Лемма III.3]</span>
{: .courier #lem-III-3}

$I\_{k+1} = I\_{k}^{[3]}$ и $\alpha\_{k}(I\_{k}) \subset I\_{k+1}$.

***<span class="accent">Доказательство</span>***.

$\mathcal{L}\_{k+1} = \mathcal{L}\_{k}^{\otimes 3}$ и $(B\_{6}/I)^{\otimes 3^{k+1}} = ((B\_{6}/I)^{\otimes 3^{k}})^{\otimes 3}$ [\[Определение III.4\]](#def-III-4), следовательно $I\_{k+1} = \ker(\mathcal{L}\_{k}^{\otimes 3} \twoheadrightarrow (\mathcal{L}\_{k}/I\_{k})^{\otimes 3}) = I\_{k}^{[3]}$. Индукция: $k = 0$ — [\[Лемма III.2\]](#lem-III-2); $k \Rightarrow k+1$: $\alpha\_{k+1}(I\_{k+1}) = \alpha\_{k}^{\otimes 3}(I\_{k}^{[3]}) = (\alpha\_{k}(I\_{k}))^{[3]} \subset I\_{k+1}^{[3]} = I\_{k+2}$; использовано $\alpha\_{k+1} = \alpha\_{k}^{\otimes 3}$, что следует из $\alpha\_{k} = F^{k}(\alpha)$. $\square$

#### <span class="accent">— [Теорема III.1]</span>
{: .courier #thm-III-1}

В $\mathbf{BoolAlg}$ существуют:

(а) $\mathbb{H}\_{core} = \varinjlim\_{k} \mathcal{L}\_{k}$ с $F$-коалгебраической структурой $\omega\_{core}: \mathbb{H}\_{core} \to F(\mathbb{H}\_{core})$.

(б) Идеал $I\_{\infty} = \varinjlim\_{k} I\_{k} \subset \mathbb{H}\_{core}$, $\alpha\_{\infty}$-инвариантный: $\alpha\_{\infty}(I\_{\infty}) \subset I\_{\infty}^{[3]}$.

(в) Фактор-коалгебра $\mathbb{H}\_{brunn} = \mathbb{H}\_{core}/I\_{\infty}$ с $\omega\_{brunn}$.

***<span class="accent">Доказательство</span>***.

(1) Копредел существует: $\mathbf{BoolAlg}$ кополна (многообразие универсальной алгебры, замкнутое относительно всех малых копределов). Поскольку $\otimes\_{\mathbb{F}\_{2}}$ — копроизведение в $\mathbf{BoolAlg}$, функтор $F$ сохраняет фильтрованные копределы: $F(\mathbb{H}\_{core}) = \varinjlim\_{k} F(\mathcal{L}\_{k}) = \varinjlim\_{k} \mathcal{L}\_{k+1}$ с конусом канонических вложений $F(\iota\_{k}): \mathcal{L}\_{k+1} \to F(\mathbb{H}\_{core})$. Согласованное семейство морфизмов $F(\iota\_{k}) \circ \alpha\_{k}: \mathcal{L}\_{k} \to F(\mathbb{H}\_{core})$ индуцирует по универсальному свойству копредела канонический изоморфизм $\omega\_{core}: \mathbb{H}\_{core} \xrightarrow{\sim} F(\mathbb{H}\_{core})$, удовлетворяющий $\omega\_{core} \circ \iota\_{k} = F(\iota\_{k}) \circ \alpha\_{k}$ для всех $k \ge 0$.

(2) $I\_{\infty}$ — идеал как фильтрованный копредел идеалов $I\_{k} \subset \mathcal{L}\_{k}$ с фактором $\mathbb{H}\_{core}/I\_{\infty} \cong \varinjlim\_{k} (\mathcal{L}\_{k}/I\_{k}) = \mathbb{H}\_{brunn}$ (в силу точности фильтрованного копредела). Имеем $I\_{\infty}^{[3]} = \ker(\mathbb{H}\_{core}^{\otimes 3} \twoheadrightarrow \mathbb{H}\_{brunn}^{\otimes 3})$ [\[Определение III.3\]](#def-III-3). Поскольку на каждом слое проекции $\pi\_{k}: \mathcal{L}\_{k} \twoheadrightarrow \mathcal{L}\_{k}/I\_{k}$ согласованы с $\alpha\_{k}$ [\[Лемма III.3\]](#lem-III-3), предельная проекция $\pi\_{\infty}: \mathbb{H}\_{core} \twoheadrightarrow \mathbb{H}\_{brunn}$ удовлетворяет $\pi\_{\infty}^{\otimes 3} \circ \omega\_{core} = \omega\_{brunn} \circ \pi\_{\infty}$, откуда $\omega\_{core}(I\_{\infty}) \subset \ker(\pi\_{\infty}^{\otimes 3}) = I\_{\infty}^{[3]}$.

(3) По (2) коумножение $\omega\_{core}$ пропускается через $\mathbb{H}\_{core}/I\_{\infty}$, индуцируя коалгебраическую структуру $\omega\_{brunn}: \mathbb{H}\_{brunn} \to F(\mathbb{H}\_{brunn})$. $\square$

#### <span class="accent">— [Следствие III.1]</span>
{: .courier #cor-III-1}

$\mathbb{H}\_{brunn} \cong \varinjlim\_{k} F^{k}(B\_{6}/I)$.

***<span class="accent">Доказательство</span>***.

(1) $\alpha$ индуцирует $\bar\alpha: B\_{6}/I \to (B\_{6}/I)^{\otimes 3}$ [\[Лемма III.2\]](#lem-III-2), $\bar\alpha(x) = x^{1} x^{2} x^{3}$.

Положим $\bar\alpha\_{k} := F^{k}(\bar\alpha): (B\_{6}/I)^{\otimes 3^{k}} \to (B\_{6}/I)^{\otimes 3^{k+1}}$; это переходные морфизмы цепи $((B\_{6}/I)^{\otimes 3^{k}}, \bar\alpha\_{k})\_{k \geq 0}$.

(2) Инъективность $\bar\alpha$: отображение $\mathbb{F}\_{2}$-точек $\{0,1\}^{3} \to \{0,1\}$, $(u^{1}, u^{2}, u^{3}) \mapsto u^{1} u^{2} u^{3}$, сюръективно ($(0,0,0) \mapsto 0$, $(1,1,1) \mapsto 1$); по булевости $B\_{6}/I \cong \mathbb{F}\_{2} \times \mathbb{F}\_{2}$ (элемент определяется значениями на $\mathbb{F}\_{2}$-точках) $\bar\alpha$ инъективно. Поскольку всякое инъективное отображение $\mathbb{F}\_{2}$-алгебр является инъекцией векторных пространств над полем $\mathbb{F}\_{2}$, а тензорное произведение над полем точно, функтор $F$ сохраняет инъективность. Значит, все $\bar\alpha\_{k}$ инъективны.

(3) $I\_{k} = \ker(\mathcal{L}\_{k} \twoheadrightarrow (B\_{6}/I)^{\otimes 3^{k}})$ [\[Определение III.4\]](#def-III-4), значит $\mathcal{L}\_{k}/I\_{k} \cong (B\_{6}/I)^{\otimes 3^{k}}$, и $\varinjlim (\mathcal{L}\_{k}/I\_{k}) \cong \varinjlim (B\_{6}/I)^{\otimes 3^{k}}$. $\square$

#### <span class="accent">— [Теорема III.2]</span>
{: .courier #thm-III-2}

$\vert\mathbb{H}\_{core}\vert = \vert\mathbb{H}\_{brunn}\vert = \aleph\_{0}$ в ZF.

***<span class="accent">Доказательство</span>***.

(1) Размерности и мощности: $\dim\_{\mathbb{F}\_{2}}(B\_{6}) = 64$ (базис — мономы $\prod\_{i \in S} x\_{i}$, $S \subseteq \{1,\ldots,6\}$), $\vert B\_{6}\vert = 2^{64}$; $\dim\_{\mathbb{F}\_{2}}(\mathcal{L}\_{k}) = 64^{3^{k}} = 2^{6 \cdot 3^{k}}$, $\vert\mathcal{L}\_{k}\vert = 2^{2^{6 \cdot 3^{k}}}$. $\dim\_{\mathbb{F}\_{2}}(B\_{6}/I) = 2$, $\vert B\_{6}/I\vert = 4$; $\dim\_{\mathbb{F}\_{2}}((B\_{6}/I)^{\otimes 3^{k}}) = 2^{3^{k}}$, $\vert F^{k}(B\_{6}/I)\vert = 2^{2^{3^{k}}}$.

(2) Счётность $\mathbb{H}\_{core}$: каждый слой $\mathcal{L}\_{k}$ конечен; $\mathbb{H}\_{core} = \bigcup\_{k \ge 0} \iota\_{k}(\mathcal{L}\_{k})$ — возрастающее объединение конечных вложенных образов (инъекции $\alpha\_{k}$ [\[Лемма III.1\]](#lem-III-1)). Выделим попарно непересекающиеся разности слоёв: $\Delta\_{0} := \mathcal{L}\_{0}$ и $\Delta\_{k} := \mathcal{L}\_{k} \setminus \alpha\_{k-1}(\mathcal{L}\_{k-1})$ при $k \ge 1$ с мощностями $\vert\Delta\_{0}\vert = \vert\mathcal{L}\_{0}\vert$ и $\vert\Delta\_{k}\vert = \vert\mathcal{L}\_{k}\vert - \vert\mathcal{L}\_{k-1}\vert$. Явная биекция с $\mathbb{N}$ без AC: элемент из $\Delta\_{0}$ с локальным индексом $m \in \{0, \ldots, \vert\mathcal{L}\_{0}\vert - 1\}$ получает номер $m$, а элемент из $\Delta\_{k}$ ($k \ge 1$) с локальным индексом $m \in \{0, \ldots, \vert\Delta\_{k}\vert - 1\}$ получает номер $\sum\_{j=0}^{k-1} \vert\Delta\_{j}\vert + m = \vert\mathcal{L}\_{k-1}\vert + m$.

(3) Счётность $\mathbb{H}\_{brunn}$: существует сюръекция $\pi\_{\infty}: \mathbb{H}\_{core} \twoheadrightarrow \mathbb{H}\_{brunn}$ [\[Следствие III.2\]](#cor-III-2); образ счётного множества при сюръекции счётен в ZF (каждому элементу образа сопоставляем наименьший прообраз в $\mathbb{N}$).

(4) Невырожденность $\mathbb{H}\_{brunn}$: все $\bar\alpha\_{k}$ инъективны [\[Следствие III.1\]](#cor-III-1), значит $I\_{\infty} \neq \mathbb{H}\_{core}$ и $\mathbb{H}\_{brunn} \neq \mathbb{F}\_{2}$: это невырожденная бесконечная счётная булева алгебра. $\square$

#### <span class="accent">— [Следствие III.2]</span>
{: .courier #cor-III-2}

Каноническая проекция $\pi\_{\infty}: \mathbb{H}\_{core} \twoheadrightarrow \mathbb{H}\_{brunn} = \mathbb{H}\_{core}/I\_{\infty}$ — сюръективный морфизм $F$-коалгебр.

***<span class="accent">Доказательство</span>***.

$\pi\_{\infty}$ — сюръекция по определению фактора. Коммутативность с коалгебраическими структурами: $\omega\_{brunn} \circ \pi\_{\infty} = (\pi\_{\infty}^{\otimes 3}) \circ \omega\_{core}$ — следует из спуска $\alpha\_{\infty}$ на фактор [\[Теорема III.1\]](#thm-III-1). $\square$

#### <span class="accent">— [Замечание III.2]</span>
{: .courier #rem-III-2}

$\mathbb{H}\_{brunn}$ — фактор $\mathbb{H}\_{core}$, не подобъект: в $\mathbf{BoolAlg}$ у сюръекции нет канонического сечения.

#### <span class="accent">— [Следствие III.3]</span>
{: .courier #cor-III-3}

$\omega\_{core} \circ \iota\_{0} = F(\iota\_{0}) \circ \alpha$ как морфизмы $B\_{6} \to \mathbb{H}\_{core}^{\otimes 3}$.

***<span class="accent">Доказательство</span>***.

Тождество непосредственно следует при $k = 0$ из определяющего свойства канонического изоморфизма $\omega\_{core} \circ \iota\_{k} = F(\iota\_{k}) \circ \alpha\_{k}$ [\[Теорема III.1\]](#thm-III-1)(1) с учётом $\alpha\_{0} = \alpha$ [\[Определение III.4\]](#def-III-4). $\square$

---

#### <span class="accent">— [Интуитивное описание III]</span>
{: .courier}

**1. <span class="accent">С чего начали и почему</span>?**

С $B\_{6}$ и идеала $I$ ([Раздел II](#prt-II)). $B\_{6}$ конечна; формализм не запрещает ввести копредел.

**2. <span class="accent">Какие шаги выполнили</span>?**

(а) Построили $\alpha: B\_{6} \to B\_{6}^{\otimes 3}$ [\[Определение III.2\]](#def-III-2);

ввели $\mathbb{H}\_{core}$, $I\_{\infty}$, $\mathbb{H}\_{brunn}$ [\[Теорема III.1\]](#thm-III-1);

индуцировали $\bar\alpha\_{k}$ и установили их инъективность [\[Следствие III.1\]](#cor-III-1).

(б) Доказали: $\alpha$ инъективно [\[Лемма III.1\]](#lem-III-1);

$\alpha(I) \subset I^{[3]}$ [\[Лемма III.2\]](#lem-III-2);

$I\_{k+1} = I\_{k}^{[3]}$, $\alpha\_{k}(I\_{k}) \subset I\_{k+1}$ [\[Лемма III.3\]](#lem-III-3);

счётность $\mathbb{H}\_{core}$ (объединение) и $\mathbb{H}\_{brunn}$ (фактор), невырожденность [\[Теорема III.2\]](#thm-III-2);

проекцию [\[Следствие III.2\]](#cor-III-2);

коммутативность с $\iota\_{0}$ [\[Следствие III.3\]](#cor-III-3).

**3. <span class="accent">К чему пришли</span>?**

$\mathbb{H}\_{core}$ — счётная $F$-коалгебра с $\omega\_{core}: \mathbb{H}\_{core} \to F(\mathbb{H}\_{core})$ (изоморфизм, так как $F$ сохраняет копределы). $\mathbb{H}\_{brunn} = \mathbb{H}\_{core}/I\_{\infty}$ — счётная невырожденная фактор-коалгебра. Оба счётны ($\aleph\_{0}$).

**4. <span class="accent">Что это значит сейчас</span>?**

Получили бесконечный счётный остов с коалгебраической структурой.

---

### **Раздел IV. Счётная бесконечность**
{: .accent #prt-IV}

#### <span class="accent">— [Определение IV.1]</span>
{: .courier #def-IV-1}

Для $A \in \mathbf{BoolAlg}$: $\mathrm{Spec}(A) := \mathrm{Hom}_{\mathbf{BoolAlg}}(A, \mathbb{F}\_{2})$ с базой $\{U\_{a} := \{h : h(a) = 1\}\}\_{a \in A}$.

Обозначим $\partial\mathbb{H}\_{core} := \mathrm{Spec}(\mathbb{H}\_{core})$, $\partial\mathbb{H}\_{brunn} := \mathrm{Spec}(\mathbb{H}\_{brunn})$.

#### <span class="accent">— [Замечание IV.1]</span>
{: .courier #rem-IV-1}

Для счётной булевой алгебры ($\vert A\vert \le \aleph_{0}$) двойственность Стоуна — биекция $\mathrm{Atom}(A) \leftrightarrow \mathrm{Isol}(\mathrm{Spec}(A))$, тождество $\mathrm{Spec}(\varinjlim A_{k}) \cong \varprojlim \mathrm{Spec}(A_{k})$, компактность $\mathrm{Spec}(A)$ — доказуема в ZF без AC: ультрафильтр на счётной алгебре строится явной рекурсией по перенумерации; для обратных пределов конечных дискретных пространств — как замкнутое подмножество счётного произведения конечных метризуемых компактов.

Полная теорема Стоуна для произвольных булевых алгебр требует BPI; здесь она не используется.

#### <span class="accent">— [Лемма IV.1]</span>
{: .courier #lem-IV-1}

$\partial\mathbb{H}\_{core} \cong \varprojlim\_{k} \mathrm{Spec}(\mathcal{L}\_{k})$ канонически.

***<span class="accent">Доказательство</span>***.

$\mathbb{H}\_{core} = \varinjlim \mathcal{L}\_{k}$ — счётный копредел; двойственность Стоуна для счётных алгебр в ZF переводит копределы в пределы [\[Замечание IV.1\]](#rem-IV-1). $\square$

#### <span class="accent">— [Лемма IV.2]</span>
{: .courier #lem-IV-2}

$\mathbb{H}\_{core}$ не имеет атомов.

***<span class="accent">Доказательство</span>***.

(1) Пусть $x \in \mathbb{H}\_{core}$, $x \neq 0$. Без ограничения $x = e\_{p}$ для атома $e\_{p} \in \mathcal{L}\_{k}$ (если бы прообраз в $\mathcal{L}\_{k}$ был суммой $\ge 2$ атомов, то в силу инъективности переходов $\alpha\_{k}$ его слагаемые давали бы собственные ненулевые подэлементы $x$ в $\mathbb{H}\_{\mathrm{core}}$, вопреки предположению об атомности $x$); $p \in \mathrm{Spec}(\mathcal{L}\_{k})$. Тогда $\alpha\_{k}(e\_{p}) = \sum\_{q \in (\alpha\_{k}^{\*})^{-1}(p)} e\_{q}$ в $\mathcal{L}\_{k+1}$.

(2) Пусть $p = (p\_{1},\dots,p\_{3^{k}})$, $p\_{t} \in \mathbb{F}\_{2}^{6}$; тогда $\vert(\alpha\_{k}^{\*})^{-1}(p)\vert = \prod\_{t=1}^{3^{k}} \vert T^{-1}(p\_{t})\vert$. Оценка $\vert T^{-1}(p\_{t})\vert \ge 16$ для любого $p\_{t} \in \mathbb{F}\_{2}^{6}$: по таблице $\mathcal{F}$ индексы $j\_{i}$ принимают значения из $\{1,2,4,5\}$, индексы $k\_{i}$ — из $\{2,3,5,6\}$; следовательно, координаты $v^{1}\_{3}, v^{1}\_{6}, v^{2}\_{1}, v^{2}\_{4}$ не входят ни в одно из уравнений $T(v^{1}, v^{2}, v^{3}) = p\_{t}$.

(3) Множество $T^{-1}(p\_{t})$ непусто [\[Лемма III.1\]](#lem-III-1); произвольное изменение этих четырёх свободных координат даёт $2^{4} = 16$ различных элементов $T^{-1}(p\_{t})$.

Значит, $\vert(\alpha\_{k}^{\*})^{-1}(p)\vert \ge 16^{3^{k}} \ge 2$: $\alpha\_{k}(e\_{p})$ — сумма $\ge 2$ различных атомов, не атом. $\square$

#### <span class="accent">— [Следствие IV.1]</span>
{: .courier #cor-IV-1}

$\partial\mathbb{H}\_{core}$ не имеет изолированных точек.

***<span class="accent">Доказательство</span>***.

Изолированная точка $\partial\mathbb{H}\_{core}$ соответствует атому $\mathbb{H}\_{core}$ [\[Замечание IV.1\]](#rem-IV-1) для счётной алгебры в ZF.

Атомов нет [\[Лемма IV.2\]](#lem-IV-2). $\square$

#### <span class="accent">— [Лемма IV.3]</span>
{: .courier #lem-IV-3}

$\mathbb{H}\_{brunn}$ имеет ровно один атом — образ $e\_{\mathbf{1}}$, соответствующий точке $\mathbf{1}\_{\infty} \in \partial\mathbb{H}\_{brunn}$.

***<span class="accent">Доказательство</span>***.

(1) В $B\_{6}/I \cong \mathbb{F}\_{2} \times \mathbb{F}\_{2}$ — два атома $e\_{\mathbf{0}}, e\_{\mathbf{1}}$. Индуцированное $\bar\alpha: B\_{6}/I \to (B\_{6}/I)^{\otimes 3}$, $x \mapsto x^{1} x^{2} x^{3}$.

На слое $k$: для $q \in \{0,1\}^{3^{k}}$ с $z(q)$ нулями, $\vert(\bar\alpha\_{k}^{\*})^{-1}(q)\vert = 7^{z(q)}$ (при $q = \mathbf{1}$: $z(q) = 0$, один прообраз $(1,1,1)$; при $q \neq \mathbf{1}$: $z(q) \ge 1$, $\ge 7$ прообразов — все тройки, кроме $(1,1,1)$).

(2) Индукцией: в каждом слое ровно один атом, выживающий при переходе — образ $e\_{\mathbf{1}}$. $\square$

#### <span class="accent">— [Следствие IV.2]</span>
{: .courier #cor-IV-2}

$\partial\mathbb{H}\_{brunn}$ имеет ровно одну изолированную точку — $\mathbf{1}\_{\infty}$.

***<span class="accent">Доказательство</span>***.

Изолированная точка $\leftrightarrow$ атом [\[Замечание IV.1\]](#rem-IV-1). Атом один [\[Лемма IV.3\]](#lem-IV-3). $\square$

#### <span class="accent">— [Теорема IV.1]</span>
{: .courier #thm-IV-1}

Следующие факты имеют место одновременно:

(а) $B\_{6}$ конечна, $\vert\mathrm{At}(B\_{6})\vert = 64$; точки $V(I) = \{\mathbf{0}, \mathbf{1}\}$ соответствуют двум атомам $B\_{6}/I$ — глобальное состояние реализуется внутри.

(б) $\mathbb{H}\_{core}$ безатомна; в $\mathbb{H}\_{core}$ нет элементов, кодирующих глобальные состояния бесконечной итерации.

(в) $\mathbb{H}\_{brunn}$ имеет ровно один атом ($\mathbf{1}\_{\infty}$); одно состояние кодируется внутри, остальные нет.

(г) Глобальные состояния $\mathbb{H}\_{core}$ (и всех, кроме $\mathbf{1}\_{\infty}$, состояний $\mathbb{H}\_{brunn}$) не реализуются элементами алгебр; переход к $\mathrm{Spec}$ даёт их.

***<span class="accent">Доказательство</span>***.

(1) Для (а): $B\_{6} \cong \mathbb{F}\_{2}^{64}$; для (б): [\[Лемма IV.2\]](#lem-IV-2); для (в): [\[Лемма IV.3\]](#lem-IV-3).

(2) Для счётных алгебр в ZF: точка $h \in \mathrm{Spec}(A)$ соответствует атому $A$ тогда и только тогда, когда $h$ изолирована [\[Замечание IV.1\]](#rem-IV-1). Нет атомов — нет точек, реализуемых элементами. $\square$

#### <span class="accent">— [Замечание IV.2]</span>
{: .courier #rem-IV-2}

Функтор $\mathrm{Spec}(A) = \mathrm{Hom}\_{\mathbf{BoolAlg}}(A, \mathbb{F}\_{2})$ определён в ZF для любой булевой алгебры $A$, а на категории счётных булевых алгебр ($\vert A\vert \le \aleph\_{0}$) он задаёт каноническую двойственность Стоуна в ZF без AC [\[Замечание IV.1\]](#rem-IV-1). Здесь переход к $\mathrm{Spec}$ востребован в момент, когда исходный объект обнаруживает дефицит атомов [\[Теорема IV.1\]](#thm-IV-1).

#### <span class="accent">— [Теорема IV.2]</span>
{: .courier #thm-IV-2}

$\partial\mathbb{H}\_{core}$ и $\partial\mathbb{H}\_{brunn}$ — компактные хаусдорфовы пространства.

***<span class="accent">Доказательство</span>***.

(1) $\partial\mathbb{H}\_{core} \cong \varprojlim \mathrm{Spec}(\mathcal{L}\_{k})$ — замкнутое подмножество $\prod\_{k} \mathrm{Spec}(\mathcal{L}\_{k})$ (конечные дискретные). На произведении зададим ультраметрику $d(u, u) = 0$, а при $u \neq v$ положим $d(u, v) = 2^{-\min\{k : u\_{k} \neq v\_{k}\}}$.

Топология, индуцированная метрикой $d$ на $\partial\mathbb{H}\_{core}$, совпадает с топологией Стоуна [\[Определение IV.1\]](#def-IV-1): в силу согласованности обратного предела открытый шар $B(u, 2^{-k}) = \{v \in \partial\mathbb{H}\_{core} : v\_{k} = u\_{k}\}$ совпадает с базисным открыто-замкнутым множеством $U\_{\iota\_{k}(e\_{u\_{k}})}$, где $e\_{u\_{k}} \in \mathcal{L}\_{k}$ — минимальный идемпотент (атом) конечного слоя $\mathcal{L}\_{k}$, соответствующий точке $u\_{k} \in \mathrm{Spec}(\mathcal{L}\_{k})$; обратно, всякое базисное множество $U\_{a}$ при $a = \iota\_{k}(a\_{k})$ есть конечное дизъюнктное объединение таких шаров по всем $p \in \mathrm{Spec}(\mathcal{L}\_{k})$ с $p(a\_{k}) = 1$.

(2) Пространство $(\prod\_{k} \mathrm{Spec}(\mathcal{L}\_{k}), d)$ полно и вполне ограничено; компактность полного вполне ограниченного метрического пространства — теорема ZF без AC, а замкнутое подмножество компакта компактно и хаусдорфово.

Аналогично для $\partial\mathbb{H}\_{brunn}$. $\square$

#### <span class="accent">— [Теорема IV.3]</span>
{: .courier #thm-IV-3}

$\vert\partial\mathbb{H}\_{core}\vert = \vert\partial\mathbb{H}\_{brunn}\vert = 2^{\aleph\_{0}}$.

***<span class="accent">Доказательство</span>***.

Для $\partial\mathbb{H}\_{core}$:

(1) Верхняя граница: $\vert\mathrm{Spec}(\mathcal{L}\_{k})\vert = \dim\_{\mathbb{F}\_{2}}(\mathcal{L}\_{k}) = 2^{6\cdot 3^{k}}$; значит $\vert\partial\mathbb{H}\_{core}\vert \le \prod\_{k} 2^{6\cdot 3^{k}} = 2^{\sum\_{k} 6\cdot 3^{k}} = 2^{\aleph\_{0}}$.

(2) Нижняя граница: слои $\alpha\_{k}^{\*}$ имеют размер $\ge 16$ [\[Лемма IV.2\]](#lem-IV-2); строим инъекцию $\{0,1\}^{\mathbb{N}} \hookrightarrow \partial\mathbb{H}\_{core}$, выбирая в каждом прообразе первый и второй элементы по лексикографическому порядку.

Явная конструкция в ZF без AC, Кантор-Бернштейн.

Для $\partial\mathbb{H}\_{brunn}$:

(1) Верхняя граница: $\vert\mathrm{Spec}(\mathcal{L}\_{k}^{brunn})\vert = \dim\_{\mathbb{F}\_{2}}((B\_{6}/I)^{\otimes 3^{k}}) = 2^{3^{k}}$; значит $\vert\partial\mathbb{H}\_{brunn}\vert \le \prod\_{k} 2^{3^{k}} = 2^{\sum\_{k} 3^{k}} = 2^{\aleph\_{0}}$.

(2) Нижняя граница: зафиксируем поблочную нумерацию координат при переходе от $3^{k}$ к $3^{k+1}$, при которой $m$-й узел ($m \in \{1, \ldots, 3^{k}\}$) слоя $k$ расщепляется в тройку последовательных координат $(3m-2, 3m-1, 3m)$ слоя $k+1$. Для каждой $\varepsilon = (\varepsilon\_{0}, \varepsilon\_{1}, \ldots) \in \{0,1\}^{\mathbb{N}}$ индуктивно строим нить $\pi = (u^{(0)}, u^{(1)}, \ldots) \in \partial\mathbb{H}\_{brunn}$: $u^{(0)} = 0$; при переходе $k \to k+1$ пусть $m\_{k} \in \{1, \ldots, 3^{k}\}$ — наименьший индекс с $u^{(k)}\_{m\_{k}} = 0$ (существует: $u^{(0)} = 0$, и индуктивно на шаге $k+1$ сохраняется хотя бы один ноль); для $m \neq m\_{k}$ полагаем тройку в позициях $(3m-2, 3m-1, 3m)$ равной $(0,0,0)$ если $u^{(k)}\_{m} = 0$, и $(1,1,1)$ если $u^{(k)}\_{m} = 1$; для $m = m\_{k}$ полагаем $(0,0,0)$ если $\varepsilon\_{k} = 0$, и $(1,0,0)$ если $\varepsilon\_{k} = 1$.

(3) Обе тройки дают произведение $0 = u^{(k)}\_{m\_{k}}$; для $m \neq m\_{k}$ произведение тройки равно $u^{(k)}\_{m}$; нить когерентна. Отображение $\varepsilon \mapsto \pi$ инъективно: если $\varepsilon\_{k} \neq \varepsilon'\_{k}$ при наименьшем таком $k$, то $u^{(k)} = u'^{(k)}$ (по индукции), значит $m\_{k} = m'\_{k}$, и $u^{(k+1)} \neq u'^{(k+1)}$ в позиции $3m\_{k}-2$.

Явная рекурсия в ZF без AC, Кантор-Бернштейн. $\square$

#### <span class="accent">— [Следствие IV.3]</span>
{: .courier #cor-IV-3}

(а) $\partial\mathbb{H}\_{core}$ — совершенный компакт веса $\aleph\_{0}$ и мощности $2^{\aleph\_{0}}$.

(б) $\partial\mathbb{H}\_{brunn}$ — компакт веса $\aleph\_{0}$ и мощности $2^{\aleph\_{0}}$, имеющий ровно одну изолированную точку $\mathbf{1}\_{\infty}$.

***<span class="accent">Доказательство</span>***.

(1) Совершенность — [\[Следствие IV.1\]](#cor-IV-1); вес $\aleph\_{0}$ — база $\{U\_{a}: a \in \mathbb{H}\_{core}\}$, $\vert\mathbb{H}\_{core}\vert = \aleph\_{0}$; мощность — [\[Теорема IV.3\]](#thm-IV-3).

(2) Единственная изолированная точка — [\[Следствие IV.2\]](#cor-IV-2); вес и мощность — аналогично. $\square$

#### <span class="accent">— [Следствие IV.4]</span>
{: .courier #cor-IV-4}

Дополнение до изолированной точки $K\_{coll} := \partial\mathbb{H}\_{brunn} \setminus \{\mathbf{1}\_{\infty}\}$ является непустым открыто-замкнутым совершенным компактом мощности $2^{\aleph\_{0}}$, а образ канонического вложения $\pi\_{\infty}^{\ast}: \partial\mathbb{H}\_{brunn} \hookrightarrow \partial\mathbb{H}\_{core}$ — замкнутым нигде не плотным подпространством в $\partial\mathbb{H}\_{core}$.

***<span class="accent">Доказательство</span>***.

(1) Поскольку $\mathbf{1}\_{\infty}$ изолирована [\[Следствие IV.2\]](#cor-IV-2), одноточечное множество $\{\mathbf{1}\_{\infty}\}$ открыто в $\partial\mathbb{H}\_{brunn}$, а в силу хаусдорфовости $\partial\mathbb{H}\_{brunn}$ [\[Теорема IV.2\]](#thm-IV-2) оно также замкнуто. Следовательно, $K\_{coll} = \partial\mathbb{H}\_{brunn} \setminus \{\mathbf{1}\_{\infty}\}$ открыто и замкнуто в компакте $\partial\mathbb{H}\_{brunn}$, то есть само компактно; любая точка, изолированная в открытом подмножестве $K\_{coll}$, была бы изолирована в $\partial\mathbb{H}\_{brunn}$, что невозможно по [\[Следствию IV.2\]](#cor-IV-2), а $\vert K\_{coll}\vert = 2^{\aleph\_{0}}$ по [\[Теореме IV.3\]](#thm-IV-3).

(2) Проекция $\pi\_{\infty}: \mathbb{H}\_{core} \twoheadrightarrow \mathbb{H}\_{brunn}$ [\[Следствие III.2\]](#cor-III-2) индуцирует непрерывную инъекцию $\pi\_{\infty}^{\ast}(h) = h \circ \pi\_{\infty}$. В метризуемом хаусдорфовом пространстве $\partial\mathbb{H}\_{core}$ [\[Теорема IV.2\]](#thm-IV-2) компактный образ $\pi\_{\infty}^{\ast}(\partial\mathbb{H}\_{brunn})$ замкнут в ZF без AC.

Его внутренность пуста, поскольку в любом шаре $B(u, 2^{-n})$ вокруг $u \in \pi\_{\infty}^{\ast}(\partial\mathbb{H}\_{brunn})$ инверсия свободной координаты $v^{1}\_{3}$ [\[Лемма IV.2\]](#lem-IV-2)(2) на слое $n+1$ выводит конфигурацию за пределы константных векторов $\pi\_{\infty}^{\ast}(\partial\mathbb{H}\_{brunn})$. $\square$

---

#### <span class="accent">— [Интуитивное описание IV]</span>
{: .courier}

**1. <span class="accent">С чего начали и почему</span>?**

С $\mathbb{H}\_{core}$, $\mathbb{H}\_{brunn}$ ([Раздел III](#prt-III)). Они счётны. Формализм не запрещает ввести $\mathrm{Spec}$ — канонический дуал булевой алгебры.

**2. <span class="accent">Какие шаги выполнили</span>?**

(а) Определили $\mathrm{Spec}$.

(б) Доказали: тождество с обратным пределом [\[Лемма IV.1\]](#lem-IV-1);

безатомность $\mathbb{H}\_{core}$ [\[Лемма IV.2\]](#lem-IV-2);

совершенность [\[Следствие IV.1\]](#cor-IV-1); единственный атом $\mathbb{H}\_{brunn}$ [\[Лемма IV.3\]](#lem-IV-3);

изолированная точка [\[Следствие IV.2\]](#cor-IV-2); переход к спектру [\[Теорема IV.1\]](#thm-IV-1);

компактность [\[Теорема IV.2\]](#thm-IV-2);

мощность $2^{\aleph\_{0}}$ [\[Теорема IV.3\]](#thm-IV-3);

спектральная структура [\[Следствие IV.3\]](#cor-IV-3).

**3. <span class="accent">К чему пришли</span>?**

$\partial\mathbb{H}\_{core}$ — совершенный компакт веса $\aleph\_{0}$ и мощности $2^{\aleph\_{0}}$. $\partial\mathbb{H}\_{brunn}$ — компакт с одной изолированной точкой $\mathbf{1}\_{\infty}$ и совершенным $K\_{coll} = \partial\mathbb{H}\_{brunn} \setminus \{\mathbf{1}\_{\infty}\}$, мощность $2^{\aleph\_{0}}$. Исходная алгебра счётна ($\aleph\_{0}$), вес спектра счётен ($\aleph\_{0}$); мощность спектра континуальна.

**4. <span class="accent">Что это значит сейчас</span>?**

Получили спектр с весом $\aleph\_{0}$ (счётная база) и мощностью $2^{\aleph\_{0}}$.

---

### **Раздел V. Несчётная бесконечность**
{: .accent #prt-V}

#### <span class="accent">— [Определение V.1]</span>
{: .courier #def-V-1}

$\Phi\_{core}: (\partial\mathbb{H}\_{core})^{3} \to \partial\mathbb{H}\_{core}$ — морфизм в $\mathbf{Stone}$, равный композиции $\mathrm{Spec}(\omega\_{core}): \mathrm{Spec}(\mathbb{H}\_{core}^{\otimes 3}) \to \partial\mathbb{H}\_{core}$ с каноническим гомеоморфизмом $\mathrm{Spec}(\mathbb{H}\_{core}^{\otimes 3}) \cong (\partial\mathbb{H}\_{core})^{3}$ (универсальное свойство копроизведения в $\mathbf{BoolAlg}$).

Аналогично $\Phi\_{brunn}: (\partial\mathbb{H}\_{brunn})^{3} \to \partial\mathbb{H}\_{brunn}$.

#### <span class="accent">— [Замечание V.1]</span>
{: .courier #rem-V-1}

Морфизмы $\omega\_{core}$, $\omega\_{brunn}$ индуцированы отображениями $\alpha\_{k}: \mathcal{L}\_{k} \to \mathcal{L}\_{k}^{\otimes 3}$ с фиксированным порядком тензорных сомножителей ($F(X) = X^{\otimes 3}$). В категории $\mathbf{BoolAlg}$ копроизведение $A^{\otimes 3}$ оснащено тремя фиксированными каноническими копроекциями $\iota\_{1}, \iota\_{2}, \iota\_{3}: A \to A^{\otimes 3}$, которые при переходе к $\mathrm{Spec}$ задают однозначные координатные проекции $p\_{1}, p\_{2}, p\_{3}: (\mathrm{Spec}(A))^{3} \to \mathrm{Spec}(A)$ независимо от симметрий исходного PROP [Раздел I](#prt-I).

#### <span class="accent">— [Лемма V.1]</span>
{: .courier #lem-V-1}

$\omega\_{core}: \mathbb{H}\_{core} \to F(\mathbb{H}\_{core})$ и $\omega\_{brunn}: \mathbb{H}\_{brunn} \to F(\mathbb{H}\_{brunn})$ — изоморфизмы в $\mathbf{BoolAlg}$.

Следовательно, $\Phi\_{core}$ и $\Phi\_{brunn}$ — гомеоморфизмы.

***<span class="accent">Доказательство</span>***.

(1) $\omega\_{core}$ — изоморфизм [\[Теорема III.1\]](#thm-III-1): $F(\mathbb{H}\_{core}) = \varinjlim F(\mathcal{L}\_{k}) = \varinjlim \mathcal{L}\_{k+1} \cong \mathbb{H}\_{core}$.

(2) $\omega\_{brunn}$: $\mathbb{H}\_{brunn} \cong \varinjlim\_{k} (B\_{6}/I)^{\otimes 3^{k}}$ [\[Следствие III.1\]](#cor-III-1); $F(\mathbb{H}\_{brunn}) \cong \varinjlim\_{k} (B\_{6}/I)^{\otimes 3^{k+1}}$ — тот же предел со сдвигом индекса; $\omega\_{brunn}$ индуцирован $\omega\_{core}$ через $I\_{\infty}$-инвариантность [\[Теорема III.1\]](#thm-III-1), значит изоморфизм.

(3) $\mathrm{Spec}$ переводит изоморфизм алгебр в гомеоморфизм пространств.

(4) $\mathrm{Spec}(A^{\otimes 3}) \cong (\mathrm{Spec}(A))^{3}$ — гомеоморфизм по двойственности Стоуна для счётных алгебр [\[Замечание IV.1\]](#rem-IV-1). Композиция гомеоморфизмов — гомеоморфизм. $\square$

#### <span class="accent">— [Определение V.2]</span>
{: .courier #def-V-2}

$\sigma\_{r} := p\_{r} \circ \Phi^{-1}: \partial\mathbb{H} \to \partial\mathbb{H}$, $r = 1,2,3$, где $p\_{r}$ — $r$-я координатная проекция, $\Phi \in \{\Phi\_{core}, \Phi\_{brunn}\}$. Далее обозначение $\sigma\_{r}$ используется единообразно для обоих пространств в зависимости от выбранного автоморфизма $\Phi \in \{\Phi\_{\mathrm{core}}, \Phi\_{\mathrm{brunn}}\}$.

#### <span class="accent">— [Лемма V.2]</span>
{: .courier #lem-V-2}

Каждое $\sigma\_{r}$ — непрерывная сюръекция; не инъекция: $\sigma\_{r}^{-1}(\eta) \cong (\partial\mathbb{H})^{2}$.

***<span class="accent">Доказательство</span>***.

$\Phi^{-1}$ — гомеоморфизм [\[Лемма V.1\]](#lem-V-1), $p\_{r}$ — непрерывная сюръекция; композиция — непрерывная сюръекция.

Неинъективность: $p\_{r}$ склеивает квадрат $(\partial\mathbb{H})^{2}$ в точку. $\square$

#### <span class="accent">— [Определение V.3]</span>
{: .courier #def-V-3}

$\mathbf{0}\_{\infty} \in \partial\mathbb{H}\_{brunn}$ — нить с $u^{(k)} = \mathbf{0}$ для всех $k \geq 0$ (корректность: $\bar\alpha^{\*}(\mathbf{0},\mathbf{0},\mathbf{0}) = 0 \cdot 0 \cdot 0 = 0$).

$K\_{coll} := \partial\mathbb{H}\_{brunn} \setminus \{\mathbf{1}\_{\infty}\} = \{\pi \in \partial\mathbb{H}\_{brunn} : \pi^{(0)} = \mathbf{0}\}$.

Корректность: $\mathbf{1}\_{\infty}$ — единственный атом $\mathbb{H}\_{brunn}$ [\[Лемма IV.3\]](#lem-IV-3), а значит единственная точка с $\pi^{(0)} = \mathbf{1}$ (остальные точки удовлетворяют $\pi(e\_{\mathbf{1}}) = 0$, т.е. $\pi^{(0)} = \mathbf{0}$). $K\_{coll} = U\_{1+e\_{\mathbf{1}}}$ — clopen (дополнение к открытому $\{\mathbf{1}\_{\infty}\}$), замкнуто, компактно.

#### <span class="accent">— [Лемма V.3]</span>
{: .courier #lem-V-3}

(а) $\sigma\_{r}(\mathbf{1}\_{\infty}) = \mathbf{1}\_{\infty}$ для $r = 1,2,3$.

(б) $\sigma\_{r}(\mathbf{0}\_{\infty}) = \mathbf{0}\_{\infty}$ для $r = 1,2,3$.

***<span class="accent">Доказательство</span>***.

(1) Для нити $\mathbf{1}\_{\infty} = (\mathbf{1}^{\otimes 3^{k}})\_{k \ge 0}$ склейка трёх экземпляров $k$-го слоя даёт $\mathbf{1}^{\otimes 3^{k+1}}$ на слое $k+1$, откуда $\Phi\_{brunn}(\mathbf{1}\_{\infty}, \mathbf{1}\_{\infty}, \mathbf{1}\_{\infty}) = \mathbf{1}\_{\infty}$ и $\sigma\_{r}(\mathbf{1}\_{\infty}) = p\_{r}(\Phi\_{brunn}^{-1}(\mathbf{1}\_{\infty})) = \mathbf{1}\_{\infty}$.

(2) Аналогично для $\mathbf{0}\_{\infty} = (\mathbf{0}^{\otimes 3^{k}})\_{k \ge 0}$ выполнено $\Phi\_{brunn}(\mathbf{0}\_{\infty}, \mathbf{0}\_{\infty}, \mathbf{0}\_{\infty}) = \mathbf{0}\_{\infty}$, откуда $\sigma\_{r}(\mathbf{0}\_{\infty}) = \mathbf{0}\_{\infty}$. $\square$

#### <span class="accent">— [Лемма V.4]</span>
{: .courier #lem-V-4}

(а) $\sigma\_{r}^{-1}(\mathbf{1}\_{\infty}) = \Phi\_{brunn}(\{(\eta\_{1}, \eta\_{2}, \eta\_{3}) \in (\partial\mathbb{H}\_{brunn})^{3} : \eta\_{r} = \mathbf{1}\_{\infty}\})$ — $r$-я грань куба, гомеоморфна $(\partial\mathbb{H}\_{brunn})^{2}$, мощность $(2^{\aleph\_{0}})^{2} = 2^{\aleph\_{0}}$, пересекает $K\_{coll}$.

(б) $\sigma\_{r}(K\_{coll}) = \partial\mathbb{H}\_{brunn}$ (в частности, $\mathbf{1}\_{\infty} \in \sigma\_{r}(K\_{coll})$).

***<span class="accent">Доказательство</span>***.

(1) По биективности $\Phi\_{brunn}$: $\sigma\_{r}(\pi) = \mathbf{1}\_{\infty} \iff p\_{r}(\Phi\_{brunn}^{-1}(\pi)) = \mathbf{1}\_{\infty} \iff$ $r$-я координата $\Phi\_{brunn}^{-1}(\pi)$ равна $\mathbf{1}\_{\infty}$. Мощность: $(\partial\mathbb{H}\_{brunn})^{2}$ — произведение двух компактов мощности $2^{\aleph\_{0}}$ [\[Теорема IV.3\]](#thm-IV-3), значит $(2^{\aleph\_{0}})^{2} = 2^{\aleph\_{0}}$.

Пересечение с $K\_{coll}$: точка $\Phi\_{brunn}(\mathbf{1}\_{\infty}, \mathbf{0}\_{\infty}, \mathbf{0}\_{\infty})$ при $r = 1$ лежит в прообразе (первая координата $\mathbf{1}\_{\infty}$) и в $K\_{coll}$ (на слое 0: $1 \cdot 0 \cdot 0 = 0$).

(2) Для $\eta \in \partial\mathbb{H}\_{brunn}$ положим $\pi := \Phi\_{brunn}(\eta, \mathbf{0}\_{\infty}, \mathbf{0}\_{\infty})$. На слое 0: $\pi^{(0)} = \eta^{(0)} \cdot 0 \cdot 0 = 0$, значит $\pi \in K\_{coll}$; $\sigma\_{1}(\pi) = \eta$. Значит $\sigma\_{1}(K\_{coll}) = \partial\mathbb{H}\_{brunn}$; аналогично для $r = 2,3$. $\square$

#### <span class="accent">— [Следствие V.1]</span>
{: .courier #cor-V-1}

$\{\mathbf{1}\_{\infty}\}$ инвариантно вперёд, но не назад. $K\_{coll}$ не инвариантно вперёд ($\sigma\_{r}(K\_{coll}) = \partial\mathbb{H}\_{brunn}$) и строго обратно инвариантно: $\sigma\_{r}^{-1}(K\_{\mathrm{coll}}) \subsetneq K\_{\mathrm{coll}}$ (поскольку $\sigma\_{r}^{-1}(\mathbf{1}\_{\infty}) \cap K\_{\mathrm{coll}} \neq \varnothing$).

***<span class="accent">Доказательство</span>***.

Непосредственно [\[Лемма V.3\]](#lem-V-3) и [\[Лемма V.4\]](#lem-V-4). $\square$

#### <span class="accent">— [Лемма V.5]</span>
{: .courier #lem-V-5}

$K\_{\mathrm{coll}}$ не имеет изолированных точек.

***<span class="accent">Доказательство</span>***.

(1) Пусть $\pi \in K\_{\mathrm{coll}}$ изолирована в $K\_{\mathrm{coll}}$. Тогда существует $V \subseteq \partial\mathbb{H}\_{\mathrm{brunn}}$ открытое с $V \cap K\_{\mathrm{coll}} = \{\pi\}$, значит $V \subseteq \{\pi, \mathbf{1}\_{\infty}\}$ (поскольку $\partial\mathbb{H}\_{\mathrm{brunn}} = K\_{\mathrm{coll}} \sqcup \{\mathbf{1}\_{\infty}\}$).

Если $V = \{\pi\}$, то $\pi$ изолирована в $\partial\mathbb{H}\_{\mathrm{brunn}}$ — противоречие: [\[Следствие IV.2\]](#cor-IV-2).

(2) Если $V = \{\pi, \mathbf{1}\_{\infty}\}$, то $\{\mathbf{1}\_{\infty}\}$ открыто [\[Следствие IV.2\]](#cor-IV-2), следовательно $\{\pi\} = V \setminus \{\mathbf{1}\_{\infty}\}$ открыто, поскольку $\{\mathbf{1}\_{\infty}\}$ замкнуто (clopen), значит $\pi$ изолирована в $\partial\mathbb{H}\_{\mathrm{brunn}}$ — противоречие: [\[Следствие IV.2\]](#cor-IV-2). $\square$

#### <span class="accent">— [Теорема V.1]</span>
{: .courier #thm-V-1}

В ZF без AC: $\partial\mathbb{H}\_{core} \cong 2^{\omega}$; $K\_{coll} \cong 2^{\omega}$.

***<span class="accent">Доказательство</span>***.

(1) Компактность: $\partial\mathbb{H}\_{core}$ компактно по [\[Теореме IV.2\]](#thm-IV-2), а $K\_{coll} = U\_{1+e\_{\mathbf{1}}}$ [\[Определение V.3\]](#def-V-3) замкнуто в компакте $\partial\mathbb{H}\_{brunn}$, следовательно компактно.

(2) Метризуемость: ультраметрика $d(\pi\_{1}, \pi\_{2}) = 2^{-k(\pi\_{1}, \pi\_{2})}$, где $k(\pi\_{1}, \pi\_{2}) := \min\{k : \pi\_{1,k} \neq \pi\_{2,k}\}$ при $\pi\_{1} \neq \pi\_{2}$ [\[Теорема IV.2\]](#thm-IV-2), задаёт топологию, совпадающую со стоуновской: открытый шар $B(\pi, 2^{-k})$ совпадает с базисным clopen-цилиндром $U\_{\iota\_{k}(e\_{\pi\_{k}})}$.

(3) Нульмерность: база $\{U\_{a}\}$ состоит из clopen-множеств; $U\_{a}^{c} = \{h : h(a) = 0\} = \{h : h(1+a) = 1\} = U\_{1+a}$.

(4) Совершенность: $\partial\mathbb{H}\_{core}$ — [\[Следствие IV.1\]](#cor-IV-1); $K\_{coll}$ — [\[Лемма V.5\]](#lem-V-5).

(5) Непустота: $\mathbf{0}\_{\infty} \in K\_{coll}$.

(6) Конструктивный гомеоморфизм на $2^{\omega}$ в ZF без AC: представим пространство $X \in \{\partial\mathbb{H}\_{core}, K\_{coll}\}$ как обратный предел конечных слоёв $X = \varprojlim\_{k} X\_{k}$, где каждый элемент $p \in X\_{k}$ расщепляется в непустое конечное множество прообразов $F\_{k}(p) \subset X\_{k+1}$ мощности $M\_{p} \ge 2$ (для $\partial\mathbb{H}\_{core}$ имеем $M\_{p} \ge 16^{3^{k}}$ [\[Лемма IV.2\]](#lem-IV-2), для $K\_{coll}$ каждая нулевая координата расщепляется в $7$ троек $\Omega\_{0}$, откуда $M\_{p} \ge 7$), канонически упорядоченное лексикографически.

Любое конечное упорядоченное множество из $M \ge 2$ элементов детерминированно разбивается на дихотомическое дерево конечной высоты $\lceil \log\_{2} M \rceil$ без пустых листьев путём рекурсивного деления списка пополам ($\lfloor M/2 \rfloor$ и $\lceil M/2 \rceil$). Склейка этих конечных двоичных деревьев по уровням $k = 0, 1, 2, \ldots$ задаёт дерево clopen-разбиений $\{C\_{s}\}\_{s \in 2^{<\omega}}$, у которого на глубине $D(k) = \sum\_{j < k} \lceil \log\_{2} \max\_{p \in X\_{j}} M\_{p} \rceil$ каждый кусок $C\_{s}$ содержится внутри одного шара радиуса $2^{-k}$, откуда $\mathrm{diam}(C\_{s}) \le 2^{-k} \to 0$.

Сопоставление каждой точке $\pi \in X$ единственной ветви $s \in 2^{\omega}$ с $\{\pi\} = \bigcap\_{n} C\_{s\vert\_{n}}$ даёт непрерывную биекцию компакта на хаусдорфово пространство $2^{\omega}$, то есть гомеоморфизм в ZF без AC. $\square$

#### <span class="accent">— [Теорема V.2]</span>
{: .courier #thm-V-2}

Имеет место топологическое разложение $\partial\mathbb{H}\_{brunn} = \{\mathbf{1}\_{\infty}\} \sqcup K\_{coll}$, где $\{\mathbf{1}\_{\infty}\}$ — clopen синглтон, $K\_{coll} \cong 2^{\omega}$ [\[Теорема V.1\]](#thm-V-1), [\[Лемма V.5\]](#lem-V-5). При этом:

(а) $\{\mathbf{1}\_{\infty}\}$ инвариантно вперёд: $\sigma\_{r}(\mathbf{1}\_{\infty}) = \mathbf{1}\_{\infty}$.

(б) $\sigma\_{r}^{-1}(\mathbf{1}\_{\infty})$ гомеоморфно $(\partial\mathbb{H}\_{brunn})^{2}$, мощность $(2^{\aleph\_{0}})^{2} = 2^{\aleph\_{0}}$, пересекает $K\_{coll}$ [\[Лемма V.4\]](#lem-V-4).

(в) $K\_{coll}$ не инвариантно; $\sigma\_{r}(K\_{coll}) = \partial\mathbb{H}\_{brunn}$ [\[Лемма V.4\]](#lem-V-4).

(г) На уровне прямого гомеоморфизма: $\Phi\_{brunn}(K\_{coll}^{3}) \subsetneq K\_{coll}$.

***<span class="accent">Доказательство</span>***.

(1) Для (а): [\[Лемма V.3\]](#lem-V-3); для (б): [\[Лемма V.4\]](#lem-V-4); для (в): [\[Лемма V.4\]](#lem-V-4).

(2) Пусть $a, b, c \in K\_{coll}$; $a^{(0)} = b^{(0)} = c^{(0)} = \mathbf{0}$ [\[Определение V.3\]](#def-V-3), значит $\Phi\_{brunn}(a,b,c)^{(0)} = 0 \cdot 0 \cdot 0 = 0$, т.е. $\Phi\_{brunn}(a,b,c) \in K\_{coll}$ — включение.

Строгость включения: $\Phi\_{brunn}(\mathbf{1}\_{\infty}, \mathbf{1}\_{\infty}, \mathbf{0}\_{\infty}) \in K\_{coll}$ (на слое 0: $1 \cdot 1 \cdot 0 = 0$), но $(\mathbf{1}\_{\infty}, \mathbf{1}\_{\infty}, \mathbf{0}\_{\infty}) \notin K\_{coll}^{3}$. $\square$

---

#### <span class="accent">— [Интуитивное описание V]</span>
{: .courier}

**1. <span class="accent">С чего начали и почему</span>?**

С $\partial\mathbb{H}\_{core}$, $\partial\mathbb{H}\_{brunn}$ ([Раздел IV](#prt-IV)). Они компактны, мощность $2^{\aleph\_{0}}$. Формализм не запрещает ввести динамику через $\mathrm{Spec}(\omega)$.

**2. <span class="accent">Какие шаги выполнили</span>?**

(а) Определили $\Phi\_{core}$, $\Phi\_{brunn}$ [\[Определение V.1\]](#def-V-1) и доказали, что это гомеоморфизмы [\[Лемма V.1\]](#lem-V-1);

определили $\sigma\_{r}$ [\[Определение V.2\]](#def-V-2) и доказали, что это непрерывные сюръекции, не инъекции [\[Лемма V.2\]](#lem-V-2);

доказали характеризацию Брауэра [\[Теорема V.1\]](#thm-V-1);

доказали совершенность $K\_{coll}$ [\[Лемма V.5\]](#lem-V-5);

доказали разложение и динамическую асимметрию [\[Теорема V.2\]](#thm-V-2).

(б) Определили $\mathbf{0}\_{\infty}$ и $K\_{coll}$ [\[Определение V.3\]](#def-V-3);

установили неподвижные точки $\mathbf{1}\_{\infty}, \mathbf{0}\_{\infty}$ [\[Лемма V.3\]](#lem-V-3);

вычислили $\sigma\_{r}^{-1}(\mathbf{1}\_{\infty})$ и $\sigma\_{r}(K\_{coll})$ [\[Лемма V.4\]](#lem-V-4);

вывели асимметрию [\[Следствие V.1\]](#cor-V-1)

**3. <span class="accent">К чему пришли</span>?**

$\partial\mathbb{H}\_{core} \cong 2^{\omega}$, $\partial\mathbb{H}\_{brunn} = \{\mathbf{1}\_{\infty}\} \sqcup K\_{coll}$ с $K\_{coll} \cong 2^{\omega}$. Три сдвига $\sigma\_{r}$ — сюръекции, не инъекции. $\mathbf{1}\_{\infty}, \mathbf{0}\_{\infty}$ неподвижны. Динамическая асимметрия: $\{\mathbf{1}\_{\infty}\}$ инвариантно вперёд, но не назад; $\sigma\_{r}(K\_{coll}) = \partial\mathbb{H}\_{brunn}$.

**4. <span class="accent">Что это значит сейчас</span>?**

Несчётность из IV стала динамической: континуум нитей, континуум орбит.

---

### **Раздел VI. Фрактал**
{: .accent #prt-VI}

#### <span class="accent">— [Определение VI.1]</span>
{: .courier #def-VI-1}

Сигнатура $\mathcal{G} = (\Sigma, \mathcal{F})$ из [Раздела I](#prt-I) задаёт тернарную подстановку постоянной длины $\theta: \Sigma \to \Sigma^{3}$ по правилу $\theta(i) = j\_{i}k\_{i}l\_{i}$:

$$
\theta(1) = 234,\quad \theta(2) = 135,\quad \theta(3) = 126,\quad \theta(4) = 561,\quad \theta(5) = 462,\quad \theta(6) = 453.
$$

Матрица инцидентности $M \in \mathbb{N}^{6 \times 6}$: $M\_{ij} = 1$ при $j \in \{j\_{i}, k\_{i}, l\_{i}\}$, $0$ иначе. Сумма каждой строки и каждого столбца $M$ равна $3$ (каждый сорт входит в три триплета, каждый триплет содержит три сорта); значит $M$ примитивна ($M^{3} > 0$; индекс примитивности 3: например, $(M^{2})\_{14} = 0$, так как $N(1) = \{2,3,4\}$ и $N(4) = \{5,6,1\}$ не пересекаются, а по симметрии призмы $P\_{3}$ для всех трёх классов расстояний в $P\_{3}$ выполнено $(M^{3})\_{11} = 2 > 0$, $(M^{3})\_{12} = 7 > 0$ и $(M^{3})\_{14} = 4 > 0$, где четыре пути длины 3 из $1$ в $4$: $1 \to 2 \to 5 \to 4$, $1 \to 3 \to 6 \to 4$, $1 \to 4 \to 5 \to 4$, $1 \to 4 \to 6 \to 4$), $\lambda\_{PF}(M) = 3$, правый и левый векторы Перрона–Фробениуса равны $\mathbf{1} = (1,\dots,1)^{T}$.

#### <span class="accent">— [Замечание VI.1]</span>
{: .courier #rem-VI-1}

Два уровня необходимо различать.

(а) Типовой подстановочный подшифт $(X\_{\theta}, S)$: пространство последовательностей $X\_{\theta} \subseteq \Sigma^{\mathbb{N}}$, порождённое $\theta$, с односторонним сдвигом $S$. По теореме Мосье сложность $p(n)$ растёт линейно, откуда $h\_{top}(S\vert\_{X\_{\theta}}) = 0$; система строго эргодична с равномерными частотами $1/6$. Число $\log 3 = \log \lambda\_{PF}(M)$ характеризует скорость роста длины $\vert\theta^{k}(i)\vert = 3^{k}$, а не энтропию.

(б) Спектральная динамика $(\partial\mathbb{H}, \sigma\_{r})$: пространство булевых оценок на координатной сетке. Мощность слоёв растёт сверхэкспоненциально ($2^{6\cdot 3^{k}}$ для $\partial\mathbb{H}\_{core}$, $2^{3^{k}}$ для $\partial\mathbb{H}\_{brunn}$).

#### <span class="accent">— [Определение VI.2]</span>
{: .courier #def-VI-2}

Нить $\mathbf{0}\_{\infty} \in \partial\mathbb{H}\_{core}$ — постоянная нить с $u^{(k)} = \mathbf{0}$ для всех $k \geq 0$ (корректность: $T(\mathbf{0},\mathbf{0},\mathbf{0}) = \mathbf{0}$ покомпонентно). Нить $\mathbf{1}\_{\infty} \in \partial\mathbb{H}\_{core}$ — постоянная нить с $u^{(k)} = \mathbf{1}$ для всех $k \geq 0$ (корректность: $T(\mathbf{1},\mathbf{1},\mathbf{1}) = \mathbf{1}$ покомпонентно).

#### <span class="accent">— [Лемма VI.1]</span>
{: .courier #lem-VI-1}

$\Phi\_{core}$ и $\Phi\_{brunn}$ — гомеоморфизмы [\[Лемма V.1\]](#lem-V-1).

Для любого $n \geq 1$ и любого $r \in \{1,2,3\}$ прообраз $\sigma\_{r}^{-n}(\mathcal{U}\_{0})$ является фактор-разбиением (огрублением) $\mathcal{U}\_{n}$, индуцированным проекцией на одну компоненту с мультииндексом $(r, \dots, r)$ слоя $\mathcal{L}\_{n}$.

***<span class="accent">Доказательство</span>***.

На конечных слоях $\Phi^{-1}$ индуцируется каноническими биекциями $\mathrm{Spec}(\mathcal{L}\_{k+1}) = \mathrm{Spec}(\mathcal{L}\_{k}^{\otimes 3}) \cong (\mathrm{Spec}(\mathcal{L}\_{k}))^{3}$, поэтому $n$-кратное применение $p\_{r} \circ \Phi^{-1}$ переводит ограничения уровня 0 в ограничения на компоненте с мультииндексом $(r, \ldots, r)$ слоя $\mathcal{L}\_{n}$. $\square$

#### <span class="accent">— [Определение VI.3]</span>
{: .courier #def-VI-3}

На $\partial\mathbb{H} \in \{\partial\mathbb{H}\_{core}, \partial\mathbb{H}\_{brunn}\}$: экспоненциальная фильтрационная ультраметрика $d(\pi\_{1}, \pi\_{2}) := 2^{-k(\pi\_{1}, \pi\_{2})}$ при $\pi\_{1} \neq \pi\_{2}$, $d(\pi, \pi) := 0$, где $k(\pi\_{1}, \pi\_{2}) := \min\{k \in \mathbb{N} : \pi\_{1}^{(k)} \neq \pi\_{2}^{(k)}\}$; послойно-нормированная ультраметрика $d\_{norm}(\pi\_{1}, \pi\_{2}) := N\_{k(\pi\_{1}, \pi\_{2})}^{-1}$ при $\pi\_{1} \neq \pi\_{2}$, $d\_{norm}(\pi, \pi) := 0$, где $N\_{k}(\partial\mathbb{H}\_{core}) := \vert\mathrm{Spec}(\mathcal{L}\_{k})\vert = 2^{6\cdot 3^{k}}$, $N\_{k}(\partial\mathbb{H}\_{brunn}) := \vert\mathrm{Spec}(\mathcal{L}\_{k}^{brunn})\vert = 2^{3^{k}}$, а на подпространстве $K\_{coll}$ используется ограничение $d\_{norm}$ со слоями мощности $N\_{k}(K\_{coll}) = 2^{3^{k}} - 1$. Обе метрики совместимы с топологией Стоуна и заданы конструктивно в ZF.

#### <span class="accent">— [Теорема VI.1]</span>
{: .courier #thm-VI-1}

Для каждого $r \in \{1,2,3\}$: $h\_{\mathrm{top}}(\sigma\_{r}\vert\_{\partial\mathbb{H}\_{\mathrm{core}}}) = h\_{\mathrm{top}}(\sigma\_{r}\vert\_{\partial\mathbb{H}\_{\mathrm{brunn}}}) = +\infty$.

***<span class="accent">Доказательство</span>***.

(1) Для произвольного $m \geq 1$ пусть $\mathcal{U}\_{m}$ — конечное clopen-разбиение уровня $m$, различающее все $3^{m}$ координатных компонент слоя $\mathcal{L}\_{m}$ (элементы $\mathcal{U}\_{m}$ — цилиндры $C\_{m}(u)$ по всем $u \in \mathrm{Spec}(\mathcal{L}\_{m})$). Обозначим через $S\_{r} := \{\pi \in \partial\mathbb{H}\_{\mathrm{brunn}} : \pi\_{r^{k}} = \mathbf{1}\_{\infty} \text{ не выполнено, т.е. } \pi\_{r^{k}}^{(0)} = 0 \text{ для всех } k \geq 0\} \subset K\_{\mathrm{coll}}$ замкнутое $\sigma\_{r}$-инвариантное подпространство деревьев с чисто нулевым $r$-лучом.

(2) Пусть $s, t \in \{1, 2, 3\} \setminus \{r\}$ — два остальных индекса ветвления. На любом дереве $\pi \in S\_{r}$ в каждом узле $r^{k}$ ($k \geq 0$) его $r$-й потомок равен $0$, поэтому пара боковых поддеревьев с корнями $r^{k}s$ и $r^{k}t$ может выбираться совершенно независимо, не нарушая условия нулевого $r$-луча. В каждом из этих двух боковых поддеревьев любое распределение значений из $\{0, 1\}^{3^{m-1}}$ на глубине $m - 1$ (то есть на глубине $k + m$ исходного дерева) допускает согласованное продолжение до полной нити; всего на шаге $k$ получаем $(2^{3^{m-1}})^{2} = 2^{2 \cdot 3^{m-1}}$ независимых конфигураций.

Поскольку для различных $k \in \{0, \dots, n-1\}$ боковые поддеревья в узлах $r^{k}s$ и $r^{k}t$ попарно не пересекаются, число непустых элементов измельчения $\bigvee\_{k=0}^{n-1} \sigma\_{r}^{-k}(\mathcal{U}\_{m})$ не меньше $(2^{2 \cdot 3^{m-1}})^{n}$, откуда

$$
h_{\mathrm{top}}(\sigma_{r}\vert_{\partial\mathbb{H}_{\mathrm{brunn}}}) \geq h_{\mathrm{top}}(\sigma_{r}\vert_{S_{r}}, \mathcal{U}_{m}) = \lim_{n \to \infty} \frac{1}{n} \log N\left(\bigvee_{k=0}^{n-1} \sigma_{r}^{-k}(\mathcal{U}_{m})\right) \geq 2 \cdot 3^{m-1} \log 2.
$$

Переходя к супремуму по $m \to \infty$, получаем $h\_{\mathrm{top}}(\sigma\_{r}\vert\_{\partial\mathbb{H}\_{\mathrm{brunn}}}) \geq \sup\_{m \geq 1} (2 \cdot 3^{m-1} \log 2) = +\infty$.

(3) Для $\partial\mathbb{H}\_{\mathrm{core}}$: каноническое вложение $\pi\_{\infty}^{\ast}: \partial\mathbb{H}\_{\mathrm{brunn}} \hookrightarrow \partial\mathbb{H}\_{\mathrm{core}}$ [\[Следствие III.2\]](#cor-III-2) является замкнутым вложением компактов и сплетает сдвиги ($\sigma\_{r}^{\mathrm{core}} \circ \pi\_{\infty}^{\ast} = \pi\_{\infty}^{\ast} \circ \sigma\_{r}^{\mathrm{brunn}}$). В силу монотонности топологической энтропии на замкнутых инвариантных подпространствах в ZF имеем $h\_{\mathrm{top}}(\sigma\_{r}\vert\_{\partial\mathbb{H}\_{\mathrm{core}}}) \geq h\_{\mathrm{top}}(\sigma\_{r}\vert\_{\partial\mathbb{H}\_{\mathrm{brunn}}}) = +\infty$. $\square$

#### <span class="accent">— [Теорема VI.2]</span>
{: .courier #thm-VI-2}

В ультраметрике $d = 2^{-k}$: $\dim\_{H}(\partial\mathbb{H}\_{\mathrm{core}}, d) = \dim\_{H}(K\_{\mathrm{coll}}, d) = +\infty$.

В послойно-нормированной ультраметрике $d\_{\mathrm{norm}}$: нижняя и верхняя коробочные размерности расслаиваются и равны $\underline{\dim}\_{B}(\partial\mathbb{H}\_{\mathrm{core}}, d\_{\mathrm{norm}}) = \underline{\dim}\_{B}(K\_{\mathrm{coll}}, d\_{\mathrm{norm}}) = \frac{1}{3}$ и $\overline{\dim}\_{B}(\partial\mathbb{H}\_{\mathrm{core}}, d\_{\mathrm{norm}}) = \overline{\dim}\_{B}(K\_{\mathrm{coll}}, d\_{\mathrm{norm}}) = 1$, тогда как хаусдорфовы размерности удовлетворяют $\dim\_{H}(K\_{\mathrm{coll}}, d\_{\mathrm{norm}}) = 0$ и $\frac{1}{9} \le \dim\_{H}(\partial\mathbb{H}\_{\mathrm{core}}, d\_{\mathrm{norm}}) \le \frac{s\_{\ast}}{3} < \frac{1}{3}$, где $s\_{\ast} := 1 + \frac{1}{12}\log\_{2} f(1/2) < 1$.

***<span class="accent">Доказательство</span>***.

(1) При $d = 2^{-k}$: верхние оценки $\dim\_{H} \leq \underline{\dim}\_{B} \leq +\infty$ тривиальны. Для нижней оценки выделим в $K\_{\mathrm{coll}}$ замкнутое компактное поддерево $Y = \varprojlim\_{k} Y\_{k}$, в котором на каждом шаге $k \to k+1$ каждый нулевой узел расщепляется только в одну из $4$ троек $\Omega\_{\ge 2} = \{(0,0,0), (1,0,0), (0,1,0), (0,0,1)\}$ (удваивая число нулей: $z(q^{(k)}) \ge 2^{k}$). Зададим на $Y$ проективно согласованную вероятностную меру $\mu\_{Y}$ индуктивным делением массы по реальным потомкам: $\mu\_{Y}(Y \cap C\_{0}(0)) := 1$ и $\mu\_{Y}(Y \cap C\_{k+1}(q')) := \mu\_{Y}(Y \cap C\_{k}(q)) / 4^{z(q)}$ (счётно-аддитивную на компакте $Y$ в ZF без AC).

Для любого цилиндра уровня $k$ выполнено $\mu\_{Y}(Y \cap C\_{k}(q)) \le \prod\_{j=0}^{k-1} 4^{-2^{j}} = 4 \cdot 2^{-2^{k+1}}$, что при любом фиксированном $t > 0$ и достаточно больших $k$ не превосходит $2^{-kt} = \mathrm{diam}\_{d}(C\_{k}(q))^{t}$.

По лемме Фростмана $\dim\_{H}(K\_{\mathrm{coll}}, d) \ge t$ для всех $t > 0$, откуда $\dim\_{H}(K\_{\mathrm{coll}}, d) = +\infty$, а в силу изометричности вложения $\pi\_{\infty}^{\ast}$ в метрике $d$ также $\dim\_{H}(\partial\mathbb{H}\_{\mathrm{core}}, d) = +\infty$.

(2) При $d\_{\mathrm{norm}}$: обозначим $r\_{k} := N\_{k}^{-1}$. Поскольку все точки цилиндра $C\_{k}(u)$ уровня $k$ совпадают на слое $k$ включительно и впервые различаются на уровне $k+1$, истинный диаметр цилиндра равен $\mathrm{diam}\_{\mathrm{norm}}(C\_{k}(u)) = r\_{k+1}$ (где $r\_{k+1} = r\_{k}^{3}$ для $\partial\mathbb{H}\_{\mathrm{core}}$ и $\frac{\log r\_{k+1}}{\log r\_{k}} \to 3$ для $K\_{\mathrm{coll}}$). Для радиуса $\varepsilon \in [r\_{k+1}, r\_{k})$ минимальное число шаров диаметра $\le \varepsilon$ равно $N\_{k}$, откуда $\overline{\dim}\_{B} = \lim\_{k \to \infty} \frac{\log N\_{k}}{-\log r\_{k}} = 1$ и $\underline{\dim}\_{B} = \lim\_{k \to \infty} \frac{\log N\_{k}}{-\log r\_{k+1}} = \frac{1}{3}$.

Для $K\_{\mathrm{coll}}$ покрытие из главного нулевого цилиндра $C\_{M}(\mathbf{0})$ уровня $M$ (диаметра $r\_{M+1} = (2^{3^{M+1}} - 1)^{-1}$) и всех $6 \cdot 3^{m-1}$ боковых цилиндров первого сбоя каждого уровня $m \ge M$ (диаметра $r\_{m+1}$) имеет сумму $s$-х степеней диаметров $r\_{M+1}^{s} + \sum\_{m=M}^{\infty} 6 \cdot 3^{m-1} r\_{m+1}^{s} \to 0$ при $M \to \infty$ для любого $s > 0$, откуда $\dim\_{H}(K\_{\mathrm{coll}}, d\_{\mathrm{norm}}) = 0$.

(3) Для $\partial\mathbb{H}\_{\mathrm{core}}$ при $d\_{\mathrm{norm}}$: обозначим $c(v) := \lvert T^{-1}(v)\rvert$ для $v \in \mathbb{F}\_{2}^{6}$; известно $16 \le c(v) \le 126\,736$ [\[Лемма IV.2\]](#lem-IV-2), $c(\mathbf{1}) = 16 \neq 126\,736 = c(\mathbf{0})$ и $\sum\_{v} c(v) = 2^{18}$. Послойно равномерная вероятностная мера $\mu\_{\mathrm{core}}(C\_{k+1}(q)) := \mu\_{\mathrm{core}}(C\_{k}(p)) / \prod\_{t=1}^{3^{k}} c(p\_{t})$ с $\mu\_{\mathrm{core}}(C\_{0}(p)) = 1/64$ удовлетворяет $\mu\_{\mathrm{core}}(C\_{k}(p)) \le 2^{-4} \cdot 2^{-2\cdot 3^{k}} = \frac{1}{16} r\_{k+1}^{1/9} = \frac{1}{16}\mathrm{diam}\_{\mathrm{norm}}(C\_{k}(p))^{1/9}$, что по лемме Фростмана даёт $\dim\_{H}(\partial\mathbb{H}\_{\mathrm{core}}, d\_{\mathrm{norm}}) \ge \frac{1}{9}$.

Для верхней оценки при $s \in (0, 1)$ построим двухуровневое покрытие $\mathcal{C}\_{k}(s)$: цилиндры $C\_{k}(p)$ с $\prod\_{t=1}^{3^{k}} c(p\_{t}) > 2^{36s\cdot 3^{k}}$ оставляем на уровне $k$ (истинный диаметр $r\_{k+1} = 2^{-18 \cdot 3^{k}}$), а остальные дробим на дочерние цилиндры уровня $k+1$ (истинный диаметр $r\_{k+2} = r\_{k+1}^{3} = 2^{-54 \cdot 3^{k}}$).

Оценивая оба вклада через показатель $\theta = 1/2$, получаем $\Sigma\_{k}(s) \le 2 \cdot \big(2^{12(1-3s)} f(1/2)\big)^{3^{k}}$, где $f(1/2) = \frac{1}{64}\sum\_{v \in \mathbb{F}\_{2}^{6}} \sqrt{c(v)/4096} < 1$ по строгому неравенству Йенсена (непостоянство $c(v)$). При $s > \frac{s\_{\ast}}{3}$, где $s\_{\ast} := 1 + \frac{1}{12}\log\_{2} f(1/2) < 1$, имеем $\Sigma\_{k}(s) \to 0$, откуда $\dim\_{H}(\partial\mathbb{H}\_{\mathrm{core}}, d\_{\mathrm{norm}}) \le \frac{s\_{\ast}}{3} < \frac{1}{3}$. $\square$

#### <span class="accent">— [Замечание VI.2]</span>
{: .courier #rem-VI-2}

В отличие от равномерной послойной разметки $1/N\_{k}$, не образующей проективной системы [\[Замечание VI.4\]](#rem-VI-4), проективно согласованная мера $\mu\_{Y}$ на поддереве $Y \subset K\_{\mathrm{coll}}$ и послойно делящаяся мера $\mu\_{\mathrm{core}}$ на $\partial\mathbb{H}\_{\mathrm{core}}$ корректно определены в ZF без AC и вскрывают мультифрактальный разрыв между осцилляцией коробочных размерностей ($\underline{\dim}\_{B} = \frac{1}{3} < 1 = \overline{\dim}\_{B}$) и хаусдорфовой размерностью ($\dim\_{H}(K\_{\mathrm{coll}}, d\_{\mathrm{norm}}) = 0$, $\frac{1}{9} \le \dim\_{H}(\partial\mathbb{H}\_{\mathrm{core}}, d\_{\mathrm{norm}}) \le \frac{s\_{\ast}}{3} < \frac{1}{3}$) в нормированной метрике $d\_{\mathrm{norm}}$.

#### <span class="accent">— [Теорема VI.3]</span>
{: .courier #thm-VI-3}

(а) $\partial\mathbb{H}\_{core} = V\_{0} \sqcup V\_{+}$, где $V\_{0} := \{\pi : \pi^{(0)} = \mathbf{0}\}$, $V\_{+} := \{\pi : \pi^{(0)} \neq \mathbf{0}\}$ — непустые clopen.

(б) $V\_{+}$ инвариантно вперёд относительно всех трёх сдвигов ($\sigma\_{r}(V\_{+}) \subseteq V\_{+}$), причём для $r \in \{1, 2\}$ включение строгое, а для $r = 3$ — равенство ($\sigma\_{3}(V\_{+}) = V\_{+}$). $V\_{0}$ отображается на всё пространство: $\sigma\_{r}(V\_{0}) = \partial\mathbb{H}\_{core}$.

(в) Ни $(\partial\mathbb{H}\_{core}, \sigma\_{r})$, ни $(\partial\mathbb{H}\_{brunn}, \sigma\_{r})$ не являются топологически транзитивными и не обладают свойством топологического перемешивания.

***<span class="accent">Доказательство</span>***.

(1) Из дискретности слоя 0 (а) — очевидно.

(2) Если $\pi \in V\_{+}$, то $T(\pi\_{1}^{(0)}, \pi\_{2}^{(0)}, \pi\_{3}^{(0)}) = \pi^{(0)} \neq \mathbf{0}$, откуда $\pi\_{r}^{(0)} \neq \mathbf{0}$ для всех $r$, т.е. $\sigma\_{r}(\pi) \in V\_{+}$. Для $r=1$ множество $\{j\_{i}\} = \{1,2,4,5\}$ не содержит $6$; если $\eta \in V\_{+}$ с $\eta^{(0)} = e\_{6}$, то $T(e\_{6}, v^{2}, v^{3}) = \mathbf{0}$ для любых $v^{2}, v^{3}$ (так как $(e\_{6})\_{j\_{i}} = 0$), значит $\sigma\_{1}^{-1}(\eta) \subseteq V\_{0}$, т.е. $\eta \notin \sigma\_{1}(V\_{+})$ — строгое включение.

(3) Для $r=2$: $\{k\_{i}\} = \{2,3,5,6\}$ не содержит $1$; если $\eta^{(0)} = e\_{1}$, то $T(v^{1}, e\_{1}, v^{3}) = \mathbf{0}$, значит $\eta \notin \sigma\_{2}(V\_{+})$ — строгое включение. Для $r=3$: $i \mapsto l\_{i}$ — биекция $\{4,5,6,1,2,3\}$; для любого $\eta \in V\_{+}$ точка $\pi := \Phi\_{core}(\mathbf{1}\_{\infty}, \mathbf{1}\_{\infty}, \eta)$ (где $\mathbf{1}\_{\infty} \in \partial\mathbb{H}\_{core}$ — [\[Определение VI.2\]](#def-VI-2)) имеет $\pi^{(0)}\_{i} = T(\mathbf{1}, \mathbf{1}, \eta^{(0)})\_{i} = 1 \cdot 1 \cdot \eta^{(0)}\_{l\_{i}} = \eta^{(0)}\_{l\_{i}}$; так как $l$ — биекция и $\eta^{(0)} \neq \mathbf{0}$, $\pi^{(0)} \neq \mathbf{0}$, т.е. $\pi \in V\_{+}$, и $\sigma\_{3}(\pi) = \eta$ — равенство.

Для $V\_{0}$: при $\pi = \Phi\_{core}(\eta, \mathbf{0}\_{\infty}, \mathbf{0}\_{\infty})$ имеем $\sigma\_{1}(\pi) = \eta$ (аналогично для $r=2,3$).

(4) В силу $\sigma\_{r}^{n}(V\_{+}) \subseteq V\_{+}$ и $V\_{0} \cap V\_{+} = \varnothing$ имеем $V\_{+} \cap \sigma\_{r}^{-n}(V\_{0}) = \varnothing$ для всех $n \geq 0$.

Для $\partial\mathbb{H}\_{brunn}$ — $\{\mathbf{1}\_{\infty}\} \cap \sigma\_{r}^{-n}(K\_{coll}) = \varnothing$ [\[Теорема V.2\]](#thm-V-2). $\square$

#### <span class="accent">— [Замечание VI.3]</span>
{: .courier #rem-VI-3}

Динамическая асимметрия $\partial\mathbb{H}\_{core} = V\_{0} \sqcup V\_{+}$ структурно аналогична разложению $\partial\mathbb{H}\_{brunn} = \{\mathbf{1}\_{\infty}\} \sqcup K\_{coll}$, но не тождественна: в $\partial\mathbb{H}\_{brunn}$ инвариантное вперёд ядро $\{\mathbf{1}\_{\infty}\}$ — одна изолированная точка, тогда как в $\partial\mathbb{H}\_{core}$ ядро $V\_{+}$ — несчётное clopen, строго вложенное в себя под действием $\sigma\_{1}, \sigma\_{2}$.

#### <span class="accent">— [Лемма VI.2]</span>
{: .courier #lem-VI-2}

(а) В $\partial\mathbb{H}\_{\mathrm{brunn}}$ общими неподвижными точками всех трёх сдвигов $\sigma\_{1}, \sigma\_{2}, \sigma\_{3}$ являются только две точки $\{\mathbf{0}\_{\infty}, \mathbf{1}\_{\infty}\}$, однако объединение периодических точек $\bigcup\_{w \in \{1,2,3\}^{+}} \mathrm{Fix}(\sigma\_{w})$ плотно во всём $\partial\mathbb{H}\_{\mathrm{brunn}}$.

(б) В $\partial\mathbb{H}\_{\mathrm{core}}$ точки $\mathbf{0}\_{\infty} \in V\_{0}$, $\mathbf{1}\_{\infty} \in V\_{+}$ — общие неподвижные точки всех $\sigma\_{r}$, но множество неподвижных точек $\sigma\_{1}$ не плотно.

***<span class="accent">Доказательство</span>***.

(1) Любое непустое базовое clopen $U \subseteq \partial\mathbb{H}\_{\mathrm{brunn}}$ задаётся фиксацией $u^{(k)} \in \{0,1\}^{3^{k}}$ на уровне $k$. Если $u^{(k)} = \mathbf{1}^{\otimes 3^{k}}$, то $\mathbf{1}\_{\infty} \in U \cap \mathrm{Fix}(\sigma\_{1})$.

Если $u^{(k)} \neq \mathbf{1}^{\otimes 3^{k}}$, то в $u^{(k)}$ существует нулевая координата с адресом $w \in \{1, 2, 3\}^{k}$ ($k \ge 1$). Определим отображение $\Phi\_{w}: \partial\mathbb{H}\_{\mathrm{brunn}} \to \partial\mathbb{H}\_{\mathrm{brunn}}$, подставляя в $k$-кратную композицию гомеоморфизма $\Phi\_{\mathrm{brunn}}$ переменную нить $\eta$ в слот с адресом $w$, а в каждый боковой слот $v \in \{1, 2, 3\}^{k} \setminus \{w\}$ — постоянную нить $\mathbf{1}\_{\infty}$ при $u\_{v}^{(k)} = 1$ и постоянную нить $\mathbf{0}\_{\infty}$ при $u\_{v}^{(k)} = 0$.

Поскольку в слоте $w$ стоит нуль ($u\_{w}^{(k)} = 0$), на уровне $k$ образом $\Phi\_{w}(\eta)$ при любом $\eta \in \partial\mathbb{H}\_{\mathrm{brunn}}$ является в точности вектор $u^{(k)}$, то есть $\Phi\_{w}(\partial\mathbb{H}\_{\mathrm{brunn}}) \subseteq U$. При этом $\Phi\_{w}$ сжимает расстояния в метрике $d = 2^{-n}$ минимум в $2^{k}$ раз; по принципу сжимающих отображений на компактном (следовательно, полном) метрическом пространстве $\partial\mathbb{H}\_{\mathrm{brunn}}$ в чистом ZF без AC существует единственная неподвижная точка $\pi = \Phi\_{w}(\pi) \in U$, удовлетворяющая $\sigma\_{w}(\pi) = \pi$.

(2) Для $\mathbf{0}\_{\infty}, \mathbf{1}\_{\infty}$ неподвижность следует из $T(\mathbf{0}, \mathbf{0}, \mathbf{0}) = \mathbf{0}$, $T(\mathbf{1}, \mathbf{1}, \mathbf{1}) = \mathbf{1}$. Clopen $\{\pi \in \partial\mathbb{H}\_{\mathrm{core}} : \pi^{(0)} = e\_{1}\}$ не содержит неподвижных точек $\sigma\_{1}$: если $\sigma\_{1}(\pi) = \pi$ и $\pi^{(0)} = e\_{1}$, то $\pi\_{1}^{(0)} = e\_{1}$ (так как $\sigma\_{1}(\pi)^{(0)} = p\_{1}(\Phi\_{\mathrm{core}}^{-1}(\pi))^{(0)} = \pi\_{1}^{(0)}$), и $T(e\_{1}, \pi\_{2}^{(0)}, \pi\_{3}^{(0)}) = \pi^{(0)} = e\_{1}$; но $T(e\_{1}, v^{2}, v^{3})\_{1} = (e\_{1})\_{j\_{1}} \cdot (v^{2})\_{k\_{1}} \cdot (v^{3})\_{l\_{1}} = (e\_{1})\_{2} \cdot \dots = 0 \neq 1 = (e\_{1})\_{1}$ — противоречие.

Значит $\pi\_{1}^{(0)} \neq e\_{1}$, т.е. $\sigma\_{1}(\pi)^{(0)} \neq \pi^{(0)}$ — не неподвижна. $\square$

#### <span class="accent">— [Замечание VI.4]</span>
{: .courier #rem-VI-4}

Границы Раздела VI:

(а) Классификация периодических орбит произвольных периодов $p \geq 2$ в $\partial\mathbb{H}\_{core}$ не проводится.

(б) Проективно согласованная равномерная послойная мера (равный вес $1/\vert\mathrm{Spec}(\mathcal{L}\_{k})\vert$ всем точкам слоя $k$) не образует проективной системы при $\alpha\_{k}^{\ast}$, поскольку мощности слоёв $(\alpha\_{k}^{\ast})^{-1}(p)$ непостоянны ($7^{z(q)}$ для $\partial\mathbb{H}\_{brunn}$, зависимость от $p\_{t}$ для $\partial\mathbb{H}\_{core}$); тривиальные $\sigma\_{r}$-инвариантные меры Дирака в точках $\mathbf{0}\_{\infty}$, $\mathbf{1}\_{\infty}$ существуют; построение неатомарных эргодических $\sigma\_{r}$-инвариантных мер остаётся за рамками и не является необходимым для Раздела VI.

(в) Аттракторные свойства в смысле сходимости орбит не устанавливаются.

---

### **Раздел VII. Противоречие**
{: .accent #prt-VII}

#### <span class="accent">— [Определение VII.1]</span>
{: .courier #def-VII-1}

Шесть рамок:

(а) $\mathcal{R}\_{1} = \mathbf{PROP}\_{\Sigma}^{\mathrm{mark}}$: свободные строгие $\Sigma$-цветные симметричные моноидальные PROP, оснащённые выделенным набором порождающих $1$-ячеек $\{\alpha\_{i}: i \to w\_{i}\}\_{i \in \Sigma}$ ($w\_{i} \in \Sigma^{\ast}$), с морфизмами PROP, сохраняющими цвета $\Sigma$ и выделенную маркировку генераторов ($\alpha\_{i} \mapsto \alpha\_{i}^{\prime}$) [\[Раздел I\]](#prt-I).

(б) $\mathcal{R}\_{2} = \mathbf{BoolAlg}$: коммутативные идемпотентные $\mathbb{F}\_{2}$-алгебры с единицей [\[Раздел II\]](#prt-II).

(в) $\mathcal{R}\_{3} = \mathbf{Coalg}\_{F}(\mathbf{BoolAlg})$: $F$-коалгебры в $\mathbf{BoolAlg}$ [\[Раздел III\]](#prt-III).

(г) $\mathcal{R}\_{4} = \mathbf{Stone}$: компактные хаусдорфовы нульмерные пространства [\[Раздел IV\]](#prt-IV).

(д) $\mathcal{R}\_{5} = \mathbf{Dyn}(\mathbf{Stone})$: пары $(X, (\sigma\_{1}, \sigma\_{2}, \sigma\_{3}))$ с непрерывными $\sigma\_{r}: X \to X$ [\[Раздел V\]](#prt-V).

(е) $\mathcal{R}\_{6} = \mathbf{UMetDyn}$: тройки $(X, (\sigma\_{1}, \sigma\_{2}, \sigma\_{3}), d)$ с ультраметрикой $d$, согласованной с топологией, и билипшицевыми (в частности, изометрическими) отображениями, коммутирующими со сдвигами $\sigma\_{r}$, в качестве морфизмов [\[Раздел VI\]](#prt-VI).

#### <span class="accent">— [Определение VII.2]</span>
{: .courier #def-VII-2}

Смена рамки между $\mathcal{R}\_{i}$ и $\mathcal{R}\_{i+1}$ — функтор $F: \mathcal{R}\_{a} \to \mathcal{R}\_{b}$ ($\{a, b\} = \{i, i+1\}$, направление указано в таблице [\[Теорема VII.1\]](#thm-VII-1)), который не отражает изоморфизмы: существуют объекты $A, A^{\prime} \in \mathcal{R}\_{a}$ с $A \not\cong A^{\prime}$, но $F(A) \cong F(A^{\prime})$ в $\mathcal{R}\_{b}$.

Инвариант изоморфизма $I$ на $\mathcal{R}\_{a}$ не восстанавливается после применения $F$, если не существует инварианта $J$ на $\mathcal{R}\_{b}$ такого, что $I = J \circ F$; это доказывается предъявлением пары $A, A^{\prime} \in \mathcal{R}\_{a}$ с $F(A) \cong F(A^{\prime})$ и $I(A) \neq I(A^{\prime})$.

#### <span class="accent">— [Теорема VII.1]</span>
{: .courier #thm-VII-1}

Конструкция Разделов I–VI реализуется как двухветвевой зигзаг из пяти функторов между шестью рамками (связывающий ветвь индивидуального ядра $B\_{6} \leftarrow (B\_{6}, \alpha) \leadsto \mathbb{H}\_{\mathrm{core}} \to \partial\mathbb{H}\_{\mathrm{core}}$ и факторную брунновскую ветвь $B\_{6}/I \leftarrow (B\_{6}/I, \bar\alpha) \leadsto \mathbb{H}\_{\mathrm{brunn}} \to \partial\mathbb{H}\_{\mathrm{brunn}}$ через факторизацию $q\_{0}: B\_{6} \twoheadrightarrow B\_{6}/I$, рекурсивную проекцию $\pi\_{\infty}: \mathbb{H}\_{\mathrm{core}} \twoheadrightarrow \mathbb{H}\_{\mathrm{brunn}}$ и двойственное $\sigma\_{r}$-эквивариантное вложение $\pi\_{\infty}^{\ast}: \partial\mathbb{H}\_{\mathrm{brunn}} \hookrightarrow \partial\mathbb{H}\_{\mathrm{core}}$). Каждый функтор не отражает изоморфизмы (примеры в таблице). Ни один из пяти функторов не запрещён в ZF; ни один не вынуждается внутренней дедукцией предыдущей рамки.

| Смена | Переход | Функтор | Пример склейки | Инвариант, не восстанавливаемый в $\mathcal{R}\_{b}$ |
|---|---|---|---|---|
| 1 | $\mathcal{R}\_{1} \to \mathcal{R}\_{2}$ (I → II) | $\mathrm{Sem}: \mathbf{PROP}\_{\Sigma}^{\mathrm{mark}} \to \mathbf{BoolAlg}$ (ковариантный, $\mathbf{C} \mapsto B\_{6}/I(\mathbf{C})$) | $\mathcal{G}\_{1}$ с $\alpha\_{1}^{(1)}: 1 \to 2\otimes 2\otimes 4$ и $\mathcal{G}\_{2}$ с $\alpha\_{1}^{(2)}: 1 \to 2\otimes 4\otimes 4$: в $B\_{6}$ оба дают $x\_{2}x\_{4}$ (по идемпотентности $x^{2} = x$), но мультимножества $\{2,2,4\} \neq \{2,4,4\}$ не эквивалентны никакой симметрией, значит $\mathbf{C}(\mathcal{G}\_{1}) \not\cong \mathbf{C}(\mathcal{G}\_{2})$ в $\mathbf{PROP}\_{\Sigma}^{\mathrm{mark}}$ | Булева структура (аксиома $x\_{i}^{2} = x\_{i}$); свойства объекта: $V(I) = \{\mathbf{0}, \mathbf{1}\}$, $I + \langle x\_{i}\rangle = \mathfrak{m}\_{\mathbf{0}}$ |
| 2 | $\mathcal{R}\_{2} \leftarrow \mathcal{R}\_{3}$ (II → III) | $U\_{2}: \mathbf{Coalg}\_{F}(\mathbf{BoolAlg}) \to \mathbf{BoolAlg}$, $(H, \omega) \mapsto H$ (забывающий) | $(B\_{6}, \alpha)$ с $\alpha$ [\[Определение III.2\]](#def-III-2) (инъективно, [\[Лемма III.1\]](#lem-III-1)) и $(B\_{6}, \alpha\_{\mathrm{triv}})$ с $\alpha\_{\mathrm{triv}}(x\_{i}) = x\_{1} \otimes x\_{1} \otimes x\_{1}$ (не инъективно: $\alpha\_{\mathrm{triv}}(x\_{1} + x\_{2}) = 0$); инъективность $\omega$ — инвариант изоморфизма коалгебр, значит $(B\_{6}, \alpha) \not\cong (B\_{6}, \alpha\_{\mathrm{triv}})$ | Копредел $\mathbb{H}\_{\mathrm{core}}$, изоморфизм $\mathbb{H} \cong \mathbb{H}^{\otimes 3}$ |
| 3 | $\mathcal{R}\_{3} \to \mathcal{R}\_{4}$ (III → IV) | $\mathrm{Spec}: \mathbf{Coalg}\_{F}(\mathbf{BoolAlg})^{\mathrm{op}} \to \mathbf{Stone}$, $(H, \omega) \mapsto \mathrm{Spec}(H)$ (контравариантный: забывание $\omega$ + двойственность Стоуна) | $(H, \omega\_{\mathrm{core}})$ и $(H, \omega\_{\mathrm{deg}})$ на $H \cong \mathrm{FreeBool}(\aleph\_{0})$, где $\omega\_{\mathrm{deg}}(a) = \varepsilon(a) \cdot (1 \otimes 1 \otimes 1)$ для $\varepsilon \in \mathrm{Spec}(H)$; $\omega\_{\mathrm{deg}}$ не инъективно ($\ker\varepsilon \neq \{0\}$), значит $(H, \omega\_{\mathrm{core}}) \not\cong (H, \omega\_{\mathrm{deg}})$ | Глобальные оценки, $\partial\mathbb{H}\_{\mathrm{core}}$; единственный атом $e\_{\mathbf{1}}$ в $\mathbb{H}\_{\mathrm{brunn}}$ и соответствующая изолированная точка $\mathbf{1}\_{\infty}$ в $\partial\mathbb{H}\_{\mathrm{brunn}}$ |
| 4 | $\mathcal{R}\_{4} \leftarrow \mathcal{R}\_{5}$ (IV → V) | $U\_{4}: \mathbf{Dyn}(\mathbf{Stone}) \to \mathbf{Stone}$, $(X, (\sigma\_{1}, \sigma\_{2}, \sigma\_{3})) \mapsto X$ (забывающий) | $(2^{\omega}, (\mathrm{id}, \mathrm{id}, \mathrm{id}))$ и $(2^{\omega}, (\sigma\_{1}, \sigma\_{2}, \sigma\_{3}))$: $U\_{4}$ одинаково, но $h\_{\mathrm{top}}(\mathrm{id}) = 0 \neq +\infty = h\_{\mathrm{top}}(\sigma\_{r})$, значит динамики неизоморфны | Необратимые сюръекции $\sigma\_{r}$, достижимость $\mathbf{1}\_{\infty}$; топологическая энтропия $h\_{\mathrm{top}}(\sigma\_{r}) = +\infty$ |
| 5 | $\mathcal{R}\_{5} \leftarrow \mathcal{R}\_{6}$ (V → VI) | $U\_{5}: \mathbf{UMetDyn} \to \mathbf{Dyn}(\mathbf{Stone})$, $(X, (\sigma\_{1}, \sigma\_{2}, \sigma\_{3}), d) \mapsto (X, (\sigma\_{1}, \sigma\_{2}, \sigma\_{3}))$ (забывающий) | $(\partial\mathbb{H}\_{\mathrm{core}}, (\sigma\_{r}), d)$ и $(\partial\mathbb{H}\_{\mathrm{core}}, (\sigma\_{r}), d\_{\mathrm{norm}})$: $U\_{5}$ одинаково, $\dim\_{H} = +\infty$ vs $\dim\_{H} \in [1/9, s\_{\ast}/3] \subset (0, 1/3)$ | $\dim\_{H} = +\infty$ (при $d = 2^{-k}$), мультифрактальное расслоение $\dim\_{H} \in [1/9, s\_{\ast}/3] < \underline{\dim}\_{B} = 1/3 < 1 = \overline{\dim}\_{B}$ (при $d\_{\mathrm{norm}}$) |

***<span class="accent">Доказательство</span>***.

Для каждой смены — предъявлен функтор и пара неизоморфных объектов $\mathcal{R}\_{a}$ с изоморфными образами в $\mathcal{R}\_{b}$.

(1) $\mathrm{Sem}$: для морфизмов маркированных PROP $f: \mathbf{C} \to \mathbf{D}$, сохраняющих цвета и выделенные генераторы, профили $w\_{i}$ совпадают и $I(\mathbf{C}) = I(\mathbf{D})$, так что $\mathrm{Sem}(f) = \mathrm{id}\_{B\_{6}/I(\mathbf{C})}$ корректно определён. В $B\_{6}$ выполнено $x^{2} = x$, значит $\mathrm{Sem}(\alpha\_{1}^{(1)})(x\_{1}) = x\_{2} \cdot x\_{2} \cdot x\_{4} = x\_{2}x\_{4} = x\_{2} \cdot x\_{4} \cdot x\_{4} = \mathrm{Sem}(\alpha\_{1}^{(2)})(x\_{1})$; тем самым $I(\mathbf{C}(\mathcal{G}\_{1})) = I(\mathbf{C}(\mathcal{G}\_{2}))$ и $\mathrm{Sem}(\mathbf{C}(\mathcal{G}\_{1})) = \mathrm{Sem}(\mathbf{C}(\mathcal{G}\_{2}))$. В $\mathbf{C}(\mathcal{G}\_{1})$ генератор $\alpha\_{1}^{(1)}$ имеет кодомен-слово $2 \otimes 2 \otimes 4$; в $\mathbf{C}(\mathcal{G}\_{2})$ — слово $2 \otimes 4 \otimes 4$; симметрии $\sigma$ переставляют множители, но не меняют кратностей; мультимножества $\{2,2,4\} \neq \{2,4,4\}$, значит $\mathbf{C}(\mathcal{G}\_{1}) \not\cong \mathbf{C}(\mathcal{G}\_{2})$.

(2) $U\_{2}$: $(B\_{6}, \alpha) \not\cong (B\_{6}, \alpha\_{\mathrm{triv}})$, так как $\alpha$ инъективно [\[Лемма III.1\]](#lem-III-1), а $\alpha\_{\mathrm{triv}}$ — нет; инъективность структурного морфизма сохраняется при изоморфизме коалгебр. При этом $U\_{2}(B\_{6}, \alpha) = B\_{6} = U\_{2}(B\_{6}, \alpha\_{\mathrm{triv}})$.

(3) $\mathrm{Spec}$ (действующий на объекты как композиция забывающего функтора $\mathbf{Coalg}\_{F}(\mathbf{BoolAlg}) \to \mathbf{BoolAlg}$ и двойственности Стоуна $(H, \omega) \mapsto \mathrm{Spec}(H)$): для счётной $H \cong \mathrm{FreeBool}(\aleph\_{0})$ все коалгебры дают $\mathrm{Spec}(H) \cong 2^{\omega}$ [\[Замечание IV.1\]](#rem-IV-1); $\omega\_{\mathrm{deg}}(a) = \varepsilon(a) \cdot (1\otimes 1\otimes 1)$ — гомоморфизм булевых алгебр с $\ker\varepsilon \neq \{0\}$, не инъективен; $\omega\_{\mathrm{core}}$ инъективен [\[Теорема III.1\]](#thm-III-1); значит $(H, \omega\_{\mathrm{core}}) \not\cong (H, \omega\_{\mathrm{deg}})$, но их образы в $\mathbf{Stone}$ гомеоморфны $2^{\omega}$.

(4) $U\_{4}$: $(\mathrm{id}, \mathrm{id}, \mathrm{id})$ на $2^{\omega}$ имеет $h\_{\mathrm{top}} = 0$; сдвиги $(\sigma\_{1}, \sigma\_{2}, \sigma\_{3})$ — $h\_{\mathrm{top}} = +\infty$ ( [\[Теорема VI.1\]](#thm-VI-1), топологический инвариант, метрика не используется); значит $(2^{\omega}, (\mathrm{id}, \mathrm{id}, \mathrm{id})) \not\cong (2^{\omega}, (\sigma\_{1}, \sigma\_{2}, \sigma\_{3}))$, но $U\_{4}$ стирает сдвиги, давая один и тот же объект $2^{\omega}$ в $\mathbf{Stone}$.

(5) $U\_{5}$: $(\partial\mathbb{H}\_{\mathrm{core}}, (\sigma\_{r}), d)$ и $(\partial\mathbb{H}\_{\mathrm{core}}, (\sigma\_{r}), d\_{\mathrm{norm}})$ [\[Теорема VI.2\]](#thm-VI-2) имеют разные $\dim\_{H}$ ($+\infty$ при $d$ против $\dim\_{H} \in [1/9, s\_{\ast}/3] \subset (0, 1/3)$ при $d\_{\mathrm{norm}}$), значит не билипшицево изоморфны в $\mathbf{UMetDyn}$; но $U\_{5}$ стирает $d$, давая один и тот же $(\partial\mathbb{H}\_{\mathrm{core}}, (\sigma\_{r}))$. $\square$


#### <span class="accent">— [Замечание VII.1]</span>
{: .courier #rem-VII-1}

Пять переходов зигзага не сводятся к однотипному «стиранию данных»: $\mathrm{Sem}$ осуществляет необратимое семантическое сжатие; $U\_{2}, U\_{4}, U\_{5}$ забывают добавленные структуры; $\mathrm{Spec}$ представляет собой двойственную смену языка представления между $\mathbf{BoolAlg}$ и $\mathbf{Stone}^{\mathrm{op}}$.

Инвариант $h\_{\mathrm{top}}$ относится к рамке $\mathcal{R}\_{5}$ (топологическая динамика), а метрика $d$ в $\mathcal{R}\_{6}$ добавляет $\dim\_{H}$, зависящую от выбора шкалы: $+\infty$ при $d = 2^{-k}$ и значение в $[1/9, s\_{\ast}/3] \subset (0, 1/3)$ при $d\_{\mathrm{norm}}$ (при $\underline{\dim}\_{B} = 1/3 < 1 = \overline{\dim}\_{B}$) [\[Теорема VI.2\]](#thm-VI-2).

#### <span class="accent">— [Теорема VII.2]</span>
{: .courier #thm-VII-2}

Ни одна из шести рамок $\mathcal{R}\_{1}, \dots, \mathcal{R}\_{6}$ не отражает изоморфизмы полной двухветвевой диаграммы реализаций $\mathfrak{A}$ (содержащей отмеченные компоненты $\mathfrak{A}\_{i} \in \mathcal{R}\_{i}$ вдоль ветвей ядра и фактора, связанные факторизацией $q\_{0}: B\_{6} \twoheadrightarrow B\_{6}/I$, рекурсивной проекцией $\pi\_{\infty}: \mathbb{H}\_{\mathrm{core}} \twoheadrightarrow \mathbb{H}\_{\mathrm{brunn}}$ и $\sigma\_{r}$-эквивариантным вложением $\pi\_{\infty}^{\ast}: \partial\mathbb{H}\_{\mathrm{brunn}} \hookrightarrow \partial\mathbb{H}\_{\mathrm{core}}$, где изоморфизм диаграмм сохраняет все отмеченные компоненты и коммутирует со структурными стрелками): для каждой проекции $P\_{i}(\mathfrak{A}) := \mathfrak{A}\_{i}$ существуют допустимые полные диаграммы $\mathfrak{A} \not\cong \mathfrak{A}^{\prime}$ с $P\_{i}(\mathfrak{A}) \cong P\_{i}(\mathfrak{A}^{\prime})$ в $\mathcal{R}\_{i}$.

***<span class="accent">Доказательство</span>***.

(1) Для проекций $P\_{2}, \dots, P\_{6}$: пусть $\mathcal{G}\_{1} = (\Sigma, \mathcal{F}\_{1})$ — каноническая лексикографическая презентация над призмой $P\_{3}$ [\[Определение I.2\]](#def-I-2), а $\mathcal{G}\_{2} = g \cdot \mathcal{G}\_{1}$ получена действием отражения $g = (2\,3)(5\,6) \in \mathrm{Aut}(P\_{3})$ на цвета $\Sigma$ без перестановки выходных столбцов ($w\_{i}^{\prime} = (g(j\_{g^{-1}(i)}), g(k\_{g^{-1}(i)}), g(l\_{g^{-1}(i)}))$). В $\mathcal{G}\_{2}$ имеем $w\_{1}^{\prime} = (3, 2, 4) \neq (2, 3, 4) = w\_{1}$ и $w\_{4}^{\prime} = (6, 5, 1) \neq (5, 6, 1) = w\_{4}$, поэтому в $\mathcal{R}\_{1} = \mathbf{PROP}\_{\Sigma}^{\mathrm{mark}}$ имеем $\mathbf{C}(\mathcal{G}\_{1}) \not\cong \mathbf{C}(\mathcal{G}\_{2})$, откуда $\mathfrak{A}(\mathcal{G}\_{1}) \not\cong \mathfrak{A}(\mathcal{G}\_{2})$ как полные диаграммы.

Однако перестановка цветов $g$ задаёт изоморфизм $\varphi\_{0}: B\_{6} \xrightarrow{\sim} B\_{6}$ ($\varphi\_{0}(x\_{i}) = x\_{g(i)}$), сохраняющий идеал $I$ и сплетающий развёртки $\alpha^{(2)} \circ \varphi\_{0} = \varphi\_{0}^{\otimes 3} \circ \alpha^{(1)}$ без перестановки тензорных сомножителей. Продолжение по слоям даёт изоморфизмы коалгебр $\mathbb{H}\_{\mathrm{core}}^{(1)} \cong \mathbb{H}\_{\mathrm{core}}^{(2)}$ и $\mathbb{H}\_{\mathrm{brunn}}^{(1)} \cong \mathbb{H}\_{\mathrm{brunn}}^{(2)}$, а двойственный гомеоморфизм Стоуна сохраняет фильтрацию (являясь изометрией для $d$ и $d\_{\mathrm{norm}}$) и коммутирует с каждым сдвигом $\sigma\_{r}$ ($r = 1, 2, 3$) и вложением $\pi\_{\infty}^{\ast}$. Тем самым $P\_{i}(\mathfrak{A}(\mathcal{G}\_{1})) \cong P\_{i}(\mathfrak{A}(\mathcal{G}\_{2}))$ для всех $i = 2, \dots, 6$.

(2) Для проекции $P\_{1}$: возьмём две полные диаграммы $\mathfrak{A}(\mathcal{G}\_{1}, d)$ и $\mathfrak{A}(\mathcal{G}\_{1}, d\_{\mathrm{norm}})$ с общей сигнатурой $\mathcal{G}\_{1}$, но с ультраметриками $d = 2^{-k}$ и $d\_{\mathrm{norm}}$ на уровне $\mathcal{R}\_{6}$ [\[Теорема VI.2\]](#thm-VI-2). Их компоненты в $\mathcal{R}\_{1}$ совпадают ($P\_{1}(\mathfrak{A}(\mathcal{G}\_{1}, d)) = \mathbf{C}(\mathcal{G}\_{1}) = P\_{1}(\mathfrak{A}(\mathcal{G}\_{1}, d\_{\mathrm{norm}}))$), но в $\mathcal{R}\_{6}$ они не изоморфны в силу различия хаусдорфовых размерностей ($+\infty$ против $\dim\_{H} < 1/3$), откуда $\mathfrak{A}(\mathcal{G}\_{1}, d) \not\cong \mathfrak{A}(\mathcal{G}\_{1}, d\_{\mathrm{norm}})$. Композиция стрелок зигзага не определена из-за несовместимости направлений функторов; цепь I–VI удерживается только как согласованная двухветвевая диаграмма. $\square$

#### <span class="accent">— [Следствие VII.1]</span>
{: .courier #cor-VII-1}

При фиксированной архитектуре переходов зигзага (включающей семантическую проекцию $\mathrm{Sem}$, рекурсивный эндофунктор $F(X) = X^{\otimes 3}$, копредел, двойственность Стоуна $\mathrm{Spec}$, адресные сдвиги $\sigma\_{r}$ и конкретное правило послойной ультраметризации $d\_{\mathrm{norm}}$) все объекты всех шести уровней определяются в чистом ZF с точностью до канонических изоморфизмов одним свободным входным параметром — выбором исходной маркированной сигнатуры $\mathcal{G} = (\Sigma, \mathcal{F})$ в Разделе I (искусственная артикуляция), не обосновываемым ни одной из рамок $\mathcal{R}\_{1}\text{–}\mathcal{R}\_{6}$.

***<span class="accent">Доказательство</span>***.

Ни одна рамка не отражает изоморфизмы полной диаграммы [\[Теорема VII.2\]](#thm-VII-2). После фиксации правила метризации и остальных конструкторов перехода каждая последующая компонента канонически наследуется от $\mathcal{G} = (\Sigma, \mathcal{F})$ с точностью до канонических изоморфизмов в ZF; обоснование самой архитектуры переходов и выбора $\mathcal{G}$ не входит ни в одну из рамок $\mathcal{R}\_{1}\text{–}\mathcal{R}\_{6}$. $\square$

#### <span class="accent">— [Замечание VII.2]</span>
{: .courier #rem-VII-2}

Раздел VII не утверждает логического противоречия вида $A \wedge \neg A$ (метатеория ZF остаётся непротиворечивой) и не утверждает невозможности построения иных собственных языков вне шести классических рамок. Его предмет — структурное противоречие требований к представлению единого объекта:

(а) Зигзаг из пяти функторов разных типов (сжатие $\mathrm{Sem}$, забывания $U\_{2}, U\_{4}, U\_{5}$ и двойственность $\mathrm{Spec}$), не отражающих изоморфизмы.

(б) Невозможность удержать полную двухветвевую диаграмму реализаций внутри одной из шести классических рамок без потери различимости других уровней.

(в) Открытое звено — выбор $\mathcal{G}$ (искусственная артикуляция, [\[Раздел I\]](#prt-I)) и архитектуры переходов, не обоснованные внутри I–VI.

---

### **Раздел VIII. Естественная артикуляция**
{: .accent #prt-VIII}

#### <span class="accent">— [Определение VIII.1]</span>
{: .courier #def-VIII-1}

Класс допустимых презентаций $\mathfrak{P}\_{6}$ — все упорядоченные $6$-сортовые тернарные сигнатуры $\mathcal{G} = (\Sigma, \mathcal{F})$ ($\Sigma = \{1, \dots, 6\}$, $\mathcal{F} = \{\alpha\_{i}: i \to j\_{i} \otimes k\_{i} \otimes l\_{i}\}\_{i \in \Sigma}$, с позиционными отображениями $\theta\_{1}(i) = j\_{i}$, $\theta\_{2}(i) = k\_{i}$, $\theta\_{3}(i) = l\_{i}$ и индуцированными отображениями куба $V = \mathbb{F}\_{2}^{6}$ правилом $P\_{r}(v)\_{i} = v\_{\theta\_{r}(i)}$, так что $\Phi\_{\mathcal{G}}(u, v, w) = P\_{1}(u) \wedge P\_{2}(v) \wedge P\_{3}(w)$), удовлетворяющие:

(а) Отсутствие самоссылок и различие множителей в каждом триплете: $j\_{i}, k\_{i}, l\_{i}$ попарно различны и $i \notin \{j\_{i}, k\_{i}, l\_{i}\}$ для всех $i \in \Sigma$.

(б) Сильная связность и примитивность матрицы инцидентности $M$ ($M^{3} > 0$).

(в) Наличие уникальных свидетелей координат: для каждого $i \in \Sigma$ существует позиция $r(i) \in \{1, 2, 3\}$ такая, что значение $\theta\_{r(i)}(i)$ не встречается в той же позиции ни в одной другой строке.

(г) Позиционное ветвление и порождение атомов: существуют три различные позиции $r\_{0}, r\_{1}, r\_{2} \in \{1, 2, 3\}$, для которых: (1) $P\_{r\_{0}}: V \to V$ биективно; (2) $P\_{r\_{1}}$ не биективно, то есть существует координата $m\_{0} \in \Sigma \setminus \mathrm{Im}(\theta\_{r\_{1}})$; (3) meet-подполурешётка $(V, \wedge)$, порождённая объединением $\mathrm{Im}(P\_{r\_{1}}) \cup \mathrm{Im}(P\_{r\_{2}})$, содержит все шесть единичных векторов $e\_{1}, \dots, e\_{6}$.

Для $\mathcal{G} \in \mathfrak{P}\_{6}$ через $\mathrm{Sym}\_{\mathrm{ord}}(\mathcal{F}) \leq S\_{6}$ обозначим группу перестановок, сохраняющих упорядоченные тройки $(j\_{i}, k\_{i}, l\_{i})$, то есть $\pi(\theta\_{r}(i)) = \theta\_{r}(\pi(i))$ для всех $i \in \Sigma$ и $r = 1, 2, 3$.

#### <span class="accent">— [Замечание VIII.1]</span>
{: .courier #rem-VIII-1}

Параметры $(6, 3)$ — число сортов и арность — зафиксированы в определении $\mathfrak{P}\_{6}$ как выбор, а не выведены из более общих принципов. Внутри принятого определения $\mathfrak{P}\_{6}$ условие сильной связности в (б) является следствием примитивности $M^{3} > 0$, а условие уникальных свидетелей (в) следует из биективности позиционной проекции $P\_{r\_{0}}$ в условии (г).

Оба пункта сохранены в формулировке для явной преемственности с предыдущими разделами. Вопрос о минимальности пары $(6, 3)$ (существуют ли сильно связные конъюнктивные сети с меньшим числом сортов или арности 2, допускающие одновременно свидетелей инъективности и нетривиальную динамическую асимметрию) в настоящем разделе не ставится и не решается.

Условие (г) объединяет минимальное ветвление ($\lvert\Phi\_{\mathcal{G}}^{-1}(w)\rvert \ge 2$) и достаточную позиционную различимость для реконструкции; вопрос о том, является ли оно минимально необходимым среди всех тернарных таблиц с тривиальным нелинейным централизатором, остаётся внешней по отношению к текущему построению границей.

#### <span class="accent">— [Определение VIII.2]</span>
{: .courier #def-VIII-2}

Пусть $(H, \omega\_{H})$ — $F$-коалгебра с изоморфизмом $\omega\_{H}: H \xrightarrow{\sim} H^{\otimes 3}$, и пусть $\omega\_{H}^{(0)} := \mathrm{id}\_{H}$, $\omega\_{H}^{(k+1)} := \omega\_{H}^{\otimes 3^{k}} \circ \omega\_{H}^{(k)}$. Для любой конечной подкоалгебры $f\_{0}: (C, \omega\_{C}) \hookrightarrow (H, \omega\_{H})$ семейство гомоморфизмов

$$
f_{k} := \left(\omega_{H}^{(k)}\right)^{-1} \circ f_{0}^{\otimes 3^{k}}: C^{\otimes 3^{k}} \longrightarrow H \qquad (k \geq 0)
$$

однозначно задаёт совместимый коконус ($f\_{k+1} \circ \omega\_{C}^{\otimes 3^{k}} = f\_{k}$ в силу $\omega\_{H} \circ f\_{0} = f\_{0}^{\otimes 3} \circ \omega\_{C}$) и канонический морфизм коалгебр $\Phi\_{C}: \varinjlim\_{k \geq 0} C^{\otimes 3^{k}} \to H$.

Подкоалгебра $C \subseteq H$ называется копредельно-порождающей $H$, если $\Phi\_{C}$ является изоморфизмом $F$-коалгебр.

#### <span class="accent">— [Теорема VIII.1]</span>
{: .courier #thm-VIII-1}

В $\mathbf{BoolAlg}$ счётная безатомная булева алгебра $\mathrm{FreeBool}(\aleph\_{0})$ (любой объект, изоморфный $\mathbb{H}\_{\mathrm{core}}(\mathcal{G})$) не определяет канонического коалгебраического эндоморфизма $\omega: \mathrm{FreeBool}(\aleph\_{0}) \to F(\mathrm{FreeBool}(\aleph\_{0}))$, порождающего структуру I–VI:

(1) Любые две $\mathcal{G}, \mathcal{G}^{\prime} \in \mathfrak{P}\_{6}$ дают $\mathbb{H}\_{\mathrm{core}}(\mathcal{G}) \cong \mathbb{H}\_{\mathrm{core}}(\mathcal{G}^{\prime}) \cong \mathrm{FreeBool}(\aleph\_{0})$ в чистом ZF;

(2) На $\mathrm{FreeBool}(\aleph\_{0})$ существуют коалгебраические структуры, не изоморфные ни одной $(\mathbb{H}\_{\mathrm{core}}(\mathcal{G}), \omega\_{\mathrm{core}}(\mathcal{G}))$;

(3) Без выбора $\mathcal{G} \in \mathfrak{P}\_{6}$ коалгебраическая динамика I–VI не определена.

***<span class="accent">Доказательство</span>***.

(1) Условие уникальных свидетелей [\[Определение VIII.1\]](#def-VIII-1) обеспечивает сюръективность $\Phi\_{\mathcal{G}}$ и инъективность начального гомоморфизма $\alpha\_{0}$ [\[Лемма III.1\]](#lem-III-1). По условию [\[Определения VIII.1\]](#def-VIII-1) одна проекция $P\_{r\_{0}}$ биективна, а проекция $P\_{r\_{1}}$ пропускает координату $m\_{0}$; для произвольного $w \in V$, полагая $v^{r\_{2}} = \mathbf{1}$, задавая единицы на всех используемых координатах $v^{r\_{1}}$ при свободном выборе бита $v\_{m\_{0}}^{r\_{1}} \in \{0, 1\}$ и определяя $v^{r\_{0}} = P\_{r\_{0}}^{-1}(w)$, получаем $\lvert\Phi\_{\mathcal{G}}^{-1}(w)\rvert \ge 2$ для каждого $w \in V$.

Следовательно, каждый атом слоя $k$ расщепляется не менее чем на $2^{3^{k}} \ge 2$ атомов следующего слоя, так что копредел $\mathbb{H}\_{\mathrm{core}}(\mathcal{G}) = \varinjlim\_{k} \mathcal{L}\_{k}$ счётен, бесконечен и безатомен; конструктивное челночное построение Кантора по явной нумерации конечных слоёв даёт изоморфизм носителей $\mathbb{H}\_{\mathrm{core}}(\mathcal{G}) \cong \mathrm{FreeBool}(\aleph\_{0})$ в чистом ZF без Аксиомы Выбора [\[Теорема III.2\]](#thm-III-2).

(2) Зафиксируем $\varepsilon \in \mathrm{Spec}(H)$ для $H = \mathrm{FreeBool}(\aleph\_{0})$; определим $\omega\_{\mathrm{deg}}: H \to H^{\otimes 3}$ правилом $\omega\_{\mathrm{deg}}(a) = \varepsilon(a) \cdot (1 \otimes 1 \otimes 1)$. Гомоморфизм булевых алгебр: $\omega\_{\mathrm{deg}}(a \wedge b) = \varepsilon(a \wedge b)(1\otimes 1\otimes 1) = \varepsilon(a)\varepsilon(b)(1\otimes 1\otimes 1) = \omega\_{\mathrm{deg}}(a)\omega\_{\mathrm{deg}}(b)$; $\omega\_{\mathrm{deg}}(1) = 1$; $\omega\_{\mathrm{deg}}(a \vee b) = \omega\_{\mathrm{deg}}(a) + \omega\_{\mathrm{deg}}(b) + \omega\_{\mathrm{deg}}(a \wedge b)$.

Не инъективен: $\ker\varepsilon \neq \{0\}$ (ядро характера в безатомной алгебре бесконечно), $\omega\_{\mathrm{deg}}(\ker\varepsilon) = 0$. При этом $\omega\_{\mathrm{core}}(\mathcal{G})$ инъективен [\[Лемма III.1\]](#lem-III-1); инъективность — инвариант изоморфизма коалгебр. Значит $(H, \omega\_{\mathrm{deg}}) \not\cong (\mathbb{H}\_{\mathrm{core}}(\mathcal{G}), \omega\_{\mathrm{core}}(\mathcal{G}))$.

(3) Из (1) и (2): носитель $\mathrm{FreeBool}(\aleph\_{0})$ не выделяет $\omega\_{\mathrm{core}}(\mathcal{G})$ без $\mathcal{G} \in \mathfrak{P}\_{6}$. $\square$

#### <span class="accent">— [Лемма VIII.1]</span>
{: .courier #lem-VIII-1}

Для любой $\mathcal{G} \in \mathfrak{P}\_{6}$:

(а) В $(\mathbb{H}\_{\mathrm{core}}(\mathcal{G}), \omega\_{\mathrm{core}}(\mathcal{G}))$ подкоалгебра $\iota\_{0}(B\_{6})$ — единственная конечная копредельно-порождающая подкоалгебра минимальной размерности ($\dim\_{\mathbb{F}\_{2}} = 64$).

(б) $\mathrm{Aut}(\mathbb{H}\_{\mathrm{core}}(\mathcal{G}), \omega\_{\mathrm{core}}(\mathcal{G})) \cong \mathrm{Aut}(B\_{6}, \alpha\_{0}) \cong \mathrm{Sym}\_{\mathrm{ord}}(\mathcal{F})$.

***<span class="accent">Доказательство</span>***.

(1) Для $C = \iota\_{0}(B\_{6})$ имеем $\dim\_{\mathbb{F}\_{2}}(C) = 64$, замкнутость относительно $\omega\_{\mathrm{core}}$ ($\omega\_{\mathrm{core}}(\iota\_{0}(x)) = \iota\_{1}(\alpha\_{0}(x)) \in \iota\_{0}(B\_{6})^{\otimes 3}$) [\[Следствие III.3\]](#cor-III-3) и совпадение $f\_{k} = \iota\_{k}$ после отождествления $B\_{6}^{\otimes 3^{k}} = \mathcal{L}\_{k}$, поэтому $\Phi\_{\iota\_{0}(B\_{6})}: \varinjlim\_{k} B\_{6}^{\otimes 3^{k}} \xrightarrow{\sim} \mathbb{H}\_{\mathrm{core}}(\mathcal{G})$ является изоморфизмом [\[Теорема III.1\]](#thm-III-1).

(2) Пусть $f\_{0}: (C, \omega\_{C}) \hookrightarrow (H, \omega\_{H})$ ($H = \mathbb{H}\_{\mathrm{core}}(\mathcal{G})$) — произвольная конечная копредельно-порождающая подкоалгебра. В силу конечности $C$ существует минимальный индекс $m \geq 0$ такой, что $f\_{0}(C) = \iota\_{m}(C\_{0}) \subseteq \iota\_{m}(\mathcal{L}\_{m})$ для некоторой булевой подалгебры $C\_{0} \subseteq \mathcal{L}\_{m}$. Из замкнутости подкоалгебры $f\_{0}(C)$ относительно $\omega\_{H}$ и инъективности $\iota\_{m}$ следует $\alpha\_{m, m+1}(C\_{0}) \subseteq C\_{0}^{\otimes 3}$. По построению копредела $\omega\_{H}^{(K)} \circ \iota\_{m+K} = \iota\_{m}^{\otimes 3^{K}}$ [\[Следствие III.3\]](#cor-III-3) при отождествлении $\mathcal{L}\_{m+K} = \mathcal{L}\_{m}^{\otimes 3^{K}}$, откуда $f\_{K}(C^{\otimes 3^{K}}) = (\omega\_{H}^{(K)})^{-1}(\iota\_{m}(C\_{0})^{\otimes 3^{K}}) = \iota\_{m+K}(C\_{0}^{\otimes 3^{K}})$.

Поскольку $\Phi\_{C}$ сюръективен, а конечномерное пространство $\iota\_{m}(\mathcal{L}\_{m})$ покрывается возрастающей цепью $\bigcup\_{K \geq 0} \iota\_{m+K}(C\_{0}^{\otimes 3^{K}})$, существует $K\_{0} \geq 1$ такое, что $\iota\_{m}(\mathcal{L}\_{m}) \subseteq \iota\_{m+K\_{0}}(C\_{0}^{\otimes 3^{K\_{0}}})$, то есть $\alpha\_{m, m+K\_{0}}(\mathcal{L}\_{m}) \subseteq C\_{0}^{\otimes 3^{K\_{0}}}$. В силу подкоалгебраической замкнутости $\alpha\_{m, m+1}(C\_{0}) \subseteq C\_{0}^{\otimes 3}$ это включение сохраняется при переходе к любому большему $K \geq \max(K\_{0}, 3)$: $\alpha\_{m, m+K}(\mathcal{L}\_{m}) \subseteq C\_{0}^{\otimes 3^{K}}$ в $\mathcal{L}\_{m}^{\otimes 3^{K}}$.

Покажем, что всякий кандидат $C\_{0} \subseteq \mathcal{L}\_{m}$ на слойное представление конечного копредельно-порождающего семени (удовлетворяющий $\alpha\_{m, m+1}(C\_{0}) \subseteq C\_{0}^{\otimes 3}$ и $\alpha\_{m, m+K}(\mathcal{L}\_{m}) \subseteq C\_{0}^{\otimes 3^{K}}$) совпадает с $\mathcal{L}\_{m}$. Пусть $\chi\_{\mathbf{1}}: \mathcal{L}\_{m} \to \mathbb{F}\_{2}$ — тождественный характер, переводящий все образующие $x\_{s, w}$ слоя $m$ ($s \in \Sigma$, $w \in \{1, 2, 3\}^{m}$) в $1$. Подставляя ограничение $\chi\_{\mathbf{1}}\mid\_{C\_{0}}$ во все тензорные сомножители $C\_{0}^{\otimes 3^{K}}$, кроме одного сомножителя с индексом $u \in \{1, 2, 3\}^{K}$, получаем $\mathbb{F}\_{2}$-линейную проекцию $\Pi\_{u}: C\_{0}^{\otimes 3^{K}} \to C\_{0}$, действующую на чистых тензорах как $\Pi\_{u}(\bigotimes\_{v \in \{1,2,3\}^{K}} a\_{v}) = \big(\prod\_{v \neq u} \chi\_{\mathbf{1}}(a\_{v})\big) a\_{u} \in C\_{0}$.

Применяя $\Pi\_{u}$ к образу $\alpha\_{m, m+K}(x\_{i, w}) = \bigotimes\_{v \in \{1, 2, 3\}^{K}} x\_{\theta\_{v}(i), w} \in C\_{0}^{\otimes 3^{K}}$ и учитывая $\chi\_{\mathbf{1}}(x\_{\theta\_{v}(i), w}) = 1$ для всех $v \neq u$, находим $\Pi\_{u}(\alpha\_{m, m+K}(x\_{i, w})) = x\_{\theta\_{u}(i), w} \in C\_{0}$. В силу примитивности $M^{3} > 0$ [\[Определение VIII.1\]](#def-VIII-1) и $K \geq 3$ множество $\{\theta\_{u}(i) : i \in \Sigma,\; u \in \{1, 2, 3\}^{K}\}$ совпадает со всем $\Sigma$, откуда все порождающие переменные $x\_{s, w}$ лежат в $C\_{0}$, то есть $C\_{0} = \mathcal{L}\_{m}$ и $C = \iota\_{m}(\mathcal{L}\_{m})$.

(3) При $m \geq 1$ имеем $\dim\_{\mathbb{F}\_{2}}(C) = 64^{3^{m}} > 64$. Минимум размерности (64) достигается единственно при $m = 0$, то есть для $C = \iota\_{0}(B\_{6})$.

(4) Свойства конечности, копредельного порождения и размерности инвариантны относительно любого изоморфизма $F$-коалгебр; в силу единственности $\iota\_{0}(B\_{6})$ по пункту (а) любой автоморфизм $\Psi$ пары $(\mathbb{H}\_{\mathrm{core}}(\mathcal{G}), \omega\_{\mathrm{core}}(\mathcal{G}))$ сохраняет $\iota\_{0}(B\_{6})$ и однозначно определяется двойственной биекцией $\varphi: V \xrightarrow{\sim} V$ ($V = \mathbb{F}\_{2}^{6}$), сплетающей $\Phi\_{\mathcal{G}}$: $\varphi(\Phi\_{\mathcal{G}}(v^{1}, v^{2}, v^{3})) = \Phi\_{\mathcal{G}}(\varphi v^{1}, \varphi v^{2}, \varphi v^{3})$.

Шаг 1: $\varphi(\mathbf{0}) = \mathbf{0}$ и $\varphi(\mathbf{1}) = \mathbf{1}$. В силу сильной связности $\mathcal{G}$ выполнено $V(I) = \{\mathbf{0}, \mathbf{1}\}$ [\[Теорема II.1\]](#thm-II-1), и из $\Phi\_{\mathcal{G}}(\varphi(\mathbf{0}), \varphi(\mathbf{0}), \varphi(\mathbf{0})) = \varphi(\mathbf{0})$ следует $\varphi(\mathbf{0}) \in V(I)$. Если $\varphi(\mathbf{0}) = \mathbf{1}$, то для $v^{2}$ с $\varphi(v^{2}) = \mathbf{0}$ (сюръективность) $\mathbf{1} = \varphi(\mathbf{0}) = \varphi(\Phi\_{\mathcal{G}}(\mathbf{0}, v^{2}, \mathbf{1})) = \Phi\_{\mathcal{G}}(\mathbf{1}, \mathbf{0}, \varphi(\mathbf{1})) = \mathbf{0}$ — противоречие.

Шаг 2: подстановка $\mathbf{1}$ на две из трёх позиций даёт $\varphi \circ P\_{r} = P\_{r} \circ \varphi$ для $r = 1, 2, 3$, а подстановка $\mathbf{1}$ на позицию $r\_{2}$ из [\[Определения VIII.1\]](#def-VIII-1) вместе с биективностью $P\_{r\_{0}}$ даёт $\varphi(a \wedge y) = \varphi(a) \wedge \varphi(y)$ для всех $a \in \mathrm{Im}(P\_{r\_{1}}) \cup \mathrm{Im}(P\_{r\_{2}})$ и всех $y \in V$.

Шаг 3: множество $A\_{\varphi} := \{a \in V : \forall y \in V,\; \varphi(a \wedge y) = \varphi(a) \wedge \varphi(y)\}$ замкнуто относительно $\wedge$: если $a, b \in A\_{\varphi}$, то $\varphi((a \wedge b) \wedge y) = \varphi(a \wedge (b \wedge y)) = \varphi(a) \wedge \varphi(b \wedge y) = \varphi(a) \wedge \varphi(b) \wedge \varphi(y) = \varphi(a \wedge b) \wedge \varphi(y)$ (с учётом $\varphi(a \wedge b) = \varphi(a) \wedge \varphi(b)$). По условию [\[Определения VIII.1\]](#def-VIII-1) отсюда следует $e\_{i} \in A\_{\varphi}$ для всех $i = 1, \dots, 6$.

Шаг 4: для каждого $i \in \{1, \dots, 6\}$ множество $A\_{i} := \{y \in V : y\_{i} = 1\}$ имеет мощность $2^{5} = 32$. Из $\varphi(e\_{i} \wedge y) = \varphi(e\_{i}) \wedge \varphi(y)$ при $y \in A\_{i}$ получаем $\varphi(e\_{i}) \leq \varphi(y)$, поэтому образ $\varphi(A\_{i})$ лежит в верхнем интервале $\{w \in V : \varphi(e\_{i}) \leq w\}$ мощности $2^{6 - q}$, где $q \geq 1$ — число единичных координат вектора $\varphi(e\_{i})$ ($\varphi(e\_{i}) \neq \mathbf{0}$ по инъективности $\varphi$ и $\varphi(\mathbf{0}) = \mathbf{0}$). Из $32 \leq 2^{6 - q}$ следует $q = 1$, то есть $\varphi(e\_{i}) = e\_{\pi(i)}$ для некоторой перестановки $\pi \in S\_{6}$, а равенство мощностей даёт $y\_{i} = 1 \iff \varphi(y)\_{\pi(i)} = 1$, то есть $\varphi(y)\_{\pi(i)} = y\_{i}$ для всех $y \in V$ и $i \in \Sigma$.

Шаг 5: сплетение $\varphi(\Phi\_{\mathcal{G}}(v^{1}, v^{2}, v^{3})) = \Phi\_{\mathcal{G}}(\varphi v^{1}, \varphi v^{2}, \varphi v^{3})$ влечёт $\pi(\theta\_{r}(i)) = \theta\_{r}(\pi(i))$ для всех $r = 1, 2, 3$, то есть $\pi \in \mathrm{Sym}\_{\mathrm{ord}}(\mathcal{F})$. Обратно, каждая $\pi \in \mathrm{Sym}\_{\mathrm{ord}}(\mathcal{F})$ задаёт автоморфизм $\varphi\_{0}: B\_{6} \xrightarrow{\sim} B\_{6}$ ($\varphi\_{0}(x\_{i}) = x\_{\pi(i)}$) с $\alpha\_{0} \circ \varphi\_{0} = \varphi\_{0}^{\otimes 3} \circ \alpha\_{0}$, который по универсальному свойству копредела единственным образом продолжается до автоморфизма $\Psi\_{\pi} = \varinjlim\_{k} \varphi\_{0}^{\otimes 3^{k}} \in \mathrm{Aut}(\mathbb{H}\_{\mathrm{core}}(\mathcal{G}), \omega\_{\mathrm{core}}(\mathcal{G}))$. $\square$

#### <span class="accent">— [Замечание VIII.2]</span>
{: .courier #rem-VIII-2}

Без условия копредельного порождения в $\mathbb{H}\_{\mathrm{core}}$ есть меньшая подкоалгебра $\mathbb{F}\_{2} = \{0, 1\}$ (размерности 1): она является подкоалгеброй, поскольку $\alpha\_{0}(1) = 1 \otimes 1 \otimes 1$ и $\alpha\_{0}(0) = 0$, но образ её коконуса равен $\mathbb{F}\_{2}$, а не $\mathbb{H}\_{\mathrm{core}}$. В $\mathbb{H}\_{\mathrm{brunn}}$ меньшими подкоалгебрами являются $\mathbb{F}\_{2}$ (не являющаяся копредельно-порождающей) и $B\_{6}/I$ (копредельно-порождающая размерности 2, с копределом $\mathrm{colim}\_{k} F^{k}(B\_{6}/I) = \mathbb{H}\_{\mathrm{brunn}}$). Только в $\mathbb{H}\_{\mathrm{core}}$ 64-мерная $\iota\_{0}(B\_{6})$ — единственная минимальная копредельно-порождающая подкоалгебра.

#### <span class="accent">— [Теорема VIII.2]</span>
{: .courier #thm-VIII-2}

(а) Для $\mathcal{G}, \mathcal{G}^{\prime} \in \mathfrak{P}\_{6}$ коалгебры $(\mathbb{H}\_{\mathrm{core}}(\mathcal{G}), \omega\_{\mathrm{core}}(\mathcal{G})) \cong (\mathbb{H}\_{\mathrm{core}}(\mathcal{G}^{\prime}), \omega\_{\mathrm{core}}(\mathcal{G}^{\prime}))$ изоморфны $\iff$ презентации $\mathcal{G}$ и $\mathcal{G}^{\prime}$ сопряжены действием некоторой перестановки $\pi \in S\_{6}$ ($\pi \circ \theta\_{r}^{\mathcal{G}} = \theta\_{r}^{\mathcal{G}^{\prime}} \circ \pi$ для $r = 1, 2, 3$), причём стабилизатором конкретной презентации является $\mathrm{Sym}\_{\mathrm{ord}}(\mathcal{G})$ (реконструкция распадается на три уровня: внутреннее распознавание минимального $64$-мерного семени $C$, восстановление операции $\alpha\_{C}$ ограничением $\omega\_{\mathrm{core}}$ и восстановление шестицветной разметки с точностью до $\mathrm{Sym}\_{\mathrm{ord}}(\mathcal{G})$).

(б) Класс $\mathfrak{P}\_{6}$ не сводится к единственному типу симметрии: для $\mathcal{F}$ из [\[Раздела I\]](#prt-I) $\mathrm{Sym}\_{\mathrm{ord}}(\mathcal{F}) = \{\mathrm{id}, s\} \cong \mathbb{Z}\_{2}$, $s = (1\,4)(2\,5)(3\,6)$; для $\mathcal{F}^{\prime}$ ($1 \to 2\otimes 3\otimes 4$, $2 \to 3\otimes 1\otimes 5$, $3 \to 1\otimes 4\otimes 6$, $4 \to 5\otimes 6\otimes 1$, $5 \to 6\otimes 4\otimes 2$, $6 \to 4\otimes 5\otimes 3$) имеем $\mathrm{Sym}\_{\mathrm{ord}}(\mathcal{F}^{\prime}) = \{\mathrm{id}\}$ и $\mathrm{Aut}(\mathbb{H}\_{\mathrm{core}}(\mathcal{F}^{\prime}), \omega\_{\mathrm{core}}(\mathcal{F}^{\prime})) = \{\mathrm{id}\}$.

***<span class="accent">Доказательство</span>***.

(1) Изоморфизм коалгебр переводит единственную копредельно-порождающую минимальной размерности подкоалгебру $\iota\_{0}(B\_{6})$ в $\iota\_{0}^{\prime}(B\_{6}^{\prime})$ [\[Лемма VIII.1\]](#lem-VIII-1). Любой изоморфизм конечных булевых алгебр $B\_{6} \xrightarrow{\sim} B\_{6}^{\prime}$ индуцирован биекцией на их множествах атомов $\pi: \Sigma \xrightarrow{\sim} \Sigma^{\prime}$, которая при коммутировании с коалгебраической структурой даёт $\pi \circ \theta\_{r}^{\mathcal{G}} = \theta\_{r}^{\mathcal{G}^{\prime}} \circ \pi$ для $r = 1, 2, 3$ [\[Лемма VIII.1\]](#lem-VIII-1).

(2) Для $\mathcal{F}$ позиционная проекция $P\_{3}$ биективна, $P\_{1}$ и $P\_{2}$ пропускают координаты $\{3, 6\}$ и $\{1, 4\}$, а meet-подполурешётка $\mathrm{Im}(P\_{1}) \cup \mathrm{Im}(P\_{2})$ порождает все шесть единичных векторов ($(e\_{2}+e\_{3}) \wedge (e\_{1}+e\_{2}) = e\_{2}$, $(e\_{5}+e\_{6}) \wedge (e\_{4}+e\_{5}) = e\_{5}$ вместе с $e\_{1}, e\_{3}, e\_{4}, e\_{6}$), так что $\mathcal{F} \in \mathfrak{P}\_{6}$; перебор по инвариантным парам $s$ и уникальным свидетелям оставляет $\mathrm{Sym}\_{\mathrm{ord}}(\mathcal{F}) = \{\mathrm{id}, s\}$.

(3) Для $\mathcal{F}^{\prime}$:

Шаг 1: отсутствие самоссылок и различие множителей проверяются по каждой строке; первый столбец $j^{\prime} = (2, 3, 1, 5, 6, 4) = (1\,2\,3)(4\,5\,6)$ и третий столбец $l^{\prime} = (4, 5, 6, 1, 2, 3) = (1\,4)(2\,5)(3\,6)$ биективны, тогда как второй столбец $k^{\prime} = (3, 1, 4, 6, 4, 5)$ пропускает координату $2$ ($\mathrm{Im}(k^{\prime}) = \{1, 3, 4, 5, 6\}$), откуда выполнены условия (в) и (г) [\[Определения VIII.1\]](#def-VIII-1).

Шаг 2: примитивность $M^{\prime 3} > 0$: прямое возведение матрицы инцидентности в куб даёт

$$
M'^{3} = \begin{pmatrix} 2 & 5 & 5 & 8 & 3 & 4 \\ 6 & 1 & 5 & 4 & 7 & 4 \\ 5 & 3 & 3 & 6 & 4 & 6 \\ 7 & 1 & 3 & 4 & 6 & 6 \\ 3 & 5 & 3 & 8 & 2 & 6 \\ 3 & 3 & 6 & 6 & 6 & 3 \end{pmatrix} > 0.
$$

Шаг 3: централизатор пары $(j^{\prime}, l^{\prime})$ в $S\_{6}$ состоит из шести перестановок $\{\mathrm{id}, j^{\prime}, j^{\prime 2}, l^{\prime}, j^{\prime}l^{\prime}, j^{\prime 2}l^{\prime}\}$. Коммутирование с $k^{\prime}$ сохраняет дополнение образа $\Sigma \setminus \mathrm{Im}(k^{\prime}) = \{2\}$, то есть требует $\pi(2) = 2$; из шести перестановок этому удовлетворяет только $\mathrm{id}$. Значит $\mathrm{Sym}\_{\mathrm{ord}}(\mathcal{F}^{\prime}) = \{\mathrm{id}\}$, а по [\[Лемме VIII.1\]](#lem-VIII-1) также $\mathrm{Aut}(\mathbb{H}\_{\mathrm{core}}(\mathcal{F}^{\prime}), \omega\_{\mathrm{core}}(\mathcal{F}^{\prime})) = \{\mathrm{id}\}$. $\square$

#### <span class="accent">— [Теорема VIII.3]</span>
{: .courier #thm-VIII-3}

(а) В классе $\mathfrak{P}\_{6}$ существуют неизоморфные коалгебраические реализации ($\mathbb{Z}\_{2}$ для $\mathcal{F}$, $\{\mathrm{id}\}$ для $\mathcal{F}^{\prime}$) над общим абстрактным булевым носителем $\mathrm{FreeBool}(\aleph\_{0})$; ни одна из них не выделяется внутренними средствами I–VII.

(б) При $\mathcal{F}$ регенерация из $(\mathbb{H}\_{\mathrm{core}}, \omega\_{\mathrm{core}})$ оставляет $\mathbb{Z}\_{2}$-неоднозначность двух способов маркированной идентификации восстановленного $64$-мерного семени, различающихся действием инволюции $s = (1\,4)(2\,5)(3\,6)$.

(в) На иерархии носителей $(B\_{6}, B\_{3}, B\_{6}/I)$ действует структурный компромисс между памятью об артикуляции и устранением симметрии с профилем автоморфизмов $(\mathbb{Z}\_{2}, \{\mathrm{id}\}, \{\mathrm{id}\})$: на $B\_{6}$ — $\mathbb{Z}\_{2} = \langle s \rangle$; на $B\_{3} = B\_{6}/J\_{\mathrm{sym}}$ ($J\_{\mathrm{sym}} = \langle x\_{1}+x\_{4}, x\_{2}+x\_{5}, x\_{3}+x\_{6}\rangle$) — $\{\mathrm{id}\}$ ценой утраты шестицветной артикуляции; на $B\_{6}/I \cong \mathbb{F}\_{2} \times \mathbb{F}\_{2}$ — $\{\mathrm{id}\}$ ценой стирания индивидуальных различий.

Более того, для исходной презентации $\mathcal{F}$ ни одно $\Phi\_{\mathcal{F}}$-замкнутое подмножество $Z \subseteq V$ ($\{\mathbf{0}, \mathbf{1}\} \subseteq Z$, $\Phi\_{\mathcal{F}}(Z^{3}) \subseteq Z$), на котором попарно различны ограничения всех шести координатных функций $x\_{1}\mid\_{Z}, \dots, x\_{6}\mid\_{Z}$, не допускает тривиальной группы коалгебраических автоморфизмов $\mathrm{Aut}(\mathbb{F}\_{2}^{Z}, \alpha\_{Z}) = \{\mathrm{id}\}$. Снятие биполярности в $\mathbf{BoolAlg}$ ($\mathbb{F}\_{2} \times \mathbb{F}\_{2} \twoheadrightarrow \mathbb{F}\_{2}$) возможно только как одна из двух координатных проекций, что уничтожает один из полюсов многообразия $V(I) = \{\mathbf{0}, \mathbf{1}\}$, а склейка обоих полюсов обращает булеву алгебру в вырожденное нулевое кольцо $\{0\}$.

***<span class="accent">Доказательство</span>***.

(1) Принадлежность $\mathcal{F}$ и $\mathcal{F}^{\prime}$ классу $\mathfrak{P}\_{6}$ установлена в [\[Теореме VIII.2\]](#thm-VIII-2).

(2) Прямое следствие [\[Лемма VIII.1\]](#lem-VIII-1).

(3) Уровень $B\_{3}$.

Идеал $J\_{\mathrm{sym}}$ — коидеал: $\alpha\_{0}(x\_{1} + x\_{4}) = x\_{2}\otimes x\_{3}\otimes x\_{4} + x\_{5}\otimes x\_{6}\otimes x\_{1}$; в $B\_{3}^{\otimes 3}$ (где $x\_{1} = x\_{4} = a$, $x\_{2} = x\_{5} = b$, $x\_{3} = x\_{6} = c$) это $b\otimes c\otimes a + b\otimes c\otimes a = 0$, значит $\alpha\_{0}(x\_{1}+x\_{4}) \in J\_{\mathrm{sym}}^{[3]}$; аналогично $\alpha\_{0}(x\_{2}+x\_{5}) = a\otimes c\otimes b + a\otimes c\otimes b = 0$ и $\alpha\_{0}(x\_{3}+x\_{6}) = a\otimes b\otimes c + a\otimes b\otimes c = 0$.

Индуцированное $\alpha\_{\mathrm{sym}}: B\_{3} \to B\_{3}^{\otimes 3}$: $\alpha\_{\mathrm{sym}}(a) = b\otimes c\otimes a$, $\alpha\_{\mathrm{sym}}(b) = a\otimes c\otimes b$, $\alpha\_{\mathrm{sym}}(c) = a\otimes b\otimes c$. На спектральных точках $v = (v\_{a}, v\_{b}, v\_{c}) \in \mathbb{F}\_{2}^{3}$ позиционные проекции имеют вид $P\_{1}(v) = (v\_{b}, v\_{a}, v\_{a})$, $P\_{2}(v) = (v\_{c}, v\_{c}, v\_{b})$ и $P\_{3}(v) = (v\_{a}, v\_{b}, v\_{c}) = v$. Здесь $P\_{3}$ биективна, а meet-подполурешётка, порождённая $\mathrm{Im}(P\_{1}) \cup \mathrm{Im}(P\_{2}) = \{000, 011, 100, 001, 110\}$, содержит все три единичных вектора: $e\_{a} = 100$, $e\_{c} = 001$ и $e\_{b} = 011 \wedge 110 = 010$.

Повторяя шаги 1—4 доказательства [\[Леммы VIII.1\]](#lem-VIII-1) (для $A\_{i} = \{y \in \mathbb{F}\_{2}^{3} : y\_{i} = 1\}$ мощности $4 \le 2^{3-q} \implies q = 1$), получаем, что любая сплетающая биекция $\psi: \mathbb{F}\_{2}^{3} \xrightarrow{\sim} \mathbb{F}\_{2}^{3}$ индуцируется перестановкой трёх координат $\pi \in S\_{3}$, сохраняющей оба множества $\mathrm{Im}(P\_{1}) = \{000, 011, 100\}$ и $\mathrm{Im}(P\_{2}) = \{000, 001, 110\}$. Общий стабилизатор этих двух множеств в $S\_{3}$ состоит исключительно из тождественной перестановки, откуда $\mathrm{Aut}(B\_{3}, \alpha\_{\mathrm{sym}}) = \{\mathrm{id}\}$.

(4) Уровень $B\_{6}/I$ и запрет на промежуточные факторы с сохранением шести цветов.

Атомы $B\_{6}/I$ обозначим $e\_{\mathbf{0}}, e\_{\mathbf{1}}$ (индикаторы точек $\mathbf{0}, \mathbf{1}$). $\bar\alpha\_{0}(e\_{\mathbf{1}}) = e\_{\mathbf{1}} \otimes e\_{\mathbf{1}} \otimes e\_{\mathbf{1}}$ (моном), $\bar\alpha\_{0}(e\_{\mathbf{0}}) = 1 - e\_{\mathbf{1}} \otimes e\_{\mathbf{1}} \otimes e\_{\mathbf{1}}$ (сумма 7 атомов). Инверсия $\tau: e\_{\mathbf{0}} \leftrightarrow e\_{\mathbf{1}}$ не сплетает $\bar\alpha\_{0}$, откуда $\mathrm{Aut}(B\_{6}/I, \bar\alpha\_{0}) = \{\mathrm{id}\}$.

Далее, для презентации $\mathcal{F}$ третья позиционная проекция совпадает с инволюцией $P\_{3}(z) = s(z)$, откуда $\Phi\_{\mathcal{F}}(\mathbf{1}, \mathbf{1}, z) = s(z)$ для всех $z \in V$. Если $\{\mathbf{0}, \mathbf{1}\} \subseteq Z \subseteq V$ и $\Phi\_{\mathcal{F}}(Z^{3}) \subseteq Z$, то для всякого $z \in Z$ выполнено $s(z) = \Phi\_{\mathcal{F}}(\mathbf{1}, \mathbf{1}, z) \in Z$, так что $s(Z) = Z$ и ограничение $s\mid\_{Z}$ задаёт автоморфизм тернарной операции на $Z$, а двойственно — автоморфизм коалгебры $(\mathbb{F}\_{2}^{Z}, \alpha\_{Z})$. Если $s\mid\_{Z} = \mathrm{id}\_{Z}$, то $z\_{1} = z\_{4}$, $z\_{2} = z\_{5}$, $z\_{3} = z\_{6}$ для всех $z \in Z$, то есть $x\_{1}\mid\_{Z} = x\_{4}\mid\_{Z}$, $x\_{2}\mid\_{Z} = x\_{5}\mid\_{Z}$ и $x\_{3}\mid\_{Z} = x\_{6}\mid\_{Z}$, вопреки попарной различности шести координатных функций на $Z$.

(5) В обоих случаях фактор-морфизмы не обратимы, информация о $\mathcal{F}$ стирается. В категории $\mathbf{BoolAlg}$ единственными собственными нетривиальными факторами $B\_{6}/I \cong \mathbb{F}\_{2}\times\mathbb{F}\_{2}$ являются координатные проекции $\pi\_{\mathbf{0}}(u, v) = u$ (идеал $\langle e\_{\mathbf{1}}\rangle$, оставляющий только полюс $V = \{\mathbf{0}\}$) и $\pi\_{\mathbf{1}}(u, v) = v$ (идеал $\langle e\_{\mathbf{0}}\rangle$, оставляющий только полюс $V = \{\mathbf{1}\}$), каждая из которых уничтожает биполярность многообразия $V(I)$; склейка же обоих полюсов ($e\_{\mathbf{0}} + e\_{\mathbf{1}} = 0$ при $e\_{\mathbf{0}} + e\_{\mathbf{1}} = 1$) влечёт $1 = 0$, превращая алгебру в вырожденное нулевое кольцо $\{0\}$. $\square$

#### <span class="accent">— [Следствие VIII.1]</span>
{: .courier #cor-VIII-1}

Выбор $\mathcal{G} = (\Sigma, \mathcal{F}) \in \mathfrak{P}\_{6}$ (Искусственная артикуляция, [\[Раздел I\]](#prt-I)) получает внутреннее структурное обоснование как неизбежность первичного выбора артикуляции и его неустранимая неоднозначность: рекурсивная коалгебра распознаёт собственное $64$-мерное порождающее семя и восстанавливает $\mathcal{G}$ с точностью до $\mathrm{Sym}\_{\mathrm{ord}}(\mathcal{F})$, но принцип отбора единственной презентации из класса $\mathfrak{P}\_{6}$ не содержится в аксиомах рекурсивной конструкции (невозможность беспрезентационного старта на $\mathrm{FreeBool}(\aleph\_{0})$ по [\[Теореме VIII.1\]](#thm-VIII-1) и вариативность и компромисс между памятью и симметрией в [\[Теореме VIII.2\]](#thm-VIII-2) и [\[Теореме VIII.3\]](#thm-VIII-3)).

***<span class="accent">Доказательство</span>***.

Непосредственно [\[Теорема VIII.1\]](#thm-VIII-1) (без выбора $\mathcal{G} \in \mathfrak{P}\_{6}$ динамика I–VI не определена) и [\[Теорема VIII.2\]](#thm-VIII-2)—[\[Теорема VIII.3\]](#thm-VIII-3) (неустранимая $\mathbb{Z}\_{2}$-неоднозначность при $\mathcal{F}$ или стирание $\mathcal{F}$ при факторизации). $\square$

---
