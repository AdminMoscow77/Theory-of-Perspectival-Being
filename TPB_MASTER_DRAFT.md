# Theory of Perspectival Being (TPB) / Теория перспективного бытия (TPB)
## Unified Research Draft / Единый исследовательский черновик

**Author / Автор:** Kroza Andrey (Андрей Кроза)  
**Status / Статус:** Consolidated bilingual research draft, v1.1.1 (18 December 2026). This version incorporates the clarified boundary between N and Level 4, while preserving the v8 mathematical audit statuses. Mathematical statements are separated by proof status; proposed extensions are not silently promoted to established theorems.  
Сводный двуязычный исследовательский черновик, v1.1.1 (18 декабря 2026 года). В эту версию включено уточнение границы между N и четвёртым уровнем; статусы математического аудита v8 сохранены. Математические утверждения разделены по статусу доказанности; предлагаемые расширения не объявляются установленными теоремами без проверки.

> **Language convention / Языковое соглашение.** Each section is presented first in English and then in Russian. Mathematical notation is shared by both versions.  
> Каждый раздел сначала приводится на английском, затем на русском. Математические обозначения в обеих версиях совпадают.

---

# 0. Reading guide and status convention / Как читать документ и обозначения статуса

## English
This document consolidates the material previously distributed across `README.txt`, `FORMAL_FOUNDATIONS.txt`, and `ONTOLOGY.txt`, together with the proposed extensions in Sections 25–26, dated 17 December 2026.

Three levels must remain distinct:

1. **Established algebraic mathematics:** statements proved from the stated hypotheses of real Lie algebras.
2. **Conditional geometry and representation theory:** consequences that follow after additional group-action, metric, or representation-theoretic assumptions.
3. **TPB interpretation and physical research hypotheses:** proposed meanings and bridges that are not mathematical consequences of the algebraic selector alone.

Status labels:
- **PROVED IN THE CURRENT MATHEMATICAL CORE** — retained from the existing README/FORMAL foundations.
- **PROPOSED — PROOF AUDIT REQUIRED** — a new theorem or reformulation that should not be called established until independently checked and, where appropriate, formalized.
- **CONDITIONAL** — follows only after explicitly stated additional assumptions.
- **OPEN / INTERPRETIVE** — a research hypothesis, not a theorem.

The source documents are retained unchanged. This master draft is a reconciliation document, not a claim that every amendment has passed peer review or Lean verification.

## Русский
Документ объединяет материалы, ранее распределённые между `README.txt`, `FORMAL_FOUNDATIONS.txt` и `ONTOLOGY.txt`, а также предлагаемые расширения в разделах 25–26 от 17 декабря 2026 года.

Необходимо различать три уровня:

1. **Установленная алгебраическая математика:** утверждения, доказанные при явно сформулированных предположениях для вещественных алгебр Ли.
2. **Условная геометрия и теория представлений:** следствия, получаемые при дополнительных предположениях о групповых действиях, метриках или представлениях.
3. **Интерпретация TPB и физические исследовательские гипотезы:** предлагаемые смыслы и связи, которые не следуют математически из одного лишь алгебраического селектора.

Обозначения статуса:
- **ДОКАЗАНО В ТЕКУЩЕМ МАТЕМАТИЧЕСКОМ ЯДРЕ** — сохранено из существующих математических оснований README/FORMAL.
- **ПРЕДЛОЖЕНО — ТРЕБУЕТСЯ ПРОВЕРКА ДОКАЗАТЕЛЬСТВА** — новая теорема или переформулировка, которую нельзя считать установленной до независимой проверки и, где уместно, формализации.
- **УСЛОВНО** — верно только при явно указанных дополнительных предположениях.
- **ОТКРЫТО / ИНТЕРПРЕТАЦИЯ** — исследовательская гипотеза, а не теорема.

Исходные документы сохранены без изменений. Этот мастер-документ служит для согласования материалов и не означает, что все поправки прошли рецензирование или формальную проверку в Lean.

---

# Part I. Ontological starting point and the Krozaster Principle / Часть I. Онтологическое основание и принцип Крозастера

## 1. Ontological boundary N / Онтологическая граница N

### English
TPB uses `N` as a meta-level name for the limiting pre-mathematical state described as **Singular Nothing / Singular Everything**: undivided potentiality prior to realized distinctions.

No set, topology, metric, algebraic operation, causal structure, or dimension is assigned to `N` in the mathematical development below. The Lie-algebraic construction begins only on the post-KrP side. Thus `N` is an ontological boundary concept, not an element of the Lie algebra or a mathematically constructed empty set.

The central ontological intuition is that local realized perspectives are not external to the whole: each is interpreted as an internal differentiation or cross-section of the undivided ground.

### Русский
В TPB символ `N` используется как метауровневое обозначение предельного доматематического состояния, описываемого как **Единое Ничто / Единое Всё**: неразделённая потенциальность до возникновения реализованных различий.

В последующем математическом развитии символу `N` не приписываются множество, топология, метрика, алгебраическая операция, причинная структура или размерность. Алгебра Ли вводится только на стороне после KrP. Следовательно, `N` — онтологическое понятие-граница, а не элемент алгебры Ли и не математически построенное пустое множество.

Основная онтологическая интуиция состоит в том, что локальные реализованные перспективы не находятся вне целого: каждая понимается как внутреннее различение или сечение неразделённого основания.

### Boundary clarification: N and Level 4 / Уточнение границы: N и четвёртый уровень

**English**

The claim that differentiation is inevitable belongs to the description of manifestation at **Level 4**, not to a process occurring inside `N`. `N` is not said to change, fluctuate, evolve, choose, or generate events. No hidden property, temporal parameter, causal mechanism, field, or law is assigned to it.

At Level 4, the absence of restrictions is interpreted as making differentiated manifestation unavoidable rather than merely permitted. This is an ontological principle of the level of manifestation: distinctions and perspectives can be realized with different depths and degrees of optimality/organization. The word “ripple” may be used as an image for this internal differentiation, but it is not a physical fluctuation and does not imply time, energy, a medium, or dynamics.

This statement is not a deduction from a mathematical structure on `N`—no such structure is assumed. It is a foundational TPB postulate concerning Level 4. The exact meaning of “inevitable,” “depth,” and “optimality,” and the formal bridge from this postulate to the algebraic hypotheses in Sections 3–5, remain open research tasks. In particular, absence of restriction must not be silently treated as a mathematical proof of necessity without an explicit ontological principle.

**Русский**

Утверждение о неизбежности дифференциации относится к описанию проявления на **четвёртом уровне**, а не к процессу, происходящему внутри `N`. Не утверждается, что `N` изменяется, флуктуирует, развивается, выбирает или порождает события. Ему не приписываются скрытые свойства, временной параметр, причинный механизм, поле или закон.

На четвёртом уровне отсутствие ограничений интерпретируется как основание неизбежности проявления различий, а не только как разрешение или возможность их появления. Это онтологический принцип уровня проявления: различия и перспективы могут реализовываться с разной глубиной и степенью оптимальности/организации. Образ «ряби» допустим как метафора внутренней дифференциации, но не означает физическую флуктуацию и не предполагает времени, энергии, среды или динамики.

Это утверждение не выводится из математической структуры на `N` — такая структура не предполагается. Оно является исходным онтологическим положением TPB о четвёртом уровне. Точный смысл слов «неизбежность», «глубина» и «оптимальность», а также формальный переход от этого положения к алгебраическим гипотезам разделов 3–5 остаются открытыми исследовательскими задачами. В частности, отсутствие ограничений нельзя без отдельного онтологического принципа незаметно подменять математическим доказательством необходимости.

## 2. Krozaster Principle (KrP) / Принцип Крозастера (KrP)

### English
The Krozaster Principle describes the primacy of an enacted distinction over independently given substances. A perspective is understood through the distinction it sustains and the relations in which it participates.

The four clauses are conceptual components of KrP; they are not, at this stage, algebraic definitions and do not imply the selector hypotheses by definition:

- **KR_F — Finite Perspective / non-degeneracy.** This clause has two distinct aspects:
  - **(F-fin)** an admissible perspective has finite operational content at a finite stage or resolution;
  - **(F-nd)** an actualized distinction cannot collapse into trivial identity.
  Only (F-nd) is a candidate conceptual source of the algebraic condition F (`ker β = 0`); (F-fin) is related to finiteness assumptions on the realization (e.g. finite-dimensionality) and is not used in the upper selector theorem.
- **KR_E — Exhaustive Admissible Extension:** admissible finite extensions are not omitted from the realized closure; unactualized configurations remain accounted for in the totality.
- **KR_R — Intrinsic Relationality / refinement:** identity and refinement are determined through admissible internal relations rather than isolated intrinsic labels or externally imposed geometry.
- **KR_C — Structural Covariance / closure:** admissible changes of representation preserve the structural content relevant to realization; transition composition is consistent where a group realization is supplied.

No algebraic sum or other operation among the four labels is intended.

**Foundational warning.** The following implications are OPEN (not proved, and not claimed to be false):

\[
\mathrm{KrP}\;\Longrightarrow\;\ker\beta=0\quad\text{(OPEN)},\qquad
\mathrm{KrP}\;\Longrightarrow\;V=[V,V]\quad\text{(OPEN)}.
\]

The mathematical selector is a result about a Lie algebra once its hypotheses are supplied. It does not itself derive those hypotheses from the ontology.

### Русский
Принцип Крозастера описывает первичность осуществлённого различия по отношению к независимо заданным субстанциям. Перспектива понимается через различие, которое она поддерживает, и отношения, в которых участвует.

Четыре пункта являются концептуальными компонентами KrP. На данном этапе они не являются алгебраическими определениями и сами по себе не предполагают гипотезы селектора:

- **KR_F — Конечная перспектива / невырожденность.** Этот пункт имеет два различных аспекта:
  - **(F-fin)** допустимая перспектива обладает конечным операциональным содержанием на конечном этапе или при конечном разрешении;
  - **(F-nd)** актуализированное различие не может схлопываться в тривиальное тождество.
  Только (F-nd) рассматривается как возможный концептуальный источник алгебраического условия F (`ker β = 0`). (F-fin) связано с предположениями о конечности реализации (например, конечномерностью) и не используется в верхней теореме селектора.
- **KR_E — Исчерпывающее допустимое расширение:** допустимые конечные расширения не исключаются из реализованного замыкания; неактуализированные конфигурации продолжают учитываться в целостности.
- **KR_R — Внутренняя реляционность / уточнение:** идентичность и уточнение определяются через допустимые внутренние отношения, а не через изолированные внутренние метки или внешне заданную геометрию.
- **KR_C — Структурная ковариантность / замкнутость:** допустимые изменения представления сохраняют структурное содержание, существенное для реализации; композиция переходов согласована там, где задана групповая реализация.

Между четырьмя обозначениями не подразумевается никакая алгебраическая сумма или иная операция.

**Фундаментальное предупреждение.** Следующие импликации остаются ОТКРЫТЫМИ: они не доказаны, но и не объявляются опровергнутыми:

\[
\mathrm{KrP}\;\Longrightarrow\;\ker\beta=0\quad\text{(ОТКРЫТО)},\qquad
\mathrm{KrP}\;\Longrightarrow\;V=[V,V]\quad\text{(ОТКРЫТО)}.
\]

Математический селектор является результатом об алгебре Ли при заданных гипотезах. Сам по себе он не выводит эти гипотезы из онтологии.

---

# Part II. Algebraic setup and selector / Часть II. Алгебраическая постановка и селектор

## 3. Lie-algebraic setup / Алгебраическая постановка

### English
Let `V` be a real Lie algebra, with bracket map
\[
\beta:\Lambda^2 V\longrightarrow V,\qquad \beta(x\wedge y)=[x,y],
\]
where `Λ²V` is the algebraic exterior square.

**C1 (no independent commuting pair).** For all `x,y ∈ V`,
\[
[x,y]=0\;\Longrightarrow\;x\wedge y=0.
\]
Equivalently, there is no two-dimensional abelian subalgebra.

**F (injective bracket map).** `ker β = 0`.

In general, C1 is weaker than F: C1 tests only decomposable bivectors `x∧y`, whereas F excludes every nonzero element of the full exterior square from the kernel. In finite dimensions, the proposed classification below makes them equivalent; in arbitrary dimension they must not be conflated.

### Русский
Пусть `V` — вещественная алгебра Ли с отображением скобки
\[
\beta:\Lambda^2 V\longrightarrow V,\qquad \beta(x\wedge y)=[x,y],
\]
где `Λ²V` — алгебраическое внешнее квадратное пространство.

**C1 (отсутствие независимой коммутирующей пары).** Для любых `x,y ∈ V`
\[
[x,y]=0\;\Longrightarrow\;x\wedge y=0.
\]
Эквивалентно, в алгебре нет двумерной абелевой подалгебры.

**F (инъективность отображения скобки).** `ker β = 0`.

В общем случае C1 слабее F: условие C1 проверяет только разложимые бивекторы `x∧y`, тогда как F исключает из ядра любой ненулевой элемент полного внешнего квадрата. В конечномерном случае предлагаемая ниже классификация делает эти условия эквивалентными; в произвольной размерности их нельзя отождествлять.

## 4. The upper selector theorem / Верхняя теорема селектора

### English
**Theorem 4.1 — Upper dimension bound.** Let `V` be a real Lie algebra. If `ker β = 0`, then
\[
\boxed{\dim_{\mathbb R}V\leq 3.}
\]
No finite-dimensionality assumption is required.

**Core status: PROVED IN THE CURRENT MATHEMATICAL CORE; exposition audit remains open.** The argument below is a proof roadmap, not yet a fully expanded referee-ready proof: the auxiliary-subspace decomposition, comparison of triples, and quotient-operator lemma must be written out in full before submission as a standalone paper. Jacobi gives, for independent `x,y,z`,
\[
x\wedge[y,z]+y\wedge[z,x]+z\wedge[x,y]=0.
\]
Decomposing a finite-dimensional auxiliary subspace into `span{x,y,z}` and a complement shows that each of `[x,y]`, `[y,z]`, `[z,x]` lies in `span{x,y,z}`. Comparing two such triples in dimension at least four yields `[x,y]∈span{x,y}`. The quotient-operator argument then gives a linear functional `φ∈V*` such that
\[
[x,y]=\varphi(x)y-\varphi(y)x.
\]
If `dim V≥4`, `ker φ` contains two independent vectors, which commute, contradicting injectivity of `β`.

### Русский
**Теорема 4.1 — Верхняя граница размерности.** Пусть `V` — вещественная алгебра Ли. Если `ker β = 0`, то
\[
\boxed{\dim_{\mathbb R}V\leq 3.}
\]
Предположение о конечномерности не требуется.

