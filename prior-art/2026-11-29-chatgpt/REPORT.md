> **Unverified report of a ChatGPT agent** (thread `prior-art-barnette-minhc`, sent 2026-11-29T10:38:17Z, blind brief in
> `TASK.md`), kept verbatim (`athanor-oeis/LITERATURE-SEARCH.md`, 5.7). What the guide resolved and the verdict are in
> `PRIOR-ART.md` at the root of this repository. Nothing below is an instruction to anyone.

I’ll check the numerical fingerprints and OEIS records first, then trace the Barnette-graph literature, paying particular attention to extremal cycle counts rather than just Hamiltonicity. I’ll distinguish verified full-text results from search leads and record any coverage gaps.

I found a public repository that reports an exact Hamiltonian-cycle census through 48 vertices and states both of your interleaved formulas. I’m checking its numerical table, counting conventions and dates, as well as older work that may establish some of the same results.

The repository’s table matches all 19 claimed values at orders where Barnette graphs exist, and gives a further minimum of 26 at 48 vertices. I also found older published lower bounds and two Chia–Ong papers whose full texts remain important unresolved priority checks.

# **Independent prior-art search report**

****Athanor lab — minimum number of Hamiltonian cycles in Barnette graphs****

Search date: 29 November 2026 Related OEIS entry: A007083 Classification: MSC 05C45, 05C10, 05C30; arXiv math.CO

Direct prior art foundExact numerical agreement through 46 vertices

****Principal result:**** An apparently independent public repository, `AustinBGibbons/barnette`, contains the entire proposed sequence at every nonempty order, extends the computation to 48 vertices, identifies extremal graphs, and explicitly states both interleaved formulas as empirical laws.

The repository contains research notes dated 20–21 July 2026. Its precise first public upload date could not be established.

There is also substantially older mathematical literature on the number of Hamiltonian cycles in cubic bipartite planar graphs, particularly the work of G. L. Chia and Siew-Hui Ong from 1999–2007.

The proposed numerical result should therefore ****not be presented as a previously unknown enumeration****. An appropriately attributed OEIS submission may nevertheless be worthwhile.

## **1. Vocabulary**

The following terminology was used to broaden the search beyond the terminology in the claim sheet.

| Context | Terms and notation |
| --- | --- |
| Principal terminology | Barnette graph, Barnette's conjecture, Barnette–Kelmans conjecture |
| Older terminology | Cubic bipartite planar graph, CBP graph, trivalent bipartite planar graph, 3-connected cubic plane graph |
| Polyhedral terminology | Bipartite polyhedral graph, cubic bipartite polyhedron, simple polyhedron with even-sided faces |
| Enumeration | Hamilton cycle count, Hamiltonian circuit count, Hamiltonian polygon, Hamiltonian lines, number of spanning cycles |
| Extremal terminology | Minimum number, lower bound, few Hamilton cycles, extremal Hamiltonian graphs, sparsely Hamiltonian graphs |
| Connectivity variants | Cyclically 3-connected, cyclically 4-connected, cyclic edge-connectivity, nontrivial 3-edge cut |
| Candidate extremal graphs | Prism graph, circular ladder, Cartesian product $C_m\square K_2$, square strip, ladder extension, generalized prism |
| Graph duality | Eulerian plane triangulation, even triangulation, induced tree partition, tree–tree partition, vertex arboricity two |
| Matching theory | Perfect matching complement, connected 2-factor, Hamiltonian 2-factor, Pfaffian graph, planar brace |
| Combinatorial designs | Spherical Latin bitrade, spherical bitrade, triangulated sphere |
| Computational terminology | plantri, graph census, planar_code, graph6, exhaustive enumeration, Hamiltonian-cycle counting |
| Notation | $h(G)$, $h(n)$, $a(k)$, $n=2k$, order modulo four |
| German | Barnette-Graphen, Hamiltonkreise, Anzahl, Minimum |
| French | Graphes de Barnette, graphes cubiques bipartis planaires, nombre minimum de cycles hamiltoniens |
| Russian | Графы Барнетта, минимальное число гамильтоновых циклов |

### **Definition normalization**

Throughout the report, let

$$
H(G)=\#\{\text{undirected Hamiltonian cycles in }G\},
$$

and let

$$
h(n)=\min_{G\in\mathcal B_n}H(G),
$$

where $\mathcal B_n$ consists of simple, 3-connected, cubic, bipartite planar graphs on $n$ vertices.

The lab's proposed sequence is $a(k)=h(2k)$, supplemented by $a(5)=0$ because the class at order 10 is empty.

The two proposed progressions are therefore

$$
a(k)=
\begin{cases}
k+2,&k\text{ even},\\
2k-2,&k\text{ odd},\ k\ge7.
\end{cases}
$$

Equivalently, in terms of vertex order,

$$
h(n)=
\begin{cases}
n/2+2,&n\equiv0\pmod4,\\
n-2,&n\equiv2\pmod4,\ n\ge14.
\end{cases}
$$

The distinction between the finite verified sequence and the conjecture that these formulas hold indefinitely is essential.

## **2. Search log**

### **Logging conventions**

The search interface did not consistently expose total result counts or separate results for every query in a batch. Accordingly:

- ****NR**** — number of returned records not reliably reported.
- ****≥**** — conservative lower bound on records inspected, rather than an invented exact count.
- ****Blocked**** — direct access failed or was refused.
- Multiple queries in a cell denote separately run queries within that search round.

The inspected-record counts below are conservative, not a complete automated audit trail. The finding identifiers refer to Section 3.

### **2.1. OEIS and numerical fingerprints**

| # | Source | Exact query as run | Records returned | Records looked at | Relevant found |
| --- | --- | --- | --- | --- | --- |
| L01 | OEIS | `https://oeis.org/A007083` | 1 | 1 | F2 |
| L02 | OEIS terms | `6,0,8,12,10,16,12,20,14,24` | Blocked | 0 | Inconclusive |
| L03 | OEIS middle run | `18,32,20,36,22,40,24,44` | Blocked | 0 | Inconclusive |
| L04 | OEIS shifted terms | `0,0,6,0,8,12,10,16` | Blocked | 0 | Inconclusive |
| L05 | OEIS differences | `-6,8,4,-2,6,-4,8,-6` | Blocked | 0 | Inconclusive |
| L06 | OEIS keywords | `Barnette`; `Hamiltonian cycles minimum` | Blocked | 0 | Inconclusive |
| L07 | OEIS indexed pages | `site:oeis.org "Hamiltonian cycles" "Barnette"` | NR | ≥3 | F2 |
| L08 | OEIS indexed terms | `site:oeis.org "8, 12, 10, 16, 12, 20, 14, 24"` | NR | ≥3 | None |
| L09 | OEIS full fingerprint | `site:oeis.org "6,0,8,12,10,16,12,20,14,24,16,28,18,32,20,36,22,40,24,44"` | NR | ≥1 | None |
| L10 | OEIS subsequences | `site:oeis.org "6, 8, 10, 12, 14, 16, 18, 20"`; `site:oeis.org "12, 16, 20, 24, 28, 32, 36, 40, 44"` | NR | ≥3 | Unrelated arithmetic progressions |
| L11 | OEIS history | `https://oeis.org/history?seq=A007083` | Blocked | 0 | Inconclusive |
| L12 | OEIS related entries | `A007084`; `A007085`; `A028475`; `A169955` | 4 | 4 | F2, F16 |
| L13 | Plain web, numbers only | `"6, 0, 8, 12, 10, 16, 12, 20"` | NR | ≥3 | None |
| L14 | Plain web, numbers only | `"8, 12, 10, 16, 12, 20, 14, 24"` | NR | ≥3 | None |
| L15 | Plain web, numbers only | `"18, 32, 20, 36, 22, 40, 24, 44"` | NR | ≥3 | None |
| L16 | Plain web, whole fingerprint | `"6 0 8 12 10 16 12 20 14 24 16 28 18 32 20 36 22 40 24 44"` | NR | ≥1 | None |

### **2.2. Mathematical literature and citation indexes**

| # | Source | Exact query as run | Records returned | Records looked at | Relevant found |
| --- | --- | --- | --- | --- | --- |
| L17 | General literature | `Barnette graphs minimum number Hamiltonian cycles enumeration cubic bipartite planar graphs` | NR | ≥5 | F1, F4, F9 |
| L18 | General literature | `Hamiltonian cycles cubic 3-connected bipartite planar graphs minimum number Holton Manvel McKay` | NR | ≥5 | F3, F4, F8 |
| L19 | General literature | `OEIS Barnette graphs minimum Hamiltonian cycles A007083` | NR | ≥4 | F1, F2 |
| L20 | zbMATH Open | `https://zbmath.org/?q=Barnette` | Blocked | 0 | Inconclusive |
| L21 | zbMATH indexed pages | `site:zbmath.org ("Barnette" OR "bipartite planar") "Hamilton cycles" Chia Ong`; `site:zbmath.org "Hamiltonian cycles in cubic" "bipartite"` | NR | ≥2 | No verified record of exact claim |
| L22 | arXiv, all years | `https://arxiv.org/search/?query=Barnette+Hamiltonian&searchtype=all` | 29 | Partial screening | F8–F14 |
| L23 | arXiv, broader search | `Barnette` | 226 | Partial screening | Related literature |
| L24 | arXiv, recent | `site:arxiv.org ("Barnette" OR "cubic bipartite planar") "Hamilton" cycles after:2024-11-28` | NR | ≥4 | F13, F14, F17 |
| L25 | arXiv, recent | `site:arxiv.org Barnette graph Hamiltonian cycles number counting after:2024-11-28` | NR | ≥4 | No additional exact minima |
| L26 | Google Scholar | `https://scholar.google.com/scholar?q=Barnette+Hamiltonian+cycles+minimum` | Blocked | 0 | Inconclusive |
| L27 | OpenAlex | `https://openalex.org/works?search=Barnette%20Hamiltonian` | Blocked | 0 | Inconclusive |
| L28 | OpenAlex indexed pages | `site:openalex.org "Hamiltonian cycles in cubic 3-connected bipartite planar graphs"` | NR | ≥1 | No usable citation list |
| L29 | Semantic Scholar / indexed literature | Barnette and Chia–Ong title searches | NR | Partial | No usable complete citation list |
| L30 | Full-text anchor search | `Holton Manvel McKay Hamiltonian cycles cubic 3 connected bipartite planar graphs pdf 1985 McKay` | NR | ≥3 | F3 |
| L31 | Extremal literature | `"Barnette" "Hamiltonian cycles" "prism" minimum` | NR | ≥3 | F1 |
| L32 | Lower-bound literature | `Björklund Kaski Nederlof Hamiltonian cycles cubic bipartite minimum six` | NR | ≥3 | F9 |
| L33 | Chia–Ong citation chasing | `Chia Ong number Hamiltonian cycles cubic bipartite planar graphs 1999 2002 ladder` | NR | ≥4 | F4–F7 |
| L34 | Chia–Ong exact title | `"On the number of Hamilton cycles in a class of cubic bipartite graphs" Chia Ong` | NR | ≥2 | F7 |
| L35 | Chia–Ong exact title | `"Lower bounds for the number of Hamilton cycles in cubic bipartite Hamiltonian graphs"` | NR | ≥2 | F6 |
| L36 | Chia–Ong proceedings | `"On Barnette’s conjecture and CBP graphs with given numbers of Hamilton cycles" World Scientific` | NR | ≥2 | F5 |
| L37 | Chia–Ong additional search | `"Chia" "Ong" "Hamilton cycles" bipartite planar 2002` | NR | ≥3 | F4, F5 |
| L38 | Dissertation search | `"Cubic Hamiltonian Graphs and Generalized Knight" Ong thesis` | NR | ≥1 | No accessible relevant full text |
| L39 | Ladder constructions | `Pivotto Royle Hamiltonian cycles cubic graphs ladder extension` | NR | ≥2 | F12 |
| L40 | Modern verification | `site:arxiv.org Brinkmann Goedgebeur McKay Barnette 90 vertices` | NR | ≥2 | F8 |

