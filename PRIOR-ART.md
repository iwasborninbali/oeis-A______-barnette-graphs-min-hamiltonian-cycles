# Prior art and credit

OEIS searches on 2026-11-13 used `https://oeis.org/search?q=QUERY&fmt=json`; these exact queries returned JSON `null` (zero results): `6,8,12,10,16,12,20,14,24`; `8,12,10,16,12,20,14,24`; `12,10,16,12,20,14,24`; `6,0,8,12,10,16,12,20,14,24`; `Barnette Hamiltonian cycles minimum`. This is a limited search, not a proof of novelty. Queries omit the empty-order convention as well as shift the start. Web search for cubic planar Hamiltonian minima did not locate an exact OEIS match.

[A007083](https://oeis.org/A007083) counts the graphs, not cycles: its terms agree with the source census for 2n=8..46, including the zero for 10. [A103889](https://oeis.org/A103889) records cycle counts for individual prism graphs, which agree for the even prisms here but do not establish class minima. [A007084](https://oeis.org/A007084) and [A007085](https://oeis.org/A007085) count restricted subclasses. [A140986](https://oeis.org/A140986) counts colourings of the cube, not Hamiltonian-cycle minima; [A268283](https://oeis.org/A268283) counts directed cycles in Platonic graphs. These are not matches.

Holton, Manvel and McKay, “Hamiltonian cycles in cubic 3-connected bipartite planar graphs”, J. Combin. Theory B 38 (1985), 279–297, investigates Hamiltonicity of this class; its precise coverage of these minimum counts has not been checked. Brinkmann and McKay, “Fast generation of planar graphs”, MATCH 58 (2007), 323–357, describe plantri's generation. The lab ledger attributes the small census to fable (2026-08-30) and the extended census to vtora (2026-08-31). Earlier work: [Austin Gibbons, Barnette results](https://github.com/AustinBGibbons/barnette/blob/6ac0bfbfced4e15ef8cbf181987081ab35548061/RESULTS.md), commit dated 2026-07-23 and session dated 2026-07-20, reports the same full minimum table through n=46 and extends it to n=48. That table predates the lab ledger dates. Gibbons reports a perfect-matching complement counter and independent cross-checks through n=28, conditional on plantri; we have not replayed that work. Chia and Ong studied Hamiltonian-cycle counts in this class, but their precise overlap remains unchecked.

Full-term and shifted OEIS JSON searches on 2026-11-13 also returned `null` (zero results): `6,0,8,12,10,16,12,20,14,24,16,28,18,32,20,36,22,40,24,44` and `0,8,12,10,16,12,20,14,24,16,28,18,32,20,36,22,40,24,44`.

## Literature search of 29 November 2026 (`athanor-oeis/LITERATURE-SEARCH.md`)

**Claim sheet.** The minimum number of Hamiltonian cycles of a Barnette graph on 2k vertices, k = 4..23:
6, 0, 8, 12, 10, 16, 12, 20, 14, 24, 16, 28, 18, 32, 20, 36, 22, 40, 24, 44. Sentinel (withheld from the agent):
Gibbons's public table (July 2026).

**Passes.** (1) A ChatGPT agent, blind brief: `prior-art/2026-11-29-chatgpt/` (`REPORT.md` verbatim, with
`IDENTIFIERS.md`). It found the sentinel (its F1) and compared the tables: 19 matches of 19 at the nonempty orders,
and one more value there, 26 at 48 vertices. (2) The guide: 16 queries, `prior-art/2026-11-29-guide/`.

**Findings.** Known to us before (see above): A. B. Gibbons's repository `AustinBGibbons/barnette`. From the
agent, not opened by the guide (reports): its counting program counts perfect matchings whose complement is one
cycle, which is our convention; for orders divisible by four the prism is reported as the unique minimiser; papers
of Chia and Ong on lower bounds for the number of Hamiltonian cycles in cubic bipartite planar graphs (not reached
by the agent); Björklund, Kaski and Nederlof; Florek; Pivotto and Royle.

**Verdict: `known-missing`.** The whole table is public in Gibbons's repository, earlier than ours and one order
further; it is not in the OEIS. By the lab's rule 1.2 it is ours to add under the finder's name, with our census as
an independent check for the orders we recompute.

**What follows.** As planned: the independent census for the upper orders first; then a new sequence credited to
Gibbons's computation, with the value at 48 vertices only if we recompute it.

**Limits.** The papers of Chia and Ong were not read by either pass: who first determined the minima for small
orders is unresolved. Google Scholar, Semantic Scholar and MathSciNet not reached.