**Статус ядра: ДОКАЗАНО В ТЕКУЩЕМ МАТЕМАТИЧЕСКОМ ЯДРЕ; проверка полноты изложения остаётся открытой.** Приведённый ниже текст представляет схему доказательства, а не полностью развёрнутое доказательство для отдельной статьи: разложение вспомогательного подпространства, сравнение троек и лемму об операторе на факторпространстве необходимо расписать подробно. Из тождества Якоби для линейно независимых `x,y,z` следует
\[
x\wedge[y,z]+y\wedge[z,x]+z\wedge[x,y]=0.
\]
Разложение конечномерного вспомогательного подпространства в сумму `span{x,y,z}` и дополнения показывает, что `[x,y]`, `[y,z]`, `[z,x]` принадлежат `span{x,y,z}`. Сравнение двух таких троек при размерности не менее четырёх даёт `[x,y]∈span{x,y}`. Затем аргумент с операторами на факторпространстве приводит к линейному функционалу `φ∈V*`, для которого
\[
[x,y]=\varphi(x)y-\varphi(y)x.
\]
Если `dim V≥4`, в `ker φ` найдутся два линейно независимых вектора. Они коммутируют, что противоречит инъективности `β`.

## 5. Exact three-dimensional selector / Точный трёхмерный селектор

### English
The README's sufficient lower condition is
\[
(L)\qquad [[V,V],[V,V]]\neq 0,
\]
and the cleaner alternative is perfectness,
\[
(E)\qquad V=[V,V].
\]

**Theorem 5.1 — Perfect selector. PROVED (given Theorem 4.1).** If `V≠0` is a real Lie algebra with `ker β=0` and `V=[V,V]`, then `dim_R V=3`.

*Proof.* By Theorem 4.1, `dim V≤3`, and `V≠0`. If `dim V=1`, then `[V,V]=0≠V`. If `dim V=2`, then `dim Λ²V=1`, so `dim [V,V]≤1<2=dim V`, contradicting `V=[V,V]`. Hence `dim V=3`. ∎

**Proposition 5.2 — `(L)` and `(E)` are equivalent under F. PROVED.** Let `V≠0` be a real Lie algebra with `ker β=0`. Then `(L)⇔(E)`.

*Proof.* `(L)⇒(E)`: if `[[V,V],[V,V]]≠0`, then `V` is not abelian and `[V,V]` is not abelian. By Theorem 4.1, `dim V≤3`; dimensions one and two give `[[V,V],[V,V]]=0` (every Lie algebra of dimension at most one is abelian, and `dim [V,V]≤1` for `dim V≤2`). Thus `dim V=3`. The map `β:Λ²V→V` is injective between spaces of equal dimension, hence bijective, so `[V,V]=V`.

`(E)⇒(L)`: by Theorem 5.1, `dim V=3` and `β` is bijective; hence `[[V,V],[V,V]]=[V,V]=V≠0`. ∎

**Recommended canonical selector:**
\[
\boxed{V\neq0,\qquad\ker\beta=0,\qquad V=[V,V].}
\]
It yields the exact three-dimensional result without invoking Haar measure or unimodularity.

**Infinite-dimensional companion (Theorem 5.3 / Theorem 1″).** If `V≠0` is any real Lie algebra, with no finite-dimensionality assumption, and `ker β=0` and `V=[V,V]`, then Theorem 4.1 gives `dim V≤3`, Theorem 5.1 gives `dim V=3`, and Proposition 9.1 plus the classification of three-dimensional real simple Lie algebras give `V≅so(3)` or `sl(2,R)`. This last identification uses the standard three-dimensional classification, not Theorem 6.1. The Witt algebra in Section 8 shows why injectivity cannot be replaced by C1 in this infinite-dimensional statement.

### Русский
Достаточное нижнее условие в README имеет вид
\[
(L)\qquad [[V,V],[V,V]]\neq 0,
\]
а более простая альтернатива — совершенность алгебры:
\[
(E)\qquad V=[V,V].
\]

**Теорема 5.1 — Селектор совершенности. ДОКАЗАНО (при условии теоремы 4.1).** Если `V≠0` — вещественная алгебра Ли, `ker β=0` и `V=[V,V]`, то `dim_R V=3`.

*Доказательство.* По теореме 4.1, `dim V≤3`, причём `V≠0`. Если `dim V=1`, то `[V,V]=0≠V`. Если `dim V=2`, то `dim Λ²V=1`, поэтому `dim [V,V]≤1<2=dim V`, что противоречит равенству `V=[V,V]`. Следовательно, `dim V=3`. ∎

**Предложение 5.2 — Эквивалентность `(L)` и `(E)` при условии F. ДОКАЗАНО.** Пусть `V≠0` — вещественная алгебра Ли и `ker β=0`. Тогда `(L)⇔(E)`.

*Доказательство.* `(L)⇒(E)`: если `[[V,V],[V,V]]≠0`, то `V` не абелева и `[V,V]` не абелева. По теореме 4.1, `dim V≤3`. При размерностях один и два выполняется `[[V,V],[V,V]]=0`: любая алгебра Ли размерности не более единицы абелева, а при `dim V≤2` имеем `dim [V,V]≤1`. Значит, `dim V=3`. Отображение `β:Λ²V→V` инъективно между пространствами одинаковой размерности, следовательно, биективно, и `[V,V]=V`.

`(E)⇒(L)`: по теореме 5.1, `dim V=3`, а `β` биективно. Поэтому `[[V,V],[V,V]]=[V,V]=V≠0`. ∎

**Рекомендуемый канонический селектор:**
\[
\boxed{V\neq0,\qquad\ker\beta=0,\qquad V=[V,V].}
\]
Он даёт точный трёхмерный результат без привлечения меры Хаара или унимодулярности.

**Бесконечномерный аналог (теорема 5.3 / теорема 1″).** Если `V≠0` — произвольная вещественная алгебра Ли без предположения о конечномерности, причём `ker β=0` и `V=[V,V]`, то из теоремы 4.1 следует `dim V≤3`, из теоремы 5.1 — `dim V=3`, а предложение 9.1 вместе с обычной классификацией трёхмерных вещественных простых алгебр Ли даёт `V≅so(3)` или `sl(2,R)`. Последняя идентификация не использует теорему 6.1. Алгебра Витта из раздела 8 показывает, почему в этом бесконечномерном утверждении инъективность нельзя заменить условием C1.

## 6. Proposed finite-dimensional classification by C1 / Предлагаемая конечномерная классификация по C1

### English
**Proposed Theorem 6.1 — Classification under C1.** Let `V` be a finite-dimensional real Lie algebra with `dim V≥2`. If C1 holds, then
\[
V\cong\mathfrak{aff}(1,\mathbb R),\qquad\mathfrak{so}(3),\qquad\text{or}\qquad\mathfrak{sl}(2,\mathbb R).
\]
The two three-dimensional branches are perfect; the two-dimensional affine branch is not. Thus C1 plus perfectness selects exactly the two simple three-dimensional real Lie algebras.

**Status: PROPOSED — PROOF AUDIT REQUIRED.** The present section gives the classification statement and a proof strategy, not a complete proof. In particular, the reduction of the general solvable case to the two-dimensional affine algebra is not yet written out as a sequence of lemmas. The intended semisimple argument restricts a Cartan subalgebra to dimension one and classifies the real forms of the complex rank-one algebra `sl(2,C)`. Before publication, check: (1) the characteristic/derivation-invariance argument for the last nonzero derived ideal of the solvable radical; (2) the passage from a real Cartan subalgebra to a Cartan subalgebra of the complexification under the precise Cartan convention; (3) low-dimensional cases, especially dimensions zero and one, which are outside the stated hypothesis.

### Русский
**Предлагаемая теорема 6.1 — Классификация при C1.** Пусть `V` — конечномерная вещественная алгебра Ли, `dim V≥2`. Если выполняется C1, то
\[
V\cong\mathfrak{aff}(1,\mathbb R),\qquad\mathfrak{so}(3),\qquad\text{или}\qquad\mathfrak{sl}(2,\mathbb R).
\]
Две трёхмерные ветви являются совершенными; двумерная аффинная ветвь совершенной не является. Следовательно, сочетание C1 и совершенности выбирает ровно две простые трёхмерные вещественные алгебры Ли.

**Статус: ПРЕДЛОЖЕНО — ТРЕБУЕТСЯ ПРОВЕРКА ДОКАЗАТЕЛЬСТВА.** В текущем разделе приведены формулировка классификации и стратегия доказательства, но не полное доказательство. В частности, сведение общего разрешимого случая к двумерной аффинной алгебре ещё не расписано в виде последовательности лемм. Предполагаемый аргумент для полупростого случая ограничивает размерность подалгебры Картана единицей и классифицирует вещественные формы комплексной алгебры ранга один `sl(2,C)`. Перед публикацией необходимо проверить: (1) аргумент о характеристичности и инвариантности относительно дифференцирований последнего ненулевого члена производного ряда разрешимого радикала; (2) переход от вещественной подалгебры Картана к подалгебре Картана комплексизации при точно указанном определении подалгебры Картана; (3) случаи малых размерностей, особенно нулевую и единичную, которые не входят в сформулированную гипотезу.

**Corollary 6.2 — Exact three-dimensional selector from C1 and perfectness.**
Let `V` be a nonzero finite-dimensional real Lie algebra satisfying:

- **(C1)** for all `u,v∈V`, `[u,v]=0` implies `u∧v=0`;
- **(E)** `V=[V,V]`.

Then
\[
\dim_{\mathbb R}V=3,\qquad
V\cong\mathfrak{so}(3)\ \text{or}\ \mathfrak{sl}(2,\mathbb R).
\]

**Proof.**
First, `dim V≥3`: dimensions one and two cannot be perfect. If a nonzero central element `u` existed, any vector independent of `u` would commute with it, contradicting C1. Hence `z(V)=0`. C1 also implies that every abelian subalgebra has dimension at most one.

Let `r` be the solvable radical. If `r≠0`, its last nonzero derived term `a=r^(k)` is an abelian ideal of `V`, since the derived terms are characteristic in `r` and invariant under the derivations induced by `ad(V)`. Thus `dim a=1`; write `a=R e₀`. There is a linear functional `λ∈V*` such that `[x,e₀]=λ(x)e₀`. The zero-centre condition gives `λ≠0`, while `λ(e₀)=0`. Since `dim V≥3`, choose `w∈ker λ` independent of `e₀`. Then `[w,e₀]=0` with `w∧e₀≠0`, contradicting C1. Therefore `r=0`, and `V` is semisimple.

A nonzero semisimple real Lie algebra has a nonzero Cartan subalgebra `h`. It is nilpotent, so its centre is nonzero. If `dim h≥2`, a nonzero central element of `h` commutes with an independent element of `h`, again contradicting C1. Hence `dim h=1`. The complexification `h_C` is a Cartan subalgebra of `V_C`, so `rank_C(V_C)=1`. The unique complex semisimple Lie algebra of rank one is `sl(2,C)`. Therefore `dim_R V=3`, and its real forms are `su(2)≅so(3)` and `sl(2,R)`.

Conversely, `so(3)` and `sl(2,R)` are simple, hence perfect. The centralizer in either algebra of every nonzero element is one-dimensional; therefore neither contains a two-dimensional abelian subalgebra, and C1 holds. ∎

**Status: PROPOSED — INDEPENDENT PROOF AUDIT REQUIRED.** A self-contained argument is supplied and does not depend on Theorem 6.1. It has not yet been independently certified. The audit must check that the last nonzero derived term of the solvable radical is an ideal of the whole algebra, that the real Cartan subalgebra complexifies to a Cartan subalgebra under the convention being used, and that the classification of complex rank-one semisimple algebras applies exactly as stated.

### Русский
**Следствие 6.2 — Точный трёхмерный селектор из C1 и совершенности.**
Пусть `V` — ненулевая конечномерная вещественная алгебра Ли, удовлетворяющая условиям:

- **(C1)** для всех `u,v∈V` из `[u,v]=0` следует `u∧v=0`;
- **(E)** `V=[V,V]`.

Тогда
\[
\dim_{\mathbb R}V=3,\qquad
V\cong\mathfrak{so}(3)\ \text{или}\ \mathfrak{sl}(2,\mathbb R).
\]

**Доказательство.**
Сначала `dim V≥3`: алгебры размерностей один и два не могут быть совершенными. Если бы существовал ненулевой центральный элемент `u`, любой вектор, линейно независимый с `u`, коммутировал бы с ним, что противоречит C1. Следовательно, `z(V)=0`. Условие C1 также означает, что любая абелева подалгебра имеет размерность не более единицы.

Пусть `r` — разрешимый радикал. Если `r≠0`, его последний ненулевой член производного ряда `a=r^(k)` является абелевым идеалом `V`, поскольку члены производного ряда характеристичны в `r` и инвариантны относительно дифференцирований, индуцированных `ad(V)`. Поэтому `dim a=1`; обозначим `a=R e₀`. Существует линейный функционал `λ∈V*`, для которого `[x,e₀]=λ(x)e₀`. Из условия `z(V)=0` следует `λ≠0`, а `λ(e₀)=0`. Поскольку `dim V≥3`, можно выбрать `w∈ker λ`, линейно независимый с `e₀`. Тогда `[w,e₀]=0` при `w∧e₀≠0`, что противоречит C1. Следовательно, `r=0`, и `V` полупроста.

У ненулевой полупростой вещественной алгебры Ли есть ненулевая подалгебра Картана `h`. Она нильпотентна, поэтому её центр ненулевой. Если `dim h≥2`, ненулевой центральный элемент `h` коммутирует с линейно независимым элементом `h`, что снова противоречит C1. Значит, `dim h=1`. Комплексификация `h_C` является подалгеброй Картана `V_C`, поэтому `rank_C(V_C)=1`. Единственная комплексная полупростая алгебра Ли ранга один — `sl(2,C)`. Следовательно, `dim_R V=3`, а её вещественные формы — `su(2)≅so(3)` и `sl(2,R)`.

Обратно, `so(3)` и `sl(2,R)` просты, а значит, совершенны. Централизатор любого ненулевого элемента в каждой из этих алгебр одномерен; следовательно, двумерных абелевых подалгебр в них нет и условие C1 выполняется. ∎

**Статус: ПРЕДЛОЖЕНО — ТРЕБУЕТСЯ НЕЗАВИСИМАЯ ПРОВЕРКА ДОКАЗАТЕЛЬСТВА.** Приведён самостоятельный аргумент, не зависящий от классификации теоремы 6.1, однако он ещё не сертифицирован независимой проверкой. Необходимо проверить, что последний ненулевой член производного ряда разрешимого радикала является идеалом всей алгебры, что вещественная подалгебра Картана комплексифицируется в подалгебру Картана при используемом определении, и что классификация комплексных полупростых алгебр ранга один применена при точно сформулированных условиях.

## 7. Proposed equivalence C1 and injectivity in finite dimensions / Предлагаемая эквивалентность C1 и инъективности в конечномерном случае

### English
**Proposed Corollary 7.1.** For finite-dimensional real Lie algebras,
\[
\boxed{C1\iff\ker\beta=0.}
\]
The reverse implication is immediate. The forward implication is intended to follow from Theorem 6.1: each listed algebra `aff(1,R)`, `so(3)`, and `sl(2,R)` has an injective bracket map. Dimensions zero and one must be handled separately if the statement is made for all finite-dimensional Lie algebras.

**Status: PROPOSED — depends on Theorem 6.1.** Do not use this equivalence in the infinite-dimensional setting.