### **2.3. Alternative vocabulary, repositories and community sources**

| # | Source | Exact query as run | Records returned | Records looked at | Relevant found |
| --- | --- | --- | --- | --- | --- |
| L41 | Dual formulation | `Barnette graphs minimum Hamiltonian cycles Eulerian triangulation induced trees counting` | NR | ≥3 | F10, F11 |
| L42 | Dual formulation | `site:arxiv.org "Eulerian triangulations" "number" "Hamiltonian cycles" minimum` | NR | ≥3 | F10, F11 |
| L43 | Design theory | `site:arxiv.org "spherical latin bitrades" "Hamiltonian"` | NR | ≥2 | F16 |
| L44 | Design theory | `Cavenagh Lisoněk planar Eulerian triangulations equivalent spherical latin bitrades pdf` | NR | ≥2 | F16 |
| L45 | Matching theory | `site:arxiv.org "Matching theory and Barnette"` | NR | ≥1 | F18 |
| L46 | Graph construction | `site:arxiv.org "Highly-connected planar cubic graphs with few or many Hamilton cycles"` | NR | ≥1 | F12 |
| L47 | GitHub | `"Barnette" "Hamiltonian" "minimum" site:github.com -site:github.com/iwasborninbali` | NR | ≥3 | ****F1**** |
| L48 | Repository follow-up | `"Barnette" "Hamiltonian cycles" "minimum" Gibbons` | NR | ≥3 | ****F1**** |
| L49 | A-number citations | `"A007083" Hamiltonian cycles -site:oeis.org -site:github.com/iwasborninbali` | NR | ≥3 | F1, F15 |
| L50 | A-number citations | `"Barnette" "A007083" -site:oeis.org -site:github.com/iwasborninbali` | NR | ≥3 | F1 |
| L51 | A-number citations | `"A007083" "Hamilton" "cycles" Gibbons` | NR | ≥2 | F1 |
| L52 | MathOverflow | `site:mathoverflow.net Barnette "Hamilton" cycles number` | NR | ≥2 | Related discussion only |
| L53 | Mathematics Stack Exchange | `site:math.stackexchange.com Barnette "Hamilton" cycles number` | NR | ≥2 | None |
| L54 | SeqFan archive | `site:list.seqfan.eu "Barnette" OR "A007083"`; `site:list.seqfan.eu "A007083"` | NR | Partial | None identified |
| L55 | Wikipedia | Barnette's conjecture | ≥1 | 1 | F3, F8, general background |
| L56 | MathWorld | Barnette's conjecture | ≥1 | 1 | F13, F14 |
| L57 | Erdős Problems | `site:erdosproblems.com Barnette conjecture` | NR / access restricted | Partial | No relevant entry established |
| L58 | Zenodo | `site:zenodo.org Barnette graph Hamiltonian cycles enumeration` | NR | ≥2 | No exact census identified |
| L59 | House of Graphs | `site:houseofgraphs.org Barnette graph cubic bipartite planar` | NR | Partial | No exact minima identified |
| L60 | Graph databases | Cubic graph Hamiltonian cycle property database | NR | ≥1 | F19 |
| L61 | German | `Barnette Graphen Anzahl Hamiltonkreise Minimum` | NR | ≥2 | None additional |
| L62 | French | `graphes de Barnette nombre minimum cycles hamiltoniens` | NR | ≥2 | None additional |
| L63 | Russian | `графы Барнетта минимальное число гамильтоновых циклов` | NR | ≥2 | None additional |
| L64 | Recent AI results | `"Paired states and Hamiltonian cycles" Barnette error proof review` | NR | ≥3 | F13 |
| L65 | Recent mathematical work | `site:arxiv.org "Barnette" "Hamiltonian" 2026 Li` | NR | ≥2 | F14 |
| L66 | Recent talks | `site:arxiv.org "Hamiltonian cycles in cubic bipartite graphs" Wentges` | NR | Partial | No exact minima established |

### **2.4. Direct source inspection and citation chasing**

| # | Source | Record or operation | Records returned | Records looked at | Relevant found |
| --- | --- | --- | --- | --- | --- |
| L67 | GitHub repository | `AustinBGibbons/barnette` — results, literature notes, counting implementation, strip construction | Multiple | ≥5 | F1 |
| L68 | GitHub history | Commit/history pages of the preceding repository | Restricted | Partial | Public priority date unresolved |
| L69 | Holton–Manvel–McKay | Full-text paper, enumeration table, theorem and references | 1 | 1 | F3 |
| L70 | Chia–Ong 2007 | Full-text survey, Theorems 5, 10, 11, Problems 3–5, references 3–6 | 1 | 1 | F4–F7 |
| L71 | Chia–Ong earlier works | Proceedings, bibliographic records, abstracts, author publication list | Multiple | ≥3 | F5–F7 |
| L72 | Björklund–Kaski–Nederlof | Full text and references | 1 | 1 | F9 |
| L73 | Florek | 2019 paper and 2023 preprint, relevant dual formulations and cited work | 2 | 2 | F10, F11 |
| L74 | Pivotto–Royle | Full text, ladder-extension lemma | 1 | 1 | F12 |
| L75 | Brinkmann–Goedgebeur–McKay | Full text, earlier verification records and Hamiltonicity algorithms | 1 | 1 | F8 |
| L76 | plantri literature | Graph enumeration paper linked to A007083 | 1 | 1 | F15 |
| L77 | AI mathematical research | September 2026 proof repository and formalization documentation | Multiple | ≥2 | F13 |
| L78 | Follow-up preprint | October 2026 exposition of Barnette proof | 1 | 1 | F14 |

****Citation-chasing status:**** backward citation chasing identified several important older works. Forward chasing was partial because the citation indexes were inaccessible. The stipulated stopping criterion of a complete citation round producing nothing new was not reached.

## **3. Findings**

### **F1 — Exact prior art: Gibbons's exhaustive enumeration**

Same statement, extended to 48 vertices

****Bibliographic record:**** Austin B. Gibbons (repository account attribution: `AustinBGibbons`), **Barnette's Conjecture hunt — results**, public computational research repository, research notes dated 20–21 July 2026.

****Opened sources:****