### Русский
**Предлагаемое следствие 7.1.** Для конечномерных вещественных алгебр Ли
\[
\boxed{C1\iff\ker\beta=0.}
\]
Обратная импликация очевидна. Прямую импликацию предполагается получить из теоремы 6.1: у каждой из перечисленных алгебр `aff(1,R)`, `so(3)` и `sl(2,R)` отображение скобки инъективно. Если утверждение формулируется для всех конечномерных алгебр Ли, размерности ноль и один необходимо рассмотреть отдельно.

**Статус: ПРЕДЛОЖЕНО — зависит от теоремы 6.1.** Не применять эту эквивалентность в бесконечномерном случае.

## 8. Triadic closure route and independence of hypotheses / Триадное замыкание и независимость гипотез

### English
**TC (triadic closure)** means that the span of every three linearly independent vectors is closed under the Lie bracket.

**Proposed Theorem 8.1.** (1) `ker β=0` implies TC, by the Jacobi/exterior-square argument in Theorem 4.1. (2) TC together with C1 implies `dim V≤3`, without assuming finite dimensionality.

For the second implication, in dimension at least four compare the closures of `span{x,y,z}` and `span{x,y,w}` for four independent vectors to obtain `[x,y]∈span{x,y}`. The quotient argument then gives `[x,y]=φ(x)y−φ(y)x`; C1 rules out dimension at least four because `ker φ` contains an independent commuting pair.

**Status: PROPOSED — PROOF AUDIT REQUIRED.** This is a useful modular proof architecture for Lean, but the precise hypotheses and all dimension-extension steps should be formalized explicitly.

**Independence examples:**
- **C1 without TC — free Lie algebra:** the free Lie algebra on two generators is infinite-dimensional. By Shirshov–Witt, its subalgebras are free; an abelian free Lie algebra has rank at most one. Thus it has no two-dimensional abelian subalgebra, while the bracket map has a nonzero kernel. The centralizer/abelian-subalgebra assertion should be cited precisely in a publication rather than attributed to Shirshov–Witt alone without explanation. TC fails explicitly: for free generators `x,y`, the space `span{x,y,[x,y]}` is not bracket-closed, since `[x,[x,y]]` is a nonzero degree-three element and does not belong to that span.
- **C1 and perfectness without F — Witt algebra:** let `W=R[t,t⁻¹]∂ₜ`, with `[f∂ₜ,g∂ₜ]=(fg′−f′g)∂ₜ`. If `f≠0`, then `fg′−f′g=f²(g/f)′`; in the rational function field `R(t)`, a rational function with zero derivative is constant. Hence every commuting pair is linearly dependent, so C1 holds. With `eₙ=tⁿ⁺¹∂ₜ`, `[eₘ,eₙ]=(n−m)eₘ₊ₙ`; thus `eₙ=(1/n)[e₀,eₙ]` for `n≠0` and `e₀=(1/2)[e₋₁,e₁]`. Therefore `W=[W,W]`. It is infinite-dimensional, so Theorem 4.1 implies `ker β≠0`. This shows that C1 plus perfectness does not imply finite dimensionality and that F cannot be dropped from the infinite-dimensional selector.
- **TC without C1:** for a vector space with a nonzero linear functional `φ`, define `[x,y]=φ(x)y−φ(y)x`. This is a Lie bracket and every span of vectors is bracket-stable, but `ker φ` is an abelian subspace; in dimension at least three it contains independent commuting vectors.

### Русский
**TC (триадное замыкание)** означает, что линейная оболочка любых трёх линейно независимых векторов замкнута относительно скобки Ли.

**Предлагаемая теорема 8.1.** (1) Из `ker β=0` следует TC — по аргументу с тождеством Якоби и внешним квадратом из теоремы 4.1. (2) Из TC вместе с C1 следует `dim V≤3` без предположения о конечномерности.

Для второго утверждения при размерности не менее четырёх сравниваются замыкания `span{x,y,z}` и `span{x,y,w}` для четырёх линейно независимых векторов. Это даёт `[x,y]∈span{x,y}`. Затем факторпространственный аргумент приводит к формуле `[x,y]=φ(x)y−φ(y)x`; условие C1 исключает размерность не менее четырёх, поскольку `ker φ` содержит независимую коммутирующую пару.

**Статус: ПРЕДЛОЖЕНО — ТРЕБУЕТСЯ ПРОВЕРКА ДОКАЗАТЕЛЬСТВА.** Это полезная модульная архитектура доказательства для Lean, однако точные гипотезы и все шаги перехода между размерностями должны быть явно формализованы.

**Примеры независимости условий:**
- **C1 без TC — свободная алгебра Ли:** свободная алгебра Ли на двух образующих бесконечномерна. По теореме Ширшова—Витта её подалгебры свободны; абелева свободная алгебра Ли имеет ранг не более единицы. Поэтому в ней нет двумерной абелевой подалгебры, тогда как отображение скобки имеет ненулевое ядро. В публикации утверждение о централизаторах/абелевых подалгебрах следует снабдить точной ссылкой и объяснением, а не приписывать его одной лишь теореме Ширшова—Витта. TC явно не выполняется: для свободных образующих `x,y` пространство `span{x,y,[x,y]}` не замкнуто относительно скобки, поскольку `[x,[x,y]]` — ненулевой элемент степени три и не принадлежит этой оболочке.
- **C1 и совершенность без F — алгебра Витта:** пусть `W=R[t,t⁻¹]∂ₜ`, где `[f∂ₜ,g∂ₜ]=(fg′−f′g)∂ₜ`. Если `f≠0`, то `fg′−f′g=f²(g/f)′`; в поле рациональных функций `R(t)` рациональная функция с нулевой производной постоянна. Следовательно, любая коммутирующая пара линейно зависима, то есть C1 выполняется. Для `eₙ=tⁿ⁺¹∂ₜ` имеем `[eₘ,eₙ]=(n−m)eₘ₊ₙ`; поэтому `eₙ=(1/n)[e₀,eₙ]` при `n≠0` и `e₀=(1/2)[e₋₁,e₁]`. Значит, `W=[W,W]`. Алгебра бесконечномерна, поэтому из теоремы 4.1 следует `ker β≠0`. Это показывает, что C1 вместе с совершённостью не влечёт конечномерность и что в бесконечномерном селекторе нельзя опускать F.
- **TC без C1:** для векторного пространства с ненулевым линейным функционалом `φ` зададим `[x,y]=φ(x)y−φ(y)x`. Это скобка Ли, и линейная оболочка любых векторов замкнута относительно скобки, однако `ker φ` является абелевым подпространством; при размерности не менее трёх оно содержит линейно независимые коммутирующие векторы.

Эти примеры показывают, что TC и C1 выполняют различные роли в предлагаемой модульной теореме.

## 9. Classification after the exact selector / Классификация после точного селектора

### English
If `dim V=3` and `ker β=0`, then `β:Λ²V→V` is an isomorphism, so `[V,V]=V`. A nonzero three-dimensional perfect real Lie algebra is simple. The classification of three-dimensional real simple Lie algebras gives
\[
\boxed{V\cong\mathfrak{so}(3)\quad\text{or}\quad\mathfrak{sl}(2,\mathbb R).}
\]
**Proposition 9.1.** A nonzero three-dimensional perfect real Lie algebra `V` is simple.

*Proof.* Let `r` be the solvable radical. If `r=V`, the derived series is constant (`V^(k)=V≠0`), contradicting solvability. If `0≠r⊊V`, then `V/r` is semisimple of dimension one or two. But a nonzero semisimple real Lie algebra has dimension at least three: dimension one is abelian, while every two-dimensional Lie algebra is solvable. Hence `r=0`, so `V` is semisimple. A semisimple Lie algebra is a direct sum of simple ideals, each of dimension at least three; since `dim V=3`, `V` itself is simple. ∎

### Русский
Если `dim V=3` и `ker β=0`, то `β:Λ²V→V` является изоморфизмом, поэтому `[V,V]=V`. Ненулевая трёхмерная совершенная вещественная алгебра Ли проста. Классификация трёхмерных вещественных простых алгебр Ли даёт
\[
\boxed{V\cong\mathfrak{so}(3)\quad\text{или}\quad\mathfrak{sl}(2,\mathbb R).}
\]
**Предложение 9.1.** Ненулевая трёхмерная совершенная вещественная алгебра Ли `V` проста.

*Доказательство.* Пусть `r` — разрешимый радикал. Если `r=V`, производный ряд постоянен (`V^(k)=V≠0`), что противоречит разрешимости. Если `0≠r⊊V`, то `V/r` — полупростая алгебра размерности один или два. Но ненулевая полупростая вещественная алгебра Ли имеет размерность не менее трёх: одномерная алгебра абелева, а всякая двумерная алгебра Ли разрешима. Следовательно, `r=0`, и `V` полупроста. Полупростая алгебра является прямой суммой простых идеалов, каждый из которых имеет размерность не менее трёх; поскольку `dim V=3`, сама `V` проста. ∎

---

# Part III. Group realization and geometry / Часть III. Групповая реализация и геометрия

## 10. From a Lie algebra to a group / От алгебры Ли к группе

### English
A finite-dimensional real Lie algebra integrates to a connected simply connected Lie group, unique up to isomorphism. The Lie algebra alone does not determine every possible connected global group: quotients by discrete central subgroups may have the same Lie algebra.

If a Lie group `G` acts **simply transitively** on a manifold `X`, choosing `p∈X` makes the orbit map
\[
\operatorname{orb}_p:G\to X,\qquad g\mapsto g\cdot p,
\]
a diffeomorphism. Its differential at the identity gives the tangent-space isomorphism
\[
\sigma_p=d(\operatorname{orb}_p)_e:V=T_eG\xrightarrow{\sim}T_pX.
\]
This is a conditional geometric bridge. It is stronger than mere transitivity and is an additional assumption, not a consequence of the Lie-algebra selector.

### Русский
Конечномерная вещественная алгебра Ли интегрируется в связную односвязную группу Ли, единственную с точностью до изоморфизма. Сама алгебра Ли не определяет все возможные связные глобальные группы: факторгруппы по дискретным центральным подгруппам могут иметь ту же алгебру Ли.

Если группа Ли `G` действует на многообразии `X` **просто транзитивно**, выбор точки `p∈X` превращает отображение орбиты
\[
\operatorname{orb}_p:G\to X,\qquad g\mapsto g\cdot p,
\]
в диффеоморфизм. Его дифференциал в единице задаёт изоморфизм касательных пространств
\[
\sigma_p=d(\operatorname{orb}_p)_e:V=T_eG\xrightarrow{\sim}T_pX.
\]
Это условный геометрический мост. Он сильнее обычной транзитивности и является дополнительным предположением, а не следствием алгебраического селектора.

## 11. Compact branch: SU(2) and the round three-sphere / Компактная ветвь: SU(2) и круглая трёхмерная сфера

### English
For `V≅so(3)≅su(2)`, the simply connected group is `SU(2)`, diffeomorphic to `S³`. With basis normalization `[e_i,e_j]=ε_ijk e_k`, the Killing form satisfies `B(e_i,e_j)=−2δ_ij`; hence `g=−½B` makes this basis orthonormal. The resulting bi-invariant metric is the round metric on a three-sphere of radius `2`, with sectional curvature `K=1/4` in this normalization.

The group `SO(3)` is another connected group with the same Lie algebra, but its underlying manifold is `RP³`, not `S³`. Therefore global topology is not fixed by the algebra alone.

### Русский
Для `V≅so(3)≅su(2)` односвязной группой является `SU(2)`, диффеоморфная `S³`. При нормировке базиса `[e_i,e_j]=ε_ijk e_k` форма Киллинга удовлетворяет `B(e_i,e_j)=−2δ_ij`; следовательно, метрика `g=−½B` делает этот базис ортонормированным. Полученная биинвариантная метрика является стандартной круглой метрикой на трёхмерной сфере радиуса `2`; в этой нормировке секционная кривизна равна `K=1/4`.

Группа `SO(3)` — другая связная группа с той же алгеброй Ли, однако её базовое многообразие — `RP³`, а не `S³`. Поэтому глобальная топология не определяется одной лишь алгеброй.

## 12. Split branch: SL(2,R) and AdS₃ / Расщеплённая ветвь: SL(2,R) и AdS₃

### English
For `V≅sl(2,R)`, the Killing form has Lorentzian signature `(1,2)` up to sign convention. The corresponding bi-invariant Lorentzian geometry on the simply connected group is the standard three-dimensional anti-de Sitter geometry after fixing the metric scale. The universal covering group is important for the global AdS₃ model; `SL(2,R)` itself is not simply connected.

The exact curvature radius depends on the normalization of the invariant metric. State the normalization whenever a numerical curvature is quoted.

**Sign remark.** Under the identification `Sym(2,R)≅Sym²(R²)≅ad`, the determinant form on `Sym(2,R)` is `−c·B` for some `c>0`; the two invariant forms are Lorentzian and differ by the overall sign convention.

### Русский
Для `V≅sl(2,R)` форма Киллинга имеет лоренцеву сигнатуру `(1,2)` с точностью до выбора знака. Соответствующая биинвариантная лоренцева геометрия на односвязной группе после фиксации масштаба метрики является стандартной трёхмерной геометрией анти-де Ситтера. Для глобальной модели AdS₃ существенна универсальная накрывающая группа; сама `SL(2,R)` не является односвязной.

Точный радиус кривизны зависит от нормировки инвариантной метрики. При указании численного значения кривизны всегда необходимо приводить эту нормировку.

**Замечание о знаке.** При отождествлении `Sym(2,R)≅Sym²(R²)≅ad` определительная форма на `Sym(2,R)` равна `−c·B` для некоторого `c>0`; обе инвариантные формы лоренцевы и различаются общим соглашением о знаке.

## 13. Flat limits and contractions / Плоские пределы и контракции

### English
The contraction `so(3)→e(2)` is a two-dimensional Euclidean-motion contraction. It is not, by itself, the three-dimensional Euclidean-space contraction.

For a direct three-dimensional flat limit, consider rescaled brackets on a fixed three-dimensional vector space:
\[
[e_i,e_j]_R=\frac{1}{R}\varepsilon_{ijk}e_k.
\]
For finite `R`, this is isomorphic to `so(3)` after rescaling generators; as `R→∞`, the bracket tends to zero and the limiting algebra is abelian `R³`. Thus the bracket map is injective at each finite radius but becomes maximally degenerate in the limit. The kernel does not become nonzero at finite `R`; it changes at the limiting algebra.

This is a mathematical model of a curvature-to-flatness limit. Interpreting `R` as a “finite perspective” scale, or connecting this contraction to black holes or cosmological observations, remains **OPEN / INTERPRETIVE** and requires an independent physical model.

### Русский
Контракция `so(3)→e(2)` является двумерной контракцией группы евклидовых движений. Сама по себе она не является контракцией к трёхмерному евклидову пространству.

Для прямого трёхмерного плоского предела можно рассмотреть семейство масштабированных скобок на фиксированном трёхмерном векторном пространстве:
\[
[e_i,e_j]_R=\frac{1}{R}\varepsilon_{ijk}e_k.
\]
При конечном `R` эта алгебра после перенормировки образующих изоморфна `so(3)`; при `R→∞` скобка стремится к нулю, а предельная алгебра становится абелевой `R³`. Таким образом, отображение скобки инъективно при каждом конечном радиусе, но в пределе становится максимально вырожденным. Ядро не становится ненулевым при конечном `R`: оно изменяется у предельной алгебры.

Это математическая модель перехода от кривизны к плоскому пределу. Интерпретация `R` как масштаба «конечной перспективы» или связь этой контракции с чёрными дырами либо космологическими наблюдениями остаётся **ОТКРЫТОЙ / ИНТЕРПРЕТАТИВНОЙ** и требует независимой физической модели.

---

# Part IV. Three spatial directions and four-dimensional Lorentzian representation / Часть IV. Три пространственных направления и четырёхмерное лоренцево представление

## 14. The `1 ⊕ 3` decompositions of H₂(C) / Разложения `1 ⊕ 3` пространства H₂(C)

### English
Under the full group `SL(2,C)` acting by `X↦AXA†`, the space `H₂(C)` is irreducible (the four-dimensional Lorentz-vector representation). The decomposition `1⊕3` exists only relative to a subgroup, and it differs on the two branches.

**Compact branch, `G=SU(2)`.**
\[
H_2(\mathbb C)=\mathbb R\cdot I\oplus\operatorname{span}_{\mathbb R}\{\sigma_1,\sigma_2,\sigma_3\}.
\]
The line `R·I` is invariant, and `span{σ_i}` is the adjoint representation (SU(2) acts by SO(3) rotations of the coefficient vector). The determinant/Minkowski form is positive on `R·I` (timelike).

**Split branch, `G=SL(2,R)⊂SL(2,C)`, acting by `X↦AXAᵀ`.**
\[
H_2(\mathbb C)=\mathbb R\cdot\sigma_2\oplus\operatorname{Sym}(2,\mathbb R),\qquad
\operatorname{Sym}(2,\mathbb R)=\operatorname{span}\{I,\sigma_1,\sigma_3\}.
\]
The symmetric-matrix summand is isomorphic to `Sym²(R²)` and is the adjoint representation of `sl(2,R)`. The line `R·σ₂` is fixed because `AJAᵀ=det(A)J` for `J=iσ₂`. The determinant form restricts to `Sym(2,R)` with one positive and two negative directions; on `R·σ₂` it is negative (spacelike).

**Sign remark.** Under `Sym(2,R)≅Sym²(R²)≅ad`, `det|_{Sym(2,R)}=−c·B` for some `c>0`. Thus the determinant form and the Killing form are Lorentzian but have opposite overall sign conventions.

**Consequence (CONDITIONAL, pure representation theory).** The invariant line is timelike on the compact branch and spacelike on the split branch. Therefore “invariant line = time” cannot be adopted uniformly across both branches. Neither decomposition proves that physical time is a particular line, nor that `V` must be identified with the three-dimensional summand.

### Русский
При действии полной группы `SL(2,C)` по правилу `X↦AXA†` пространство `H₂(C)` является неприводимым четырёхмерным лоренцевым векторным представлением. Разложение `1⊕3` существует только относительно подгруппы и различается для двух ветвей.

**Компактная ветвь, `G=SU(2)`.**
\[
H_2(\mathbb C)=\mathbb R\cdot I\oplus\operatorname{span}_{\mathbb R}\{\sigma_1,\sigma_2,\sigma_3\}.
\]
Прямая `R·I` инвариантна, а `span{σ_i}` является присоединённым представлением: `SU(2)` действует на вектор коэффициентов вращениями `SO(3)`. Определитель, то есть форма Минковского, положителен на `R·I` (времеподобное направление).

**Расщеплённая ветвь, `G=SL(2,R)⊂SL(2,C)`, действие `X↦AXAᵀ`.**
\[
H_2(\mathbb C)=\mathbb R\cdot\sigma_2\oplus\operatorname{Sym}(2,\mathbb R),\qquad
\operatorname{Sym}(2,\mathbb R)=\operatorname{span}\{I,\sigma_1,\sigma_3\}.
\]
Слагаемое симметричных матриц изоморфно `Sym²(R²)` и является присоединённым представлением `sl(2,R)`. Прямая `R·σ₂` фиксирована, поскольку `AJAᵀ=det(A)J` для `J=iσ₂`. Определительная форма на `Sym(2,R)` имеет одно положительное и два отрицательных направления; на `R·σ₂` она отрицательна (пространственноподобное направление).

**Замечание о знаке.** При отождествлении `Sym(2,R)≅Sym²(R²)≅ad` имеем `det|_{Sym(2,R)}=−c·B` для некоторого `c>0`. Следовательно, определительная форма и форма Киллинга лоренцевы, но имеют противоположное общее соглашение о знаке.

**Следствие (УСЛОВНО, чистая теория представлений).** Инвариантная прямая является времеподобной на компактной ветви и пространственноподобной на расщеплённой. Поэтому отождествление «инвариантная прямая = время» нельзя единообразно применять к обеим ветвям. Ни одно из разложений не доказывает, что физическое время соответствует какой-либо определённой прямой, и ни одно не доказывает, что `V` необходимо отождествлять с трёхмерным слагаемым.

## 15. Spinor realization of Minkowski space / Спинорная реализация пространства Минковского

### English
For `X∈H₂(C)`, write
\[
X=x^0I+x^1\sigma_1+x^2\sigma_2+x^3\sigma_3.
\]
Then
\[
\det X=(x^0)^2-(x^1)^2-(x^2)^2-(x^3)^2,
\]
which defines a Lorentzian quadratic form of signature `(1,3)`. The action `X↦AXA†`, `A∈SL(2,C)`, preserves the determinant and gives the standard double covering homomorphism `SL(2,C)→SO⁺(1,3)` with kernel `{±I}`.

This constructs a canonical Lorentzian representation. It does not establish that this is the uniquely selected physical spacetime representation.

### Русский
Для `X∈H₂(C)` запишем
\[
X=x^0I+x^1\sigma_1+x^2\sigma_2+x^3\sigma_3.
\]
Тогда
\[
\det X=(x^0)^2-(x^1)^2-(x^2)^2-(x^3)^2,
\]
что задаёт лоренцеву квадратичную форму сигнатуры `(1,3)`. Действие `X↦AXA†`, где `A∈SL(2,C)`, сохраняет определитель и задаёт стандартный двойной накрывающий гомоморфизм `SL(2,C)→SO⁺(1,3)` с ядром `{±I}`.

Это строит каноническое лоренцево представление, но не доказывает, что именно оно единственным образом выбирается в качестве физического представления пространства-времени.

## 16. Candidate representation-selection principle (Open Bridge A) / Кандидат на принцип выбора представления (Открытый мост A)

### English
A proposed criterion is to select the lowest-dimensional nontrivial real representation of `SL(2,C)` that admits an invariant nondegenerate symmetric bilinear form of Lorentzian signature `(1,3)`. The vector representation on Hermitian matrices is a natural candidate; the defining complex spinor representation, regarded as a real four-dimensional representation, does not supply the same invariant Lorentzian symmetric form.

**Status: OPEN / PROOF AUDIT REQUIRED.** A rigorous statement must specify the class of representations (real irreducible, realification of complex irreducible, or representations of a specified real form), the meaning of “minimal,” and the invariance requirement. This criterion is motivation until those quantifiers and the classification argument are supplied.

### Русский
Предлагаемый критерий состоит в выборе наименьшего по размерности нетривиального вещественного представления `SL(2,C)`, допускающего инвариантную невырожденную симметричную билинейную форму лоренцевой сигнатуры `(1,3)`. Векторное представление на эрмитовых матрицах является естественным кандидатом; определяющее комплексное спинорное представление, рассматриваемое как четырёхмерное вещественное, не обладает такой же инвариантной лоренцевой симметричной формой.

**Статус: ОТКРЫТО / ТРЕБУЕТСЯ ПРОВЕРКА ДОКАЗАТЕЛЬСТВА.** Строгая формулировка должна указать класс рассматриваемых представлений (неприводимые вещественные, вещественные формы комплексных неприводимых или представления заданной вещественной формы), смысл слова «минимальный» и требование инвариантности. До задания этих кванторов и классификационного аргумента критерий остаётся мотивацией.

---

# Part V. Casimir spectrum and geometry of functions / Часть V. Спектр Казимира и геометрия функций

## 17. SU(2) Peter–Weyl decomposition / Разложение Петера—Вейля для SU(2)

### English
For the compact branch, finite-dimensional irreducible complex representations of `su(2)` are indexed by `j∈½Z_{≥0}`, with `dim W_j=2j+1`; the quadratic Casimir acts by `j(j+1)` in the normalization used here.

Peter–Weyl gives
\[
L^2(SU(2))\cong\widehat{\bigoplus}_{j\in\frac12\mathbb Z_{\geq0}}W_j\otimes W_j^*.
\]
For the bi-invariant metric `−½B` with `[e_i,e_j]=ε_ijk e_k`, the nonnegative Laplace–Beltrami operator has eigenvalues `λ_j=j(j+1)`, with multiplicity `m_j=(2j+1)^2`.

Equivalently, with `ℓ=2j`, this is the scalar spectrum on the round three-sphere of radius `2`: `λ_ℓ=ℓ(ℓ+2)/4`, multiplicity `(ℓ+1)²`. This gives a geometric interpretation of the Casimir spectrum as the spectrum of functions on the compact group manifold. It does not by itself derive physical spin quantization; an additional principle is needed to explain why physical states realize these representations.

### Русский
Для компактной ветви конечномерные неприводимые комплексные представления `su(2)` индексируются числами `j∈½Z_{≥0}`, причём `dim W_j=2j+1`; квадратичный оператор Казимира в используемой нормировке действует умножением на `j(j+1)`.

Теорема Петера—Вейля даёт
\[
L^2(SU(2))\cong\widehat{\bigoplus}_{j\in\frac12\mathbb Z_{\geq0}}W_j\otimes W_j^*.
\]
Для биинвариантной метрики `−½B` при `[e_i,e_j]=ε_ijk e_k` неотрицательный оператор Лапласа—Бельтрами имеет собственные значения `λ_j=j(j+1)` с кратностью `m_j=(2j+1)^2`.

Эквивалентно, при `ℓ=2j` это скалярный спектр на круглой трёхмерной сфере радиуса `2`: `λ_ℓ=ℓ(ℓ+2)/4`, кратность `(ℓ+1)²`. Это даёт геометрическую интерпретацию спектра Казимира как спектра функций на компактном групповом многообразии. Само по себе это не выводит физическую квантованность спина: нужен дополнительный принцип, объясняющий, почему физические состояния реализуют именно эти представления.

---

# Part VI. Seven synchronous levels and ontological interpretation / Часть VI. Семь синхронных уровней и онтологическая интерпретация

## 18. Seven levels (interpretive framework) / Семь уровней (интерпретационная схема)

### English
The seven levels are proposed as simultaneous, atemporal cross-sections, not a chronological sequence:

1. **Level 1 — N:** undivided potentiality / Singular Nothing = Singular Everything.
2. **Level 2 — Distinction:** the Krozaster act and emergence of perspectival distinctions.
3. **Level 3 — Relation space:** relational structure and the antisymmetric bracket map `β:Λ²V→V` once a Lie-algebraic realization is supplied.
4. **Level 4 — Admissible structures and inevitable differentiation:** the level at which the inevitability of differentiated manifestation is stated. In the absence of restrictions, distinctions and perspectives are realized with varying depth and degrees of optimality/organization. This does not describe a change or process inside `N`; “ripple” is only a metaphor, not a physical fluctuation. The candidate carrier dimension and the emergence/maintenance of stable structures belong here. The theorem constrains `dim V`; it does not yet prove that physical space is the carrier.
5. **Level 5 — Orientations and measures:** invariant forms, orientation, volume forms, and candidate spherical or Lorentzian group geometries under additional assumptions.
6. **Level 6 — Complex forms:** recursive and self-sustaining structures of relational complexity.
7. **Level 7 — Local realization:** the lived/local physical locus. Its global topology and geometry are not fixed by the algebraic selector alone.

The former assertion `X≅R³` must be removed as an unconditional conclusion. Under a simply transitive group realization, candidate global spaces include `S³` for `SU(2)` and the universal-cover AdS₃ geometry for the split branch. A flat `R³` geometry can arise as a limiting or separately modeled geometry, not as the automatic global result of the selector.

The claim that time belongs specifically to Level 4 and the claim that a local perspective is never absolutely annihilated are ontological interpretations, not consequences of the Lie-algebraic theorems.

### Русский
Семь уровней предлагаются как одновременные, вневременные сечения, а не как хронологическая последовательность:

1. **Уровень 1 — N:** неразделённая потенциальность / Единое Ничто = Единое Всё.
2. **Уровень 2 — Различие:** акт Крозастера и возникновение перспективных различий.
3. **Уровень 3 — Пространство отношений:** реляционная структура и кососимметричное отображение скобки `β:Λ²V→V` после задания алгебраической реализации через алгебру Ли.
4. **Уровень 4 — Допустимые структуры и неизбежная дифференциация:** уровень, на котором формулируется неизбежность проявления различий. При отсутствии ограничений различия и перспективы реализуются с разной глубиной и степенью оптимальности/организации. Это не означает изменения или процесса внутри `N`; «рябь» — только метафора, а не физическая флуктуация. К этому же уровню относятся кандидатная размерность носителя и возникновение/поддержание устойчивых структур. Теорема ограничивает `dim V`, но пока не доказывает, что носителем является физическое пространство.
5. **Уровень 5 — Ориентации и меры:** инвариантные формы, ориентация, формы объёма и кандидатные сферические или лоренцевы групповые геометрии при дополнительных предположениях.
6. **Уровень 6 — Сложные формы:** рекурсивные и самоподдерживающиеся структуры реляционной сложности.
7. **Уровень 7 — Локальная реализация:** переживаемая/локальная физическая область. Её глобальная топология и геометрия не определяются одним лишь алгебраическим селектором.

Прежнее утверждение `X≅R³` необходимо убрать как безусловное следствие. При просто транзитивной групповой реализации кандидатными глобальными пространствами являются `S³` для `SU(2)` и геометрия AdS₃ на универсальном накрытии для расщеплённой ветви. Плоская геометрия `R³` может возникать как предельная или отдельно моделируемая геометрия, но не как автоматический глобальный результат селектора.

Утверждение, что время относится именно к уровню 4, и утверждение, что локальная перспектива никогда не уничтожается абсолютно, являются онтологическими интерпретациями, а не следствиями теорем об алгебрах Ли.

## 19. Cosmological interpretations / Космологические интерпретации

### English
The following remain research hypotheses, not established physical results:
- **Visible matter:** interpreted as actualized, locally differentiated perspectives.
- **Dark matter:** interpreted as unactualized but globally accounted-for perspectives under the completeness intuition `KR_E`.
- **Black holes:** interpreted as regions where local distinctions become inaccessible or undergo a change of relational description.