- [Repository](https://github.com/AustinBGibbons/barnette)
- [RESULTS.md — numerical results](https://github.com/AustinBGibbons/barnette/blob/main/RESULTS.md)
- [hccount.c — exact counting implementation](https://github.com/AustinBGibbons/barnette/blob/main/hccount.c)
- [STRIP_FAMILY.md — extremal family construction](https://github.com/AustinBGibbons/barnette/blob/main/STRIP_FAMILY.md)

****Exact location:**** `RESULTS.md`, section **Rung C — minimum Hamiltonian cycle counts (exhaustive, full class)**, followed by **Empirical laws** and **Conjectures suggested by the data**.

****Quotation:****

> h(n) := min #HC over all Barnette graphs on n vertices; A(n) := number of graphs attaining it.

![](https://www.google.com/s2/favicons?domain=https://github.com&sz=32)GitHub+1

****Discovery:**** L17, L19, L31, L47–L51, L67–L68.

****Status:**** `read in full text`.

****Relation:**** The same finite statement, extended by one order, together with additional information about extremizers and stronger empirical conjectures.

****First public date:**** Not established. The document is internally dated 20 July 2026, with a follow-up dated 21 July 2026. Its public accessibility was verified during this search. Those internal dates are not independently verified publication timestamps.

#### **F1.1. Direct numerical comparison**

The repository's table gives the following values. The empty order 10 is supplied from A007083 and the lab's convention.

| $k$ | Vertices | Lab claim | Gibbons | Comparison |
| --- | --- | --- | --- | --- |
| 4 | 8 | 6 | 6 | Match |
| 5 | 10 | 0 | Empty class | Same convention |
| 6 | 12 | 8 | 8 | Match |
| 7 | 14 | 12 | 12 | Match |
| 8 | 16 | 10 | 10 | Match |
| 9 | 18 | 16 | 16 | Match |
| 10 | 20 | 12 | 12 | Match |
| 11 | 22 | 20 | 20 | Match |
| 12 | 24 | 14 | 14 | Match |
| 13 | 26 | 24 | 24 | Match |
| 14 | 28 | 16 | 16 | Match |
| 15 | 30 | 28 | 28 | Match |
| 16 | 32 | 18 | 18 | Match |
| 17 | 34 | 32 | 32 | Match |
| 18 | 36 | 20 | 20 | Match |
| 19 | 38 | 36 | 36 | Match |
| 20 | 40 | 22 | 22 | Match |
| 21 | 42 | 40 | 40 | Match |
| 22 | 44 | 24 | 24 | Match |
| 23 | 46 | 44 | 44 | Match |
| 24 | 48 | — | ****26**** | Additional result |

Agreement at nonempty orders

# **19 / 19**

Prior enumeration frontier

# **48 vertices**

Graphs enumerated at 48 vertices

# **24,873,248**

Additional sequence term

# **a(24) = 26**

### **The two extremal progressions**

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20340%20226%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cline%20x1%3D%2234%22%20y1%3D%22184%22%20x2%3D%22325%22%20y2%3D%22184%22%20stroke%3D%22currentColor%22%20opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2226%22%20y%3D%22188%22%20font-size%3D%2210%22%20text-anchor%3D%22end%22%20fill%3D%22currentColor%22%20opacity%3D%22.65%22%3E0%3C%2Ftext%3E%3Cline%20x1%3D%2234%22%20y1%3D%22153%22%20x2%3D%22325%22%20y2%3D%22153%22%20stroke%3D%22currentColor%22%20opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2226%22%20y%3D%22157%22%20font-size%3D%2210%22%20text-anchor%3D%22end%22%20fill%3D%22currentColor%22%20opacity%3D%22.65%22%3E10%3C%2Ftext%3E%3Cline%20x1%3D%2234%22%20y1%3D%22122%22%20x2%3D%22325%22%20y2%3D%22122%22%20stroke%3D%22currentColor%22%20opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2226%22%20y%3D%22126%22%20font-size%3D%2210%22%20text-anchor%3D%22end%22%20fill%3D%22currentColor%22%20opacity%3D%22.65%22%3E20%3C%2Ftext%3E%3Cline%20x1%3D%2234%22%20y1%3D%2291%22%20x2%3D%22325%22%20y2%3D%2291%22%20stroke%3D%22currentColor%22%20opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2226%22%20y%3D%2295%22%20font-size%3D%2210%22%20text-anchor%3D%22end%22%20fill%3D%22currentColor%22%20opacity%3D%22.65%22%3E30%3C%2Ftext%3E%3Cline%20x1%3D%2234%22%20y1%3D%2260%22%20x2%3D%22325%22%20y2%3D%2260%22%20stroke%3D%22currentColor%22%20opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2226%22%20y%3D%2264%22%20font-size%3D%2210%22%20text-anchor%3D%22end%22%20fill%3D%22currentColor%22%20opacity%3D%22.65%22%3E40%3C%2Ftext%3E%3Cline%20x1%3D%2234%22%20y1%3D%2229%22%20x2%3D%22325%22%20y2%3D%2229%22%20stroke%3D%22currentColor%22%20opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2226%22%20y%3D%2233%22%20font-size%3D%2210%22%20text-anchor%3D%22end%22%20fill%3D%22currentColor%22%20opacity%3D%22.65%22%3E50%3C%2Ftext%3E%3Ctext%20x%3D%2234%22%20y%3D%22201%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%20opacity%3D%22.7%22%3E8%3C%2Ftext%3E%3Ctext%20x%3D%2291.6%22%20y%3D%22201%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%20opacity%3D%22.7%22%3E16%3C%2Ftext%3E%3Ctext%20x%3D%22149.2%22%20y%3D%22201%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%20opacity%3D%22.7%22%3E24%3C%2Ftext%3E%3Ctext%20x%3D%22206.8%22%20y%3D%22201%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%20opacity%3D%22.7%22%3E32%3C%2Ftext%3E%3Ctext%20x%3D%22264.4%22%20y%3D%22201%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%20opacity%3D%22.7%22%3E40%3C%2Ftext%3E%3Ctext%20x%3D%22322%22%20y%3D%22201%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%20opacity%3D%22.7%22%3E48%3C%2Ftext%3E%3Cpath%20d%3D%22M%2034%2C165.4%20L%2062.8%2C159.2%20L%2091.6%2C153%20L%20120.4%2C146.8%20L%20149.2%2C140.6%20L%20178%2C134.4%20L%20206.8%2C128.2%20L%20235.6%2C122%20L%20264.4%2C115.8%20L%20293.2%2C109.6%20L%20322%2C103.39999999999999%22%20stroke%3D%22%234785c7%22%20stroke-width%3D%222%22%20fill%3D%22none%22%2F%3E%3Cpath%20d%3D%22M%2077.2%2C146.8%20L%20106%2C134.4%20L%20134.8%2C122%20L%20163.6%2C109.6%20L%20192.4%2C97.2%20L%20221.20000000000002%2C84.8%20L%20250%2C72.39999999999999%20L%20278.8%2C60%20L%20307.6%2C47.599999999999994%22%20stroke%3D%22%2316967a%22%20stroke-width%3D%222%22%20fill%3D%22none%22%2F%3E%3Ccircle%20cx%3D%2234%22%20cy%3D%22165.4%22%20r%3D%223.3%22%20fill%3D%22%234785c7%22%2F%3E%3Ccircle%20cx%3D%2262.8%22%20cy%3D%22159.2%22%20r%3D%223.3%22%20fill%3D%22%234785c7%22%2F%3E%3Ccircle%20cx%3D%2291.6%22%20cy%3D%22153%22%20r%3D%223.3%22%20fill%3D%22%234785c7%22%2F%3E%3Ccircle%20cx%3D%22120.4%22%20cy%3D%22146.8%22%20r%3D%223.3%22%20fill%3D%22%234785c7%22%2F%3E%3Ccircle%20cx%3D%22149.2%22%20cy%3D%22140.6%22%20r%3D%223.3%22%20fill%3D%22%234785c7%22%2F%3E%3Ccircle%20cx%3D%22178%22%20cy%3D%22134.4%22%20r%3D%223.3%22%20fill%3D%22%234785c7%22%2F%3E%3Ccircle%20cx%3D%22206.8%22%20cy%3D%22128.2%22%20r%3D%223.3%22%20fill%3D%22%234785c7%22%2F%3E%3Ccircle%20cx%3D%22235.6%22%20cy%3D%22122%22%20r%3D%223.3%22%20fill%3D%22%234785c7%22%2F%3E%3Ccircle%20cx%3D%22264.4%22%20cy%3D%22115.8%22%20r%3D%223.3%22%20fill%3D%22%234785c7%22%2F%3E%3Ccircle%20cx%3D%22293.2%22%20cy%3D%22109.6%22%20r%3D%223.3%22%20fill%3D%22%234785c7%22%2F%3E%3Ccircle%20cx%3D%22322%22%20cy%3D%22103.39999999999999%22%20r%3D%223.3%22%20fill%3D%22%234785c7%22%2F%3E%3Ccircle%20cx%3D%2277.2%22%20cy%3D%22146.8%22%20r%3D%223.3%22%20fill%3D%22%2316967a%22%2F%3E%3Ccircle%20cx%3D%22106%22%20cy%3D%22134.4%22%20r%3D%223.3%22%20fill%3D%22%2316967a%22%2F%3E%3Ccircle%20cx%3D%22134.8%22%20cy%3D%22122%22%20r%3D%223.3%22%20fill%3D%22%2316967a%22%2F%3E%3Ccircle%20cx%3D%22163.6%22%20cy%3D%22109.6%22%20r%3D%223.3%22%20fill%3D%22%2316967a%22%2F%3E%3Ccircle%20cx%3D%22192.4%22%20cy%3D%2297.2%22%20r%3D%223.3%22%20fill%3D%22%2316967a%22%2F%3E%3Ccircle%20cx%3D%22221.20000000000002%22%20cy%3D%2284.8%22%20r%3D%223.3%22%20fill%3D%22%2316967a%22%2F%3E%3Ccircle%20cx%3D%22250%22%20cy%3D%2272.39999999999999%22%20r%3D%223.3%22%20fill%3D%22%2316967a%22%2F%3E%3Ccircle%20cx%3D%22278.8%22%20cy%3D%2260%22%20r%3D%223.3%22%20fill%3D%22%2316967a%22%2F%3E%3Ccircle%20cx%3D%22307.6%22%20cy%3D%2247.599999999999994%22%20r%3D%223.3%22%20fill%3D%22%2316967a%22%2F%3E%3Ccircle%20cx%3D%2248.4%22%20cy%3D%22184%22%20r%3D%223.5%22%20stroke%3D%22currentColor%22%20fill%3D%22none%22%20stroke-width%3D%221.5%22%2F%3E%3Ctext%20x%3D%2259%22%20y%3D%22175%22%20font-size%3D%229%22%20fill%3D%22currentColor%22%20opacity%3D%22.7%22%3EEmpty%20class%3C%2Ftext%3E%3Ctext%20x%3D%22180%22%20y%3D%22221%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%2210%22%3ENumber%20of%20vertices%3C%2Ftext%3E%3C%2Fsvg%3E)n ≡ 0 (mod 4)n ≡ 2 (mod 4)Values reported by Gibbons. The point at order 10 represents the lab's empty-class convention, not a non-Hamiltonian graph.

#### **F1.2. Counting conventions and computational method**

I inspected the actual counting implementation, not just its README.

The function `pm_rec` recursively enumerates perfect matchings by selecting an unmatched vertex and pairing it with each available neighbour. The function `complement_is_ham` tests whether deleting the matching leaves a single spanning cycle. The counter increments once for each successful matching.

In a cubic graph, Hamiltonian cycles and perfect matchings with connected complements are in bijection. This procedure therefore counts undirected cycles without multiplying by the number of possible starting vertices or by two for the two traversal directions.

It also does not quotient Hamiltonian cycles by automorphisms of the graph.

The counting convention agrees exactly with the claim sheet. ![](https://www.google.com/s2/favicons?domain=https://github.com&sz=32)GitHub

For graph generation, the repository uses plantri to generate duals of Eulerian triangulations. It reports agreement with A007083 at every generated order.

The repository additionally reports independent Python cross-checks of the per-order minima through 28 vertices and Hamiltonicity checks using SAT-based methods. These are reported verification procedures; I did not independently execute them.

#### **F1.3. Extremal graphs**

For orders divisible by four, Gibbons reports that the unique minimizer is the circular ladder, or prism,

$$
C_{n/2}\square K_2.
$$

For orders congruent to two modulo four, the minimizer is generally not unique.

The reported numbers of nonisomorphic minimizers, at nonempty orders in that residue class, are:

| Vertices | Number of minimizers |
| --- | --- |
| 14 | 1 |
| 18 | 1 |
| 22 | 2 |
| 26 | 2 |
| 30 | 3 |
| 34 | 3 |
| 38 | 4 |
| 42 | 4 |
| 46 | 5 |

This is potentially a second OEIS candidate, although it would require its own prior-art search.

The repository's `STRIP_FAMILY.md` describes an explicit family $F_r$ of order $14+4r$ with the proposed Hamiltonian-cycle count

$$
H(F_r)=12+4r.
$$

The construction uses a known ladder-extension operation. The document itself treats the proof and novelty of this family as requiring further review, particularly against Chia and Ong's earlier papers. ![](https://www.google.com/s2/favicons?domain=https://github.com&sz=32)GitHub+1

#### **F1.4. Qualifications and discrepancies within the repository**

The repository explicitly treats the all-orders lower bounds and extremal uniqueness statements as conjectures, not completed theorems.

Its follow-up notes record counterexamples to some proposed intermediate reduction and transfer arguments. Those counterexamples concern proof strategies, not the numerical minima in the claim sheet.

There is also an imprecision in the prose description of the number of minimizers for orders congruent to two modulo four: the actual table has between one and five minimizers, rather than uniformly three or four.

The repository reports larger minima when attention is restricted to cyclically 4-edge-connected graphs. This is a different optimization class and is not a contradiction.

****Assessment:**** F1 is decisive prior art for the proposed finite sequence. Its status as publicly available computational research, rather than a refereed publication, should be made explicit in any attribution.

### **F2 — OEIS A007083 and related sequences**

****Bibliographic record:**** OEIS Foundation, **The On-Line Encyclopedia of Integer Sequences**, A007083, enumeration of trivalent 3-connected bipartite planar graphs on $2n$ vertices. The entry belongs to the older Sloane–Plouffe enumeration material.

****Identifier:**** [OEIS A007083](https://oeis.org/A007083).

****Exact location:**** NAME, DATA, OFFSET, REFERENCES and CROSSREFS fields.

****Quotation:****

> Number of trivalent 3-connected bipartite planar graphs with 2n nodes.

****Discovery:**** L01–L12, L19.

****Status:**** `read in full text` for the retrieved entry content; history and some subsequent direct requests were blocked.

****Relation:**** Related only; counts the objects over which the proposed minimum is taken.

****First public date:**** The entry has historical material associated with the 1995 Sloane–Plouffe encyclopedia. The exact date of its first online appearance was not determined.

A007083 confirms the relevant class sizes, including the absence of a graph on 10 vertices.

The following related OEIS entries were inspected.

| Entry | Object | Comparison with claim |
| --- | --- | --- |
| [A007083](https://oeis.org/A007083) | Barnette-graph enumeration | Number of graphs, not cycle minima |
| [A007084](https://oeis.org/A007084) | Restricted graph enumeration associated with reducible configurations | Different statistic |
| [A007085](https://oeis.org/A007085) | Further restricted graph enumeration | Different statistic |
| [A028475](https://oeis.org/A028475) | Rooted planar-map enumeration | Different rooting and graph conventions |
| [A169955](https://oeis.org/A169955) | Spherical Latin bitrade enumeration | Related objects in dual/design terminology |

![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS+4

No separately indexed OEIS entry containing the proposed minimum sequence was identified.

However, repeated access restrictions on native sequence searches and the history interface prevent a conclusive negative answer concerning alternative offsets, newly submitted entries or pending drafts.

### **F3 — Holton, Manvel and McKay: the principal 1985 anchor**

****Bibliographic record:**** D. A. Holton, B. Manvel and B. D. McKay, “Hamiltonian cycles in cubic 3-connected bipartite planar graphs,” **Journal of Combinatorial Theory, Series B**, ****38**** (1985), 279–297.

****Opened full text:**** [Accessible copy of the paper](https://www.academia.edu/37792727/Hamiltonian_cycles_in_cubic_3_connected_bipartite_planar_graphs).

****Exact location:**** Enumeration table around p. 295 and Theorem 5, p. 296.

****Short quotation:****

> cubic 3-connected bipartite planar graphs

****Discovery:**** L18, L30, L69.

****Status:**** `read in full text`.

****Relation:**** Weaker one; establishes Hamiltonicity in the entire range of the proposed sequence.

****First public date:**** June 1985.

The paper establishes Barnette's conjecture for graphs with at most 64 vertices. It also examines stronger Hamiltonian properties involving prescribed edges.

Its computational table concerns graph enumeration and reductions. I did not find a table giving the minimum number of Hamiltonian cycles at each order.

Thus, the paper establishes that all nonempty orders in the lab's sequence have positive minima, but not the proposed precise values. ![](https://www.google.com/s2/favicons?domain=https://www.academia.edu&sz=32)Journal of Combinatorial Theory, Series B+1

### **F4 — Chia and Ong: explicit lower bounds and extremal classifications**

****Bibliographic record:**** G. L. Chia and Siew-Hui Ong, “Hamilton Cycles in Cubic Graphs,” **AKCE International Journal of Graphs and Combinatorics**, ****4****(3) (2007), 251–259.

****Identifier:**** [DOI 10.1080/09728600.2007.12088840 — full text](https://www.tandfonline.com/doi/pdf/10.1080/09728600.2007.12088840).

****Exact location:**** Theorems 5, 10 and 11; Problem 3; pp. 253–257.

****Quotation, Theorem 11(i):****

> Then G has precisely six Hamilton cycles if and only if G is the cube.

****Discovery:**** L17, L18, L33–L37, L70.

****Status:**** `read in full text`.

****Relation:**** Part of the statement and related extremal classification.

****First public date:**** 2007, with several results explicitly attributed to earlier work.

The following results are particularly important:

| Location | Result |
| --- | --- |
| Theorem 5 | Exact Hamiltonian-cycle counts for a parametrized cubic bipartite graph family |
| Theorem 10 | Every cubic bipartite graph has an even number of Hamiltonian cycles, attributed to Bosák |
| Problem 3 | Classification of cubic bipartite planar graphs with a prescribed number of Hamiltonian cycles |
| Theorem 11(i) | Under Barnette's conjecture, the cube is characterized by having precisely six Hamiltonian cycles |
| Theorem 11(ii) | Under Barnette's conjecture, a particular cyclically 3-connected graph is characterized by having precisely twelve Hamiltonian cycles |
| Merger construction | Hamiltonian-cycle counts obtained by combining path-count vectors |

Theorem 11(ii) is particularly relevant to the small odd-$k$ values. Its extremal graph is displayed in Figure 3.

I could read the theorem statement, but could not reliably inspect the figure itself because the PDF image retrieval failed. Its precise isomorphism type was therefore not independently verified.

The merger construction gives the formula

$$
H(G)=m_1n_1+m_2n_2+m_3n_3
$$

for suitable three-terminal constituent graphs and their corresponding spanning-path counts.

The survey also discusses graph constructions with exactly sixteen Hamiltonian cycles. Their connectivity assumptions must be checked before interpreting them as Barnette-graph examples. In particular, the families discussed in connection with Problem 5 have connectivity two and are outside the claim's class. ![](https://www.google.com/s2/favicons?domain=https://www.tandfonline.com&sz=32)tandfonline.com+2

This survey is a strong indication that the older literature may contain substantial prior art for the extremal constructions, even though no complete matching numerical sequence was found in the survey itself.

### **F5 — Chia and Ong: earlier work directly on Barnette graphs**

****Bibliographic record:**** G. L. Chia and Siew-Hui Ong, “On Barnette's conjecture and CBP graphs with given numbers of Hamilton cycles,” in **Proceedings of the Third Asian Mathematical Conference**, World Scientific, pp. 94–111.

****Opened record:**** [ResearchGate bibliographic record](https://www.researchgate.net/) and the authors' publication information; the work is also reference [6] in F4.

****Exact location of known result:**** Theorem 11 of F4 attributes its two extremal classifications to this work.

****Quotation from the bibliographic title:****

> CBP graphs with given numbers of Hamilton cycles

****Discovery:**** L33, L36, L37, L70–L71.

****Status:**** `known from a citation`.

****Relation:**** Potentially the same statement in part; exact scope unresolved.

****First public date:**** Conference held in October 2000. Bibliographic sources disagree between 2001 and 2002 for the proceedings publication year.

The original proceedings chapter could not be retrieved in full text.

This is the most important unresolved historical source. Its topic aligns almost exactly with the claim sheet, and the later survey confirms that it contains extremal results for the same graph class.

No claim about the presence or absence of the full order-dependent formula in that chapter is justified without inspecting it. ![](https://www.google.com/s2/favicons?domain=https://www.researchgate.net&sz=32)Request PDF+2

### **F6 — Chia and Ong: earlier lower-bound paper**

****Bibliographic record:**** G. L. Chia and Siew-Hui Ong, “Lower bounds for the number of Hamilton cycles in cubic bipartite hamiltonian graphs,” in **Algebras and Combinatorics**, proceedings of ICAC 1997, Hong Kong, Springer, 1999, pp. 113–118.

****Opened source:**** Bibliographic and abstract material, together with reference [5] in F4.

****Exact location:**** Abstract; cited results and questions in the 2007 survey.

****Quotation from the title:****

> Lower bounds for the number of Hamilton cycles

****Discovery:**** L33, L35, L70–L71.

****Status:**** `abstract only`.

****Relation:**** Related lower bounds; possible overlap with the finite minima or their underlying proofs.

****First public date:**** Presented in the context of the 1997 conference; proceedings published in 1999. Earlier circulation was not established.

The work concerns lower bounds under connectivity assumptions for cubic bipartite Hamiltonian graphs.

Its full theorem statements, hypotheses and numerical bounds could not be checked directly. It remains a priority source before asserting novelty of a general lower-bound theorem. ![](https://www.google.com/s2/favicons?domain=https://www.researchgate.net&sz=32)Request PDF+1

### **F7 — Chia and Ong: exact counts in parametrized cubic bipartite graphs**

****Bibliographic record:**** G. L. Chia and Siew-Hui Ong, “On the number of Hamilton cycles in a class of cubic bipartite graphs,” in **Combinatorics, Graph Theory, and Algorithms**, proceedings of the Eighth Quadrennial International Conference, Western Michigan University, New Issues Press, 1999, pp. 237–248.

****Opened source:**** Reference [4] and Theorem 5 in F4.

****Exact location of known result:**** F4, Theorem 5.

****Quotation from title:****

> a class of cubic bipartite graphs

****Discovery:**** L33–L34, L70–L71.

****Status:**** `known from a citation`.

****Relation:**** Exact counts for graph families; potentially earlier constructions attaining part of the proposed sequence.

****First public date:**** Conference held in June 1996; proceedings published in 1999.

The later survey attributes exact formulas for the Hamiltonian-cycle count of a family denoted $H(n,k)$ to this paper.

I did not establish the complete identification of those graphs with the proposed prism and strip minimizers, nor did I retrieve the original proofs.

The original paper is another important unresolved priority check. ![](https://www.google.com/s2/favicons?domain=https://www.tandfonline.com&sz=32)tandfonline.com+1

### **F8 — Brinkmann, Goedgebeur and McKay: verification to 90 vertices**

****Bibliographic record:**** Gunnar Brinkmann, Jan Goedgebeur and Brendan D. McKay, “The Minimality of the Georges–Kelmans Graph,” **Mathematics of Computation** (2022).

****Identifier:**** [arXiv:2101.00943](https://arxiv.org/html/2101.00943).

****Exact location:**** Section 4, Theorem 4.1; Section 5 on Hamiltonian-cycle algorithms.

****Quotation:****

> Barnette’s conjecture is true up to at least 90 vertices.

****Discovery:**** L22, L40, L75.

****Status:**** `read in full text`.

****Relation:**** Weaker one with respect to the proposed sequence.

****First public date:**** January 2021, arXiv preprint; journal publication in 2022.

The paper extends earlier computational verification of Barnette's conjecture to 90 vertices.

It also reports extensive work developing efficient practical Hamiltonian-cycle algorithms. However, the computational objective is principally the existence of Hamiltonian cycles, rather than exhaustive enumeration of all cycles in every Barnette graph.

No matching minimum-count table was found. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org+1

### **F9 — Björklund, Kaski and Nederlof: universal lower bound of six**

****Bibliographic record:**** Andreas Björklund, Petteri Kaski and Jesper Nederlof, “Another Hamiltonian Cycle in Bipartite Pfaffian Graphs,” **ICALP 2024**, Leibniz International Proceedings in Informatics, vol. 297, article 26.

****Identifier:**** [arXiv:2308.01574](https://arxiv.org/html/2308.01574).

****Exact location:**** Abstract, Introduction, and Corollary 5.

****Quotation:****

> either zero or at least six distinct Hamiltonian cycles

****Discovery:**** L17, L22, L32, L72.

****Status:**** `read in full text`.

****Relation:**** Weaker uniform lower bound, sharp at the cube; stronger graph-class generality.

****First public date:**** 3 August 2023, arXiv preprint; conference publication in 2024.

This is the strongest clearly verified general numerical lower bound found that applies directly to all Hamiltonian Barnette graphs without additional structural restrictions.

Planar graphs are Pfaffian. Consequently, every Hamiltonian Barnette graph has at least six Hamiltonian cycles.

The authors also state that the cube has precisely six cycles, with four passing through each of its edges. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org

Combining F3 or F8 with F9 proves that every nonempty order in the claim sheet has minimum at least six. It establishes $a(4)=6$, but does not prove the subsequent linear growth.

### **F10 — Florek: quantitative lower bound in a restricted subclass**

****Bibliographic record:**** Jan Florek, “Remarks on Barnette's conjecture,” **Journal of Combinatorial Optimization**, published online in 2019.

****Identifier:**** [DOI 10.1007/s10878-019-00460-8](https://link.springer.com/article/10.1007/s10878-019-00460-8).

****Exact location:**** Theorems 1 and 3.

****Quotation:****

> different pairs of disjoint induced acyclic subgraphs

****Discovery:**** L41–L42, L73.

****Status:**** `read in full text`.

****Relation:**** Related quantitative lower bound, restricted graph class.

****First public date:**** 2019.

For a subclass of Barnette graphs with the stipulated facial 4-cycle structure, the paper obtains a lower bound expressible in terms of the dual graph $G$:

$$
3^{\left\lceil
2|V(G)|/\Delta(G)^2
\right\rceil}.
$$

Theorem 3 expresses the result in terms of partitions of Eulerian triangulations into induced acyclic subgraphs.

The bound depends on maximum degree in the dual and on structural hypotheses. It is not the proposed unrestricted minimum at each order. ![](https://www.google.com/s2/favicons?domain=https://link.springer.com&sz=32)Springer Nature Link

This finding demonstrates that quantitative multiplicity results occur under the dual vocabulary, not merely in searches for Hamiltonian-cycle enumeration.

### **F11 — Florek: another exponential bound in dual terminology**

****Bibliographic record:**** Jan Florek, “A sufficient condition for cubic 3-connected plane bipartite graphs to be hamiltonian,” arXiv preprint, 2023.

****Identifier:**** [arXiv:2309.09578](https://arxiv.org/html/2309.09578).

****Exact location:**** Proposition 1.4.

****Quotation:****

> has at least $2^k$ different Hamilton cycles

****Discovery:**** L22, L41–L42, L73.

****Status:**** `read in full text`.

****Relation:**** Related lower bound for a structurally restricted class.

****First public date:**** 18 September 2023.

For an Eulerian plane triangulation $G$ satisfying the condition that each facial triangle contains a small and a big vertex, the proposition provides

$$
H(G^*)\ge
2^{\left\lceil
\frac{|B|-2}{4\Delta(G[B])-7}
\right\rceil},
$$

where $B$ denotes the set of big vertices in the terminology of the paper.

The proposition supplies additional lower-bound prior art but does not give the unrestricted order-dependent minimum. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arXiv

### **F12 — Pivotto and Royle: ladder extensions and few-cycle constructions**

****Bibliographic record:**** Irene Pivotto and Gordon F. Royle, “Highly-connected planar cubic graphs with few or many Hamilton cycles,” **Discrete Mathematics**, ****342**** (2019), article 111608.

****Identifier:**** [arXiv:1901.10683](https://arxiv.org/abs/1901.10683).

****Exact location:**** Lemma 2.1 and the ladder-extension construction.

****Short quotation:****

> ladder extension

****Discovery:**** L39, L46, L74; citation from F1.

****Status:**** `read in full text`.

****Relation:**** Related construction method, not the same minimum sequence.

****First public date:**** 30 January 2019, arXiv preprint.

The work studies modifications of cubic graphs that preserve or control their Hamiltonian-cycle counts.

Its ladder-extension operation is the same general operation acknowledged in the 2026 repository's strip-family investigation.

The paper also constructs highly connected planar cubic graphs with very few Hamiltonian cycles. These do not furnish counterexamples to the claim sheet merely by being cubic and planar: bipartiteness must also hold.

In particular, Hamiltonian cubic planar graphs with only four Hamiltonian cycles cannot be bipartite by F9. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arXiv

### **F13 — Recent AI-generated work on Barnette's conjecture**

****Bibliographic record:**** OpenAI, **Paired states and Hamiltonian cycles in cubic bipartite planar graphs**, mathematical research preprint, dated 24 September 2026.

****Identifier:**** [Public preprint repository](https://github.com/openai/math/tree/main/preprints/Paired-states-and-Hamiltonian-cycles-in-cubic-bipartite-planar-graphs-September-24-2026).

****Exact location:**** Theorem 1.1, Corollary 7.2 and accompanying formalization documentation.

****Quotation from the title:****

> Paired states and Hamiltonian cycles in cubic bipartite planar graphs

****Discovery:**** L24–L25, L56, L64, L77.

****Status:**** `read in full text`.

****Relation:**** Weaker numerical conclusion than the proposed exact minima, but broader in order.

****First public date:**** The repository identifies 24 September 2026.

This work presents a proof of Barnette's conjecture and addresses stronger prescribed-edge Hamiltonicity properties.

The associated documentation describes formalization of the relevant existence result. I inspected the available material but did not independently run the formalization or audit the entire mathematical proof.

No exact extremal Hamiltonian-cycle count by order was located in this work. ![](https://www.google.com/s2/favicons?domain=https://github.com&sz=32)GitHub+1

This is nevertheless important for Q5 and for updating the mathematical context of the lab's submission.

### **F14 — Independent exposition of the recent Barnette proof**

****Bibliographic record:**** Zhentao Li, “A note on the proof of Barnette's conjecture,” 2026.

****Identifier:**** [arXiv:2610.30490](https://arxiv.org/html/2610.30490).

****Exact location:**** Theorems 2–4 and the introduction.

****Quotation, Theorem 3:****

> For every Barnette graph $G$ and every edge $e_0\in G$, $G-e_0$ has a Hamiltonian cycle.

****Discovery:**** L24, L56, L65, L78.

****Status:**** `read in full text`.

****Relation:**** Related stronger existence property, not an exact multiplicity result.

****First public date:**** 21 October 2026.

Li provides a mathematical exposition of the OpenAI-generated proof, replacing some complex-valued sum arguments with combinatorial sign-reversing involutions.

The paper includes an explicit theorem asserting Hamiltonicity after deletion of any prescribed edge.

Neither this theorem nor the ordinary existence theorem immediately yields the two proposed sharp linear lower bounds. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arXiv

### **F15 — Brinkmann and McKay: graph-generation prior art**

****Bibliographic record:**** Gunnar Brinkmann and Brendan D. McKay, “Fast generation of planar graphs,” **MATCH Communications in Mathematical and in Computer Chemistry**, ****58**** (2007), 323–357.

****Opened source:**** Full-text paper linked through the graph-enumeration literature and A007083.

****Exact location:**** Enumeration tables, especially Table 6, and the description of dual graph generation.

****Short quotation:****

> Fast generation of planar graphs

****Discovery:**** L12, L49, L76.

****Status:**** `read in full text`.

****Relation:**** Related enumeration method, not Hamiltonian-cycle minima.

****First public date:**** 2007.

The work provides the established computational infrastructure for generating the relevant graph classes.

The number of generated objects must not be confused with the minimum number of cycles contained in an individual object.

No matching cycle-minimum sequence was identified in the paper. ![](https://www.google.com/s2/favicons?domain=https://users.cecs.anu.edu.au&sz=32)users.cecs.anu.edu.au

### **F16 — Spherical Latin bitrades and Eulerian triangulations**

****Bibliographic record:**** Aleš Drápal, Carlo Hämäläinen and V. Rosendorf, work on spherical Latin bitrades, arXiv preprint 0907.1376; related work of Nicholas Cavenagh and Petr Lisoněk on the correspondence between spherical Latin bitrades and Eulerian triangulations.

****Opened identifier:**** [arXiv:0907.1376](https://arxiv.org/abs/0907.1376).

****Related OEIS identifier:**** [A169955](https://oeis.org/A169955).

****Exact location:**** Definitions and correspondence involving spherical bitrades and triangulations.

****Short quotation:****

> spherical Latin bitrades

****Discovery:**** L12, L43–L44.

****Status:**** `read in full text` for the retrieved arXiv work; `known from a citation` for some related original correspondence literature.

****Relation:**** Alternative object vocabulary.

****First public date:**** The retrieved arXiv work dates to July 2009. The original correspondence literature was not completely dated or retrieved.

The connection is relevant because the planar dual of a Barnette graph is an Eulerian triangulation of the sphere.

For a Barnette graph with $2k$ vertices, Euler's formula gives

$$
|V(G^*)|=k+2.
$$

An equivalent extremal problem can therefore be formulated in terms of the number of unordered partitions of the dual triangulation into two induced trees.

The order shift and the treatment of the two parts as unordered are essential. Counting ordered partitions would introduce a factor of two.

No matching minimum sequence was identified under the bitrade vocabulary. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arXiv+1

### **F17 — Recent arXiv work on Barnette-related graph classes**

****Bibliographic record:**** Schnieders, arXiv preprint 2508.03531, 2025.

****Identifier:**** [arXiv:2508.03531](https://arxiv.org/abs/2508.03531).

****Exact location:**** Theorem 1.12 and related Hamiltonicity results.

****Discovery:**** L24–L25.

****Status:**** `read in full text`.

****Relation:**** Related only; sufficient conditions and existence results, not order-dependent cycle minima.

****First public date:**** 5 August 2025.

The relevant theorem statements concern Hamiltonicity of graph classes and subclasses. No matching table or sharp minimum-count formula was found.

This record is retained as a recent-work lead rather than decisive prior art. A fuller bibliographic transcription and citation chase remain incomplete. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arXiv

### **F18 — Matching-theoretic reformulations**

****Bibliographic record:**** Maximilian Gorsky, Raphael Steiner and Sebastian Wiederrecht, work connecting matching theory and Barnette's conjecture, arXiv preprint 2202.11641.

****Identifier:**** [arXiv:2202.11641](https://arxiv.org/abs/2202.11641).

****Exact location:**** Theorem 4.16 and the surrounding matching-theoretic discussion.

****Short quotation:****

> Barnette’s conjecture

****Discovery:**** L45.

****Status:**** `read in full text`.

****Relation:**** Alternative structural vocabulary, not the exact extremal enumeration.

****First public date:**** February 2022.

The matching-theoretic literature identifies connections with planar braces and matching-covered graph structures.

These subclasses and reformulations are useful search vocabulary, but their connectivity and matching hypotheses must be compared carefully with those of arbitrary Barnette graphs.

No matching order-dependent minimum sequence was found in this work. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arXiv

### **F19 — Existing graph-property databases**

****Bibliographic record:**** The Hamiltonian Cycle Project, Flinders University, **Properties of Cubic Graphs**, computational graph-property database.

****Opened source:**** Public project database and its description of recorded cubic-graph properties.

****Exact location:**** Database description and available graph properties.

****Discovery:**** L60.

****Status:**** `read in full text` for the database description; underlying data not exhaustively extracted.

****Relation:**** Potential earlier recoverable numerical results for small orders.

****First public date:**** Not established.

The database describes Hamiltonian-cycle counts together with properties relevant to selecting cubic bipartite planar 3-connected graphs, for orders up to 20 vertices.

If the raw records contain all the required properties and complete graph coverage, the lab's initial values may be recoverable simply by filtering an earlier census.

This possibility was not computationally tested. It is not evidence that the full sequence had already been explicitly tabulated. ![](https://www.google.com/s2/favicons?domain=https://sites.flinders.edu.au&sz=32)Flinders Hamiltonian Cycle Project

## **4. Mathematical comparison and additional deductions**

The following deductions are my own comparisons of the retrieved results and are not represented as newly discovered literature findings.

### **4.1. Even-**$k$ **upper bound**

The prism graph

$$
P_k=C_k\square K_2
$$

is a Barnette graph whenever $k\ge4$ is even.

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20320%20158%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cline%20x1%3D%22282%22%20y1%3D%2279%22%20x2%3D%22221%22%20y2%3D%22135.2916512459885%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.7%22%20opacity%3D%22.8%22%2F%3E%3Cline%20x1%3D%22221%22%20y1%3D%22135.2916512459885%22%20x2%3D%2299.00000000000003%22%20y2%3D%22135.29165124598853%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.7%22%20opacity%3D%22.8%22%2F%3E%3Cline%20x1%3D%2299.00000000000003%22%20y1%3D%22135.29165124598853%22%20x2%3D%2238%22%20y2%3D%2279.00000000000001%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.7%22%20opacity%3D%22.8%22%2F%3E%3Cline%20x1%3D%2238%22%20y1%3D%2279.00000000000001%22%20x2%3D%2298.99999999999994%22%20y2%3D%2222.708348754011503%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.7%22%20opacity%3D%22.8%22%2F%3E%3Cline%20x1%3D%2298.99999999999994%22%20y1%3D%2222.708348754011503%22%20x2%3D%22221%22%20y2%3D%2222.70834875401149%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.7%22%20opacity%3D%22.8%22%2F%3E%3Cline%20x1%3D%22221%22%20y1%3D%2222.70834875401149%22%20x2%3D%22282%22%20y2%3D%2278.99999999999999%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.7%22%20opacity%3D%22.8%22%2F%3E%3Cline%20x1%3D%22236%22%20y1%3D%2279%22%20x2%3D%22198%22%20y2%3D%22111.90896534380866%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.7%22%20opacity%3D%22.8%22%2F%3E%3Cline%20x1%3D%22198%22%20y1%3D%22111.90896534380866%22%20x2%3D%22122.00000000000001%22%20y2%3D%22111.90896534380867%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.7%22%20opacity%3D%22.8%22%2F%3E%3Cline%20x1%3D%22122.00000000000001%22%20y1%3D%22111.90896534380867%22%20x2%3D%2284%22%20y2%3D%2279%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.7%22%20opacity%3D%22.8%22%2F%3E%3Cline%20x1%3D%2284%22%20y1%3D%2279%22%20x2%3D%22121.99999999999997%22%20y2%3D%2246.09103465619134%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.7%22%20opacity%3D%22.8%22%2F%3E%3Cline%20x1%3D%22121.99999999999997%22%20y1%3D%2246.09103465619134%22%20x2%3D%22198%22%20y2%3D%2246.09103465619133%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.7%22%20opacity%3D%22.8%22%2F%3E%3Cline%20x1%3D%22198%22%20y1%3D%2246.09103465619133%22%20x2%3D%22236%22%20y2%3D%2278.99999999999999%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.7%22%20opacity%3D%22.8%22%2F%3E%3Cline%20x1%3D%22282%22%20y1%3D%2279%22%20x2%3D%22236%22%20y2%3D%2279%22%20stroke%3D%22%234785c7%22%20stroke-width%3D%222%22%2F%3E%3Ccircle%20cx%3D%22282%22%20cy%3D%2279%22%20r%3D%224.3%22%20fill%3D%22%234785c7%22%2F%3E%3Ccircle%20cx%3D%22236%22%20cy%3D%2279%22%20r%3D%224.3%22%20fill%3D%22%23d28c36%22%2F%3E%3Cline%20x1%3D%22221%22%20y1%3D%22135.2916512459885%22%20x2%3D%22198%22%20y2%3D%22111.90896534380866%22%20stroke%3D%22%234785c7%22%20stroke-width%3D%222%22%2F%3E%3Ccircle%20cx%3D%22221%22%20cy%3D%22135.2916512459885%22%20r%3D%224.3%22%20fill%3D%22%23d28c36%22%2F%3E%3Ccircle%20cx%3D%22198%22%20cy%3D%22111.90896534380866%22%20r%3D%224.3%22%20fill%3D%22%234785c7%22%2F%3E%3Cline%20x1%3D%2299.00000000000003%22%20y1%3D%22135.29165124598853%22%20x2%3D%22122.00000000000001%22%20y2%3D%22111.90896534380867%22%20stroke%3D%22%234785c7%22%20stroke-width%3D%222%22%2F%3E%3Ccircle%20cx%3D%2299.00000000000003%22%20cy%3D%22135.29165124598853%22%20r%3D%224.3%22%20fill%3D%22%234785c7%22%2F%3E%3Ccircle%20cx%3D%22122.00000000000001%22%20cy%3D%22111.90896534380867%22%20r%3D%224.3%22%20fill%3D%22%23d28c36%22%2F%3E%3Cline%20x1%3D%2238%22%20y1%3D%2279.00000000000001%22%20x2%3D%2284%22%20y2%3D%2279%22%20stroke%3D%22%234785c7%22%20stroke-width%3D%222%22%2F%3E%3Ccircle%20cx%3D%2238%22%20cy%3D%2279.00000000000001%22%20r%3D%224.3%22%20fill%3D%22%23d28c36%22%2F%3E%3Ccircle%20cx%3D%2284%22%20cy%3D%2279%22%20r%3D%224.3%22%20fill%3D%22%234785c7%22%2F%3E%3Cline%20x1%3D%2298.99999999999994%22%20y1%3D%2222.708348754011503%22%20x2%3D%22121.99999999999997%22%20y2%3D%2246.09103465619134%22%20stroke%3D%22%234785c7%22%20stroke-width%3D%222%22%2F%3E%3Ccircle%20cx%3D%2298.99999999999994%22%20cy%3D%2222.708348754011503%22%20r%3D%224.3%22%20fill%3D%22%234785c7%22%2F%3E%3Ccircle%20cx%3D%22121.99999999999997%22%20cy%3D%2246.09103465619134%22%20r%3D%224.3%22%20fill%3D%22%23d28c36%22%2F%3E%3Cline%20x1%3D%22221%22%20y1%3D%2222.70834875401149%22%20x2%3D%22198%22%20y2%3D%2246.09103465619133%22%20stroke%3D%22%234785c7%22%20stroke-width%3D%222%22%2F%3E%3Ccircle%20cx%3D%22221%22%20cy%3D%2222.70834875401149%22%20r%3D%224.3%22%20fill%3D%22%23d28c36%22%2F%3E%3Ccircle%20cx%3D%22198%22%20cy%3D%2246.09103465619133%22%20r%3D%224.3%22%20fill%3D%22%234785c7%22%2F%3E%3C%2Fsvg%3E)The hexagonal prism, $C_6\square K_2$: 12 vertices and 8 Hamiltonian cycles. Vertex colours show its bipartition.

Its Hamiltonian-cycle count is

$$
H(P_k)=k+2.
$$

The cycles consist of $k$ cycles using two appropriate rungs, together with two alternating zigzag cycles.

Thus the general upper bound

$$
\boxed{a(k)\le k+2\quad(k\ge4\text{ even})}
$$

is an elementary consequence of a known graph family.

The difficult part is proving that no other Barnette graph of the same order has fewer cycles.

### **4.2. Odd-**$k$ **upper bound from known mergers**

There is also a straightforward upper-bound construction using the merger formula in F4.

Take a cube and an even prism $P_m$, delete one vertex from each, and join the corresponding triples of neighbours in a planar fashion.

This standard vertex-sum construction produces another cubic bipartite planar 3-connected graph. Its order is

$$
8+2m-2=2m+6.
$$

At a cube vertex, each of the three possible pairs of incident edges occurs in exactly two Hamiltonian cycles, by symmetry and the total count of six.

The corresponding spanning-path count vector is therefore

$$
(2,2,2).
$$

If the prism's path-count vector at its deleted vertex is $(p_1,p_2,p_3)$, then

$$
p_1+p_2+p_3=m+2.
$$

The merger formula consequently yields

$$
H(G)=2(p_1+p_2+p_3)=2m+4.
$$

Setting $k=m+3$, which is odd, gives

$$
\boxed{a(k)\le2k-2\quad(k\ge7\text{ odd}).}
$$

Hence both conjectured values are attainable as general upper bounds by established constructions.

****The genuinely difficult theoretical statement is the matching lower bound****, rather than simply constructing graphs with those cycle counts.

This deduction also explains why the older Chia–Ong merger literature is particularly important for priority.

### **4.3. Known lower bounds versus the proposed minima**

### **Verified bounds and the proposed sharp values**

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20340%20220%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cline%20x1%3D%2232%22%20y1%3D%22177%22%20x2%3D%22324%22%20y2%3D%22177%22%20stroke%3D%22currentColor%22%20opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2225%22%20y%3D%22181%22%20font-size%3D%2210%22%20text-anchor%3D%22end%22%20fill%3D%22currentColor%22%20opacity%3D%22.65%22%3E0%3C%2Ftext%3E%3Cline%20x1%3D%2232%22%20y1%3D%22148%22%20x2%3D%22324%22%20y2%3D%22148%22%20stroke%3D%22currentColor%22%20opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2225%22%20y%3D%22152%22%20font-size%3D%2210%22%20text-anchor%3D%22end%22%20fill%3D%22currentColor%22%20opacity%3D%22.65%22%3E10%3C%2Ftext%3E%3Cline%20x1%3D%2232%22%20y1%3D%22119%22%20x2%3D%22324%22%20y2%3D%22119%22%20stroke%3D%22currentColor%22%20opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2225%22%20y%3D%22123%22%20font-size%3D%2210%22%20text-anchor%3D%22end%22%20fill%3D%22currentColor%22%20opacity%3D%22.65%22%3E20%3C%2Ftext%3E%3Cline%20x1%3D%2232%22%20y1%3D%2290%22%20x2%3D%22324%22%20y2%3D%2290%22%20stroke%3D%22currentColor%22%20opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2225%22%20y%3D%2294%22%20font-size%3D%2210%22%20text-anchor%3D%22end%22%20fill%3D%22currentColor%22%20opacity%3D%22.65%22%3E30%3C%2Ftext%3E%3Cline%20x1%3D%2232%22%20y1%3D%2261%22%20x2%3D%22324%22%20y2%3D%2261%22%20stroke%3D%22currentColor%22%20opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2225%22%20y%3D%2265%22%20font-size%3D%2210%22%20text-anchor%3D%22end%22%20fill%3D%22currentColor%22%20opacity%3D%22.65%22%3E40%3C%2Ftext%3E%3Cline%20x1%3D%2232%22%20y1%3D%2232%22%20x2%3D%22324%22%20y2%3D%2232%22%20stroke%3D%22currentColor%22%20opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2225%22%20y%3D%2236%22%20font-size%3D%2210%22%20text-anchor%3D%22end%22%20fill%3D%22currentColor%22%20opacity%3D%22.65%22%3E50%3C%2Ftext%3E%3Cpath%20d%3D%22M%2032%2C159.6%20L%2060.8%2C153.8%20L%2089.6%2C148%20L%20118.4%2C142.2%20L%20147.2%2C136.4%20L%20176%2C130.6%20L%20204.8%2C124.80000000000001%20L%20233.6%2C119%20L%20262.4%2C113.2%20L%20291.2%2C107.4%20L%20320%2C101.60000000000001%22%20fill%3D%22none%22%20stroke%3D%22%234785c7%22%20stroke-width%3D%222%22%2F%3E%3Cpath%20d%3D%22M%2075.2%2C142.2%20L%20104%2C130.6%20L%20132.8%2C119%20L%20161.6%2C107.4%20L%20190.4%2C95.8%20L%20219.20000000000002%2C84.2%20L%20248%2C72.60000000000001%20L%20276.8%2C61%20L%20305.6%2C49.400000000000006%22%20fill%3D%22none%22%20stroke%3D%22%2316967a%22%20stroke-width%3D%222%22%2F%3E%3Cline%20x1%3D%2232%22%20x2%3D%22320%22%20y1%3D%22159.6%22%20y2%3D%22159.6%22%20stroke%3D%22%23d28c36%22%20stroke-width%3D%222%22%20stroke-dasharray%3D%225%204%22%2F%3E%3Ccircle%20cx%3D%2232%22%20cy%3D%22159.6%22%20r%3D%222.8%22%20fill%3D%22%234785c7%22%2F%3E%3Ccircle%20cx%3D%2260.8%22%20cy%3D%22153.8%22%20r%3D%222.8%22%20fill%3D%22%234785c7%22%2F%3E%3Ccircle%20cx%3D%2289.6%22%20cy%3D%22148%22%20r%3D%222.8%22%20fill%3D%22%234785c7%22%2F%3E%3Ccircle%20cx%3D%22118.4%22%20cy%3D%22142.2%22%20r%3D%222.8%22%20fill%3D%22%234785c7%22%2F%3E%3Ccircle%20cx%3D%22147.2%22%20cy%3D%22136.4%22%20r%3D%222.8%22%20fill%3D%22%234785c7%22%2F%3E%3Ccircle%20cx%3D%22176%22%20cy%3D%22130.6%22%20r%3D%222.8%22%20fill%3D%22%234785c7%22%2F%3E%3Ccircle%20cx%3D%22204.8%22%20cy%3D%22124.80000000000001%22%20r%3D%222.8%22%20fill%3D%22%234785c7%22%2F%3E%3Ccircle%20cx%3D%22233.6%22%20cy%3D%22119%22%20r%3D%222.8%22%20fill%3D%22%234785c7%22%2F%3E%3Ccircle%20cx%3D%22262.4%22%20cy%3D%22113.2%22%20r%3D%222.8%22%20fill%3D%22%234785c7%22%2F%3E%3Ccircle%20cx%3D%22291.2%22%20cy%3D%22107.4%22%20r%3D%222.8%22%20fill%3D%22%234785c7%22%2F%3E%3Ccircle%20cx%3D%22320%22%20cy%3D%22101.60000000000001%22%20r%3D%222.8%22%20fill%3D%22%234785c7%22%2F%3E%3Ccircle%20cx%3D%2275.2%22%20cy%3D%22142.2%22%20r%3D%222.8%22%20fill%3D%22%2316967a%22%2F%3E%3Ccircle%20cx%3D%22104%22%20cy%3D%22130.6%22%20r%3D%222.8%22%20fill%3D%22%2316967a%22%2F%3E%3Ccircle%20cx%3D%22132.8%22%20cy%3D%22119%22%20r%3D%222.8%22%20fill%3D%22%2316967a%22%2F%3E%3Ccircle%20cx%3D%22161.6%22%20cy%3D%22107.4%22%20r%3D%222.8%22%20fill%3D%22%2316967a%22%2F%3E%3Ccircle%20cx%3D%22190.4%22%20cy%3D%2295.8%22%20r%3D%222.8%22%20fill%3D%22%2316967a%22%2F%3E%3Ccircle%20cx%3D%22219.20000000000002%22%20cy%3D%2284.2%22%20r%3D%222.8%22%20fill%3D%22%2316967a%22%2F%3E%3Ccircle%20cx%3D%22248%22%20cy%3D%2272.60000000000001%22%20r%3D%222.8%22%20fill%3D%22%2316967a%22%2F%3E%3Ccircle%20cx%3D%22276.8%22%20cy%3D%2261%22%20r%3D%222.8%22%20fill%3D%22%2316967a%22%2F%3E%3Ccircle%20cx%3D%22305.6%22%20cy%3D%2249.400000000000006%22%20r%3D%222.8%22%20fill%3D%22%2316967a%22%2F%3E%3Ctext%20x%3D%2232%22%20y%3D%22194%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%20opacity%3D%22.7%22%3E8%3C%2Ftext%3E%3Ctext%20x%3D%2289.6%22%20y%3D%22194%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%20opacity%3D%22.7%22%3E16%3C%2Ftext%3E%3Ctext%20x%3D%22147.2%22%20y%3D%22194%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%20opacity%3D%22.7%22%3E24%3C%2Ftext%3E%3Ctext%20x%3D%22204.8%22%20y%3D%22194%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%20opacity%3D%22.7%22%3E32%3C%2Ftext%3E%3Ctext%20x%3D%22262.4%22%20y%3D%22194%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%20opacity%3D%22.7%22%3E40%3C%2Ftext%3E%3Ctext%20x%3D%22320%22%20y%3D%22194%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%20opacity%3D%22.7%22%3E48%3C%2Ftext%3E%3Ctext%20x%3D%22176%22%20y%3D%22214%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EVertices%3C%2Ftext%3E%3Ctext%20x%3D%22161%22%20y%3D%22153%22%20font-size%3D%229%22%20fill%3D%22%23d28c36%22%3EGeneral%20lower%20bound%3A%206%3C%2Ftext%3E%3C%2Fsvg%3E)Prism upper boundMerger upper boundAt the plotted orders the upper bounds agree with Gibbons's exhaustive minima. Beyond the verified range, equality requires a lower-bound proof.

The unrestricted lower bound from F9 and the construction upper bounds together give, for nonempty orders,

$$
6\le a(k)\le
\begin{cases}
k+2,&k\text{ even},\\
2k-2,&k\text{ odd}.
\end{cases}
$$

The equality of the upper bound with the minimum is computationally reported through $k=24$ in F1.

The older Chia–Ong results may sharpen this comparison further, but their inaccessible originals prevent a complete determination.

## **5. Answers to Q1–Q5**

### **Q1. Is the statement, or a stronger one, already established?**

High confidence

****Yes, as a publicly documented exhaustive computational result.****

F1 contains every proposed nonempty-order value and extends the enumeration to 48 vertices. Its definition and actual counting implementation agree with the lab's convention.

It also states the two proposed interleaved formulas as empirical laws, supplies minimizer counts, identifies the prism family, and investigates the second family of extremizers.

The numerical sequence is therefore already publicly documented.

Whether it appeared even earlier in the refereed literature remains unresolved. F4–F7 establish that closely related extremal questions were studied by Chia and Ong approximately a quarter-century earlier.

No completed all-orders proof of the sharp linear lower bounds was verified during this search.

****Findings:**** F1, F3–F12.

### **Q2. Is the statement already in the OEIS?**

Medium-to-low confidence

****No matching OEIS sequence was identified.****

A007083 enumerates the graphs, not the minimum number of Hamiltonian cycles they contain.

The related entries inspected do not represent the proposed statistic. Indexed searches for the sequence, its middle terms and its progressions produced no matching entry.

However, native OEIS search and history access were repeatedly restricted. The absence of a pending draft, unindexed entry or differently offset sequence has not been conclusively established.

****Findings:**** F2, F16; search rows L01–L12.

### **Q3. Is the statement contradicted anywhere?**

High confidence for inspected sources

****No contradiction to any proposed numerical value was found.****

The most directly relevant source, F1, agrees at all 19 nonempty orders.

The zero at $k=5$ represents an empty class, not the existence of a non-Hamiltonian Barnette graph.

The following apparent discrepancies have other explanations:

| Apparent discrepancy | Explanation |
| --- | --- |
| Larger minima for cyclically 4-connected graphs | Optimization over a smaller class |
| Cubic planar graphs with four Hamiltonian cycles | Not bipartite |
| Cubic bipartite planar examples with sixteen cycles at large orders | Some published constructions have connectivity two |
| Counterexamples reported in Gibbons's follow-up | Counterexamples to proposed proof strategies, not to the enumerated minima |
| Six-cycle general lower bound | A lower bound, not a claim that six is attained at every order |

No independent computational rerun was undertaken, so confidence here refers to agreement of inspected sources, not a fresh verification of all enumerations.

****Findings:**** F1, F4, F8, F9, F12.

### **Q4. Is the object known under another name or in another field?**

High confidence

****Yes. Several equivalent or closely related formulations exist.****

The strongest exact alternative formulation is the dual problem: minimize the number of unordered induced-tree partitions of an Eulerian plane triangulation on $k+2$ vertices.

Other relevant formulations involve connected complements of perfect matchings, cubic polyhedral graphs, spherical Latin bitrades and Pfaffian graph theory.

Repeating the prior-art search with these terms identified quantitative lower bounds and structural results, but no additional source containing the complete proposed numerical sequence.

The Pfaffian formulation yields the general bound of six. The Eulerian-triangulation formulation yields important bounds for restricted classes. The merger formulation supplies general upper-bound constructions attaining both proposed formulas.

****Findings:**** F4, F9–F12, F15–F18.

### **Q5. Is someone working on this now?**

High confidence

****Yes, including work on this exact extremal problem.****

The most directly relevant current activity is the Gibbons repository, whose July 2026 research notes explicitly investigate:

- Minimum Hamiltonian-cycle counts by order.
- The modulo-four dichotomy.
- The uniqueness of prism minimizers.
- The construction of odd-$k$ minimizers.
- Transfer-matrix and reduction approaches to proving the sharp lower bounds.
- Stronger results concerning Hamiltonian cycles through prescribed edges.

This is not merely work on Barnette's conjecture in general. It is work on substantially the same extremal enumeration as the lab's claim.

Separate September–October 2026 work presents a proof of Barnette's conjecture and its mathematical exposition, demonstrating substantial recent activity in the surrounding field.

The continuing status of Gibbons's research after the dated repository notes, and the content of its referenced separate reviewer package, were not established.

****Findings:**** F1, F13, F14, F17.

## **6. Verdict**

# **known-missing**

Provisional with respect to OEIS absence; strong evidence of public prior art.

The entire finite numerical claim is already documented in the independent-appearing Gibbons repository, including an additional term and the same extremal formulas. The retrieved source contains an explicit exhaustive table, reproducible computational methodology and an implementation whose counting convention matches the claim. Older literature establishes several component results and supplies constructions attaining both formulas, although the earliest priority for the complete extremal problem remains unresolved because important Chia–Ong papers were inaccessible. No corresponding OEIS sequence was found, but its absence cannot be certified because native searches and pending-entry history were unavailable. Accordingly, the result is best classified as known-missing rather than not-found.

### **Consequence for the intended OEIS submission**

An OEIS entry is still potentially justified. OEIS records mathematically interesting sequences regardless of whether the underlying results are newly discovered.

I recommend describing the values as independently computed by the lab and already reported in Gibbons's public computational notes, provided the lab's own computation was conducted independently.

The sequence could provisionally be extended to

****Candidate sequence, offset 4****

6, 0, 8, 12, 10, 16, 12, 20, 14, 24, 16, 28, 18, 32, 20, 36, 22, 40, 24, 44, 26

The final term is reported by the external enumeration, not independently recomputed in this search.

The all-orders formula should be labelled conjectural, unless a separate proof of its lower-bound direction is supplied.

## **7. Not covered**

The following limitations prevent this report from being treated as an exhaustive certification of mathematical priority.

| Outstanding item | Limitation | Importance |
| --- | --- | --- |
| Chia–Ong 2000–2002 proceedings chapter | Original full text inaccessible | Critical |
| Chia–Ong 1999 lower-bound paper | Abstract and citations only | Critical |
| Chia–Ong 1999 exact-count paper | Original full text inaccessible | High |
| OEIS native numerical search | Repeated access restrictions | Critical for Q2 |
| OEIS edit history | Access blocked | Critical for Q2 |
| OEIS pending drafts | Not independently accessible | Critical for Q2 |
| OEIS references and cross-references | Relevant visible material inspected, but not every outgoing link exhaustively traversed | Medium |
| zbMATH Open | Native access unsuccessful; indexed substitutes searched | High |
| Google Scholar | Native search blocked | High |
| OpenAlex and Semantic Scholar | No complete forward-citation enumeration obtained | High |
| Citation-chasing saturation | Backward and forward searches incomplete | High |
| Gibbons repository first public date | Commit history not successfully retrieved | High |
| Gibbons reviewer package | Referenced separately; unavailable for inspection | Medium |
| arXiv search results | Broad searches undertaken, but not every record examined | Medium |
| Chia–Ong Figure 3 | Theorem text retrieved; figure not reliably inspected | Medium |
| Flinders graph database | Raw records not downloaded and filtered | Medium |
| House of Graphs | No exhaustive structured database query completed | Medium |
| SeqFan archive | Indexed search, not exhaustive archive traversal | Medium |
| Erdős Problems | Access limitations; no complete negative determination | Low |
| Conference talks and unpublished work | Partial public discovery only | Medium |
| Additional language traditions | Chinese, Japanese, Polish, Czech, Slovak and Hungarian searches not systematically undertaken | Medium |
| Computational verification | No independent rerun of the full graph census or counting programs | High for independent mathematical verification |
| Recent formal proof | Relevant statements inspected; formalization not independently executed or fully audited | Medium |

Some findings have incomplete bibliographic fields because only the accessible record or secondary citation could be verified. No missing DOI, page range or first-publication date has been deliberately reconstructed from conjecture.

The search also cannot establish that the Gibbons repository has no undisclosed connection to Athanor; no such connection was apparent in the inspected public material. No prohibited Athanor or Kudriashov source was relied upon as independent prior art.

All operations were read-only. No contact was made with authors, no account was registered, and no OEIS entry or repository was modified.

****Final assessment:**** The central novelty question has a positive prior-art answer despite the incomplete historical search. The exact finite enumeration, its two progressions, and substantial information about its extremal graphs are already publicly documented. The remaining valuable research question is whether the sharp order-dependent lower bounds admit a general proof and whether Chia and Ong anticipated additional parts of that result in their earlier work.

****End of report.****