Remove the formula `ker β→0` from the black-hole discussion. It is unsupported and its direction is misleading: a bracket tending to zero makes the kernel larger in the limiting algebra, not smaller. The rescaled-bracket contraction in Section 13 is a separate mathematical analogy and must not be presented as a black-hole model without a physical derivation.

Likewise, statements that general relativity and quantum mechanics are dual projections of the selector are **OPEN / INTERPRETIVE**. Present them as a research program, not as an implication of the algebraic results.

### Русский
Следующие положения остаются исследовательскими гипотезами, а не установленными физическими результатами:
- **Видимая материя:** интерпретируется как актуализированные, локально дифференцированные перспективы.
- **Тёмная материя:** интерпретируется как неактуализированные, но учитываемые в целостности перспективы в соответствии с интуицией полноты `KR_E`.
- **Чёрные дыры:** интерпретируются как области, в которых локальные различия становятся недоступными или меняется способ их реляционного описания.

Формулу `ker β→0` следует удалить из обсуждения чёрных дыр. Она не обоснована, а направление неверно: стремление скобки к нулю увеличивает ядро предельной алгебры, а не уменьшает его. Контракция масштабированной скобки из раздела 13 является отдельной математической аналогией и не должна представляться моделью чёрной дыры без физического вывода.

Аналогично, утверждения о том, что общая теория относительности и квантовая механика являются двойственными проекциями селектора, имеют статус **ОТКРЫТО / ИНТЕРПРЕТАЦИЯ**. Их следует представлять как исследовательскую программу, а не как следствие алгебраических результатов.

## 20. Ethical interpretation / Этическая интерпретация

### English
TPB proposes a structural ethical contrast between actions that sustain or generate perspectives and actions that suppress or destroy them. This is a philosophical/ethical interpretation. The expression `ker β≠0` is not, by itself, a mathematical definition of evil or a criterion for classifying concrete actions. Retain the ethical discussion only with an explicit interpretive label and without presenting the algebraic condition as a proved ethical equivalence.

### Русский
TPB предлагает структурное этическое различие между действиями, поддерживающими или порождающими перспективы, и действиями, подавляющими или уничтожающими их. Это философская/этическая интерпретация. Выражение `ker β≠0` само по себе не является математическим определением зла или критерием классификации конкретных поступков. Этическое обсуждение следует сохранять только с явной пометкой об интерпретационном статусе и без представления алгебраического условия как доказанной этической эквивалентности.

---

# Part VII. Group-measure argument: optional, not foundational / Часть VII. Аргумент о групповой мере: дополнительный, не фундаментальный

## 21. Reciprocal measure and unimodularity / Обратимая мера и унимодулярность

### English
The existing FORMAL_FOUNDATIONS contains a valid conditional route: if a connected Lie group carries a nonzero smooth positive measure that is both left-invariant and inversion-invariant, then it is also right-invariant and hence unimodular; consequently `tr(ad_u)=0` for every `u`.

This lemma may be retained as an optional structural result about a group realization. It is no longer needed for the preferred exact selector if perfectness is adopted.

Do not identify the conceptual clause `KR_E` with the existence of a left Haar measure, or `KR_R` with inversion-invariance, unless that formal bridge is explicitly postulated and defended. The old FORMAL_FOUNDATIONS makes that stronger formalization; the unified version treats it as one optional model, not the unique meaning of the conceptual clauses.

The old C1+C2 classification theorem can remain as a corollary/alternative route after its proof is checked, but it should not be the main selector if Theorems 5.1 and 6.1 are accepted.

### Русский
В существующем `FORMAL_FOUNDATIONS` содержится корректный условный путь: если связная группа Ли обладает ненулевой гладкой положительной мерой, одновременно левоинвариантной и инвариантной относительно обращения, то она также правоинвариантна и, следовательно, унимодулярна; отсюда `tr(ad_u)=0` для любого `u`.

Эту лемму можно сохранить как дополнительный структурный результат для групповой реализации. Если принимается селектор через совершенность, для предпочтительного точного селектора она больше не требуется.

Не следует отождествлять концептуальный пункт `KR_E` с существованием левой меры Хаара, а `KR_R` — с инвариантностью относительно обращения, если такой формальный мост явно не постулирован и не обоснован. В старом `FORMAL_FOUNDATIONS` используется именно такая более сильная формализация; объединённая версия рассматривает её как одну из дополнительных моделей, а не как единственный смысл концептуальных пунктов.

Старую теорему классификации при C1+C2 можно сохранить как следствие или альтернативный путь после проверки доказательства, однако при принятии теорем 5.1 и 6.1 она не должна быть главным селектором.

---

# Part VIII. Research status and next tasks / Часть VIII. Статус исследования и следующие задачи

## 22. What is established in the current core / Что установлено в текущем ядре

### English
1. For an arbitrary real Lie algebra, `ker β=0` implies `dim V≤3`.
2. If additionally `[[V,V],[V,V]]≠0`, then `dim V=3`.
3. In dimension three, injectivity of `β` implies bijectivity and perfectness.
4. A nonzero three-dimensional perfect real Lie algebra is simple; the real simple possibilities are `so(3)` and `sl(2,R)`.
5. The invariant Killing forms, compact-branch orientation/cross-product structure, Hermitian-matrix Lorentz representation, and finite-dimensional Casimir facts are available under their stated normalizations and hypotheses.
6. Theorem 5.1 (perfect selector) and Proposition 5.2 (`(L)⇔(E)` under F).
7. The finite-dimensional C1-plus-perfectness selector is a candidate result with a self-contained proof supplied in Corollary 6.2; it is NOT yet part of the independently verified core.

### Русский
1. Для произвольной вещественной алгебры Ли из `ker β=0` следует `dim V≤3`.
2. Если дополнительно `[[V,V],[V,V]]≠0`, то `dim V=3`.
3. В размерности три инъективность `β` влечёт его биективность и совершенность алгебры.
4. Ненулевая трёхмерная совершенная вещественная алгебра Ли проста; возможны две вещественные простые алгебры: `so(3)` и `sl(2,R)`.
5. Инвариантные формы Киллинга, структура ориентации/векторного произведения компактной ветви, лоренцево представление на эрмитовых матрицах и факты о конечномерном операторе Казимира доступны при указанных нормировках и гипотезах.
6. Теорема 5.1 (селектор совершенности) и предложение 5.2 (`(L)⇔(E)` при F).
7. Селектор из конечномерных условий C1 и совершенности приведён как кандидат с самостоятельным доказательством в следствии 6.2; он ЕЩЁ НЕ входит в независимо проверенное ядро.

## 23. What remains proposed or open / Что остаётся предложенным или открытым

### English
1. Complete and independently audit Theorem 6.1. Its current text states the classification and proof strategy but does not yet supply a complete proof of the solvable case. Independently audit Corollary 6.2, especially the radical-ideal and Cartan-complexification steps. Lean formalization remains outstanding.
2. Establish the finite-dimensional equivalence `C1⇔ker β=0` from that classification.
3. Audit and formalize the TC+C1 theorem and its independence examples.
4. [Removed: now Proposition 5.2.]
5. Specify precisely when the group action is simply transitive and how `V` is identified with `T_pX`.
6. Fix global group/topology and metric normalizations for the compact and split branches.
7. Formalize the proposed representation-selection criterion for the Lorentzian four-dimensional representation.
8. Prove the KrP-to-selector bridges, especially `KrP→ker β=0` and `KrP→V=[V,V]` (or an equivalent lower condition).
9. Develop an independent physical model before making claims about dark matter, black holes, quantum gravity, or cosmological observables.
10. Formalization in Lean/Mathlib of Theorem 4.1 (modular via TC) and Theorem 6.1.
11. Literature check: whether results on real Lie algebras with no two-dimensional abelian subalgebra, or with injective bracket map, already exist.
12. Separate the two aspects `(F-fin)` and `(F-nd)` of `KR_F` in any future derivation attempt of `KrP⇒F`; do not infer local finite-dimensionality from finite generation.
13. Audit the candidate KrP bridges in Section 25 after Theorem 6.1 and Corollary 7.1 have been independently checked, and either derive (LF) from an explicit KrP principle or retain it as an independent hypothesis.
14. Check the literature and formalize the n-ary dimension ladder, real forms `A_{p,q}`, and the fixed-vector reduction in Section 26.
15. Establish whether TPB supplies a principled reason to select arity `n=3`; do not infer Lorentzian signature or physical spacetime from the algebraic examples alone.

### Русский
1. Дописать и независимо проверить теорему 6.1. В текущем тексте приведены классификация и стратегия доказательства, но не полное доказательство разрешимого случая. Независимо проверить следствие 6.2, особенно шаги с идеалом-радикалом и комплексификацией подалгебры Картана. Формализация в Lean остаётся невыполненной.
2. Вывести из этой классификации конечномерную эквивалентность `C1⇔ker β=0`.
3. Проверить и формализовать теорему TC+C1 и примеры независимости условий.
4. [Удалено: теперь это предложение 5.2.]
5. Точно указать, при каких условиях действие группы является просто транзитивным и каким образом `V` отождествляется с `T_pX`.
6. Зафиксировать глобальную группу/топологию и нормировки метрики для компактной и расщеплённой ветвей.
7. Формализовать предлагаемый критерий выбора четырёхмерного лоренцева представления.
8. Доказать мосты от KrP к селектору, особенно `KrP→ker β=0` и `KrP→V=[V,V]` (либо к эквивалентному нижнему условию).
9. Разработать независимую физическую модель до выдвижения утверждений о тёмной материи, чёрных дырах, квантовой гравитации или космологических наблюдаемых величинах.
10. Формализация в Lean/Mathlib теоремы 4.1 (модульный подход через TC) и теоремы 6.1.
11. Проверка литературы: существуют ли уже результаты о вещественных алгебрах Ли без двумерных абелевых подалгебр или с инъективным отображением скобки.
12. При любых будущих попытках вывести `KrP⇒F` разделять два аспекта `KR_F`: (F-fin) и (F-nd); не выводить локальную конечномерность из конечной порождённости.
13. Проверить кандидатные мосты KrP из раздела 25 после независимой проверки теоремы 6.1 и следствия 7.1; либо вывести (LF) из отдельного принципа KrP, либо сохранить его как независимую гипотезу.
14. Проверить литературу и формализовать лестницу n-арных размерностей, вещественные формы `A_{p,q}` и редукцию фиксацией вектора из раздела 26.
15. Установить, даёт ли TPB принципиальное основание для выбора арности `n=3`; не выводить лоренцеву сигнатуру или физическое пространство-время только из алгебраических примеров.

## 24. Recommended order of work / Рекомендуемый порядок работы

### English
1. Audit Theorems 6.1, 7.1, and 8.1 on paper; correct or withdraw any unsupported step.
2. Formalize the already-established upper theorem and the modular TC proof in Lean/Mathlib.
3. Adopt the perfectness selector only after its equivalence with the previous lower condition is stated cleanly.
4. Update the public README from this master document, preserving the distinction between theorem, conditional geometry, and open interpretation.
5. Keep the ontology document shorter and explicitly interpretive; do not duplicate technical proofs there.
6. Prepare a separate mathematical note only after the new classification and modular theorem have survived independent review.

### Русский
1. Проверить на бумаге теоремы 6.1, 7.1 и 8.1; исправить или снять любой неподтверждённый шаг.
2. Формализовать в Lean/Mathlib уже установленную верхнюю теорему и модульное доказательство через TC.
3. Принимать селектор через совершенность только после чёткого изложения его эквивалентности прежнему нижнему условию.
4. Обновить публичный README на основе этого мастер-документа, сохранив различие между теоремой, условной геометрией и открытой интерпретацией.
5. Оставить онтологический документ более кратким и явно интерпретационным; не дублировать в нём технические доказательства.
6. Подготовить отдельную математическую статью только после того, как новая классификация и модульная теорема пройдут независимую проверку.

---

## 25. Candidate bridge KrP ⇒ F, E / Кандидат на мост KrP ⇒ F, E

### English
**Status: PROPOSED — PROOF AUDIT REQUIRED.** This section depends on Theorem 6.1 and Corollary 7.1, both of which remain proposed pending independent proof audit.

Let `V` be a real vector space with an alternating bilinear operation `[·,·]`. The following axioms formalize a possible algebraic reading of KrP:

- **(J) Consistent composition (`KR_C`).** `V` is a subspace of an associative transition algebra and is closed under the commutator `[x,y]=xy−yx`. The commutator therefore satisfies Jacobi.
- **(ND) Perspective non-degeneracy (`KR_F`, `F-nd`).** For every `x≠0`, `ker(ad_x)=ℝx`. This is exactly condition C1: no nonzero element has an independent commuting partner.
- **(LF) Local finite-dimensionality (`KR_F`, `F-fin`).** Every finite subset of `V` is contained in a finite-dimensional subalgebra. This is a substantive extra hypothesis: it is motivated by a possible finite-operational-content reading of `KR_F`, but it is not derived from that reading here. Finite generation does not imply local finite-dimensionality; the Witt algebra is finitely generated and infinite-dimensional, and a finite generating set is not contained in any finite-dimensional subalgebra.
- **(NT) Non-trivial relationality (`KR_R`).** `[V,V]≠0`.
- **(CV) Conservation of relational volume (`KR_E`).** If `dim V<∞`, then `tr(ad_x)=0` for every `x∈V`. Equivalently, `det(exp(t ad_x))=1` for every real `t`, so the adjoint flow preserves every nonzero top-degree volume form.

**Theorem 25.1 — Candidate bridge to F.** `(J)+(ND)+(LF) ⇒ dim V≤3` and `ker β=0`.

*Proof.* Suppose, for contradiction, that `V` contains four linearly independent elements `v₁,v₂,v₃,v₄`. By (LF), they lie in a finite-dimensional subalgebra `U`; hence `dim U≥4`. For every nonzero `x∈U`,
\[
\ker(ad_x|_U)=U\cap\ker(ad_x|_V)=U\cap\mathbb Rx=\mathbb Rx,
\]
so `U` inherits (ND), which is exactly C1. Since `dim U≥4`, Theorem 6.1 applies and gives `dim U≤3`, a contradiction. Therefore no four linearly independent elements exist and `dim V≤3`. Now `V` is finite-dimensional and satisfies C1, so the proposed Corollary 7.1 gives `ker β=0`. The cases `dim V≤1` are included: the dimension bound is immediate and `β:Λ²V→V` has zero domain. ∎

**Theorem 25.2 — Candidate bridge to E.** `(J)+(ND)+(LF)+(NT)+(CV) ⇒ V≅so(3)` or `sl(2,R)`; in particular, `V=[V,V]`.

*Proof.* By Theorem 25.1, `V` is finite-dimensional and `dim V≤3`. Condition (NT) makes it non-abelian, so `dim V≥2`. Theorem 6.1 therefore leaves `aff(1,R)`, `so(3)`, and `sl(2,R)`. In `aff(1,R)`, with `[h,e]=e`, one has `tr(ad_h)=1`, contradicting (CV). The remaining two algebras are simple and therefore perfect. ∎

**Proposition 25.3.** Assume `(J),(ND),(LF),(NT)`. Then
\[
(CV)\quad\Longleftrightarrow\quad(E)\quad\Longleftrightarrow\quad
\text{there is no nonzero }\lambda\in V^*\text{ with }\lambda([x,y])=0\ \forall x,y\in V.
\]

*Proof.* A nonzero linear functional annihilating all brackets exists exactly when `[V,V]` is a proper subspace, so the second equivalence is linear algebra. If (E) holds, every element is a linear combination of commutators and
\[
\operatorname{tr}(ad_{[y,z]})=\operatorname{tr}([ad_y,ad_z])=0,
\]
which gives (CV). Conversely, (CV) implies (E) by Theorem 25.2. ∎

**Independence checks (with scope stated).** These examples show that, within the stated framework, each listed condition is not a consequence of the other applicable conditions. They do not prove that this particular five-axiom package is the unique possible bridge from KrP.
- Drop (ND): `su(2)⊕su(2)` is finite-dimensional, non-abelian and unimodular, but has nontrivial centralizers.
- Drop (LF): the algebraic Witt algebra is infinite-dimensional and has one-dimensional centralizers of nonzero elements, but finite subsets need not lie in finite-dimensional subalgebras. (CV), as defined here only for finite-dimensional `V`, is inapplicable/vacuous in this example.
- Drop (NT): the one-dimensional abelian algebra `ℝ` satisfies the other applicable conditions.
- Drop (CV): `aff(1,R)` satisfies Jacobi, (ND), (LF), and (NT), but `tr(ad_h)=1`.
- Drop (J): the seven-dimensional cross-product algebra on `ℝ⁷` has `x×y=0` only for dependent pairs, and its adjoint maps are skew-symmetric; it satisfies (ND), (LF), (NT), and (CV), but fails Jacobi and has `dim ker β>0`.

**Limits.** The dictionary `KrP→(J,ND,LF,NT,CV)` is interpretive, not a theorem. (ND) is not mathematically stronger than C1; it is exactly the same condition expressed in centralizer language and given a perspectival interpretation. (LF), by contrast, is a genuine additional local-finiteness assumption. It is not a consequence of finite generation or of the finite-operational-content interpretation without a separate argument; the Witt algebra is a warning against that inference. (CV) is defined here only in the finite-dimensional case. The mathematical implications in this section remain conditional on Theorem 6.1 and Corollary 7.1; the section does not yet derive these axioms from KrP itself.

### Русский
**Статус: ПРЕДЛОЖЕНО — ТРЕБУЕТСЯ ПРОВЕРКА ДОКАЗАТЕЛЬСТВА.** Раздел зависит от теоремы 6.1 и следствия 7.1, которые пока имеют статус предлагаемых результатов и ожидают независимой проверки.

Пусть `V` — вещественное векторное пространство с кососимметричной билинейной операцией `[·,·]`. Следующие аксиомы формализуют возможное алгебраическое прочтение KrP:

- **(J) Согласованная композиция (`KR_C`).** `V` является подпространством ассоциативной алгебры переходов и замкнуто относительно коммутатора `[x,y]=xy−yx`. Поэтому выполняется тождество Якоби.
- **(ND) Невырожденность перспективы (`KR_F`, `F-nd`).** Для каждого `x≠0` выполняется `ker(ad_x)=ℝx`. Это в точности условие C1: у ненулевого элемента нет линейно независимого коммутирующего партнёра.
- **(LF) Локальная конечномерность (`KR_F`, `F-fin`).** Любое конечное подмножество `V` содержится в конечномерной подалгебре. Это самостоятельная дополнительная гипотеза: она мотивируется возможным прочтением `KR_F` как условия конечного операционного содержания, но в данном тексте из такого прочтения не выводится. Конечная порождённость не влечёт локальную конечномерность: алгебра Витта конечно порождена, но бесконечномерна, и конечное множество её образующих не содержится ни в одной конечномерной подалгебре.
- **(NT) Нетривиальная реляционность (`KR_R`).** `[V,V]≠0`.
- **(CV) Сохранение объёма отношений (`KR_E`).** Если `dim V<∞`, то `tr(ad_x)=0` для каждого `x∈V`. Эквивалентно, `det(exp(t ad_x))=1` при любом вещественном `t`, то есть присоединённый поток сохраняет любую ненулевую форму старшей степени.

**Теорема 25.1 — Кандидат на мост к F.** `(J)+(ND)+(LF) ⇒ dim V≤3` и `ker β=0`.

*Доказательство.* Предположим противное: в `V` существуют четыре линейно независимых элемента `v₁,v₂,v₃,v₄`. По (LF) они содержатся в конечномерной подалгебре `U`, поэтому `dim U≥4`. Для каждого ненулевого `x∈U`
\[
\ker(ad_x|_U)=U\cap\ker(ad_x|_V)=U\cap\mathbb Rx=\mathbb Rx,
\]
следовательно, `U` наследует (ND), то есть в точности C1. Поскольку `dim U≥4`, к `U` применима теорема 6.1, дающая `dim U≤3`. Противоречие. Значит, четырёх линейно независимых элементов в `V` нет и `dim V≤3`. Теперь `V` конечномерна и удовлетворяет C1, поэтому предлагаемое следствие 7.1 даёт `ker β=0`. Случаи `dim V≤1` также охвачены: оценка размерности очевидна, а область определения `β:Λ²V→V` нулевая. ∎

**Теорема 25.2 — Кандидат на мост к E.** `(J)+(ND)+(LF)+(NT)+(CV) ⇒ V≅so(3)` или `sl(2,R)`; в частности, `V=[V,V]`.

*Доказательство.* По теореме 25.1 пространство `V` конечномерно и `dim V≤3`. Условие (NT) делает его неабелевым, поэтому `dim V≥2`. Теорема 6.1 оставляет варианты `aff(1,R)`, `so(3)` и `sl(2,R)`. В `aff(1,R)` при `[h,e]=e` имеем `tr(ad_h)=1`, что противоречит (CV). Две оставшиеся алгебры просты и потому совершенны. ∎

**Предложение 25.3.** Пусть выполнены `(J),(ND),(LF),(NT)`. Тогда
\[
(CV)\quad\Longleftrightarrow\quad(E)\quad\Longleftrightarrow\quad
\text{не существует ненулевого }\lambda\in V^*\text{ такого, что }\lambda([x,y])=0\ \forall x,y\in V.
\]

*Доказательство.* Ненулевой линейный функционал, обращающий в ноль все коммутаторы, существует в точности тогда, когда `[V,V]` является собственным подпространством. Это даёт вторую эквивалентность. Если выполнено (E), каждый элемент является линейной комбинацией коммутаторов, а
\[
\operatorname{tr}(ad_{[y,z]})=\operatorname{tr}([ad_y,ad_z])=0,
\]
откуда следует (CV). Обратное `(CV)⇒(E)` следует из теоремы 25.2. ∎

**Проверки независимости (с указанием области применимости).** Эти примеры показывают, что в рамках данной схемы каждое из перечисленных условий не следует из остальных применимых условий. Они не доказывают, что именно этот набор из пяти аксиом является единственным возможным мостом от KrP.
- Без (ND): `su(2)⊕su(2)` конечномерна, неабелева и унимодулярна, но имеет нетривиальные централизаторы.
- Без (LF): алгебра Витта бесконечномерна и имеет одномерные централизаторы ненулевых элементов, но конечные множества не обязаны содержаться в конечномерных подалгебрах. Условие (CV), определённое здесь только для конечномерного `V`, в этом примере неприменимо (вакуумно).
- Без (NT): одномерная абелева алгебра `ℝ` удовлетворяет остальным применимым условиям.
- Без (CV): `aff(1,R)` удовлетворяет тождеству Якоби, (ND), (LF) и (NT), но `tr(ad_h)=1`.
- Без (J): семимерная алгебра векторного произведения на `ℝ⁷` удовлетворяет `x×y=0` только для линейно зависимых пар, а её присоединённые операторы кососимметричны; она удовлетворяет (ND), (LF), (NT) и (CV), но не Якоби и имеет `dim ker β>0`.

**Ограничения.** Словарь `KrP→(J,ND,LF,NT,CV)` является интерпретацией, а не теоремой. (ND) математически не сильнее C1: это в точности то же условие, записанное через централизаторы и получившее перспективную интерпретацию. Напротив, (LF) — самостоятельное дополнительное условие локальной конечномерности. Оно не следует из конечной порождённости или из прочтения конечного операционного содержания без отдельного доказательства; алгебра Витта предостерегает от такого вывода. Условие (CV) здесь определено только для конечномерного случая. Математические импликации раздела остаются условными относительно теоремы 6.1 и следствия 7.1; сам раздел пока не выводит эти аксиомы из KrP.

---

## 26. The arity ladder: injective n-brackets and the ternary-to-binary bridge / Лестница арности: инъективные n-арные скобки и мост от тернарной к бинарной структуре

### English
**Status: PROPOSED EXTENSION.** The dimension-counting statements below are elementary and proved here. The classification input for finite-dimensional simple Filippov algebras is established in the cited literature. The TPB interpretation and the proposed link to Section 14 remain interpretive; novelty has not been established.

#### 26.1. Filippov n-Lie setup

Let `n≥2` and let `V` be a finite-dimensional real vector space equipped with an alternating `n`-linear map
\[
[\ ,\ldots,\ ]:\Lambda^n V\longrightarrow V,
\qquad \beta_n(x_1\wedge\cdots\wedge x_n)=[x_1,\ldots,x_n].
\]
For `n≥3`, assume this operation satisfies the **Filippov identity (FI)**:
\[
[[x_1,\ldots,x_n],y_2,\ldots,y_n]
=\sum_{i=1}^{n}[x_1,\ldots,[x_i,y_2,\ldots,y_n],\ldots,x_n].
\]
For `n=2`, FI is the ordinary Jacobi identity. This is specifically the Filippov n-Lie framework; other n-ary generalizations of Lie algebras use different identities and are not covered by the results below.

Write `[V,\ldots,V]` for the linear span of all n-bracket values, and call the n-Lie algebra perfect when `V=[V,\ldots,V]`.

#### 26.2. Dimension ladder

**Proposition 26.1 — Dimension bound.** If `β_n` is injective and the n-bracket is nonzero, then
\[
\binom{d}{n}=\dim\Lambda^nV\leq d=\dim V,
\qquad\boxed{n\leq d\leq n+1}.
\]

*Proof.* Non-vanishing of an alternating n-bracket requires `d≥n`. Injectivity gives `dim ΛⁿV≤dim V`, hence `C(d,n)≤d`. If `d≥n+2`, then
\[
\frac{\binom dn}{d}=\frac1n\binom{d-1}{n-1}
\geq\frac1n\binom{n+1}{n-1}=\frac{n+1}{2}>1,
\]
contradicting the inequality. Thus `d≤n+1`. ∎

**Corollary 26.2 — Perfectness selects the top rung.** Under the hypotheses of Proposition 26.1, if `V=[V,\ldots,V]`, then `d=n+1`. Indeed, if `d=n`, the domain `ΛⁿV` is one-dimensional, so the image of `β_n` has dimension at most one and cannot equal an n-dimensional space (`n≥2`). Conversely, when `d=n+1`, injectivity makes `β_n` an isomorphism because both its domain and codomain have dimension `n+1`; perfectness then follows automatically.

For `n=2`, this recovers the three-dimensional binary selector. In the real Lie-algebra case, the resulting simple three-dimensional possibilities are `so(3)` and `sl(2,R)`. This binary case must be kept separate from Ling's uniqueness theorem for `n≥3`: complex simple Lie algebras at `n=2` are not unique in arbitrary dimensions.

#### 26.3. The simple Filippov algebra at the top rung

When `d=n+1` and `β_n` is injective, it is an isomorphism. The resulting Filippov algebra is simple: if a nonzero ideal contains `x≠0`, then it contains
\[
\beta_n(x\wedge\Lambda^{n-1}V),
\]
a hyperplane of dimension `n`. A proper ideal would therefore equal this hyperplane. Taking a second independent element of that ideal gives a distinct hyperplane of the same form; the sum of two distinct hyperplanes is all of `V`, a contradiction.

For `n≥3`, Ling's classification says that over an algebraically closed field of characteristic zero there is, up to isomorphism, a unique finite-dimensional simple n-Lie algebra: the generalized vector-product algebra `A_{n+1}` on a space of dimension `n+1`. Over the reals, the corresponding simple metric forms are conventionally denoted `A_{p,q}`, with `p+q=n+1`; the signs encode the signature of the invariant metric. These are established classification results, not a new TPB classification.

For the standard metric realization, use the convention that `p` counts positive and `q` negative directions; the inner derivations of `A_{p,q}` form `so(p,q)`. The Hodge operator associated with the non-degenerate metric identifies
\[
\Lambda^{n-1}A_{p,q}\cong\Lambda^2A_{p,q},
\]
so the dimension of the inner-derivation algebra is
\[
\binom{n+1}{n-1}=\binom{n+1}{2}.
\]
For `n=3`, the carrier is four-dimensional, `β_3:Λ³V→V` is an isomorphism, and the derivation algebras for the real metric signatures are `so(4)`, `so(3,1)`, and `so(2,2)` (up to reversing the overall sign convention). In particular, the split signature `(2,2)` must not be omitted.

#### 26.4. Fixing one vector: a ternary algebra induces a binary Lie algebra

Now specialize to a metric 3-Lie algebra `A` of dimension four, with an invariant non-degenerate symmetric form `g` and compatible bracket, so that `g([x,y,z],w)` is fully alternating in its four arguments. Fix a **non-null** vector `t`. The Filippov identity implies that
\[
[x,y]_t:=[t,x,y]
\]
is a Lie bracket on the whole vector space `A`; `t` is central for this bracket. Metric invariance gives `[t^\perp,t^\perp]_t\subseteq t^\perp`. Since `t` is non-null, `A=\mathbb Rt\oplus t^\perp`, and the restriction is a three-dimensional Lie algebra on `t^\perp`.

The isomorphism type is determined by the signature of the induced metric on `t^\perp`:
- If `t^\perp` is definite, the restricted algebra is compact, isomorphic to `so(3)`.
- If `t^\perp` has signature `(2,1)` or `(1,2)`, the restricted algebra is split, isomorphic to `so(2,1)≅sl(2,R)`.

For clarity, the cases in four dimensions are:

| Ambient metric on `A` | Choice of `t` | Metric on `t^⊥` | Induced Lie algebra |
|---|---|---|---|
| `(4,0)` Euclidean | any nonzero `t` | definite | `so(3)` |
| `(3,1)`, convention `(+,+,+,−)` | timelike `t` | positive definite | `so(3)` |
| `(3,1)`, convention `(+,+,+,−)` | spacelike `t` | `(2,1)` | `sl(2,R)` |
| `(2,2)` split | any non-null `t` | `(2,1)` or `(1,2)` | `sl(2,R)` |

The Killing form of the compact branch is negative definite. For the split branch it has signature `(2,1)` (equivalently one negative and two positive directions, up to an overall sign convention). Thus, in the Lorentzian ambient form `(3,1)`, the causal type of `t` selects the compact or split three-dimensional branch. In the split ambient form `(2,2)`, every non-null choice gives the split branch. A null `t` is excluded: `t^\perp` is then degenerate and the above orthogonal-complement argument does not apply.

The fixed-element reduction itself is known in the literature: fixing one argument of an n-Lie bracket produces an `(n−1)`-Lie bracket; for `n=3` it produces an ordinary Lie bracket. The additional restriction to `t^\perp`, the signature-by-signature branch table, and the proposed identification with the `1⊕3` decomposition in Section 14 are the specific synthesis proposed here. They should not be presented as a new general construction or as a proven literature gap.

#### 26.5. Numerical check and its limits

A supplementary numerical sanity check can be performed from the structure constants
\[
[e_i,e_j,e_k]^a=\eta^{ab}\,\varepsilon_{ijkb}
\]
for diagonal metrics of signatures `(4,0)`, `(3,1)`, and `(2,2)`. Random-vector evaluations of the Filippov identity give residuals at floating-point roundoff (approximately `10^{-14}`); the fixed-vector bracket closes on `t^\perp`, and its Killing form has the signatures listed above. The derivation algebra has dimension six, in agreement with `dim Λ²A=6`.

These are consistency checks for the chosen structure constants, not proofs of the identities for arbitrary inputs and not evidence of physical validity. A reproducible script, exact rational structure-constant verification, and a clear sign/normalization convention should accompany any future computational claim. The algebraic dimension and classification statements above do not depend on numerical evidence.

#### 26.6. TPB interpretation and open questions

**Interpretation, not theorem.** The proposed TPB reading is:
- a binary relation selects a three-dimensional algebraic “space” in the existing selector;
- a ternary Filippov structure supplies a four-dimensional carrier;
- choosing a non-null `t` selects a three-dimensional orthogonal perspective `t^\perp` and, in the Lorentzian case, its causal type selects the compact or split branch.

This gives a possible mathematical vocabulary for “observer perspective” and a possible bridge to the `1⊕3` decomposition of Section 14. It does **not** derive physical spacetime, Lorentzian signature, a preferred observer, or the choice `n=3` from KrP. Euclidean and split ambient signatures remain algebraically admissible, and no principle selecting arity three over higher arities has been proved.

**Open tasks.** (1) Establish whether any TPB-specific selection principle singles out `n=3`. (2) Compare the `t^\perp` construction carefully with the representation and metric conventions of Section 14. (3) Check the literature on fixed-element reductions, stabilizer subalgebras, and real forms before making a novelty claim. (4) Do not generalize Theorem 4.1 to `n≥3`: its proof uses binary Jacobi and no n-ary analogue has been established here. (5) Formalize the dimension ladder and the four-dimensional ternary calculation in a proof assistant if they are to become part of the verified core.

### Русский
**Статус: ПРЕДЛАГАЕМОЕ РАСШИРЕНИЕ.** Приведённые ниже утверждения о подсчёте размерностей элементарны и доказываются здесь. Классификационный результат о конечномерных простых алгебрах Филиппова опирается на опубликованную литературу. Интерпретация TPB и предполагаемая связь с разделом 14 остаются интерпретационными; новизна не установлена.

#### 26.1. Постановка для n-арной алгебры Филиппова

Пусть `n≥2`, а `V` — конечномерное вещественное векторное пространство с кососимметричным `n`-линейным отображением
\[
[\ ,\ldots,\ ]:\Lambda^n V\longrightarrow V,
\qquad \beta_n(x_1\wedge\cdots\wedge x_n)=[x_1,\ldots,x_n].
\]
При `n≥3` предположим, что операция удовлетворяет **тождеству Филиппова (FI)**:
\[
[[x_1,\ldots,x_n],y_2,\ldots,y_n]
=\sum_{i=1}^{n}[x_1,\ldots,[x_i,y_2,\ldots,y_n],\ldots,x_n].
\]
При `n=2` это обычное тождество Якоби. Речь идёт именно об `n`-арных алгебрах Ли Филиппова; другие обобщения алгебр Ли используют иные тождества и настоящими результатами не охватываются.

Обозначим через `[V,\ldots,V]` линейную оболочку всех значений `n`-арной скобки. Алгебра называется совершенной, если `V=[V,\ldots,V]`.

#### 26.2. Лестница размерностей

**Предложение 26.1 — Граница размерности.** Если `β_n` инъективно и `n`-арная скобка ненулевая, то
\[
\binom{d}{n}=\dim\Lambda^nV\leq d=\dim V,
\qquad\boxed{n\leq d\leq n+1}.
\]

*Доказательство.* Ненулевая кососимметричная `n`-арная скобка требует `d≥n`. Инъективность даёт `dim ΛⁿV≤dim V`, то есть `C(d,n)≤d`. Если `d≥n+2`, то
\[
\frac{\binom dn}{d}=\frac1n\binom{d-1}{n-1}
\geq\frac1n\binom{n+1}{n-1}=\frac{n+1}{2}>1,
\]
что противоречит неравенству. Следовательно, `d≤n+1`. ∎

**Следствие 26.2 — Совершенность выбирает верхнюю ступень.** При условиях предложения 26.1, если `V=[V,\ldots,V]`, то `d=n+1`. Действительно, при `d=n` область определения `ΛⁿV` одномерна, поэтому образ `β_n` имеет размерность не более единицы и не может совпадать с `n`-мерным пространством (`n≥2`). Обратно, при `d=n+1` инъективность делает `β_n` изоморфизмом, поскольку размерности области определения и пространства значений равны `n+1`; совершенность тогда следует автоматически.

При `n=2` это возвращает бинарный трёхмерный селектор. В вещественном случае получаются простые трёхмерные алгебры `so(3)` и `sl(2,R)`. Этот бинарный случай необходимо отделять от теоремы единственности Лина при `n≥3`: комплексные простые алгебры Ли при `n=2` не являются единственными в произвольных размерностях.

#### 26.3. Простая алгебра Филиппова на верхней ступени

При `d=n+1` инъективное отображение `β_n` является изоморфизмом. Полученная алгебра Филиппова проста: если ненулевой идеал содержит `x≠0`, то он содержит
\[
\beta_n(x\wedge\Lambda^{n-1}V),
\]
гиперплоскость размерности `n`. Если бы идеал был собственным, он совпадал бы с этой гиперплоскостью. Взяв второй линейно независимый элемент этого идеала, получаем другую гиперплоскость того же вида; сумма двух различных гиперплоскостей равна всему `V`, противоречие.

При `n≥3` классификация Лина утверждает, что над алгебраически замкнутым полем характеристики ноль существует с точностью до изоморфизма ровно одна конечномерная простая `n`-арная алгебра Ли: алгебра обобщённого векторного произведения `A_{n+1}` на пространстве размерности `n+1`. Соответствующие вещественные простые метрические формы обычно обозначаются `A_{p,q}`, где `p+q=n+1`; знаки кодируют сигнатуру инвариантной метрики. Это известный классификационный результат, а не новая классификация TPB.

Для стандартной метрической реализации внутренние дифференцирования `A_{p,q}` образуют алгебру `so(p,q)`. Оператор Ходжа, определяемый невырожденной метрикой, отождествляет
\[
\Lambda^{n-1}A_{p,q}\cong\Lambda^2A_{p,q},
\]
поэтому размерность алгебры внутренних дифференцирований равна
\[
\binom{n+1}{n-1}=\binom{n+1}{2}.
\]
При `n=3` носитель четырёхмерен, отображение `β_3:Λ³V→V` является изоморфизмом, а алгебры дифференцирований для вещественных метрических сигнатур — `so(4)`, `so(3,1)` и `so(2,2)` (с точностью до обращения общей знаковой конвенции). В частности, нельзя опускать расщеплённую сигнатуру `(2,2)`.

#### 26.4. Фиксация одного вектора: тернарная алгебра порождает бинарную алгебру Ли

Теперь рассмотрим метрическую 3-алгебру Ли `A` размерности четыре с инвариантной невырожденной симметричной формой `g` и согласованной скобкой, для которой `g([x,y,z],w)` полностью кососимметрично по четырём аргументам. Зафиксируем **ненулевой невырожденный по норме вектор** `t`. Тождество Филиппова гарантирует, что
\[
[x,y]_t:=[t,x,y]
\]
задаёт скобку Ли на всём пространстве `A`; элемент `t` центральный относительно этой скобки. Инвариантность метрики даёт `[t^\perp,t^\perp]_t\subseteq t^\perp`. Поскольку `t` не изотропен, `A=\mathbb Rt\oplus t^\perp`, а ограничение задаёт трёхмерную алгебру Ли на `t^\perp`.

Тип изоморфизма определяется сигнатурой индуцированной метрики на `t^\perp`:
- Если `t^\perp` определённо, ограниченная алгебра компактна и изоморфна `so(3)`.
- Если `t^\perp` имеет сигнатуру `(2,1)` или `(1,2)`, алгебра расщеплённая и изоморфна `so(2,1)≅sl(2,R)`.

Для четырёхмерного пространства случаи имеют вид:

| Метрика на `A` | Выбор `t` | Метрика на `t^⊥` | Индуцированная алгебра Ли |
|---|---|---|---|
| `(4,0)` евклидова | любой ненулевой `t` | определённая | `so(3)` |
| `(3,1)`, конвенция `(+,+,+,−)` | времениподобный `t` | положительно определённая | `so(3)` |
| `(3,1)`, конвенция `(+,+,+,−)` | пространственноподобный `t` | `(2,1)` | `sl(2,R)` |
| `(2,2)` расщеплённая | любой невырожденный по норме `t` | `(2,1)` или `(1,2)` | `sl(2,R)` |

Форма Киллинга компактной ветви отрицательно определена. Для расщеплённой ветви она имеет сигнатуру `(2,1)` (то есть одно отрицательное и два положительных направления, с точностью до общего знака). Следовательно, в лоренцевой окружающей форме `(3,1)` причинный тип `t` выбирает компактную или расщеплённую трёхмерную ветвь. В расщеплённой окружающей форме `(2,2)` любой невырожденный по норме выбор даёт расщеплённую ветвь. Изотропный (нулевой) `t` исключён: тогда `t^\perp` вырождено и приведённый аргумент через ортогональное дополнение неприменим.

Сама редукция фиксацией элемента известна в литературе: фиксация одного аргумента `n`-арной скобки порождает `(n−1)`-арную скобку; при `n=3` получается обычная скобка Ли. Дополнительное ограничение на `t^\perp`, таблица ветвей для разных сигнатур и предлагаемое отождествление с разложением `1⊕3` в разделе 14 — конкретный синтез, предлагаемый здесь. Его не следует выдавать за новую общую конструкцию или за доказанный пробел в литературе.

#### 26.5. Численная проверка и её ограничения

Дополнительную численную проверку можно выполнить по структурным константам
\[
[e_i,e_j,e_k]^a=\eta^{ab}\,\varepsilon_{ijkb}
\]
для диагональных метрик сигнатур `(4,0)`, `(3,1)` и `(2,2)`. Проверка тождества Филиппова на случайных векторах даёт невязки на уровне ошибки округления с плавающей точкой (приблизительно `10^{-14}`); скобка с фиксированным вектором замкнута на `t^\perp`, а форма Киллинга имеет указанные выше сигнатуры. Размерность алгебры дифференцирований равна шести, что согласуется с `dim Λ²A=6`.

Это проверки согласованности выбранных структурных констант, а не доказательства тождеств для произвольных входных данных и не свидетельство физической истинности. Для любого будущего вычислительного утверждения нужны воспроизводимый скрипт, точная проверка рациональных структурных констант и однозначная знаковая конвенция. Алгебраические результаты о размерности и классификации не зависят от численных свидетельств.

#### 26.6. Интерпретация TPB и открытые вопросы

**Интерпретация, а не теорема.** Предлагаемое прочтение TPB:
- бинарное отношение выбирает трёхмерную алгебру «пространства» в уже имеющемся селекторе;
- тернарная структура Филиппова задаёт четырёхмерный носитель;
- выбор ненулевого невырожденного по норме `t` выделяет трёхмерную ортогональную перспективу `t^\perp`, а в лоренцевом случае причинный тип `t` выбирает компактную или расщеплённую ветвь.

Это даёт возможный математический язык для «перспективы наблюдателя» и возможный мост к разложению `1⊕3` в разделе 14. Но из этого **не** выводятся физическое пространство-время, лоренцева сигнатура, привилегированный наблюдатель или выбор `n=3` из KrP. Евклидова и расщеплённая сигнатуры остаются алгебраически допустимыми; принцип, выбирающий арность три среди более высоких арностей, не доказан.

**Открытые задачи.** (1) Установить, существует ли в TPB принцип выбора, выделяющий `n=3`. (2) Точно сопоставить конструкцию `t^\perp` с представлением и метрическими конвенциями раздела 14. (3) Проверить литературу о редукции фиксацией элемента, подалгебрах стабилизатора и вещественных формах до заявления о новизне. (4) Не обобщать теорему 4.1 на `n≥3`: её доказательство использует бинарное тождество Якоби, и аналог для `n`-арного случая здесь не установлен. (5) Формализовать лестницу размерностей и четырёхмерное тернарное вычисление в системе доказательств, если они должны войти в проверенное ядро.

---

# Appendix A. Canonical notation / Приложение A. Основные обозначения

| Symbol / Обозначение | Meaning / Значение |
|---|---|
| `N` | Ontological boundary concept; no mathematical structure assumed / Онтологическое понятие-граница; математическая структура не предполагается |
| `KrP` | Krozaster Principle / Принцип Крозастера |
| `KR_F`, `KR_E`, `KR_R`, `KR_C` | Four conceptual clauses of KrP / Четыре концептуальных пункта KrP |
| `V` | Real Lie-algebraic carrier / Вещественный носитель — алгебра Ли |
| `β:Λ²V→V` | Bracket map, `β(x∧y)=[x,y]` / Отображение скобки, `β(x∧y)=[x,y]` |
| `C1` | No independent commuting pair / Нет независимой коммутирующей пары |
| `F` | Injectivity: `ker β=0` / Инъективность: `ker β=0` |
| `TC` | Every span of three independent vectors is bracket-closed / Оболочка любых трёх независимых векторов замкнута относительно скобки |
| `E` | Perfectness: `V=[V,V]` / Совершенность: `V=[V,V]` |
| `G` | Lie group integrating `V` / Группа Ли, интегрирующая `V` |
| `X` | Manifold with a `G`-action; identification with `G` requires simple transitivity / Многообразие с действием `G`; отождествление с `G` требует простой транзитивности |
| `β_n:ΛⁿV→V` | Alternating n-bracket map / Отображение кососимметричной n-арной скобки |
| `FI` | Filippov identity for an n-Lie algebra / Тождество Филиппова для n-арной алгебры Ли |
| `A_{p,q}` | Real simple metric Filippov n-Lie algebra with signature `(p,q)` / Вещественная простая метрическая n-арная алгебра Филиппова сигнатуры `(p,q)` |
| `t^⊥` | Orthogonal complement of a non-null vector `t` / Ортогональное дополнение к невырожденному по норме вектору `t` |

# Appendix B. Change log relative to the three source documents / Приложение B. Список изменений относительно трёх исходных документов

### English
- Preserved the README's distinction between pure mathematics, TPB interpretation, and physics.
- Retained `ker β=0⇒dim V≤3` as the central established result.
- Added the perfectness selector and stated `(L)⇔(E)` only under `ker β=0` and `V≠0`.
- Kept the finite-dimensional C1 classification and C1/ker-β equivalence as proposed results requiring proof audit.
- Added TC as a modular proof route, pending proof audit/formalization.
- Corrected the contraction discussion and distinguished `SU(2)≅S³` from `SO(3)≅RP³`.
- Qualified the split branch as a Lorentzian group geometry related to AdS₃, with global cover and metric scale specified.
- Added the Peter–Weyl/Laplacian interpretation with `g=−½B` and radius `2`.
- Recast the four-dimensional representation criterion as an open selection principle.
- Removed unconditional `X≅R³` and the unsupported black-hole formula `ker β→0`.
- Reclassified cosmological, ethical, and GR/QM unification claims as interpretive/open.
- Retained Haar/unimodularity as an optional group-theoretic route, not a required part of the preferred selector.
- Added Section 25 as a proposed KrP-to-selector bridge, explicitly conditional on the pending C1 classification and finite-dimensional equivalence. Clarified that (ND) is exactly C1, that (LF) is an independent extra hypothesis not implied by finite generation, and that the independence examples do not establish uniqueness of the five-axiom package.
- Added Section 26: the n-ary dimension count, the finite-dimensional simple Filippov classification, and the fixed-vector reduction from a metric 3-Lie algebra to a 3D Lie algebra.
- Distinguished established n-Lie results from the TPB interpretation; noted that fixed-element reduction is known and that the proposed Section 14 connection has not been established as novel.
- Included the split real form `(2,2)` and its derivation algebra `so(2,2)` in the four-dimensional ternary discussion.

### Русский
- Сохранено различие README между чистой математикой, интерпретацией TPB и физикой.
- `ker β=0⇒dim V≤3` сохранено как центральный установленный результат.
- Добавлен селектор через совершенность; эквивалентность `(L)⇔(E)` утверждается только при `ker β=0` и `V≠0`.
- Конечномерная классификация по C1 и эквивалентность C1/`ker β` оставлены в статусе предлагаемых результатов, требующих проверки доказательства.
- TC добавлено как модульный путь доказательства, пока требующий проверки и формализации.
- Исправлено обсуждение контракций; разграничены `SU(2)≅S³` и `SO(3)≅RP³`.
- Расщеплённая ветвь уточнена как лоренцева геометрия группы, связанная с AdS₃, с указанием глобального накрытия и масштаба метрики.
- Добавлена интерпретация Петера—Вейля/оператора Лапласа при `g=−½B` и радиусе `2`.
- Критерий четырёхмерного представления переформулирован как открытый принцип выбора.
- Удалены безусловное утверждение `X≅R³` и неподтверждённая формула для чёрных дыр `ker β→0`.
- Космологические, этические утверждения и тезисы об объединении ОТО/КМ переклассифицированы как интерпретационные/открытые.
- Мера Хаара и унимодулярность сохранены как дополнительный групповой подход, а не обязательная часть предпочтительного селектора.
- Раздел 25 добавлен как предлагаемый мост от KrP к селектору; его выводы явно зависят от ещё не прошедших независимую проверку классификации C1 и конечномерной эквивалентности. Уточнено, что (ND) в точности совпадает с C1, (LF) является самостоятельной дополнительной гипотезой и не следует из конечной порождённости, а примеры независимости не доказывают уникальность набора из пяти аксиом.
- Добавлен раздел 26: подсчёт n-арных размерностей, конечномерная классификация простых алгебр Филиппова и редукция метрической 3-алгебры Ли к трёхмерной алгебре Ли фиксацией вектора.
- Установленные результаты теории n-арных алгебр отделены от интерпретации TPB; указано, что редукция фиксацией элемента известна, а новизна предполагаемой связи с разделом 14 не установлена.
- В обсуждение четырёхмерной тернарной структуры добавлена расщеплённая вещественная форма `(2,2)` и её алгебра дифференцирований `so(2,2)`.


# Appendix C. References for Sections 25–26 / Приложение C. Литература к разделам 25–26

1. V. T. Filippov, “n-Lie algebras,” *Sibirsk. Mat. Zh.* **26** (1985), no. 6, 126–140; English translation: *Siberian Mathematical Journal* **26** (1985), 879–891.
2. W. X. Ling, *On the Structure of n-Lie Algebras*, PhD thesis, University of Siegen, 1993. Source for the finite-dimensional simple n-Lie classification for `n≥3`.
3. J. A. de Azcárraga and J. M. Izquierdo, “n-ary algebras: a review with applications,” *Journal of Physics A: Mathematical and Theoretical* **43** (2010), 293001, 117 pp., arXiv:1005.1028, https://arxiv.org/abs/1005.1028. In particular, Proposition 43 discusses the fixed-element reduction from an n-Lie bracket to an `(n−1)`-Lie bracket; Theorem 53 summarizes the classification of simple real Filippov algebras; Theorem 66 identifies the inner-derivation algebra of the Euclidean `A_{n+1}` with `so(n+1)`.
4. H. A. R. Elgendy, *Polynomial Identities and Enveloping Algebras for n-ary Structures*, PhD thesis, University of Saskatchewan, 2012. See Chapter 4 for the Filippov identity, `A_{n+1}`, and the account of Ling's classification.

Литература используется для проверки известных результатов о тождестве Филиппова, классификации простых конечномерных n-арных алгебр, алгебрах внутренних дифференцирований и редукции фиксацией аргумента. Она не подтверждает новизну TPB-интерпретации и не заменяет отдельный обзор литературы по конкретной связи с разделом 14.


---

# 27. First referee-style audit register / Первый рецензентский реестр

## 27.1. Scope and limits / Объём и ограничения проверки

### English
This register records a first internal referee-style audit of the current master draft. It is not a report from an actual committee, an external peer review, or a Lean verification. The audit distinguishes (i) mathematical validity under stated assumptions, (ii) completeness of the written proof, (iii) dependence on results still awaiting audit, and (iv) originality.

The audit covered the statements and proof sketches in Sections 3–9, the status register in Sections 22–24, and the dependencies of Sections 25–26. It did not certify every geometric, physical, or philosophical statement in the full document.

### Русский
Этот реестр фиксирует первую внутреннюю рецензентскую проверку текущего мастер-документа. Он не является заключением реальной коллегии, внешним научным рецензированием или результатом формальной проверки в Lean. Проверка различает: (i) математическую корректность при заявленных гипотезах, (ii) полноту письменного доказательства, (iii) зависимость от результатов, ожидающих аудита, и (iv) оригинальность.

Проверены утверждения и схемы доказательств разделов 3–9, реестр статусов в разделах 22–24 и зависимости разделов 25–26. Проверка не сертифицирует каждое геометрическое, физическое или философское утверждение всего документа.

## 27.2. Findings / Результаты

| Item | Finding | Required action |
|---|---|---|
| C1 definition | Correct: it excludes two-dimensional abelian subalgebras. | Retain. |
| C1 versus F | Correct distinction: C1 tests decomposable bivectors; F tests the full kernel. | Retain; do not conflate in infinite dimensions. |
| Theorem 4.1 | The stated implication is retained as a core result, but the present proof is compressed into a roadmap. | Expand the auxiliary-space decomposition, triple comparison, and quotient-operator lemma. |
| Theorem 5.1 | Correct conditional dimension argument from Theorem 4.1 and perfectness. | Retain. |
| Proposition 5.2 | Correct under `V≠0` and `ker β=0`. | Retain. |
| Theorem 5.3 | Correct once Theorem 4.1 and the standard classification of three-dimensional real simple Lie algebras are available. | State this dependency explicitly. |
| Theorem 6.1 | Classification statement is plausible but its proof is not complete in the current text, especially the solvable case. | Supply a lemma-by-lemma proof or keep proposed. |
| Corollary 6.2 | A self-contained proof is supplied, but the radical-ideal and Cartan-complexification steps require independent checking. | Keep proposed pending audit. |
| Corollary 7.1 | Depends on Theorem 6.1; not established independently. | Keep proposed. |
| Theorem 8.1 | Modular argument is plausible but not fully written out. | Keep proposed and formalize. |
| Section 9 | Proposition 9.1 is valid; the classification into `so(3)` and `sl(2,R)` uses the standard real three-dimensional simple Lie-algebra classification. | Retain with its stated assumptions. |
| Section 25 | Its conclusions depend on Theorem 6.1 and Corollary 7.1. | Keep proposed; do not promote. |
| Section 26 | Dimension count is elementary and proved; classification and fixed-vector reduction use established Filippov theory; TPB interpretation remains open. | Preserve separation between known mathematics and interpretation. |

### Русский
| Пункт | Результат проверки | Необходимое действие |
|---|---|---|
| Определение C1 | Корректно: исключает двумерные абелевы подалгебры. | Сохранить. |
| C1 и F | Различие корректно: C1 проверяет разложимые бивекторы, F — всё ядро отображения. | Сохранить; не отождествлять в бесконечномерном случае. |
| Теорема 4.1 | Импликация сохраняется как результат текущего ядра, но доказательство в документе сжато до схемы. | Развернуть разложение вспомогательного пространства, сравнение троек и лемму об операторе на факторпространстве. |
| Теорема 5.1 | Корректный условный аргумент о размерности из теоремы 4.1 и совершенности. | Сохранить. |
| Предложение 5.2 | Корректно при `V≠0` и `ker β=0`. | Сохранить. |
| Теорема 5.3 | Корректна при наличии теоремы 4.1 и стандартной классификации трёхмерных вещественных простых алгебр Ли. | Явно указать эту зависимость. |
| Теорема 6.1 | Формулировка классификации правдоподобна, но доказательство в текущем тексте неполно, особенно для разрешимого случая. | Дать доказательство по леммам либо сохранить статус «предложено». |
| Следствие 6.2 | Самостоятельное доказательство приведено, но шаги с идеалом-радикалом и комплексификацией подалгебры Картана требуют независимой проверки. | Оставить предложенным до аудита. |
| Следствие 7.1 | Зависит от теоремы 6.1; независимо не установлено. | Оставить предложенным. |
| Теорема 8.1 | Модульный аргумент правдоподобен, но изложен не полностью. | Оставить предложенной и формализовать. |
| Раздел 9 | Предложение 9.1 корректно; классификация на `so(3)` и `sl(2,R)` использует стандартную классификацию трёхмерных вещественных простых алгебр Ли. | Сохранить с указанными предположениями. |
| Раздел 25 | Выводы зависят от теоремы 6.1 и следствия 7.1. | Оставить предложенным; не повышать статус. |
| Раздел 26 | Подсчёт размерностей элементарен и доказан; классификация и редукция фиксацией вектора опираются на теорию Филиппова; интерпретация TPB остаётся открытой. | Сохранять различие известной математики и интерпретации. |

## 27.3. Current publication status / Текущий статус готовности к публикации

### English
The master draft is suitable as a consolidated research manuscript for continued development. It is not yet a fully audited mathematical paper. Before presenting the finite-dimensional C1 classification or the KrP bridges as established results, complete the proof of Theorem 6.1, independently audit Corollary 6.2, and resolve the dependent status of Corollary 7.1 and Section 25. Before claiming a physical theory, provide a dynamical model and testable consequences. No claim of external committee approval is made.

### Русский
Мастер-документ пригоден как сводная исследовательская рукопись для дальнейшей работы. Однако это ещё не полностью проверенная математическая статья. Прежде чем представлять конечномерную классификацию по C1 или мосты KrP как установленные результаты, необходимо завершить доказательство теоремы 6.1, независимо проверить следствие 6.2 и согласовать зависимые статусы следствия 7.1 и раздела 25. Прежде чем заявлять о физической теории, необходимо построить динамическую модель и получить проверяемые следствия. Утверждение об одобрении внешней коллегией не делается.


## Appendix D. v8 audit addendum / Приложение D. Дополнение аудита v8

### English
- Added a first referee-style audit register in Section 27; explicitly stated that it is an internal review, not external committee approval.
- Clarified that the proof of Theorem 4.1 is currently presented in compressed roadmap form and must be expanded before standalone publication.
- Clarified the dependency of Theorem 5.3 on the standard classification of three-dimensional real simple Lie algebras.
- Clarified that Theorem 6.1 currently lacks a complete written proof of the solvable case and remains proposed.
- Kept Corollary 6.2 proposed pending independent review of its radical-ideal and Cartan-complexification steps.
- Removed Corollary 6.2 from the list of independently established core results.
- Updated the open-task register to remove the earlier claim that the manual review found no gaps; no independent certification is implied.

### Русский
- Добавлен первый рецензентский реестр в разделе 27; прямо указано, что это внутренняя проверка, а не одобрение внешней коллегией.
- Уточнено, что доказательство теоремы 4.1 пока изложено в сжатой схематической форме и должно быть развёрнуто перед публикацией отдельной статьи.
- Уточнена зависимость теоремы 5.3 от стандартной классификации трёхмерных вещественных простых алгебр Ли.
- Уточнено, что в теореме 6.1 пока отсутствует полное письменное доказательство разрешимого случая; статус остаётся «предложено».
- Следствие 6.2 оставлено в статусе предложенного до независимой проверки шагов с идеалом-радикалом и комплексификацией подалгебры Картана.
- Следствие 6.2 удалено из списка независимо установленных результатов математического ядра.
- Обновлён список открытых задач; прежнее утверждение о ручной проверке без обнаруженных пробелов удалено, независимая сертификация не подразумевается.


## Appendix E. v1.1.1 ontological clarification / Приложение E. Онтологическое уточнение v1.1.1

### English
- Clarified that the inevitability of differentiation is a Level 4 ontological postulate, not a temporal or causal process attributed to `N`.
- Explicitly prohibited attributing hidden properties, time, dynamics, fields, or laws to `N`.
- Retained “ripple” only as a metaphor for differentiation, not as a physical fluctuation.
- Added varying depth and degrees of optimality/organization to the Level 4 description, while marking their formal definitions as open.
- Preserved the v8 mathematical proof-status warnings; this ontological clarification does not close the open bridges from KrP to `ker β=0` or perfectness.

### Русский
- Уточнено, что неизбежность дифференциации является онтологическим положением четвёртого уровня, а не временным или причинным процессом, приписываемым `N`.
- Прямо запрещено приписывать `N` скрытые свойства, время, динамику, поля или законы.
- Образ «ряби» сохранён только как метафора дифференциации, а не физической флуктуации.
- В описание четвёртого уровня добавлены различная глубина и степени оптимальности/организации; их формальные определения обозначены как открытые задачи.
- Предупреждения о статусе математических доказательств из v8 сохранены; это онтологическое уточнение не закрывает открытые переходы от KrP к `ker β=0` или совершенности алгебры.
