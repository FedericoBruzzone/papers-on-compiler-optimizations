# Papers on Compiler Optimizations: Analysis and Transformations

> [!NOTE]
> This repository is updated periodically.
> **Contributions are welcome!**
<!-- The papers up to 1994 should be almost complete. The following years are being added incrementally. -->

This repository curates a _chronologically_ sorted list of influential papers on compiler optimization, starting from the seminal works of 1952. It's an essential resource for students, researchers, and engineers seeking to understand the foundational and critical advancements in compiler design, analysis, and optimization techniques.

The list is the markdown table below. The full bibliographic references are in the [BibTeX file](./papers.bib), and the `BibTeX` column of the table gives the key of each paper's entry.

> [!TIP]
> If you find this repository useful for your research or studies, please consider citing it:
> ```bibtex
> @misc{Bruzzone2025papers,
>   author = {Bruzzone, Federico},
>   title = {Papers on Compiler Optimizations: Analysis and Transformations},
>   about = {A chronologically sorted list of influential papers on compiler optimization, starting from the seminal works of 1952},
>   howpublished = {\url{https://github.com/FedericoBruzzone/papers-on-compiler-optimizations}},
>   note = {GitHub Repository},
>   year = {2025},
> }
> ```

# Table of Papers

**Key for Columns**

Sources :
- A: [Advanced Compiler Design and Implementation](https://dl.acm.org/doi/10.5555/286076)
- D: [Compilers: Principles, Techniques, and Tools](https://dl.acm.org/doi/10.5555/1177220)
- E: [Engineering a Compiler](https://dl.acm.org/doi/book/10.5555/1526330)
- M: Modern Compiler Implementation in [C](https://dl.acm.org/doi/10.5555/550932)/[Java](https://dl.acm.org/doi/10.5555/599718)/[ML](https://dl.acm.org/doi/10.5555/993972)
- O: [Optimizing Compilers for Modern Architectures: A Dependence-Based Approach](https://dl.acm.org/doi/10.5555/502981) 
- S: [Compiler transformations for high-performance computing](https://dl.acm.org/doi/10.1145/197405.197406) - a 1994 survey paper
- R: Found by [Federico Bruzzone](https://federicobruzzone.github.io/) via scraping and filtering the Web (more details in the future 😉)
- F: Found by _contributions_.

Type:
- C: Conference
- J: Journal
- W: Workshop
- B: Book or book chapter
- T: Thesis or technical report
- P: Preprint

Authors: surnames of all the authors

BibTeX: the key of the entry in [papers.bib](./papers.bib)

| Paper Title | Authors | Venue Type | Venue Name | Type | Year | Sources | BibTeX |
|---|---|---|---|---|---|---|---|
| [The problem of simplifying truth functions](https://doi.org/10.1080/00029890.1952.11988183) | Quine | T&F | AMM | J | 1952 | O | `Quine52` |
| [Minimization of Boolean functions](https://doi.org/10.1002/j.1538-7305.1956.tb03835.x) | McCluskey | Bell Labs | Bell System Tech. J. | J | 1956 | O | `McCluskey56` |
| [The FORTRAN automatic coding system](https://doi.org/10.1145/1455567.1455599) | Backus, Beeber, Best, Goldberg, Haibt, Herrick, Nelson, Sayre, Sheridan, Stern, Ziller, Hughes, Nutt | - | WJCC | C | 1957 | - | `Backus57` |
| [On programming of arithmetic operations](https://doi.org/10.1145/368892.368907) | Ershov | ACM | CACM | J | 1958 | R | `Ershov58` |
| [Applications of Boolean matrices to the analysis of flow diagrams](https://doi.org/10.1145/1460299.1460314) | Prosser | ACM | EJCC | C | 1959 | R | `Prosser59` |
| [An algorithm for translating Boolean expressions](https://doi.org/10.1145/321119.321121) | Arden, Galler, Graham | ACM | JACM | J | 1962 | S | `Arden62` |
| [A programming language](https://doi.org/10.1145/1460833.1460872) | Iverson | ACM | AFIPS (SJCC) | C | 1962 | - | `Iverson62` |
| [Store economy in closed operator schemes](https://doi.org/10.1016/0041-5553(63)90176-9) | Lavrov | Elsevier | USSR Comput. Math. Math. Phys. | J | 1962 | R | `Lavrov62` |
| [High speed compilation of efficient object code](https://doi.org/10.1145/365474.365489) | Gear | ACM | CACM | J | 1965 | D | `Gear65` |
| [Peephole optimization](https://doi.org/10.1145/364995.365000) | McKeeman | ACM | CACM | J | 1965 | E | `McKeeman65` |
| [Index Register Allocation](https://doi.org/10.1145/321312.321317) | Horwitz, Karp, Miller, Winograd | ACM | JACM | J | 1966 | E | `Horwitz66` |
| [Analysis of Programs for Parallel Processing](https://doi.org/10.1109/PGEC.1966.264565) | Bernstein | IEEE | TC (TEC) | J | 1966 | O | `Bernstein66` |
| Program optimization | Allen | - | PP | C | 1966 | A, D, E, M, O, S | `Allen66` |
| [Object code optimization](https://doi.org/10.1145/362835.362838) | Lowry, Medlock | ACM | CACM | J | 1969 | A, D, E | `Lowry69` |
| [Optimization of expressions in Fortran](https://doi.org/10.1145/363626.363635) | Busam, Englund | ACM | CACM | J | 1969 | R | `Busam69` |
| [Expression optimization using unary complement operators](http://dx.doi.org/10.1145/800028.808485) | Frailey | ACM | PLDI (SCO) | C | 1970 | E | `Frailey70` |
| [Local optimizations](https://doi.org/10.1145/390013.808484) | Bagwell | ACM | PLDI (SCO) | C | 1970 | E | `Bagwell70` |
| [Detection and parallel execution of independent instructions](https://doi.org/10.1109/T-C.1970.222795) | Tjaden, Flynn | IEEE | TCO | J | 1970 | S | `Tjaden70` |
| [Global common subexpression elimination](https://doi.org/10.1145/800028.808480) | Cocke | ACM | PLDI (SCO) | C | 1970 | D, E, M | `Cocke70` |
| [The Generation of Optimal Code for Arithmetic Expressions](https://doi.org/10.1145/321607.321620) | Sethi, Ullman | ACM | JACM | J | 1970 | D, E, M | `Sethi70` |
| [Control flow analysis](https://doi.org/10.1145/390013.808479) | Allen | ACM | PLDI (SCO) | C | 1970 | D, E | `Allen70` |
| A Basis for Program Optimization | Allen | IFIP | NH | C | 1971 | A, D, E, M, O, S | `Allen71` |
| Parallelism exposure and exploitation in programs | Muraoka | UIUC | PhD Thesis | T | 1971 | R | `Muraoka71` |
| A catalogue of optimizing transformations | Allen, Cocke | - | PH | C | 1972 | A, D, E, M, O, S | `Allen72` |
| [Flow graph reducibility](https://doi.org/10.1145/800152.804919) | Hecht, Ullman | ACM | STOC | C | 1972 | D | `Hecht72` |
| [Use-definition chains with applications](https://doi.org/https://doi.org/10.1016/0096-0551(78)90009-7) | Kennedy | Elsevier | COLA (COMLAN) | C | 1972 | E | `Kennedy78` |
| A global flow analysis algorithm | Kennedy | T&F | JCM | J | 1972 | E | `Kennedy72` |
| [Safety of code motion](https://doi.org/10.1080/00207167208803056) | Kennedy | T&F | JCM | J | 1972 | O | `Kennedy72b` |
| [On the Number of Operations Simultaneously Executable in Fortran-Like Programs and Their Resulting Speedup](https://doi.org/10.1109/T-C.1972.223501) | Kuck, Muraoka, Chen | IEEE | TCO | J | 1972 | D, O | `Kuck72` |
| [Algorithm 430 [H]: Immediate predominators in a directed graph](https://doi.org/10.1145/361532.361566) | Purdom, Moore | ACM | CACM | J | 1972 | R | `Purdom72` |
| [Complete register allocation problems](https://doi.org/10.1145/800125.80404) | Sethi | ACM | STOC | C | 1973 | - | `Sethi73` |
| [Testing flow graph reducibility](https://doi.org/10.1145/800125.804040) | Tarjan | ACM | STOC | C | 1973 | A | `Tarjan73` |
| [A unified approach to global program optimization](https://doi.org/10.1145/512927.512945) | Kildall | ACM | POPL | C | 1973 | A, D, E, M, O, S | `Kildall73` |
| [Fast algorithms for the elimination of common subexpressions](https://link.springer.com/article/10.1007/BF00289078) | Ullman | Springer | Acta Inf. | J | 1973 | A, D, E, O | `Ullman73` |
| [A survey of compiler optimization techniques](https://doi.org/10.1145/800192.805690) | Schneck | ACM | ACM Annual Conf. | C | 1973 | R | `Schneck73` |
| [Interprocedural Analysis and the Information derived by it](https://doi.org/10.1007/BF00264216) | Allen | Springer | Prog. Meth. | J | 1974 | - | `Allen74b` |
| [Register allocation via usage counts](https://doi.org/10.1145/361179.361201) | Freiburghouse | ACM | CACM | J | 1974 | A | `Freiburghouse74` |
| [Analysis of structured programs](https://doi.org/10.1145/800125.804055) | Kosaraju | ACM | STOC | C | 1974 | D | `Kosaraju73` |
| [Characterizations of Reducible Flow Graphs](https://doi.org/10.1145/321832.321835) | Hecht, Ullman | ACM | JACM | J | 1974 | D, E | `Hecht74` |
| [The parallel execution of DO loops](https://doi.org/10.1145/360827.360844) | Lamport | ACM | CACM | J | 1974 | D, O | `Lamport74` |
| Interprocedural Data Flow Analysis | Allen | - | IFIP | J | 1974 | D, O | `Allen74` |
| [Application of lattice algebra to loop optimization](https://doi.org/10.1145/512976.512977) | Fong, Kam, Ullman | ACM | POPL | C | 1975 | - | `Fong75` |
| [Program optimization - theory and practice](https://doi.org/10.1145/390015.808407) | Loveman, Faneuf | ACM | PLDI (SCC) | C | 1975 | - | `Loveman75` |
| Time and parallel processor bounds for linear recurrence systems | Chen, Kuck | IEEE | TCO | J | 1975 | S | `Chen75` |
| [A simple algorithm for global data flow analysis problems](https://doi.org/10.1145/512927.512946) | Hecht, Ullman | SIAM | SICOMP | J | 1975 | A, E, O | `Hecht75` |
| The Design of an Optimizing Compiler | Wulf, Johnsson, Weinstock, Hobbs, Geschke | American Elsevier | Book | B | 1975 | R | `Wulf75` |
| [NP-complete scheduling problems](https://doi.org/10.1016/s0022-0000(75)80008-0) | Ullman | Elsevier | JCSS | J | 1975 | R | `Ullman75` |
| [Program improvement by source to source transformation](http://dx.doi.org/10.1145/800168.811548) | Loveman | ACM | POPL | C | 1976 | - | `Loveman76` |
| [A program data flow analysis procedure](https://doi.org/10.1145/360018.360025) | Allen, Cocke | ACM | CACM | J | 1976 | A | `Allen76` |
| [Recursion analysis for compiler optimization](https://doi.org/10.1145/360336.360341) | Walter | ACM | CACM | J | 1976 | O | `Walter76` |
| [Optimal Code Generation for Expression Trees](https://doi.org/10.1145/321958.321970) | Aho, Johnson | ACM | JACM | J | 1976 | A, D, E | `Aho76b` |
| [A Fast and Usually Linear Algorithm for Global Flow Analysis](https://doi.org/10.1145/321921.321939) | Graham, Wegman | ACM | JACM | J | 1976 | E, O | `Graham76` |
| [Code generation for expressions with common subexpressions](https://doi.org/10.1145/321992.322001) | Aho, Johnson, Ullman | ACM | POPL | C | 1976 | E, S | `Aho76` |
| [Global data flow analysis and iterative algorithms](https://doi.org/10.1145/321921.321938) | Kam, Ullman | ACM | JACM | J | 1976 | E, O | `Kam76` |
| Control and data dependence for program transformations. | Towle | UIUC | PhD Thesis | T | 1976 | R | `Towle76` |
| [Compiler Analysis of the Value Ranges for Variables](https://doi.org/10.1109/TSE.1977.231133) | Harrison | IEEE | TSE | J | 1977 | - | `Harrison77` |
| [On Live-Dead Analysis for Global Data Flow Problems](https://doi.org/10.1145/322017.322027) | Kou | ACM | JACM | J | 1977 | A | `Kou77` |
| [Symbolic evaluation and the global value graph](https://doi.org/10.1145/512950.512961) | Reif, Lewis | ACM | POPL | C | 1977 | A | `Reif77` |
| [High-level data flow analysis](https://doi.org/10.1145/359842.359849) | Rosen | ACM | CACM | J | 1977 | A | `Rosen77` |
| [Abstract interpretation](https://doi.org/10.1145/512950.512973) | Cousot, Cousot | ACM | POPL | C | 1977 | D | `Cousot77` |
| [An algorithm for reduction of operator strength](https://doi.org/10.1145/359863.359888) | Cocke, Kennedy | ACM | CACM | J | 1977 | E | `Cocke77` |
| [A transformation system for developing recursive programs](https://dl.acm.org/doi/10.1145/321992.321996) | Burstall, Darlington | ACM | JACM | J | 1977 | S | `Burstall77` |
| [Arithmetic shifting considered harmful](https://doi.org/10.1145/956641.956647) | Steele | ACM | SIGPLAN Notices | J | 1977 | S | `Steele77` |
| [Monotone data flow analysis frameworks](https://doi.org/10.1007/BF00290339) | Kam, Ullman | Springer | Acta Inf. | J | 1977 | A, D, E, O | `Kam77` |
| Program Improvement by Source-to-Source Transformation | Loveman | ACM | CACM | J | 1977 | D, O | `Loveman77` |
| [An analysis of inline substitution for a structured programming language](https://doi.org/10.1145/359810.359830) | Scheifler | ACM | CACM | J | 1977 | M, S | `Scheifler77` |
| [Program optimization using invariants](https://doi.org/10.1109/TSE.1978.233858) | Katz | IEEE | TSE | J | 1978 | - | `Katz78` |
| [A new method for compiler code generation](https://doi.org/10.1145/512760.512785) | Glanville, Graham | ACM | POPL | C | 1978 | D | `Glanville78` |
| [A practical interprocedural data flow analysis algorithm](https://doi.org/10.1145/359588.359596) | Barth | ACM | CACM | J | 1978 | A, D, E, O | `Barth78` |
| [Data Flow Analysis for Procedural Languages](https://doi.org/10.1145/322123.322135) | Rosen | ACM | JACM | J | 1979 | A | `Rosen79` |
| [Constructing the Call Graph of a Program](https://doi.org/10.1109/TSE.1979.234183) | Ryder | IEEE | TSE | J | 1979 | O | `Ryder79` |
| [Data flow languages](https://doi.org/10.1109/MARK.1979.8817131) | Ackerman | IEEE | MARK | W | 1979 | S | `Ackerman79` |
| Time and parallel processor bounds for Fortran-like loops | Banerjee, Chen, Kuck, Towle | IEEE | TCO | J | 1979 | S | `Chen79` |
| [Unrolling loops in Fortran](https://doi.org/10.1002/spe.4380090307) | Dongarra, Hinds | Wiley | SPE | J | 1979 | S | `Dongarra79` |
| [A fast algorithm for finding dominators in a flowgraph](https://doi.org/10.1145/357062.357071) | Lengauer, Tarjan | ACM | TOPLAS | J | 1979 | A, E, M, O | `Lengauer79` |
| An efficient way to find the side effects of procedural calls and the aliases of variables | Banning | ACM | POPL | C | 1979 | A, D, E, S | `Banning79` |
| [Global optimization by suppression of partial redundancies](https://doi.org/10.1145/359060.359069) | Morel, Renvoise | ACM | CAMC | J | 1979 | A, D, E, O, S | `Morel79` |
| Predicting the effects of optimization on a procedure body | Ball | ACM | PLDI (SCC) | C | 1979 | E, S | `Ball79` |
| Speedup of ordinary programs | Banerjee | UIUC | PhD Thesis | T | 1979 | R | `Banerjee79` |
| [Structural analysis: A new approach to flow analysis in optimizing compilers](https://doi.org/10.1016/0096-0551(80)90007-7) | Sharir | Elsevier | COLA (COMLAN) | C | 1980 | A | `Sharir80` |
| [The design and application of a retargetable peephole optimizer](https://doi.org/10.1145/357094.357098) | Davidson, Fraser | ACM | TOPLAS | J | 1980 | E | `Davidson80` |
| [Data flow supercomputers](https://doi.org/10.1109/MC.1980.1653418) | Dennis | IEEE | Computer | J | 1980 | S | `Dennis80` |
| A composite algorithm for strength reduction and code movement optimization | Dhamdhere, Isaac | Springer | ACIS | J | 1980 | E | `Dhamdhere80` |
| High-speed multiprocessors and compilation techniques | Padua, Kuck, Lawrie | IEEE | TCO | J | 1980 | S | `Padua80` |
| [Interprocedural data flow analysis in the presence of pointers, procedure variables, and label variables](https://doi.org/10.1145/567446.567455) | Weihl | ACM | POPL | C | 1980 | A, E, O | `Weihl80` |
| [Deciding Linear Inequalities by Computing Loop Residues](https://doi.org/10.1145/322276.322288) | Shostak | ACM | JACM | J | 1981 | D | `Shostak81` |
| [A precise inter-procedural data flow algorithm](https://doi.org/10.1145/567532.567556) | Myers | ACM | POPL | C | 1981 | O, S | `Myers81` |
| [Register allocation via coloring](https://doi.org/10.1016/0096-0551(81)90025-5) | Chaitin, Auslander, Chandra, Cocke, Hopkins, Markstein | Elsevier | COLA (COMLAN) | C | 1981 | A, D, E, O, S | `Chaitin81` |
| Reduction of operator strength | Allen, Cocke, Kennedy | NJ | Program flow analysis | J | 1981 | A, E, S | `Allen81` |
| [Dependence graphs and compiler optimizatlons](https://doi.org/10.1145/567532.567555) | Kuck, Kuhn, Padua, Leasure, Wolfe | ACM | POPL | C | 1981 | O, S | `Kuck81b` |
| [On the performance enhancement of paging systems through program analysis and transformations](https://doi.org/10.1109/TC.1981.1675792) | Kuck, Lawrie | IEEE | TCO | J | 1981 | D, S | `Kuck81` |
| A Survey of Data Flow Analysis Techniques | Kennedy | Prentice-Hall | Program Flow Analysis | B | 1981 | R | `Kennedy81` |
| [Using peephole optimization on intermediate code](https://doi.org/10.1145/357153.357155) | Tanenbaum, van Staveren, Stevenson | ACM | TOPLAS | J | 1982 | - | `Tanenbaum82` |
| [Optimizing delayed branches](https://doi.org/10.1145/1014194.800941) | Gross, Hennessy | ACM | MICRO | W | 1982 | D | `Gross82` |
| A composite hoisting-strength reduction transformation for global program optimization part i | Joshi, Dhamdhere | T&F | JCM | J | 1982 | E | `Joshi82` |
| [Optimization of range checking](https://doi.org/10.1145/800230.806986) | Markstein, Cocke, Markstein | ACM | PLDI (SCC) | C | 1982 | E | `Markstein82` |
| [Register allocation and spilling via graph coloring](https://doi.org/10.1145/872726.806984) | Chaitin | ACM | PLDI | C | 1982 | A, D, E, M, O, S | `Chaitin82` |
| Optimizing supercompilers for supercomputers | Wolfe | UIUC | PhD Thesis | T | 1982 | R | `Wolfe82` |
| [Smallest-last ordering and clustering and graph coloring algorithms](https://doi.org/10.1145/2402.322385) | Matula, Beck | ACM | JACM | J | 1983 | - | `Matula83` |
| [Experience with the SETL optimizer](https://doi.org/10.1145/357195.357197) | Freudenberger, Schwartz, Sharir | ACM | TOPLAS | J | 1983 | S | `Freudenberger83` |
| [Postpass Code Optimization of Pipeline Constraints](https://doi.org/10.1145/2166.357217) | Hennessy, Gross | ACM | TOPLAS | J | 1983 | A, E | `Hennessy83` |
| [Conversion of control dependence to data dependence](https://doi.org/10.1145/567067.567085) | Allen, Kennedy, Porterfield, Warren | ACM | POPL | C | 1983 | O, S | `Allen83` |
| Dependence analysis for subscripted variables and its application to program transformations | Allen | Rice University | PhD Thesis | T | 1983 | R | `Allen83b` |
| [Code selection through object code optimization](https://doi.org/10.1145/1780.1783) | Davidson, Fraser | ACM | TOPLAS | J | 1984 | - | `Davidson84c` |
| [Register allocation and exhaustive peephole optimization](https://doi.org/10.1002/spe.4380140906) | Davidson, Fraser | Wiley | SPE | J | 1984 | E | `Davidson84b` |
| [Automatic generation of peephole optimizations](https://doi.org/10.1145/502874.502885) | Davidson, Fraser | ACM | PLDI (SCC) | C | 1984 | E | `Davidson84` |
| Analysis of interprocedural side effects in a parallel programming environment | Callahan, Kennedy | Springer | ICSP | C | 1984 | O | `Callahan87` |
| [Polyvariant mixed computation for analyzer programs](https://doi.org/10.1007/BF00271642) | Bulyonkov | Springer | Acta Inf. | J | 1984 | O | `Bulyonkov84` |
| [Stream processing](https://doi.org/10.1145/800055.802021) | Goldberg, Paige | ACM | LFP | C | 1984 | O | `Goldberg84` |
| [A hierarchical basis for reordering transformations](https://doi.org/10.1145/800017.800539) | Warren | ACM | POPL | C | 1984 | O | `Warren84` |
| [Register allocation by priority-based coloring](https://doi.org/10.1145/502949.502896) | Chow, Hennessy | ACM | PLDI (SCC) | C | 1984 | A, E, O | `Chow84` |
| Automatic loop interchange | Allen, Kennedy | ACM | PLDI (SCC) | C | 1984 | O, S | `Allen84` |
| Efficient computation of flow insensitive interprocedural summary information | Cooper, Kennedy | ACM | PLDI (SCC) | C | 1984 | A, O | `Cooper84` |
| [Program transformations in a denotational setting](https://doi.org/10.1145/3916.3917) | Nielson | ACM | TOPLAS | J | 1985 | - | `Nielson85` |
| [On linearizing parallel code](https://doi.org/10.1145/318593.318636) | Ferrante, Mace | ACM | POPL | C | 1985 | O | `Ferrante85` |
| Distributed execution of functional programs using serial combinators | Hudak, Goldberg | IEEE | TCO | J | 1985 | S | `Hudak85` |
| Strictness analysis-a practical approach | Clack, Peyton Jones | Springer | FPCA | C | 1985 | S | `Clack85` |
| [A linear algorithm for finding dominators in flow graphs and related problems](https://doi.org/10.1145/22145.22166) | Harel | ACM | STOC | C | 1985 | E, M, O | `Harel85` |
| [Advanced compiler optimizations for supercomputers](https://doi.org/10.1145/7902.7904) | Padua, Wolfe | ACM | CACM | J | 1986 | - | `Padua86` |
| [The impact of interprocedural analysis and optimization in the Rn programming environment](https://doi.org/10.1145/6465.6489) | Cooper, Kennedy, Torczon | ACM | TOPLAS (LOPES) | C | 1986 | - | `Cooper86b` |
| Efficient instruction scheduling for a pipelined architecture | Gibbons, Muchnick | ACM | PLDI (SCC) | C | 1986 | A | `Gibbons86` |
| [Efficient symbolic analysis of programs](https://doi.org/https://doi.org/10.1016/0022-0000(86)90031-0) | Reif, Lewis | ACM | JCSS | J | 1986 | A | `Reif86` |
| [Graph-Based Algorithms for Boolean Function Manipulation](https://doi.org/10.1109/TC.1986.1676819) | Bryant | IEEE | TC | J | 1986 | D | `Bryant86` |
| [Loops skewing: The wavefront method revisited](https://doi.org/10.1007/BF01407876) | Wolfe | Springer | JPP | J | 1986 | O | `Wolfe86` |
| [Highly concurrent scalar processing](https://doi.org/10.1145/17356.17401) | Hsu, Davidson | ACM | CAN | J | 1986 | O | `Hsu86` |
| [Multiplication by integer constants](https://doi.org/10.1002/spe.4380160704) | Bernstein | Wiley | SPE | J | 1986 | S | `Bernstein86` |
| [Global register allocation at link time](https://doi.org/10.1145/12276.13338) | Wall | ACM | PLDI | C | 1986 | A, E | `Wall86` |
| [Interprocedural constant propagation](https://doi.org/10.1145/13310.13327) | Callahan, Cooper, Kennedy, Torczon | ACM | PLDI | C | 1986 | A, D, E, O, S | `Callahan86` |
| [Interprocedural optimization: eliminating unnecessary recompilation](https://doi.org/10.1145/12276.13317) | Cooper, Kennedy, Torczon | ACM | CC | C | 1986 | A, E, O | `Cooper86` |
| Interprocedural dependence analysis and parallelization | Burke, Cytron | ACM | PLDI | C | 1986 | O, S | `Burke86` |
| [Effectiveness of a machine-level, global optimizer](https://doi.org/10.1145/12276.13321) | Johnson, Miller | ACM | PLDI (SCC) | C | 1986 | A, E | `Johnson86` |
| [Direct parallelization of call statements](https://doi.org/10.1145/13310.13329) | Triolet, Irigoin, Feautrier | ACM | PLDI (SCC) | C | 1986 | O, S | `Triolet86` |
| Code motion of control structures in high-level languages | Cytron, Lowry, Zadeck | ACM | POPL | C | 1986 | E, M | `Cytron86` |
| [Efficient compilation of linear recursive functions into object level loops](https://doi.org/10.1145/12276.13332) | Harrison, Khoshnevisan | ACM | PLDI (SCC) | C | 1986 | - | `Harrison86` |
| [Automatic inference and fast interpretation of peephole optimization rules](https://doi.org/10.1002/spe.4380171104) | Davidson, Fraser | Wiley | SPE | J | 1987 | E | `Davidson87` |
| [Compiler Algorithms for Synchronization](https://doi.org/10.1109/TC.1987.5009499) | Midkiff, Padua | IEEE | TCO | J | 1987 | O | `Midkiff87` |
| [Automatic decomposition of scientific programs for parallel execution](https://doi.org/10.1145/41625.41631) | Allen, Callahan, Kennedy | ACM | POPL | C | 1987 | O | `Allen87b` |
| [Guided Self-Scheduling: A Practical Scheduling Scheme for Parallel Supercomputers](https://doi.org/10.1109/TC.1987.5009495) | Polychronopoulos, Kuck | IEEE | TCO | J | 1987 | S | `Polychronopoulos87b` |
| Loop coalescing: A compiler transformation for parallel machines | Polychronopoulos | ACM | ICPP | C | 1987 | S | `Polychronopoulos87` |
| Strategies for cache and local memory management by global program transformation | Gannon, Jalby, Gallivan | Springer | ICS | C | 1987 | S | `Gannon87` |
| [The program dependence graph and its use in optimization](https://doi.org/10.1145/24039.24041) | Ferrante, Ottenstein, Warren | ACM | TOPLAS | J | 1987 | A, E, M, O | `Ferrante87` |
| [Automatic translation of Fortran programs to vector form](https://doi.org/10.1145/29873.29875) | Allen, Kennedy | ACM | TOPLAS | J | 1987 | D, O, S | `Allen87` |
| What's In a Name?-or-The Value of Renaming for Parallelism Detection and Storage Allocation | Cytron, Ferrante | - | ICPP | C | 1987 | R | `Cytron87` |
| [Safety consideration for storage allocation optimizations](https://doi.org/10.1145/53990.53991) | Chase | ACM | PLDI | C | 1988 | - | `Chase88` |
| [Efficient and correct execution of parallel programs that share memory](https://doi.org/10.1145/42190.42277) | Shasha, Snir | ACM | TOPLAS (LOPES) | C | 1988 | - | `Shasha88` |
| [On the control dependence in the program dependence graph](https://doi.org/10.1145/322609.322862) | Natour | ACM | CSC | C | 1988 | - | `Natour88` |
| [Resource requirements of dataflow programs](https://dl.acm.org/doi/10.5555/52400.52417) | Culler, Arvind | ACM | ISCA | C | 1988 | - | `Culler88` |
| [Incremental data flow analysis via dominator and attribute update](http://dx.doi.org/10.1145/73560.73584) | Carroll, Ryder | ACM | POPL | C | 1988 | - | `Carroll88` |
| [An efficient approach to data flow analysis in a multiple pass global optimizer](https://doi.org/10.1145/960116.54006) | Jain, Thompson | ACM | PLDI | C | 1988 | A | `Jain88` |
| [A solution to a problem with Morel and Renvoise's ``Global optimization by suppression of partial redundancies''](https://doi.org/10.1145/48022.214509) | Drechsler, Stadel | ACM | TOPLAS | J | 1988 | E | `Drechsler88` |
| [Efficient computation of flow-insensitive interprocedural summary information—a correction](https://doi.org/10.1145/44326.44329) | Cooper, Kennedy | ACM | SIGPLAN Notices | J | 1988 | O | `Cooper88b` |
| [Dependence of multi-dimensional array references](https://doi.org/10.1145/55364.55405) | Wallace | ACM | ICS | C | 1988 | O | `Wallace88` |
| [The importance of direct dependences for automatic parallelization](https://doi.org/10.1145/55364.55404) | Brandes | ACM | ICS | C | 1988 | O | `Brandes88` |
| [Introducing symbolic problem solving techniques in the dependence testing phases of a vectorizer](https://doi.org/10.1145/55364.55403) | Lichnewsky, Thomasset | ACM | ICS | C | 1988 | O | `Lichnewsky88` |
| [Generating sequential code from parallel code](https://doi.org/10.1145/55364.55421) | Ferrante, Mace, Simons | ACM | SC | C | 1988 | O | `Ferrante88` |
| [CRegs: a new kind of memory for referencing arrays and pointers](https://doi.org/10.1109/SUPERC.1988.44673) | Dietz, Chi | ACM | ICS | C | 1988 | - | `Dietz88` |
| Advanced loop optimizations for parallel computers | Polychronopoulos | ACM | ICS | C | 1988 | S | `Polychronopoulos88` |
| An introduction to a formal theory of dependence analysis | Banerjee | Springer | JSC | J | 1988 | S | `Banerjee88` |
| [Analysis of interprocedural side effects in a parallel programming environment](https://doi.org/10.1016/0743-7315(88)90011-1) | Callahan, Kennedy | ACM | ICS | C | 1988 | S | `Callahan88c` |
| Array expansion | Feautrier | ACM | ICS | C | 1988 | S | `Feautrier88` |
| [Loop quantization: A generalized loop unwinding technique](https://doi.org/https://doi.org/10.1016/0743-7315(88)90013-5) | Nicolau | ACM | JPDC | J | 1988 | S | `Nicolau88` |
| Supernode partitioning | Irigoin, Triolet | ACM | PLDI | C | 1988 | S | `Irigoin88` |
| [A fast algorithm for code movement optimisation](https://doi.org/10.1145/51607.51621) | Dhamdhere | ACM | PLDI | C | 1988 | A, E | `Dhamdhere88` |
| Compiling programs for distributed-memory multiprocessors | Callahan, Kennedy | Elsevier | JSC | J | 1988 | O, S | `Callahan88b` |
| [Optimal loop parallelization](https://doi.org/10.1145/53990.54021) | Aiken, Nicolau | ACM | PLDI | C | 1988 | A, E, M, S | `Aiken88` |
| [Software pipelining: an effective scheduling technique for VLIW machines](https://doi.org/10.1145/960116.54022) | Lam | ACM | PLDI | C | 1988 | D, E | `Lam88` |
| The program summary graph and flow-sensitive interprocedual data flow analysis | Callahan | ACM | PLDI | C | 1988 | A, O | `Callahan88d` |
| A framework for determining useful parallelism | Allen, Burke, Cytron, Ferrante, Hsieh | ACM | ICS | C | 1988 | O, S | `Allen88b` |
| An overview of the PTRAN analysis system for multiprocessing | Allen, Burke, Charles, Cytron, Ferrante | Elsevier | JPDC | J | 1988 | D, S | `Allen88` |
| [Efficient interprocedural analysis for program parallelization and restructuring](https://doi.org/10.1145/62116.62125) | Li, Yew | ACM | PPoPP (PPEALS) | C | 1988 | O, S | `Li88` |
| Compiling issues for supercomputers | Girkar, Polychronopoulos | ACM/IEEE | SC | C | 1988 | O, S | `Girkar88` |
| [Minimizing register usage penalty at procedure calls](https://doi.org/10.1145/73141.74849) | Chow | ACM | PLDI | C | 1988 | A, S | `Chow88` |
| Estimating interlock and improving balance for pipelined architectures | Callahan, Cocke, Kennedy | Elsevier | JPDC | J | 1988 | O, S | `Callahan88` |
| [Global value numbers and redundant computations](https://doi.org/10.1145/73560.73562) | Rosen, Wegman, Zadeck | ACM | POPL | C | 1988 | E, O | `Rosen88` |
| [Perfect pipelining: A new loop parallelization technique](https://doi.org/10.1007/3-540-19027-9_15) | Aiken, Nicolau | Springer | ESOP | C | 1988 | A, S | `Aiken88b` |
| Code scheduling and register allocation in large basic blocks | Goodman, Hsu | ACM | SC | C | 1988 | A, E | `Goodman88` |
| [Interprocedural side-effect analysis in linear time](https://doi.org/10.1145/53990.53996) | Cooper, Kennedy | ACM | PLDI | C | 1988 | A, E, O | `Cooper88` |
| A mathematics of arrays | Mullin | Syracuse | PhD Thesis | T | 1988 | - | `Mullin88` |
| [Detecting equality of variables in programs](https://doi.org/10.1145/73560.73561) | Alpern, Wegman, Zadeck | ACM | POPL | C | 1988 | R | `Alpern88` |
| [A technique for summarizing data access and its use in parallelism enhancing transformations](https://doi.org/10.1145/74818.74822) | Balasundaram, Kennedy | ACM | PLDI | C | 1989 | - | `Balasundaram89` |
| [Interprocedural analysis vs. procedure integration](https://doi.org/10.1016/0020-0190(89)90014-8}) | Richardson, Ganapathi | Elsevier | IPL | J | 1989 | - | `Richardson89` |
| Unified management of registers and cache using liveness and cache bypass | Chi, Dietz | ACM | PLDI | C | 1989 | A | `Chi89` |
| A new algorithm for composite hoisting and strength reduction optimisation | Dhamdhere | T&F | JCM | J | 1989 | E | `Dhamdhere89` |
| [Interprocedual data flow testing](https://dl.acm.org/doi/10.1145/75309.75327) | Harrold, Soffa | ACM | SEN | C | 1989 | - | `Harrold89` |
| [Program optimization for instruction caches](https://doi.org/10.1145/68182.68200) | McFarling | ACM | ASPLOS | C | 1989 | A | `McFarling89` |
| [Dependence analysis for pointer variables](https://doi.org/10.1145/73141.74821) | Horwitz, Pfeiffer, Reps | ACM | PLDI | C | 1989 | E | `Horwitz89` |
| [The program dependence graph and vectorization](https://doi.org/10.1145/75277.75278) | Baxter, Bauer | ACM | POPL | C | 1989 | O | `Baxter89` |
| [Achieving high instruction cache performance with an optimizing compiler](https://doi.org/10.1109/ISCA.1989.714559) | Hwu, Chang | ACM | ISCA | C | 1989 | S | `Hwu89` |
| Evaluating the performance of four snooping cache coherency protocols | Eggers, Katz | IEEE | ICSA | C | 1989 | S | `Eggers89` |
| [Scans as primitive parallel operations](https://doi.org/10.1109/12.42122) | Blelloch | IEEE | TCO | J | 1989 | S | `Blelloch89` |
| [Code generation using tree matching and dynamic programming](https://doi.org/10.1145/69558.75700) | Aho, Ganapathi, Tjiang | ACM | TOPLAS | J | 1989 | A, D, E, M | `Aho89` |
| [Register allocation via clique separators](https://doi.org/10.1145/73141.74842) | Gupta, Soffa, Steele | ACM | PLDI | C | 1989 | A, E | `Gupta89` |
| [Fast interprocedual alias analysis](https://doi.org/10.1145/75277.75282) | Cooper, Kennedy | ACM | POPL | C | 1989 | A, E, O, S | `Cooper89` |
| [Coloring heuristics for register allocation](https://doi.org/10.1145/73141.74843) | Briggs, Cooper, Kennedy, Torczon | ACM | PLDI | C | 1989 | A, E, O | `Briggs89` |
| [More iteration space tiling](https://doi.org/10.1145/76263.76337) | Wolfe | ACM/IEEE | SC | C | 1989 | A, S | `Wolfe89` |
| [Data dependence analysis on multi-dimensional array references](https://doi.org/10.1145/318789.318813) | Li, Yew, Zhu | ACM | ICS | C | 1989 | O, S | `Li89` |
| [Spill code minimization techniques for optimizing compliers](https://doi.org/10.1145/73141.74841) | Bernstein, Golumbic, Mansour, Pinter, Goldin, Krawczyk, Nahshon | ACM | PLDI | C | 1989 | A, E | `Bernstein89` |
| [Customization: Optimizing compiler technology for SELF, a dynamically-typed OOP language](https://doi.org/10.1145/74818.74831) | Chambers, Ungar | ACM | PLDI | C | 1989 | O, S | `Chambers89b` |
| [An efficient method of computing static single assignment form](https://doi.org/10.1145/75277.75280) | Cytron, Ferrante, Rosen, Wegman, Zadeck | ACM | POPL | C | 1989 | A, O | `Cytron89` |
| [The value flow graph: A program representation for optimal program transformations](https://doi.org/10.1007/3-540-52592-0_76) | Steffen, Knoop, Rüthing | Springer | ESOP | C | 1990 | - | `Steffen90` |
| [Compiler techniques for data partitioning of sequentially iterated parallel loops](https://doi.org/10.1145/79147.79159) | Hudak, Abraham | ACM | SC | C | 1990 | - | `Hudak90` |
| [Vectorization of tree traversals](https://doi.org/10.1145/77726.255156) | Hernquist | Elsevier | JCP | J | 1990 | - | `Hernquist90` |
| [Loop displacement: an approach for transforming and scheduling loops for parallel execution](https://doi.org/10.1109/SUPERC.1990.130046) | Gupta | ACM | SC | C | 1990 | - | `Gupta90b` |
| [Experience with interprocedural analysis of array side effects](https://dl.acm.org/doi/10.5555/110382.110626) | Havlak, Kennedy | ACM | SC | C | 1990 | - | `Havlak90` |
| [An approach to ordering optimizing transformations](https://doi.org/10.1145/99163.99179) | Whitfield, Soffa | ACM | PPoPP | C | 1990 | A | `Whitfield90` |
| [Register allocation across procedure and module boundaries](https://doi.org/10.1145/93548.93551) | Santhanam, Odnert | ACM | PLDI | C | 1990 | A | `Santhanam90` |
| [Region Scheduling: An Approach for Detecting and Redistributing Parallelism](https://doi.org/10.1109/32.54294) | Gupta, Soffa | IEEE | TSE | J | 1990 | E | `Gupta90` |
| [Constructing the procedure call multigraph](https://doi.org/10.1109/32.54302) | Callahan, Carle, Hall, Kennedy | IEEE | TSE | J | 1990 | O | `Callahan90b` |
| [On the perfect accuracy of an approximate subscript analysis test](https://doi.org/10.1145/255129.255158) | Klappholz, Psarris, Kong | ACM | CAN | J | 1990 | O | `Klappholz90` |
| [Structured dataflow analysis for arrays and its use in an optimizing compiler](https://doi.org/10.1002/spe.4380200203) | Gross, Steenkiste | Wiley | Software: Practice and Experience | J | 1990 | O | `Gross90` |
| Compilation of Haskell array comprehensions for scientific computing | Anderson, Hudak | ACM | PLDI | C | 1990 | S | `Anderson90` |
| [How to read floating point numbers accurately](https://doi.org/10.1145/93548.93557) | Clinger | ACM | PLDI | C | 1990 | S | `Clinger90` |
| [How to print floating-point numbers accurately](https://doi.org/10.1145/93548.93559) | Steele, White | ACM | PLDI | C | 1990 | S | `Steele90` |
| [Profile guided code positioning](https://doi.org/10.1145/93548.93550) | Pettis, Hansen | ACM | PLDI | C | 1990 | S | `Pettis90` |
| Updating distributed variables in local computations | Gerndt | Wiley | SPE | J | 1990 | S | `Gerndt90` |
| [An interval-based approach to exhaustive and incremental interprocedural data-flow analysis](https://doi.org/10.1145/78969.78963) | Burke | ACM | TOPLAS | J | 1990 | E, O | `Burke90` |
| [The priority-based coloring approach to register allocation](https://doi.org/10.1145/88616.88621) | Chow, Hennessy | ACM | TOPLAS | J | 1990 | A, D, E, S | `Chow90` |
| [Improving register allocation for subscripted variables](https://doi.org/10.1145/93548.93553) | Callahan, Carr, Kennedy | ACM | PLDI | C | 1990 | A, E, M, O, S | `Callahan90` |
| [Analysis of pointers and structures](https://doi.org/10.1145/93542.93585) | Chase, Wegman, Zadeck | ACM | PLDI | C | 1990 | A, E | `Chase90` |
| Loop distribution with arbitrary control flow | Kennedy, McKinley | ACM | PLDI | C | 1990 | O, S | `Kennedy90` |
| [Graph coloring register allocation for processors with multi-register operands](https://doi.org/10.1145/93548.93552) | Nickerson | ACM | PLDI | C | 1990 | A, E | `Nickerson90` |
| [Index domain alignment: minimizing cost of cross-referencing between distributed arrays](https://doi.org/10.1109/fmpc.1990.89493) | Li, Chen | IEEE | Frontiers | C | 1990 | R | `Li90` |
| [On optimal parallelization of arbitrary loops](https://doi.org/10.1016/0743-7315(91)90118-S) | Schwiegelshohn, Gasperoni, Ebcioğlu | Elsevier | JPDC | J | 1991 | - | `Schwiegelshohn91` |
| [On the adequacy of dependence-based representations for programs with heaps](https://doi.org/10.1007/3-540-54415-1_55) | Pfeiffer, Selke | Springer | TACS | C | 1991 | - | `Pfeiffer91` |
| [Program optimization and parallelization using idioms](http://dx.doi.org/10.1145/99583.99597) | Pinter, Pinter | ACM | POPL | C | 1991 | - | `Pinter91` |
| [Automatic construction of sparse data flow evaluation graphs](http://dx.doi.org/10.1145/99583.99594) | Choi, Cytron, Ferrante | ACM | POPL | C | 1991 | - | `Choi91` |
| [Compiler optimizations for Fortran D on MIMD distributed-memory machines](https://doi.org/10.1145/125826.125886) | Hiranandani, Kennedy, Tseng | ACM | SC | C | 1991 | - | `Hiranandani91` |
| [Register allocation via hierarchical graph coloring](https://doi.org/10.1145/113446.113462) | Callahan, Koblenz | ACM | PLDI | C | 1991 | A | `Callahan91` |
| [Circular scheduling: a new technique to perform software pipelining](https://doi.org/10.1145/113445.113464) | Jain | ACM | PLDI | C | 1991 | A | `Jain91` |
| [Efficient DAG construction and heuristic calculation for instruction scheduling](https://doi.org/10.1145/123465.123482) | Smotherman, Krishnamurthy, Aravind, Hunnicutt | ACM | MICRO | W | 1991 | E | `Smotherman91` |
| [Software prefetching](https://doi.org/10.1145/106972.106979) | Callahan, Kennedy, Porterfield | ACM | ASPLOS | C | 1991 | O | `Callahan91b` |
| [Compiling global name-space parallel loops for distributed execution](https://doi.org/10.1109/71.97901) | Koelbel, Mehrotra | IEEE | TPDS | J | 1991 | O | `Koelbel91` |
| An implementation of interprocedural bounded regular section analysis | Havlak, Kennedy | ACM | TPDS | J | 1991 | O | `Havlak91` |
| Limits of instruction-level parallelism | Wall | ACM | ASPLOS | C | 1991 | S | `Wall91` |
| [Uniform techniques for loop optimization](https://doi.org/10.1145/109025.109108) | Pugh | ACM | ICS | C | 1991 | S | `Pugh91` |
| [A data locality optimizing algorithm](https://doi.org/10.1145/113445.113449) | Wolf, Lam | ACM | PLDI | C | 1991 | A, D, M, O | `Wolf91b` |
| [Constant propagation with conditional branches](https://doi.org/10.1145/103135.103136) | Wegman, Zadeck | ACM | TOPLAS | J | 1991 | A, E, M, O, S | `Wegman91` |
| [Efficient and exact data dependence analysis](https://doi.org/10.1145/113446.113447) | Maydan, Hennessy, Lam | ACM | PLDI | C | 1991 | A, D, O | `Maydan91` |
| [Efficiently computing static single assignment form and the control dependence graph](https://doi.org/10.1145/115372.115320) | Cytron, Ferrante, Rosen, Wegman, Zadeck | ACM | TOPLAS | J | 1991 | A, D, E, M, O | `Cytron91` |
| [Global instruction scheduling for superscalar machines](https://doi.org/10.1145/113446.113466) | Bernstein, Rodeh | ACM | PLDI | C | 1991 | A, D, E | `Bernstein91` |
| [Practical adaption of the global optimization algorithm of Morel and Renvoise](https://doi.org/10.1145/103135.214520) | Dhamdhere | ACM | TOPLAS | J | 1991 | A, E | `Dhamdhere91` |
| [The cache performance and optimizations of blocked algorithms](https://doi.org/10.1145/106972.106981) | Lam, Rothberg, Wolf | ACM | ASPLOS | C | 1991 | A, D | `Lam91` |
| [A loop transformation theory and an algorithm to maximize parallelism](https://doi.org/10.1109/71.97902) | Wolf, Lam | IEEE | TPDS | J | 1991 | O, S | `Wolf91` |
| [Dataflow analysis of array and scalar references](https://doi.org/10.1007/BF01407931) | Feautrier | Springer | JPP | J | 1991 | A, S | `Feautrier91` |
| [Optimization of array accesses by collective loop transformations](https://doi.org/10.1145/109025.109077) | Sarkar, Gao | ACM | SC | C | 1991 | D, O | `Sarkar91` |
| Interprocedural transformations for parallel code generation | Hall, Kennedy, McKinley | ACM/IEEE | SC | C | 1991 | O, S | `Hall91` |
| [Practical dependence testing](https://doi.org/10.1145/113445.113448) | Goff, Kennedy, Tseng | ACM | PLDI | C | 1991 | A, O | `Goff91` |
| [Procedure merging with instruction caches](https://doi.org/10.1145/113446.113452) | McFarling | ACM | PLDI | C | 1991 | A, S | `McFarling91` |
| [An experiment with inline substitution](https://doi.org/10.1002/spe.4380210604) | Cooper, Hall, Torczon | Wiley | SPE | J | 1991 | E, S | `Cooper91` |
| [Scanning polyhedra with DO loops](https://doi.org/10.1145/109626.109631) | Ancourt, Irigoin | ACM | PPoPP | C | 1991 | R | `Ancourt91` |
| [Non-unimodular transformations of nested loops](https://doi.org/10.1109/SUPERC.1992.236692) | Ramanujam | ACM | SC | C | 1992 | - | `Ramanujam92` |
| [A general framework for iteration-reordering loop transformations](https://doi.org/10.1145/143103.143132) | Sarkar, Thekkath | ACM | PLDI | C | 1992 | - | `Sarkar92` |
| [A program integration algorithm that accommodates semantics-preserving transformations](https://doi.org/10.1145/131736.131756) | Yang, Horwitz, Reps | ACM | TOSEM | J | 1992 | - | `Yang92` |
| [The transitive closure of control dependence: The iterated join](https://doi.org/10.1145/151333.151337) | Weiss | ACM | TOPLAS (LOPLAS) | J | 1992 | - | `Weiss92` |
| [Abstract description of pointer data structures: an approach for improving the analysis and optimization of imperative programs](https://doi.org/10.1145/151640.151644) | Hummel, Hendren, Nicolau | ACM | TOPLAS (LOPLAS) | J | 1992 | - | `Hummel92` |
| [Abstractions for recursive pointer data structures: improving the analysis and transformation of imperative programs](https://doi.org/10.1145/143095.143138) | Hendren, Hummel, Nicolau | ACM | PLDI | C | 1992 | - | `Hendren92` |
| [Generalized dominators and post-dominators](http://dx.doi.org/10.1145/143165.143216) | Gupta | ACM | POPL | C | 1992 | - | `Gupta92` |
| [A comprehensive approach to parallel data flow analysis](https://doi.org/10.1145/143369.143415) | Lee, Ryder | ACM | ICS | C | 1992 | A | `Lee92` |
| Integrating scalar optimization and parallelization | Tjiang, Wolf, Lam, Pieper, Hennessy | Springer | LCPC | C | 1992 | A | `Tjiang92b` |
| [Sharlit—a tool for building optimizers](https://doi.org/10.1145/143103.143120) | Tjiang, Hennessy | ACM | PLDI | C | 1992 | A | `Tjiang92` |
| [How to analyze large programs efficiently and informatively](https://doi.org/10.1145/143103.143135) | Dhamdhere, Rosen, Zadeck | ACM | PLDI | C | 1992 | A | `Dhamdhere92` |
| Compiler code transformations for superscalar-based high performance systems | Mahlke, Chen, Gyllenhaal, Hwu | IEEE | SC | C | 1992 | A | `Mahlke92` |
| [Engineering a simple, efficient code-generator generator](https://doi.org/10.1145/151640.151642) | Fraser, Hanson, Proebsting | ACM | TOPLAS (LOPLAS) | J | 1992 | D | `Fraser92` |
| [Some efficient solutions to the affine scheduling problem. I. One-dimensional time](https://doi.org/10.1007/BF01407835) | Feautrier | Springer | JPP | J | 1992 | D | `Feautrier92` |
| [Some efficient solutions to the affine scheduling problem. Part II. Multidimensional time](https://doi.org/10.1007/BF01379404) | Feautrier | Springer | JPP | J | 1992 | D | `Feautrier92b` |
| [Avoiding unconditional jumps by code replication](https://doi.org/10.1145/143095.143144) | Mueller, Whalley | ACM | PLDI | C | 1992 | E | `Mueller92` |
| [Rematerialization](https://doi.org/10.1145/143103.143143) | Briggs, Cooper, Torczon | ACM | PLDI | C | 1992 | E | `Briggs92b` |
| [Coloring register pairs](https://doi.org/10.1145/130616.130617) | Briggs, Cooper, Torczon | ACM | TOPLAS (LOPLAS) | J | 1992 | E | `Briggs92` |
| Optimizing for parallelism and data locality | Kennedy, McKinley | ACM | SC | C | 1992 | O | `Kennedy92` |
| Maximizing loop parallelism and improving data locality via loop fusion and distribution | Kennedy, McKinley | ACM | LCPC | W | 1992 | O | `Kennedy93` |
| [Beyond induction variables](https://doi.org/10.1145/143103.143131) | Wolfe | ACM | PLDI | C | 1992 | O | `Wolfe92b` |
| [Efficient call graph analysis](https://doi.org/10.1145/151640.151643) | Hall, Kennedy | ACM | TOPLAS (LOPLAS) | J | 1992 | O | `Hall92` |
| [A safe approximate algorithm for interprocedural aliasing](https://doi.org/10.1145/143095.143137) | Landi, Ryder | ACM | PLDI | C | 1992 | O | `Landi92` |
| [Relaxing SIMD control flow constraints using loop transformations](https://doi.org/10.1145/143103.143133) | von Hanxleden, Kennedy | ACM | PLDI | C | 1992 | S | `Hanxleden92` |
| [Unexpected side effects of inline substitution: a case study](https://doi.org/10.1145/130616.130619) | Cooper, Hall, Torczon | ACM | TOPLAS (LOPLAS) | J | 1992 | S | `Cooper92` |
| [Eliminating false positives using the omega test](https://doi.org/10.1145/143103.143129) | Pugh, Wonnacott | ACM | PLDI | C | 1992 | A, D, O | `Pugh92b` |
| [Lazy code motion](https://doi.org/10.1145/143103.143136) | Knoop, Rüthing, Steffen | ACM | PLDI | C | 1992 | A, D, E | `Knoop92` |
| [Software support for speculative loads](https://doi.org/10.1145/143365.143484) | Rogers, Li | ACM | ASPLOS | C | 1992 | A, E | `Rogers92` |
| [A practical algorithm for exact array dependence analysis](https://doi.org/10.1145/135226.135233) | Pugh | ACM | CACM | J | 1992 | O, S | `Pugh92` |
| [Array privatization for parallel execution of loops](https://doi.org/10.1145/143369.143426) | Li | ACM | ICS | C | 1992 | O, S | `Li92` |
| [The power test for data dependence](https://doi.org/10.1109/71.159042) | Wolfe, Tseng | IEEE | TPDS | J | 1992 | A, S | `Wolfe92` |
| [Eliminating branches using a superoptimizer and the GNU C compiler](https://doi.org/10.1145/143095.143146) | Granlund, Kenner | ACM | PLDI | C | 1992 | E, S | `Granlund92` |
| [Design and evaluation of a compiler algorithm for prefetching](https://doi.org/10.1145/143371.143488) | Mowry, Lam, Gupta | ACM | ASPLOS | C | 1992 | D, O | `Mowry92` |
| [Data dependence and data-flow analysis of arrays](https://doi.org/10.1007/3-540-57502-2_63) | Maydan, Amarasinghe, Lam | Springer | LCPC | C | 1992 | - | `Maydan93b` |
| [An efficient resource-constrained global scheduling technique for superscalar and VLIW processors](https://doi.org/10.1145/144965.145000) | Moon, Ebcioğlu | ACM | MICRO | W | 1992 | - | `Moon92` |
| [Access normalization: loop restructuring for NUMA compilers](https://doi.org/10.1145/143371.143541) | Li, Pingali | ACM | ASPLOS | C | 1992 | - | `Li92b` |
| [Phase Ordering of Register Allocation and Instruction Scheduling](https://doi.org/10.1007/978-1-4471-3501-2_9) | Freudenberger, Ruttenberg | Springer | Code Generation Workshop | W | 1992 | R | `Freudenberger92` |
| [Advanced compiler optimizations for sparse computations](https://doi.org/10.1145/169627.169765) | Bik, Wijshoff | ACM | SC | C | 1993 | - | `Bik93` |
| [Access normalization: loop restructuring for NUMA computers](https://doi.org/10.1145/161541.159766) | Li, Pingali | ACM | TOCS | J | 1993 | - | `Li93` |
| [On the conversion of indirect to direct recursion](https://doi.org/10.1145/176454.176510) | Kaser, Ramakrishnan, Pawagi | ACM | TOPLAS (LOPLAS) | J | 1993 | - | `Kaser93` |
| [A practical data flow framework for array reference analysis and its use in optimizations](http://dx.doi.org/10.1145/155090.155097) | Duesterwald, Gupta, Soffa | ACM | PLDI | C | 1993 | - | `Duesterwald93` |
| [Using lifetime predictors to improve memory allocation performance](http://dx.doi.org/10.1145/155090.155108) | Barrett, Zorn | ACM | PLDI | C | 1993 | - | `Barrett93` |
| [Data flow analysis for parallel programs](https://doi.org/10.1145/170791.170853) | Ito, Zaafrani | ACM | CSC | C | 1993 | - | `Ito93` |
| [Dependence-based program analysis](https://doi.org/10.1145/155090.155098) | Johnson, Pingali | ACM | PLDI | C | 1993 | A | `Johnson93` |
| [A variation of Knoop, Rüthing, and Steffen's lazy code motion](https://doi.org/10.1145/152819.152823) | Drechsler, Stadel | ACM | PLDI | C | 1993 | E | `Drechsler93` |
| [Lazy strength reduction](https://www.clear.rice.edu/comp512/Lectures/Papers/Knoop-LazyStrengthReduction.pdf) | Knoop | C&H | JPL | J | 1993 | A, E | `Knoop93` |
| Collective loop fusion for array contraction | Gao, Olsen, Sarkar, Thekkath | Springer | LCPC | C | 1993 | O | `Gao93` |
| [Interprocedural constant propagation: an empirical study](https://doi.org/10.1145/176454.176526) | Metzger, Stroud | ACM | TOPLAS (LOPLAS) | J | 1993 | O | `Metzger93` |
| Symbolic analysis: A basis for parallelization, optimization, and scheduling of programs | Haghighat, Polychronopoulos | Springer | LCPC | W | 1993 | O | `Haghighat93` |
| [Array-data flow analysis and its use in array privatization](https://doi.org/10.1145/158511.158515) | Maydan, Amarasinghe, Lam | ACM | POPL | C | 1993 | S | `Maydan93` |
| [Automatic array alignment in data-parallel programs](https://doi.org/10.1145/158511.158517) | Chatterjee, Gilbert, Schreiber, Teng | ACM | POPL | C | 1993 | S | `Chatterjee93` |
| Global optimizations for parallelism and locality on scalable parallel machines | Anderson, Lam | ACM | PLDI | C | 1993 | S | `Anderson93` |
| [Instruction-Level Parallel Processing: History, Overview, and Perspective](https://doi.org/10.1007/978-1-4615-3200-2_3) | Rau, Fisher | Springer | JSC | J | 1993 | S | `Rau93` |
| [A practical system for intermodule code optimization at link-time](https://web.stanford.edu/class/cs343/resources/om.pdf) | Srivastava | C&H | JPL | J | 1993 | A | `Srivastava93` |
| Loop-level parallelism in numeric and symbolic programs | Larus | IEEE | TPDS | J | 1993 | S | `Larus93` |
| [Orchestrating interactions among parallel computations](https://doi.org/10.1145/173262.155100) | Graham, Lucco, Sharp | ACM | PLDI | C | 1993 | S | `Graham93` |
| The superblock: an effective technique for VLIW and superscalar compilation | Hwu, Mahlke, Chen, Chang, Warter, Bringmann, Ouellette, Hank, Kiyohara, Haab, Holm, Lavery | Springer | JSC | J | 1993 | S | `Hwu93` |
| [Optimizing array bound checks using flow analysis](https://doi.org/10.1145/176454.176507) | Gupta | ACM | PLDI | C | 1993 | A, E | `Gupta93` |
| [Register allocation with instruction scheduling](https://doi.org/10.1145/173262.155114) | Pinter | ACM | PLDI | C | 1993 | A, E | `Pinter93` |
| [A methodology for procedure cloning](https://doi.org/10.1016/0096-0551(93)90005-L) | Cooper, Hall, Kennedy | Elsevier | COLA (COMLAN) | J | 1993 | A, O, S | `Cooper93` |
| [Efficient flow-sensitive interprocedural computation of pointer-induced aliases and side effects](https://doi.org/10.1145/158511.158639) | Choi, Burke, Carini | ACM | POPL | C | 1993 | E, O, S | `Choi93` |
| [Automatic array privatization](https://dl.acm.org/doi/10.5555/645671.665384) | Tu, Padua | Springer | LCPC | W | 1993 | O, S | `Tu93` |
| [Interprocedural modification side effect analysis with pointer aliasing](https://doi.org/10.1145/155090.155102) | Landi, Ryder, Zhang | ACM | PLDI | C | 1993 | M, S | `Landi93` |
| [Branch prediction for free](https://doi.org/10.1145/155090.155119) | Ball, Larus | ACM | PLDI | C | 1993 | A, M | `Ball93` |
| [Automatic program parallelization](https://doi.org/10.1109/5.214548) | Banerjee, Eigenmann, Nicolau, Padua | IEEE | Proc. IEEE | J | 1993 | R | `Banerjee93` |
| [Loop parallelization in the polytope model](https://doi.org/10.1007/3-540-57208-2_28) | Lengauer | Springer | CONCUR | C | 1993 | R | `Lengauer93` |
| [The essence of compiling with continuations](https://doi.org/10.1145/173262.155113) | Flanagan, Sabry, Duba, Felleisen | ACM | PLDI | C | 1993 | R | `Flanagan93` |
| [Enabling unimodular transformations](https://doi.org/10.1109/SUPERC.1994.344341) | Sass, Mutka | ACM | SC | C | 1994 | - | `Sass94` |
| [Compiler optimizations for improving data locality](https://doi.org/10.1145/195470.195557) | Carr, McKinley, Tseng | ACM | ASPLOS | C | 1994 | - | `Carr94c` |
| [The revival transformation](https://doi.org/10.1145/174675.178043) | Feigen, Klappholz, Casazza, Xue | ACM | PLDI | C | 1994 | - | `Feigen94` |
| [The range test: a dependence test for symbolic, non-linear expressions](https://dl.acm.org/doi/10.5555/602770.602858) | Blume, Eigenmann | ACM | SC | C | 1994 | - | `Blume94` |
| [Link-time optimization of address calculation on a 64-bit architecture](https://doi.org/10.1145/178243.178248) | Srivastava, Wall | ACM | PLDI | C | 1994 | A, R | `Srivastava94` |
| [Effective partial redundancy elimination](https://doi.org/10.1145/178243.178257) | Briggs, Cooper | ACM | PLDI | C | 1994 | A, R | `Briggs94b` |
| [Partial dead code elimination](https://doi.org/10.1145/773473.178256) | Knoop, Rüthing, Steffen | ACM | PLDI | C | 1994 | A, R | `Knoop94` |
| [A general data dependence test for dynamic, pointer-based data structures](https://doi.org/10.1145/178243.178262) | Hummel, Hendren, Nicolau | ACM | PLDI | C | 1994 | A | `Hummel94` |
| Instruction scheduling over regions: A framework for scheduling across basic blocks | Mahadevan, Ramakrishnan | Springer | CC | C | 1994 | A, R | `Mahadevan94` |
| [Value dependence graphs: representation without taxation](https://doi.org/10.1145/174675.177907) | Weise, Crew, Ernst, Steensgaard | ACM | POPL | C | 1994 | A | `Weise94` |
| [Zero-cost range splitting](https://doi.org/10.1145/773473.178420) | Kurlander, Fischer | ACM | PLDI | C | 1994 | E, R | `Kurlander94` |
| [Reducing branch costs via branch alignment](https://doi.org/10.1145/381792.195553) | Calder, Grunwald | ACM | OSR | J | 1994 | E | `Calder94` |
| [Improving the ratio of memory operations to floating-point operations in loops](https://doi.org/10.1145/197320.197366) | Carr, Kennedy | ACM | TOPLAS | J | 1994 | M, R | `Carr94b` |
| [Optimizing multi-method dispatch using compressed dispatch tables](https://doi.org/10.1145/191081.191117) | Amiel, Gruber, Simon | ACM | OOPSLA | C | 1994 | M | `Amiel94` |
| [Improving the accuracy of static branch prediction using branch correlation](https://doi.org/10.1145/381792.195549) | Young, Smith | ACM | ASPLOS | C | 1994 | M | `Young94` |
| [A compiler framework for restructuring data declarations to enhance cache and TLB effectiveness](https://dl.acm.org/citation.cfm?id=782188) | Bacon, Chow, Ju, Muthukumar, Sarkar | IEEE | CASCON | C | 1994 | S | `Bacon94b` |
| [False sharing and spatial locality in multiprocessor caches](https://doi.org/10.1109/12.286299) | Torrellas, Lam, Hennessy | IEEE | TCO | J | 1994 | S | `Torrellas94` |
| Reassociation and strength reduction | Markstein, Markstein, Zadeck | ACM | SCO | C | 1994 | S | `Markstein94` |
| The alignment-distribution graph | Chatterjee, Gilbert, Schreiber | Springer | LCPC | W | 1994 | S | `Chatterjee94` |
| [Improvements to graph coloring register allocation](https://doi.org/10.1145/177492.177575) | Briggs, Cooper, Torczon | ACM | TOPLAS | J | 1994 | A, E, M, R | `Briggs94` |
| [Context-sensitive interprocedural points-to analysis in the presence of function pointers](https://doi.org/10.1145/178243.178264) | Emami, Ghiya, Hendren | ACM | PLDI | C | 1994 | D, E | `Emami94` |
| [Interprocedural may-alias analysis for pointers: beyond k-limiting](https://doi.org/10.1145/178243.178263) | Deutsch | ACM | PLDI | C | 1994 | A, E | `Deutsch94` |
| [Scalar replacement in the presence of conditional control flow](https://doi.org/10.1002/spe.4380240104) | Carr, Kennedy | Wiley | SPE | J | 1994 | E, O, R | `Carr94` |
| [A strategy for array management in local memory](https://doi.org/10.1007/bf01582075) | Eisenbeis, Jalby, Windheiser, Bodin | Springer | Mathematical Programming | J | 1994 | R | `Eisenbeis94` |
| [Division by invariant integers using multiplication](https://doi.org/10.1145/178243.178249) | Granlund, Montgomery | ACM | PLDI | C | 1994 | R | `Granlund94` |
| [Optimal Code Motion: Theory and Practice](https://doi.org/10.1145/183432.183443) | Knoop, Rüthing, Steffen | ACM | TOPLAS | J | 1994 | R | `Knoop94b` |
| [A singular loop transformation framework based on non-singular matrices](https://doi.org/10.1007/bf02577874) | Li, Pingali | Springer | JPP | J | 1994 | R | `Li94` |
| [Register allocation over the program dependence graph](https://doi.org/10.1145/178243.178427) | Norris, Pollock | ACM | PLDI | C | 1994 | R | `Norris94` |
| [A unifying framework for iteration reordering transformations](https://doi.org/10.1109/ICAPP.1995.472180) | Kelly, Pugh | IEEE | ICA3PP | C | 1995 | - | `Kelly95` |
| Corpus-based static branch prediction | Calder, Grunwald, Lindsay, Martin, Mozer, Zorn | ACM | PLDI | C | 1995 | A | `Calder95` |
| [Resource-Constrained Software Pipelining](https://doi.org/10.1109/71.476167) | Aiken, Nicolau, Novack | IEEE | TPDS | J | 1995 | A, R | `Aiken95` |
| [Elimination of redundant array subscript range checks](https://doi.org/10.1145/223428.207160) | Kolte, Wolfe | ACM | PLDI | C | 1995 | A, R | `Kolte95` |
| [Improving balanced scheduling with compiler optimizations that increase instruction-level parallelism](https://doi.org/10.1145/223428.207132) | Lo, Eggers | ACM | PLDI | C | 1995 | A, R | `Jack95` |
| [Accurate static branch prediction by value range propagation](https://doi.org/10.1145/207110.207117) | Patterson | ACM | PLDI | C | 1995 | A, R | `Patterson95` |
| [Tile size selection using cache organization and data layout](https://doi.org/10.1145/207110.207162) | Coleman, McKinley | ACM | PLDI | C | 1995 | E, R | `Coleman95` |
| [Combining analyses, combining optimizations](https://doi.org/10.1145/201059.201061) | Click, Cooper | ACM | TOPLAS | J | 1995 | E, R | `Click95b` |
| [Global code motion/global value numbering](https://doi.org/10.1145/207110.207154) | Click | ACM | PLDI | C | 1995 | E, R | `Click95` |
| [A linear time algorithm for placing φ-nodes](https://doi.org/10.1145/199448.199464) | Sreedhar, Gao | ACM | POPL | C | 1995 | O | `Sreedhar95` |
| [Interprocedural partial redundancy elimination and its application to distributed memory compilation](https://doi.org/10.1145/207110.207157) | Agrawal, Saltz, Das | ACM | PLDI | C | 1995 | R | `Agrawal95` |
| [An optimal instruction scheduler for superscalar processor](https://doi.org/10.1109/71.372778) | Chou, Chung | IEEE | TPDS | J | 1995 | R | `Chou95` |
| [The power of assignment motion](https://doi.org/10.1145/207110.207150) | Knoop, Rüthing, Steffen | ACM | PLDI | C | 1995 | R | `Knoop95` |
| [Unrolling-based optimizations for modulo scheduling](https://doi.org/10.1109/micro.1995.476842) | Lavery, Hwu | IEEE | MICRO | C | 1995 | R | `Lavery95` |
| [A hierarchical approach to instruction-level parallelization](https://doi.org/10.1007/bf02577783) | Novack, Nicolau | Springer | JPP | J | 1995 | R | `Novack95` |
| [Beyond unimodular transformations](https://doi.org/10.1007/bf01206273) | Ramanujam | Springer | JSC | J | 1995 | R | `Ramanujam95` |
| [Software pipelining](https://doi.org/10.1145/212094.212131) | Allan, Jones, Lee, Allan | ACM | CSUR | J | 1995 | R | `Allan95` |
| [A simple graph-based intermediate representation](https://doi.org/10.1145/202530.202534) | Click, Paleczny | ACM | IR Workshop | W | 1995 | R | `Click95c` |
| [Points-to analysis in linear time](https://doi.org/10.1145/237721.237727) | Steensgaard | ACM | POPL | C | 1996 | D | `Steensgaard96` |
| Aggressive loop unrolling in a retargetable, optimizing compiler | Davidson, Jinturkar | Springer | CC | C | 1996 | E, R | `Davidson96` |
| [Iterated register coalescing](https://doi.org/10.1145/229542.229546) | George, Appel | ACM | TOPLAS | J | 1996 | E, M, R | `George96` |
| [Improving data locality with loop transformations](https://doi.org/10.1145/233561.233564) | McKinley, Carr, Tseng | ACM | TOPLAS | J | 1996 | E, O, R | `McKinley96` |
| [Array Data Flow Analysis for Load-Store Optimizations in Fine-Grain Architectures](https://doi.org/10.1007/bf03356757) | Bodík, Gupta | Springer | JPP | J | 1996 | R | `Bodik96` |
| [Combining optimization for cache and instruction-level parallelism](https://doi.org/10.1109/pact.1996.552672) | Carr | IEEE | PACT | C | 1996 | R | `Carr96` |
| [Improving software pipelining with unroll-and-jam](https://doi.org/10.1109/hicss.1996.495462) | Carr, Ding, Sweany | IEEE | HICSS | C | 1996 | R | `Carr96b` |
| [Optimal and Near-optimal Global Register Allocation Using 0-1 Integer Programming](https://doi.org/10.1002/(sici)1097-024x(199608)26:8%3C929::aid-spe40%3E3.0.co;2-t) | Goodwin, Wilken | Wiley | SPE | J | 1996 | R | `Goodwin96` |
| [Transformations for imperfectly nested loops](https://doi.org/10.1145/369028.369051) | Kodukula, Pingali | IEEE | SC | C | 1996 | R | `Kodukula96` |
| [Loop induction variable canonicalization in parallelizing compilers](https://doi.org/10.1109/pact.1996.554033) | Liu, Lo, Chow | IEEE | PACT | C | 1996 | R | `Liu96` |
| [Compiler-based prefetching for recursive data structures](https://doi.org/10.1145/237090.237190) | Luk, Mowry | ACM | ASPLOS | C | 1996 | R | `Luk96` |
| [Iterative Modulo Scheduling](https://doi.org/10.1007/bf03356742) | Rau | Springer | JPP | J | 1996 | R | `Rau96` |
| [On the removal of anti and output dependences](https://doi.org/10.1109/asap.1996.542829) | Calland, Darte, Robert, Vivien | IEEE | ASAP | C | 1996 | R | `Calland96` |
| [Mapping affine loop nests](https://doi.org/10.1016/s0167-8191(96)00049-x) | Dion, Robert | Elsevier | Parallel Computing | J | 1996 | R | `Dion96` |
| [Identifying loops using DJ graphs](https://doi.org/10.1145/236114.236115) | Sreedhar, Gao, Lee | ACM | TOPLAS | J | 1996 | R | `Sreedhar96` |
| [Automatic parallelization in the polytope model](https://doi.org/10.1007/3-540-61736-1_44) | Feautrier | Springer | The Data Parallel Programming Model | B | 1996 | R | `Feautrier96` |
| [Software pipelining showdown: optimal vs. heuristic methods in a production compiler](https://doi.org/10.1145/231379.231385) | Ruttenberg, Gao, Stoutchinin, Lichtenstein | ACM | PLDI | C | 1996 | R | `Ruttenberg96` |
| [Maximizing parallelism and minimizing synchronization with affine transforms](https://doi.org/10.1145/263699.263719) | Lim, Lam | ACM | POPL | C | 1997 | D | `Lim97` |
| [Fast and accurate flow-insensitive points-to analysiS](https://doi.org/10.1145/263699.263703) | Shapiro, Horwitz | ACM | PLDI | C | 1997 | E | `Shapiro97` |
| Register promotion in C programs | Lu, Cooper | ACM | PLDI | C | 1997 | E, R | `Lu97` |
| [Efficient procedure mapping using cache line coloring](https://doi.org/10.1145/258916.258931) | Hashemi, Kaeli, Calder | ACM | PLDI | C | 1997 | E | `Hashemi97` |
| [Spill code minimization via interference region spilling](https://doi.org/10.1145/258916.258941) | Bergner, Dahl, Engebretsen, O'Keefe | ACM | PLDI | C | 1997 | E, R | `Bergner97` |
| Aggressive inlining | Ayers, Schooler, Gottlieb | ACM | PLDI | C | 1997 | E, R | `Ayers97` |
| [Optimal weighted loop fusion for parallel programs](https://doi.org/10.1145/258492.258520) | Megiddo, Sarkar | ACM | SPAA | C | 1997 | O | `Megiddo97` |
| [Near-optimal intraprocedural branch alignment](https://doi.org/10.1145/258915.258932) | Young, Johnson, Smith, Karger | ACM | PLDI | C | 1997 | E, M | `Young97` |
| [Value numbering](https://doi.org/10.1002/(sici)1097-024x(199706)27:6%3C701::aid-spe104%3E3.0.co;2-0) | Briggs, Cooper, Simpson | Wiley | SPE | J | 1997 | A, E, R | `Briggs97` |
| [Efficient instruction scheduling using finite state automata](https://doi.org/10.1007/bf02700047) | Bala, Rubin | Springer | JPP | J | 1997 | R | `Bala97` |
| [Interprocedural conditional branch elimination](https://doi.org/10.1145/258915.258929) | Bodík, Gupta, Soffa | ACM | PLDI | C | 1997 | R | `Bodik97` |
| [Partial dead code elimination using slicing transformations](https://doi.org/10.1145/258915.258930) | Bodík, Gupta | ACM | PLDI | C | 1997 | R | `Bodik97b` |
| [Unroll-and-jam using uniformly generated sets](https://doi.org/10.1109/micro.1997.645832) | Carr, Guan | IEEE | MICRO | C | 1997 | R | `Carr97` |
| [Using integer linear programming for instruction scheduling and register allocation in multi-issue processors](https://doi.org/10.1016/s0898-1221(97)00184-3) | Chang, Chen, King | Elsevier | Computers & Mathematics with Applications | J | 1997 | R | `Chang97` |
| [A new algorithm for partial redundancy elimination based on SSA form](https://doi.org/10.1145/258915.258940) | Chow, Chan, Kennedy, Liu, Lo, Tu | ACM | PLDI | C | 1997 | R | `Chow97` |
| [Interprocedural array remapping](https://doi.org/10.1109/pact.1997.644011) | Cierniak, Li | IEEE | PACT | C | 1997 | R | `Cierniak97` |
| [Code compression](https://doi.org/10.1145/258915.258947) | Ernst, Evans, Fraser, Proebsting, Lucco | ACM | PLDI | C | 1997 | R | `Ernst97` |
| [Partial redundancy elimination driven by a cost-benefit analysis](https://doi.org/10.1109/iccsse.1997.599882) | Horspool, Ho | IEEE | ICCSSE | C | 1997 | R | `Horspool97` |
| [Data-centric multi-level blocking](https://doi.org/10.1145/258915.258946) | Kodukula, Ahmed, Pingali | ACM | PLDI | C | 1997 | R | `Kodukula97` |
| [Principled strength reduction](https://doi.org/10.1007/978-0-387-35264-0_14) | Liu | Springer | IFIP TC2 Working Conf. | C | 1997 | R | `Liu97` |
| [Parallelizing nonnumerical code with selective scheduling and software pipelining](https://doi.org/10.1145/267959.269966) | Moon, Ebcioğlu | ACM | TOPLAS | J | 1997 | R | `Moon97` |
| [Nesting of reducible and irreducible loops](https://doi.org/10.1145/262004.262005) | Havlak | ACM | TOPLAS | J | 1997 | R | `Havlak97` |
| [An approach for exploring code improving transformations](https://doi.org/10.1145/267959.267960) | Whitfield, Soffa | ACM | TOPLAS | J | 1997 | R | `Whitfield97` |
| [Plugging anti and output dependence removal techniques into loop parallelization algorithm](https://doi.org/10.1016/s0167-8191(96)00108-1) | Calland, Darte, Robert, Vivien | Elsevier | Parallel Computing | J | 1997 | R | `Calland97` |
| [A new algorithm for scalar register promotion based on SSA form](https://doi.org/10.1145/277650.277656) | Sastry, Ju | ACM | PLDI | C | 1998 | E | `Sastry98` |
| [Register promotion by sparse partial redundancy elimination of loads and stores](https://doi.org/10.1145/277650.277659) | Lo, Chow, Kennedy, Liu, Tu | ACM | PLDI | C | 1998 | E, R | `Lo98` |
| [Cost-optimal code motion](https://doi.org/10.1145/295656.295664) | Hailperin | ACM | TOPLAS | J | 1998 | E, R | `Hailperin98` |
| International Conference on Compiler Construction | Cooper, Simpson | Springer | CC | C | 1998 | E | `Cooper98` |
| [Complete removal of redundant expressions](https://doi.org/10.1145/277652.277653) | Bodík, Gupta, Soffa | ACM | PLDI | C | 1998 | E, R | `Bodik98` |
| [Using integer sets for data-parallel program analysis and optimization](https://doi.org/10.1145/277652.277721) | Adve, Mellor-Crummey | ACM | PLDI | C | 1998 | O | `Adve98` |
| [Live range splitting in a graph coloring register allocator](https://doi.org/10.1007/bfb0026430) | Cooper, Taylor Simpson | Springer | CC | C | 1998 | R | `Cooper98b` |
| [Optimization of Machine Descriptions for Efficient Use](https://doi.org/10.1023/a:1018750515365) | Gyllenhaal, Hwu, Rau | Springer | JPP | J | 1998 | R | `Gyllenhaal98` |
| [A general algorithm for tiling the register level](https://doi.org/10.1145/277830.277859) | Jiménez, Llabería, Fernández, Morancho | ACM | ICS | C | 1998 | R | `Jimenez98` |
| [Performance evaluation of tiling for the register level](https://doi.org/10.1109/hpca.1998.650564) | Jimenez, Llaberia, Fernandez | IEEE | HPCA | C | 1998 | R | `Jimenez98b` |
| [Improving locality using loop and data transformations in an integrated framework](https://doi.org/10.1109/micro.1998.742790) | Kandemir, Choudhary, Ramanujam, Banerjee | IEEE | MICRO | C | 1998 | R | `Kandemir98` |
| [Strength reduction via SSAPRE](https://doi.org/10.1007/bfb0026428) | Kennedy, Chow, Dahl, Liu, Lo, Streich | Springer | CC | C | 1998 | R | `Kennedy98` |
| [Transformations for improving data access locality in non-perfectly nested loops](https://doi.org/10.1109/pact.1998.727267) | Kulkarni | IEEE | PACT | C | 1998 | R | `Kulkarni98` |
| [Quantifying the Multi-Level Nature of Tiling Interactions](https://doi.org/10.1023/a:1018782528453) | Mitchell, Högstedt, Carter, Ferrante | Springer | JPP | J | 1998 | R | `Mitchell98` |
| [All Structured Programs Have Small Tree Width and Good Register Allocation](https://doi.org/10.1006/inco.1997.2697) | Thorup | Elsevier | Information and Computation | J | 1998 | R | `Thorup98` |
| [Quality and speed in linear-scan register allocation](https://doi.org/10.1145/277652.277714) | Traub, Holloway, Smith | ACM | PLDI | J | 1998 | R | `Traub98` |
| [Combining Loop Transformations Considering Caches and Scheduling](https://doi.org/10.1023/a:1018754616274) | Wolf, Maydan, Chen | Springer | JPP | J | 1998 | R | `Wolf98` |
| [Using algebraic transformations to optimize expression evaluation in scientific code](https://doi.org/10.1109/pact.1998.727284) | Zory, Coelho | IEEE | PACT | C | 1998 | R | `Zory98` |
| [Array SSA form and its use in parallelization](https://doi.org/10.1145/268946.268956) | Knobe, Sarkar | ACM | POPL | C | 1998 | R | `Knobe98` |
| [Code generation in the polytope model](https://doi.org/10.1109/pact.1998.727179) | Griebl, Lengauer, Wetzel | IEEE | PACT | C | 1998 | R | `Griebl98` |
| [Concurrent SSA form in the presence of mutual exclusion](https://doi.org/10.1109/icpp.1998.708506) | Novillo, Unrau, Schaeffer | IEEE | ICPP | C | 1998 | R | `Novillo98` |
| [Bidirectional data flow analysis: myths and reality](https://doi.org/10.1145/606666.606676) | Khedker, Dhamdhere | ACM | SIGPLAN Notices | J | 1999 | A | `Khedker99` |
| [An affine partitioning algorithm to maximize parallelism and minimize communication](https://doi.org/10.1145/305138.305197) | Lim, Cheong, Lam | ACM | SC | C | 1999 | D | `Lim99` |
| [Interprocedural pointer alias analysis](https://doi.org/10.1145/325478.325519) | Hind, Burke, Carini, Choi | ACM | TOPLAS | J | 1999 | E | `Hind99` |
| [Dominators in linear time](https://doi.org/10.1137/S0097539797317263) | Alstrup, Harel, Lauridsen, Thorup | SIAM | SICOMP | J | 1999 | E | `Alstrup99` |
| [The Partial Reverse If-Conversion Framework for Balancing Control Flow and Predication](https://doi.org/10.1023/a:1018787007582) | August, Hwu, Mahlke | Springer | JPP | J | 1999 | R | `August99` |
| [Optimal code selection in DAGs](https://doi.org/10.1145/292540.292562) | Ertl | ACM | POPL | C | 1999 | R | `Ertl99` |
| [A Matrix-Based Approach to Global Locality Optimization](https://doi.org/10.1006/jpdc.1999.1552) | Kandemir, Choudhary, Ramanujam, Banerjee | Elsevier | JPDC | J | 1999 | R | `Kandemir99` |
| [An integer linear programming approach for optimizing cache locality](https://doi.org/10.1145/305138.305247) | Kandemir, Banerjee, Choudhary, Ramanujam, Ayguadé | ACM | ICS | C | 1999 | R | `Kandemir99b` |
| [Partial redundancy elimination in SSA form](https://doi.org/10.1145/319301.319348) | Kennedy, Chan, Liu, Lo, Tu, Chow | ACM | TOPLAS | J | 1999 | R | `Kennedy99` |
| [Nonsingular Data Transformations: Definition, Validity, and Applications](https://doi.org/10.1023/a:1018744411700) | O’Boyle, Knijnenburg | Springer | JPP | J | 1999 | R | `OBoyle99` |
| [Augmenting loop tiling with data alignment for improved cache performance](https://doi.org/10.1109/12.752655) | Panda, Nakamura, Dutt, Nicolau | IEEE | TCO | J | 1999 | R | `Panda99` |
| [Linear scan register allocation](https://doi.org/10.1145/330249.330250) | Poletto, Sarkar | ACM | TOPLAS | J | 1999 | R | `Poletto99` |
| [New tiling techniques to improve cache temporal locality](https://doi.org/10.1145/301618.301668) | Song, Li | ACM | PLDI | C | 1999 | R | `Song99` |
| [Translating Out of Static Single Assignment Form](https://doi.org/10.1007/3-540-48294-6_13) | Sreedhar, Ju, Gillies, Santhanam | Springer | SAS | C | 1999 | R | `Sreedhar99` |
| [Partial Dead Code Elimination Using Extended Value Graph](https://doi.org/10.1007/3-540-48294-6_12) | Takimoto, Harada | Springer | SAS | C | 1999 | R | `Takimoto99` |
| [LaTTe: a Java VM just-in-time compiler with fast and efficient register allocation](https://doi.org/10.1109/pact.1999.807503) | Yang, Moon, Park, Lee, Lee, Park, Chung, Kim, Ebcioglu, Altman | IEEE | PACT | C | 1999 | R | `Yang99` |
| [Optimizing for reduced code space using genetic algorithms](https://doi.org/10.1145/315253.314414) | Cooper, Schielke, Subramanian | ACM | LCTES | W | 1999 | R | `Cooper99` |
| [Predicated static single assignment](https://doi.org/10.1109/pact.1999.807561) | Carter, Simon, Calder, Carter, Ferrante | IEEE | PACT | C | 1999 | R | `Carter99` |
| [Scalable context-sensitive flow analysis using instantiation constraints](https://doi.org/10.1145/358438.349332) | Fähndrich, Rehof, Das | ACM | PLDI | C | 2000 | D | `Fahndrich00` |
| Unification-based pointer analysis with directional assignments | Das | ACM | PLDI | C | 2000 | E | `Das00` |
| [Fast greedy weighted fusion](https://doi.org/10.1145/335231.335244) | Kennedy | ACM | ICS | C | 2000 | O, R | `Kennedy00` |
| [Synthesizing transformations for locality enhancement of imperfectly-nested loop nests](https://doi.org/10.1145/335231.335245) | Ahmed, Mateev, Pingali | ACM | ICS | C | 2000 | R | `Ahmed00` |
| [ABCD: Eliminating Array Bounds Checks on Demand](https://doi.org/10.1145/349299.349342) | Bodík, Gupta, Sarkar | ACM | PLDI | C | 2000 | R | `Bodik00` |
| [Improving Memory Traffic by Assembly-Level Exploitation of Reuses for Vector Registers](https://doi.org/10.1023/a:1008134522009) | Chang, Chen, Sheu | Springer | JSC | J | 2000 | R | `Chang00` |
| [Compiler techniques for code compaction](https://doi.org/10.1145/349214.349233) | Debray, Evans, Muth, De Sutter | ACM | TOPLAS | J | 2000 | R | `Debray00` |
| [An automatic object inlining optimization and its evaluation](https://doi.org/10.1145/358438.349344) | Dolby, Chien | ACM | PLDI | J | 2000 | R | `Dolby00` |
| [Automated cache optimizations using CME driven diagnosis](https://doi.org/10.1145/335231.335262) | Ghosh, Martonosi, Malik | ACM | ICS | C | 2000 | R | `Ghosh00` |
| [Data relation vectors: a new abstraction for data optimizations](https://doi.org/10.1109/pact.2000.888347) | Kandemir, Ramanujam | IEEE | PACT | C | 2000 | R | `Kandemir00` |
| [Partial Redundancy Elimination on Predicated Code](https://doi.org/10.1007/978-3-540-45099-3_14) | Knoop, Collard, Ju | Springer | SAS | C | 2000 | R | `Knoop00` |
| [Compilation Techniques for Multimedia Processors](https://doi.org/10.1023/a:1007507005174) | Krall, Lelait | Springer | JPP | J | 2000 | R | `Krall00` |
| [Exploiting superword level parallelism with multimedia instruction sets](https://doi.org/10.1145/349299.349320) | Larsen, Amarasinghe | ACM | PLDI | C | 2000 | R | `Larsen00` |
| [Fusion-based register allocation](https://doi.org/10.1145/353926.353929) | Lueh, Gross, Adl-Tabatabai | ACM | TOPLAS | J | 2000 | R | `Lueh00` |
| [Optimizing memory usage in the polyhedral model](https://doi.org/10.1145/365151.365152) | Quilleré, Rajopadhye | ACM | TOPLAS | J | 2000 | R | `Quillere00` |
| [Advanced Scalarization of Array Syntax](https://doi.org/10.1007/3-540-46423-9_15) | Roth | Springer | CC | C | 2000 | R | `Roth00` |
| [Sparse code motion](https://doi.org/10.1145/325694.325715) | Rüthing, Knoop, Steffen | ACM | POPL | C | 2000 | R | `Ruthing00` |
| [A Vectorizing Compiler for Multimedia Extensions](https://doi.org/10.1023/a:1007559022013) | Sreraman, Govindarajan | Springer | JPP | J | 2000 | R | `Sreraman00` |
| [Optimal instruction scheduling using integer programming](https://doi.org/10.1145/349299.349318) | Wilken, Liu, Heffernan | ACM | PLDI | C | 2000 | R | `Wilken00` |
| [Transforming loops to recursion for multi-level memory hierarchies](https://doi.org/10.1145/349299.349323) | Yi, Adve, Kennedy | ACM | PLDI | C | 2000 | R | `Yi00` |
| [Simple Generation of Static Single-Assignment Form](https://doi.org/10.1007/3-540-46423-9_8) | Aycock, Horspool | Springer | CC | C | 2000 | R | `Aycock00` |
| [The store-load address table and speculative register promotion](https://doi.org/10.1145/360128.360152) | Postiff, Greene, Mudge | ACM | MICRO | C | 2000 | R | `Postiff00` |
| [Efficient and safe-for-space closure conversion](https://doi.org/10.1145/345099.345125) | Shao, Appel | ACM | TOPLAS | J | 2000 | R | `Shao00` |
| [Data prefetch mechanisms](https://doi.org/10.1145/358923.358939) | VanderWiel, Lilja | ACM | CSUR | J | 2000 | R | `VanderWiel00` |
| [Monotonic evolution: an alternative to induction variable substitution for dependence analysis](https://doi.org/10.1145/377792.377809) | Wu, Cohen, Hoeflinger, Padua | ACM | ICS | C | 2001 | D | `Wu01` |
| [Blocking and array contraction across arbitrarily nested loops using affine partitioning](https://doi.org/10.1145/568014.379586) | Lim, Liao, Lam | ACM | PPoPP | C | 2001 | D, R | `Lim01` |
| [Ultra-fast Aliasing Analysis using CLA: A Million Lines of C Code in a Second](https://doi.org/10.1145/381694.378855) | Heintze, Tardieu | ACM | PLDI | C | 2001 | D | `Heintze01` |
| [A simple, fast dominance algorithm](https://www.cs.tufts.edu/~nr/cs257/archive/keith-cooper/dom14.pdf) | Cooper, Harvey, Kennedy | Wiley | SPE | J | 2001 | E, O | `Cooper01b` |
| [Operator Strength Reduction](https://doi.org/10.1145/504709.504710) | Cooper, Simpson, Vick | ACM | TOPLAS | J | 2001 | A, E, R | `Cooper01` |
| [An Efficient Semi-Hierarchical Array Layout](https://doi.org/10.1007/978-1-4757-3337-2_2) | Drakenberg, Lundevall, Lisper | Springer | ICCA | C | 2001 | - | `Drakenberg01` |
| [Optimal spilling for CISC machines with few registers](https://doi.org/10.1145/378795.378854) | Appel, George | ACM | PLDI | C | 2001 | R | `Appel01` |
| [Eliminating redundancies in sum-of-product array computations](https://doi.org/10.1145/377792.377807) | Deitz, Chamberlain, Snyder | ACM | ICS | C | 2001 | R | `Deitz01` |
| [Improving effective bandwidth through compiler enhancement of global cache reuse](https://doi.org/10.1109/ipdps.2001.924975) | Ding, Kennedy | IEEE | IPDPS | C | 2001 | R | `Ding01` |
| [Minimum register instruction sequence problem: revisiting optimal code generation for DAGs](https://doi.org/10.1109/ipdps.2001.924962) | Govindarajan, Yang, Amaral, Zhang, Gao | IEEE | IPDPS | C | 2001 | R | `Govindarajan01` |
| [Partial redundancy elimination for access path expressions](https://doi.org/10.1002/spe.371) | Hosking, Nystrom, Whitlock, Cutts, Diwan | Wiley | SPE | J | 2001 | R | `Hosking01` |
| [Increasing temporal locality with skewing and recursive blocking](https://doi.org/10.1145/582034.582077) | Jin, Mellor-Crummey, Fowler | ACM | SC | C | 2001 | R | `Jin01` |
| [A layout-conscious iteration space transformation technique](https://doi.org/10.1109/tc.2001.970571) | Kandemir, Ramanujam, Choudhary, Banerjee | IEEE | TCO | J | 2001 | R | `Kandemir01` |
| [Array Unification: A Locality Optimization Technique](https://doi.org/10.1007/3-540-45306-7_18) | Kandemir | Springer | CC | C | 2001 | R | `Kandemir01b` |
| [Static and dynamic locality optimizations using integer linear programming](https://doi.org/10.1109/tpds.2001.1184186) | Kandemir, Banerjee, Choudhary, Ramanujam, Ayguade | IEEE | TPDS | J | 2001 | R | `Kandemir01c` |
| [Data-Centric Transformations for Locality Enhancement](https://doi.org/10.1023/a:1011172104768) | Kodukula, Pingali | Springer | JPP | J | 2001 | R | `Kodukula01` |
| [Lifetime-sensitive modulo scheduling in a production environment](https://doi.org/10.1109/12.910814) | Llosa, Ayguade, Gonzalez, Valero, Eckhardt | IEEE | TCO | J | 2001 | R | `Llosa01` |
| [Dual-Issue Scheduling for Binary Trees with Spills and Pipelined Loads](https://doi.org/10.1137/s009753979834610x) | Meleis | SIAM | SIAM Journal on Computing | J | 2001 | R | `Meleis01` |
| [Comparing and combining read miss clustering and software prefetching](https://doi.org/10.1109/pact.2001.953310) | Pai, Adve | IEEE | PACT | C | 2001 | R | `Pai01` |
| [Optimized Unrolling of Nested Loops](https://doi.org/10.1023/a:1012246031671) | Sarkar | Springer | JPP | J | 2001 | R | `Sarkar01` |
| [Loop peeling based on quasi-invariance/induction variables](https://doi.org/10.1007/bf03160270) | Song, Glück, Futamura | EDP Sciences | Wuhan University Journal of Natural Sciences | J | 2001 | R | `Song01` |
| The static single information form | Ananian | MIT | Master Thesis | T | 2001 | R | `Ananian01` |
| [Loop optimization for a class of memory-constrained computations](https://doi.org/10.1145/377792.377814) | Cociorva, Wilkins, Lam, Baumgartner, Ramanujam, Sadayappan | ACM | ICS | C | 2001 | R | `Cociorva01` |
| The Java HotSpot Server Compiler | Paleczny, Vick, Click | USENIX | JVM | C | 2001 | R | `Paleczny01` |
| [Symbolic pointer analysis](https://doi.org/10.1109/iccad.2002.1167527) | Zhu | IEEE | ICCAD | C | 2002 | D | `Zhu02` |
| [Automatic Intra-Register Vectorization for the Intel® Architecture](https://doi.org/10.1023/a:1014230429447) | Bik, Girkar, Grey, Tian | Springer | JPP | J | 2002 | R | `Bik02` |
| [Tiling and Memory Reuse for Sequences of Nested Loops](https://doi.org/10.1007/3-540-45706-2_34) | Bouchebaba, Coelho | Springer | Euro-Par | C | 2002 | R | `Bouchebaba02` |
| [A faster optimal register allocator](https://doi.org/10.1109/micro.2002.1176254) | Fu, Wilken | IEEE | MICRO | C | 2002 | R | `Fu02` |
| [A sparse algorithm for predicated global value numbering](https://doi.org/10.1145/512529.512536) | Gargi | ACM | PLDI | C | 2002 | R | `Gargi02` |
| [Register tiling in nonrectangular iteration spaces](https://doi.org/10.1145/567097.567101) | Jiménez, Llabería, Fernández | ACM | TOPLAS | J | 2002 | R | `Jimenez02` |
| [Denali: A Goal-Directed Superoptimizer](https://doi.org/10.1145/512529.512566) | Joshi, Nelson, Randall | ACM | PLDI | C | 2002 | R | `Joshi02` |
| [Unroll-based copy elimination for enhanced pipeline scheduling](https://doi.org/10.1109/tc.2002.1032620) | Kim, Moon, Park, Ebcioglu | IEEE | TCO | J | 2002 | R | `Kim02` |
| [Preference-directed graph coloring](https://doi.org/10.1145/512529.512535) | Koseki, Komatsu, Nakatani | ACM | PLDI | C | 2002 | R | `Koseki02` |
| [Increasing and detecting memory address congruence](https://doi.org/10.1109/pact.2002.1105970) | Larsen, Witchel, Amarasinghe | IEEE | PACT | C | 2002 | R | `Larsen02` |
| [Composing dataflow analyses and transformations](https://doi.org/10.1145/503272.503298) | Lerner, Grove, Chambers | ACM | POPL | C | 2002 | R | `Lerner02` |
| [Linear Scan Register Allocation in the Context of SSA Form and Register Constraints](https://doi.org/10.1007/3-540-45937-5_17) | Mössenböck, Pfeiffer | Springer | CC | C | 2002 | R | `Mossenbock02` |
| [On loops, dominators, and dominance frontiers](https://doi.org/10.1145/570886.570887) | Ramalingam | ACM | TOPLAS | J | 2002 | F | `Ramalingam02` |
| [Handling irreducible loops: optimized node splitting versus DJ-graphs](https://doi.org/10.1145/567097.567098) | Unger, Mueller | ACM | TOPLAS | J | 2002 | R | `Unger02` |
| [Achieving Scalable Locality with Time Skewing](https://doi.org/10.1023/a:1015460304860) | Wonnacott | Springer | JPP | J | 2002 | R | `Wonnacott02` |
| [Adaptive Optimizing Compilers for the 21st Century](https://doi.org/10.1023/a:1015729001611) | Cooper, Subramanian, Torczon | Springer | JSC | J | 2002 | R | `Cooper02` |
| [Compiler-directed instruction cache leakage optimization](https://doi.org/10.1109/micro.2002.1176251) | Zhang, Hu, Degalahal, Kandemir, Vijaykrishnan, Irwin | IEEE | MICRO | C | 2002 | R | `Zhang02` |
| [Static load classification for improving the value predictability of data-cache misses](https://doi.org/10.1145/543552.512556) | Burtscher, Diwan, Hauswirth | ACM | PLDI | C | 2002 | R | `Burtscher02` |
| [Data Layout Optimizations for Variable Coefficient Multigrid](https://doi.org/10.1007/3-540-47789-6_67) | Kowarschik, Rüde, Weiß | Springer | ICCS | C | 2002 | R | `Kowarschik02` |
| [Design and evaluation of compiler algorithms for pre-execution](https://doi.org/10.1145/605432.605415) | Kim, Yeung | ACM | ASPLOS | C | 2002 | R | `Kim02b` |
| [Register Allocation by Optimal Graph Coloring](https://doi.org/10.1007/3-540-36579-6_3) | Andersson | Springer | CC | C | 2003 | R | `Andersson03` |
| [Code Compaction of Matching Single-Entry Multiple-Exit Regions](https://doi.org/10.1007/3-540-44898-5_23) | Chen, Li, Gupta | Springer | SAS | C | 2003 | R | `Chen03` |
| [Reasoning About Program Transformations: Imperative Programming and Flow of Data](https://doi.org/10.1007/b97654) | Collard | Springer | Book | B | 2003 | F | `Collard03` |
| [Code optimization for code compression](https://doi.org/10.1109/cgo.2003.1191555) | Drinic, Kirovski, Vo | IEEE | CGO | C | 2003 | R | `Drinic03` |
| [An efficient code generation technique for tiled iteration spaces](https://doi.org/10.1109/tpds.2003.1239870) | Goumas, Athanasaki, Koziris | IEEE | TPDS | J | 2003 | R | `Goumas03` |
| [Minimum register instruction sequencing to reduce register spills in out-of-order issue superscalar architectures](https://doi.org/10.1109/tc.2003.1159750) | Govindarajan, Yang, Amaral, Zhang, Gao | IEEE | TCO | J | 2003 | R | `Govindarajan03` |
| [Graph Coloring vs. Optimal Register Allocation for Optimizing Compilers](https://doi.org/10.1007/978-3-540-45213-3_26) | Hirnschrott, Krall, Scholz | Springer | JMLC | C | 2003 | R | `Hirnschrott03` |
| [Register Allocation Based on a Reference Flow Analysis](https://doi.org/10.1007/978-3-540-40018-9_26) | Kim, Lee | Springer | APLAS | C | 2003 | R | `Kim03` |
| [Constant Propagation on Predicated Code](https://doi.org/10.3217/jucs-009-08-0829) | Knoop, Rüthing | TU Graz | Journal of universal computer science | J | 2003 | R | `Knoop03` |
| [Spill code minimization by spill code motion](https://doi.org/10.1109/pact.2003.1238009) | Koseki, Komatsu, Nakatani | IEEE | PACT | C | 2003 | R | `Koseki03` |
| [Inter-procedural loop fusion, array contraction and rotation](https://doi.org/10.1109/pact.2003.1238008) | Ng, Kulkarni, Li, Cox, Bobholz | IEEE | PACT | C | 2003 | R | `Ng03` |
| [Register Allocation by Proof Transformation](https://doi.org/10.1007/3-540-36575-3_27) | Ohori | Springer | ESOP | C | 2003 | R | `Ohori03` |
| [Tiling, block data layout, and memory hierarchy performance](https://doi.org/10.1109/tpds.2003.1214317) | Park, Hong, Prasanna | IEEE | TPDS | J | 2003 | R | `Park03` |
| [Experimental evaluation and improvements to linear scan register allocation](https://doi.org/10.1002/spe.533) | Sagonas, Stenman | Wiley | SPE | J | 2003 | R | `Sagonas03` |
| [Exploiting Superword-Level Locality in Multimedia Extension Architectures](http://www.jilp.org/vol5/v5paper4.pdf) | Shin, Chame, Hall | JILP | J. Instr. Level Parallelism | J | 2003 | R | `Shin03` |
| [Bitwidth aware global register allocation](https://doi.org/10.1145/604131.604139) | Tallam, Gupta | ACM | POPL | C | 2003 | R | `Tallam03` |
| [Loop Transformations for Reducing Data Space Requirements of Resource-Constrained Applications](https://doi.org/10.1007/3-540-44898-5_22) | Unnikrishnan, Chen, Kandemir, Karakoy, Kolcu | Springer | SAS | C | 2003 | R | `Unnikrishnan03` |
| [Optimizing program locality through CMEs and GAs](https://doi.org/10.1109/pact.2003.1238003) | Vera, Abella, Gonzalez, Llosa | IEEE | PACT | C | 2003 | R | `Vera03` |
| [Time Optimal Software Pipelining of Loops with Control Flows](https://doi.org/10.1023/a:1027387028481) | Yun, Kim, Moon | Springer | JPP | J | 2003 | R | `Yun03` |
| [Compiler optimization-space exploration](https://doi.org/10.1109/cgo.2003.1191546) | Triantafyllis, Vachharajani, Vachharajani, August | IEEE | CGO | C | 2003 | R | `Triantafyllis03` |
| [Phi-predication for light-weight if-conversion](https://doi.org/10.1109/cgo.2003.1191544) | Chuang, Calder, Ferrante | IEEE | CGO | C | 2003 | R | `Chuang03` |
| [The design, implementation, and evaluation of a compiler algorithm for CPU energy reduction](https://doi.org/10.1145/781131.781137) | Hsu, Kremer | ACM | PLDI | C | 2003 | R | `Hsu03` |
| [Guided region prefetching: a cooperative hardware/software approach](https://doi.org/10.1145/859618.859663) | Wang, Burger, McKinley, Reinhardt, Weems | ACM | ISCA | C | 2003 | R | `Wang03` |
| [Compile-time dynamic voltage scaling settings: opportunities and limits](https://doi.org/10.1145/781131.781138) | Xie, Martonosi, Malik | ACM | PLDI | C | 2003 | R | `Xie03` |
| [Survey of code-size reduction methods](https://doi.org/10.1145/937503.937504) | Beszédes, Ferenc, Gyimóthy, Dolenc, Karsisto | ACM | CSUR | J | 2003 | R | `Beszedes03` |
| [Cloning-based context-sensitive pointer alias analysis using binary decision diagrams](https://doi.org/10.1145/996841.996859) | Whaley, Lam | ACM | PLDI | C | 2004 | D | `Whaley04` |
| [Symbolic pointer analysis Revisited](https://doi.org/10.1145/996893.996860) | Zhu, Calman | ACM | PLDI | C | 2004 | D | `Zhu04` |
| [A generalized algorithm for graph-coloring register allocation](https://doi.org/10.1145/996893.996875) | Smith, Ramsey, Holloway | ACM | PLDI | C | 2004 | E, R | `Smith04` |
| [Optimistic register coalescing](https://doi.org/10.1145/1011508.1011512) | Park, Moon | ACM | TOPLAS | J | 2004 | E, R | `Park04` |
| [If-Conversion in SSA Form](https://doi.org/10.1007/978-3-540-27866-5_43) | Stoutchinin, Gao | Springer | Euro-Par | C | 2004 | R | `Stoutchinin04` |
| [A Polyhedral Approach to Ease the Composition of Program Transformations](https://doi.org/10.1007/978-3-540-27866-5_38) | Cohen, Girbal, Temam | Springer | Euro-Par | C | 2004 | R | `Cohen04` |
| [Vectorization for SIMD architectures with alignment constraints](https://doi.org/10.1145/996841.996853) | Eichenberger, Wu, O’Brien | ACM | PLDI | C | 2004 | R | `Eichenberger04` |
| [Quasidynamic layout optimizations for improving data locality](https://doi.org/10.1109/tpds.2004.70) | Kadayif, Kandemir | IEEE | TPDS | J | 2004 | R | `Kadayif04` |
| [Automatic tiling of iterative stencil loops](https://doi.org/10.1145/1034774.1034777) | Li, Song | ACM | TOPLAS | J | 2004 | R | `Li04` |
| [Array regrouping and its use in compiling data-intensive embedded applications](https://doi.org/10.1109/tc.2004.1255787) | De La Luz, Kandemir | IEEE | TCO | J | 2004 | R | `DeLaLuz04` |
| [A Geometric Programming Framework for Optimal Multi-Level Tiling](https://doi.org/10.1109/sc.2004.3) | Renganarayana, Rajopadhye | IEEE | SC | C | 2004 | R | `Renganarayana04` |
| [Architecture-Independent Meta-optimization by Aggressive Tail Splitting](https://doi.org/10.1007/978-3-540-27866-5_42) | Rock, Koch | Springer | Euro-Par | C | 2004 | R | `Rock04` |
| [Improving data locality by array contraction](https://doi.org/10.1109/tc.2004.62) | Song, Xu, Wang, Li | IEEE | TCO | J | 2004 | R | `Song04` |
| [Anticipation‐based partial redundancy elimination for static single assignment form](https://doi.org/10.1002/spe.618) | VanDrunen, Hosking | Wiley | SPE | J | 2004 | R | `VanDrunen04` |
| [Value-Based Partial Redundancy Elimination](https://doi.org/10.1007/978-3-540-24723-4_12) | VanDrunen, Hosking | Springer | CC | C | 2004 | R | `VanDrunen04b` |
| [Improving Memory Hierarchy Performance through Combined Loop Interchange and Multi-Level Fusion](https://doi.org/10.1177/1094342004038956) | Yi, Kennedy | SAGE | The International Journal of High Performance Computing Applications | J | 2004 | R | `Yi04` |
| [Transforming Complex Loop Nests for Locality](https://doi.org/10.1023/b:supe.0000011386.69245.f5) | Yi, Kennedy, Adve | Springer | JSC | J | 2004 | R | `Yi04b` |
| [Code generation in the polyhedral model is easier than you think](https://doi.org/10.1109/pact.2004.1342537) | Bastoul | IEEE | PACT | C | 2004 | R | `Bastoul04` |
| [Finding effective compilation sequences](https://doi.org/10.1145/998300.997196) | Almagor, Cooper, Grosul, Harvey, Reeves, Subramanian, Torczon, Waterman | ACM | LCTES | C | 2004 | R | `Almagor04` |
| [Fast searches for effective optimization phase sequences](https://doi.org/10.1145/996893.996863) | Kulkarni, Hines, Hiser, Whalley, Davidson, Jones | ACM | PLDI | C | 2004 | R | `Kulkarni04` |
| [LLVM: a compilation framework for lifelong program analysis \& transformation](https://doi.org/10.1109/cgo.2004.1281665) | Lattner, Adve | IEEE | CGO | C | 2004 | R | `Lattner04` |
| [Reducing instruction cache energy consumption using a compiler-based strategy](https://doi.org/10.1145/980152.980154) | Zhang, Hu, Degalahal, Kandemir, Vijaykrishnan, Irwin | ACM | TACO | J | 2004 | R | `Zhang04` |
| [Compiler orchestrated prefetching via speculation and predication](https://doi.org/10.1145/1037187.1024416) | Rabbah, Sandanagobalane, Ekpanyapong, Wong | ACM | ASPLOS | C | 2004 | R | `Rabbah04` |
| [Context-sensitive program analysis as database queries](https://doi.org/10.1145/1065167.1065169) | Lam, Whaley, Livshits, Martin, Avots, Carbin, Unkel | ACM | PODS | C | 2005 | D | `Lam05b` |
| [Improving software security with a C pointer analysis](https://doi.org/10.1145/1062455.1062520) | Avots, Dalton, Livshits, Lam | IEEE | ICSE | C | 2005 | D | `Avots05` |
| [Register allocation via coloring of chordal graphs](https://doi.org/10.1007/11575467_21) | Pereira, Palsberg | Springer | APLAS | C | 2005 | E, R | `Pereira05` |
| Polynomial time graph coloring register allocation | Brisk, Dabiri, Macbeth, Sarrafzadeh | ACM | PLDI | C | 2005 | E | `Brisk05` |
| [Fast indexing for blocked array layouts to reduce cache misses](https://doi.org/10.1504/ijhpcn.2005.009429) | Athanasaki, Koziris | Inderscience | International Journal of High Performance Computing and Networking | J | 2005 | R | `Athanasaki05` |
| [System-wide compaction and specialization of the linux kernel](https://doi.org/10.1145/1065910.1065925) | Chanet, De Sutter, De Bus, Van Put, De Bosschere | ACM | LCTES | C | 2005 | R | `Chanet05` |
| [Facilitating the search for compositions of program transformations](https://doi.org/10.1145/1088149.1088169) | Cohen, Sigler, Girbal, Temam, Parello, Vasilache | ACM | ICS | C | 2005 | R | `Cohen05` |
| [Comparing conservative coalescing criteria](https://doi.org/10.1145/1065887.1065894) | Hailperin | ACM | TOPLAS | J | 2005 | R | `Hailperin05` |
| [Improving whole-program locality using intra-procedural and inter-procedural transformations](https://doi.org/10.1016/j.jpdc.2004.12.004) | Taylan Kandemir | Elsevier | JPDC | J | 2005 | R | `TaylanKandemir05` |
| [A Progressive Register Allocator for Irregular Architectures](https://doi.org/10.1109/cgo.2005.4) | Koes, Goldstein | IEEE | CGO | C | 2005 | R | `Koes05` |
| [Optimizing aggregate array computations in loops](https://doi.org/10.1145/1053468.1053471) | Liu, Stoller, Li, Rothamel | ACM | TOPLAS | J | 2005 | R | `Liu05` |
| [Superword-Level Parallelism in the Presence of Control Flow](https://doi.org/10.1109/cgo.2005.33) | Shin, Hall, Chame | IEEE | CGO | C | 2005 | R | `Shin05` |
| [Link-time binary rewriting techniques for program compaction](https://doi.org/10.1145/1086642.1086645) | De Sutter, De Bus, De Bosschere | ACM | TOPLAS | J | 2005 | R | `DeSutter05` |
| [Register Saturation in Instruction Level Parallelism](https://doi.org/10.1007/s10766-005-6466-x) | Touati | Springer | JPP | J | 2005 | R | `Touati05` |
| [Optimized interval splitting in a linear scan register allocator](https://doi.org/10.1145/1064979.1064998) | Wimmer, Mössenböck | ACM | VEE | C | 2005 | R | `Wimmer05` |
| [Cooperative Instruction Scheduling with Linear Scan Register Allocation](https://doi.org/10.1007/11602569_54) | Win, Wong | Springer | HiPC | C | 2005 | R | `Win05` |
| [An integrated simdization framework using virtual vectors](https://doi.org/10.1145/1088149.1088172) | Wu, Eichenberger, Wang, Zhao | ACM | ICS | C | 2005 | R | `Wu05` |
| [Efficient SIMD Code Generation for Runtime Alignment and Length Conversion](https://doi.org/10.1109/cgo.2005.18) | Wu, Eichenberger, Wang | IEEE | CGO | C | 2005 | R | `Wu05b` |
| [A Model-Based Framework: An Approach for Profit-Driven Optimization](https://doi.org/10.1109/cgo.2005.2) | Zhao, Childers, Soffa | IEEE | CGO | C | 2005 | R | `Zhao05` |
| [Scalarization on Short Vector Machines](https://doi.org/10.1109/ispass.2005.1430573) | Zhao, Kennedy | IEEE | ISPASS | C | 2005 | R | `Zhao05b` |
| [Scalarization Using Loop Alignment and Loop Skewing](https://doi.org/10.1023/b:supe.0000049323.47732.02) | Zhao, Kennedy | Springer | JSC | J | 2005 | R | `Zhao05c` |
| [Generating cache hints for improved program efficiency](https://doi.org/10.1016/j.sysarc.2004.09.004) | Beyls, D'Hollander | Elsevier | Journal of Systems Architecture | J | 2005 | R | `Beyls05` |
| [Differential register allocation](https://doi.org/10.1145/1064978.1065031) | Zhuang, Pande | ACM | PLDI | C | 2005 | R | `Zhuang05` |
| [A survey of strategies in rule-based program transformation systems](https://doi.org/10.1016/j.jsc.2004.12.011) | Visser | Elsevier | J. Symb. Comput. | J | 2005 | R | `Visser05` |
| [Optimal register allocation for SSA-form programs in polynomial time](https://doi.org/10.1016/j.ipl.2006.01.008) | Hack, Goos | Elsevier | IPL | J | 2006 | E | `Hack06` |
| [Automatic generation of peephole superoptimizers](https://doi.org/10.1145/1168857.1168906) | Bansal, Aiken | ACM | ASPLOS | C | 2006 | R | `Bansal06` |
| [Enhanced Bitwidth-Aware Register Allocation](https://doi.org/10.1007/11688839_21) | Barik, Sarkar | Springer | CC | C | 2006 | R | `Barik06` |
| [Simplifying reductions](https://doi.org/10.1145/1111037.1111041) | Gautam, Rajopadhye | ACM | POPL | C | 2006 | R | `Gautam06` |
| [Register Allocation for Programs in SSA-Form](https://doi.org/10.1007/11688839_20) | Hack, Grund, Goos | Springer | CC | C | 2006 | R | `Hack06b` |
| [Nearly Optimal Register Allocation with PBQP](https://doi.org/10.1007/11860990_21) | Hames, Scholz | Springer | JMLC | C | 2006 | R | `Hames06` |
| [Optimal integrated code generation for VLIW architectures](https://doi.org/10.1002/cpe.1012) | Kessler, Bednarski | Wiley | CCPE | J | 2006 | R | `Kessler06` |
| [A global progressive register allocator](https://doi.org/10.1145/1133981.1134006) | Koes, Goldstein | ACM | PLDI | C | 2006 | R | `Koes06` |
| [SARA: Combining Stack Allocation and Register Allocation](https://doi.org/10.1007/11688839_19) | Nandivada, Palsberg | Springer | CC | C | 2006 | R | `Nandivada06` |
| [Auto-vectorization of interleaved data for SIMD](https://doi.org/10.1145/1133981.1133997) | Nuzman, Rosen, Zaks | ACM | PLDI | C | 2006 | R | `Nuzman06` |
| [Multi-platform Auto-vectorization](https://doi.org/10.1109/cgo.2006.25) | Nuzman, Henderson | IEEE | CGO | C | 2006 | R | `Nuzman06b` |
| [Optimizing data permutations for SIMD devices](https://doi.org/10.1145/1133981.1133996) | Ren, Wu, Padua | ACM | PLDI | C | 2006 | R | `Ren06` |
| [On minimizing materializations of array-valued temporaries](https://doi.org/10.1145/1186632.1186637) | Rosenkrantz, Mullin, Hunt III | ACM | TOPLAS | J | 2006 | R | `Rosenkrantz06` |
| [Complete Inlining of Recursive Calls: Beyond Tail-Recursion Elimination](https://doi.org/10.1145/1185448.1185574) | Tang | ACM | ACM SE | C | 2006 | R | `Tang06` |
| [Polyhedral Code Generation in the Real World](https://doi.org/10.1007/11688839_16) | Vasilache, Bastoul, Cohen | Springer | CC | C | 2006 | R | `Vasilache06` |
| [A 0-1 Integer Linear Programming Based Approach for Global Locality Optimizations](https://doi.org/10.1007/11859802_23) | Xia, Luo, Yang | Springer | ACSAC | C | 2006 | R | `Xia06` |
| [A Fresh Look at PRE as a Maximum Flow Problem](https://doi.org/10.1007/11688839_13) | Xue, Knoop | Springer | CC | C | 2006 | R | `Xue06` |
| [Partial dead code elimination on predicated code regions](https://doi.org/10.1002/spe.739) | Xue, Cai, Gao | Wiley | SPE | J | 2006 | R | `Xue06b` |
| [On the decidability of phase ordering problem in optimizing compilation](https://doi.org/10.1145/1128022.1128042) | Touati, Barthou | ACM | CF | C | 2006 | R | `Touati06` |
| [An approach toward profit-driven optimization](https://doi.org/10.1145/1162690.1162691) | Zhao, Childers, Soffa | ACM | TACO | J | 2006 | R | `Zhao06` |
| [Fast and Effective Orchestration of Compiler Optimizations for Automatic Performance Tuning](https://doi.org/10.1109/cgo.2006.38) | Pan, Eigenmann | IEEE | CGO | C | 2006 | R | `Pan06` |
| [Finding Dominators in Practice](https://doi.org/10.7155/jgaa.00119) | Georgiadis, Tarjan, Werneck | JGAA | JGAA | J | 2006 | R | `Georgiadis06` |
| [Whole-program optimization of global variable layout](https://doi.org/10.1145/1152154.1152181) | McIntosh, Mannarswamy, Hundt | ACM | PACT | C | 2006 | R | `McIntosh06` |
| [With-Loop Fusion for Data Locality and Parallelism](https://doi.org/10.1007/11964681_11) | Grelck, Hinckfuß, Scholz | Springer | IFL | C | 2006 | R | `Grelck06` |
| [Practical Structure Layout Optimization and Advice](https://doi.org/10.1109/cgo.2006.29) | Hundt, Mannarswamy, Chakrabarti | IEEE | CGO | C | 2006 | R | `Hundt06` |
| [On the Complexity of Register Coalescing](https://doi.org/10.1109/cgo.2007.26) | Bouchez, Darte, Rastello | IEEE | CGO | C | 2007 | R | `Bouchez07` |
| [On the complexity of spill everywhere under SSA form](https://doi.org/10.1145/1254766.1254782) | Bouchez, Darte, Rastello | ACM | LCTES | C | 2007 | R | `Bouchez07b` |
| [New Algorithms for SIMD Alignment](https://doi.org/10.1007/978-3-540-71229-9_1) | Fireman, Petrank, Zaks | Springer | CC | C | 2007 | R | `Fireman07` |
| [A Fast Cutting-Plane Algorithm for Optimal Coalescing](https://doi.org/10.1007/978-3-540-71229-9_8) | Grund, Hack | Springer | CC | C | 2007 | R | `Grund07` |
| [Layout Transformations for Heap Objects Using Static Access Patterns](https://doi.org/10.1007/978-3-540-71229-9_13) | Jeon, Shin, Han | Springer | CC | C | 2007 | R | `Jeon07` |
| [Register Allocation and Optimal Spill Code Scheduling in Software Pipelined Loops Using 0-1 Integer Linear Programming Formulation](https://doi.org/10.1007/978-3-540-71229-9_9) | Nagarakatte, Govindarajan | Springer | CC | C | 2007 | R | `Nagarakatte07` |
| [Composing Transformations to Optimize Linear Code](https://doi.org/10.1007/978-3-540-75292-9_29) | Noll, Rieger | Springer | ICTAC | C | 2007 | R | `Noll07` |
| [Compiler optimizations for processors with SIMD instructions](https://doi.org/10.1002/spe.751) | Pryanishnikov, Krall, Horspool | Wiley | SPE | J | 2007 | R | `Pryanishnikov07` |
| [Single-dimension software pipelining for multidimensional loops](https://doi.org/10.1145/1216544.1216550) | Rong, Tang, Govindarajan, Douillet, Gao | ACM | TACO | J | 2007 | R | `Rong07` |
| [Extended Linear Scan: An Alternate Foundation for Global Register Allocation](https://doi.org/10.1007/978-3-540-71229-9_10) | Sarkar, Barik | Springer | CC | C | 2007 | R | `Sarkar07` |
| [Introducing Control Flow into Vectorized Code](https://doi.org/10.1109/pact.2007.4336219) | Shin | IEEE | PACT | C | 2007 | R | `Shin07` |
| [Link-time compaction and optimization of ARM executables](https://doi.org/10.1145/1210268.1210273) | De Sutter, Van Put, Chanet, De Bus, De Bosschere | ACM | TECS | J | 2007 | R | `DeSutter07` |
| [Automatic Correction of Loop Transformations](https://doi.org/10.1109/pact.2007.4336220) | Vasilache, Cohen, Pouchet | IEEE | PACT | C | 2007 | R | `Vasilache07` |
| [Optimal versus Heuristic Global Code Scheduling](https://doi.org/10.1109/micro.2007.10) | Winkel | IEEE | MICRO | C | 2007 | R | `Winkel07` |
| [Data cache locking for tight timing calculations](https://doi.org/10.1145/1324969.1324973) | Vera, Lisper, Xue | ACM | TECS | J | 2007 | R | `Vera07` |
| [Incremental hierarchical memory size estimation for steering of loop transformations](https://doi.org/10.1145/1278349.1278363) | Hu, Kjeldsberg, Vandecappelle, Palkovic, Catthoor | ACM | TODAES | J | 2007 | R | `Hu07` |
| [Iterative Optimization in the Polyhedral Model: Part I, One-Dimensional Time](https://doi.org/10.1109/cgo.2007.21) | Pouchet, Bastoul, Cohen, Vasilache | IEEE | CGO | C | 2007 | R | `Pouchet07` |
| [A practical automatic polyhedral parallelizer and locality optimizer](https://doi.org/10.1145/1375581.1375595) | Bondhugula, Hartono, Ramanujam, Sadayappan | ACM | PLDI | C | 2008 | R | `Bondhugula08` |
| [Redundancy elimination revisited](https://doi.org/10.1145/1454115.1454120) | Cooper, Eckhardt, Kennedy | ACM | PACT | C | 2008 | R | `Cooper08` |
| [Fast, frequency‐based, integrated register allocation and instruction scheduling](https://doi.org/10.1002/spe.860) | Cutcutache, Wong | Wiley | SPE | J | 2008 | R | `Cutcutache08` |
| [Compositional approach applied to loop specialization](https://doi.org/10.1002/cpe.1337) | Djoudi, Acquaviva, Barthou | Wiley | CCPE | J | 2008 | R | `Djoudi08` |
| [Generalized Instruction Selection Using SSA-Graphs](https://doi.org/10.1145/1375657.1375663) | Ebner, Brandner, Scholz, Krall, Wiedermann, Kadlec | ACM | LCTES | C | 2008 | R | `Ebner08` |
| [Copy coalescing by graph recoloring](https://doi.org/10.1145/1375581.1375610) | Hack, Goos | ACM | PLDI | C | 2008 | R | `Hack08` |
| [Using Padding to Optimize Locality in Scientific Applications](https://doi.org/10.1007/978-3-540-69384-0_91) | Herruzo, Plata, Zapata | Springer | ICCS | C | 2008 | R | `Herruzo08` |
| [Near-optimal instruction selection on dags](https://doi.org/10.1145/1356058.1356065) | Koes, Goldstein | ACM | CGO | C | 2008 | R | `Koes08` |
| [Aliased register allocation for straight-line programs is NP-complete](https://doi.org/10.1016/j.tcs.2008.05.025) | Lee, Palsberg, Pereira | Elsevier | Theoretical Computer Science | J | 2008 | R | `Lee08` |
| [Hybrid evolutionary algorithm for graph coloring register allocation](https://doi.org/10.1109/cec.2008.4630943) | Mahajan, Ali | IEEE | CEC | C | 2008 | R | `Mahajan08` |
| [Optimal Basic Block Instruction Scheduling for Multiple-Issue Processors Using Constraint Programming](https://doi.org/10.1142/s0218213008003765) | Malik, McInnes, van Beek | World Scientific | International Journal on Artificial Intelligence Tools | J | 2008 | R | `Malik08` |
| [Outer-Loop Vectorization: Revisited for Short SIMD Architectures](https://doi.org/10.1145/1454115.1454119) | Nuzman, Zaks | ACM | PACT | C | 2008 | R | `Nuzman08` |
| [A Practical Improvement to the Partial Redundancy Elimination in SSA Form](https://doi.org/10.5626/jcse.2008.2.3.301) | Park, Lee | KIISE | Journal of Computing Science and Engineering | J | 2008 | R | `Park08` |
| [Register allocation by puzzle solving](https://doi.org/10.1145/1375581.1375609) | Quintão Pereira, Palsberg | ACM | PLDI | C | 2008 | R | `QuintaoPereira08` |
| [Positivity, posynomials and tile size selection](https://doi.org/10.1109/sc.2008.5213293) | Renganarayana, Rajopadhye | IEEE | SC | C | 2008 | R | `Renganarayana08` |
| [Graph Rewriting for Hardware Dependent Program Optimizations](https://doi.org/10.1007/978-3-540-89020-1_17) | Schösser, Geiß | Springer | AGTIVE | C | 2008 | R | `Schosser08` |
| [A Compile/Run-time Environment for the Automatic Transformation of Linked List Data Structures](https://doi.org/10.1007/s10766-008-0085-2) | van der Spek, Groot, Bakker, Wijshoff | Springer | JPP | J | 2008 | R | `VanderSpek08` |
| [Efficient SIMD optimization for media processors](https://doi.org/10.1631/jzus.a071203) | Zhou, Shi | Zhejiang Univ. Press | Journal of Zhejiang University-SCIENCE A | J | 2008 | R | `Zhou08` |
| [PEAK---a fast and effective performance tuning system via compiler optimization orchestration](https://doi.org/10.1145/1353445.1353451) | Pan, Eigenmann | ACM | TOPLAS | J | 2008 | R | `Pan08` |
| A survey on register allocation | Pereira | UCLA | Technical Report | T | 2008 | R | `Pereira08` |
| [Iterative optimization in the polyhedral model: part ii, multidimensional time](https://doi.org/10.1145/1375581.1375594) | Pouchet, Bastoul, Cohen, Cavazos | ACM | PLDI | C | 2008 | R | `Pouchet08` |
| [Prefetching irregular references for software cache on cell](https://doi.org/10.1145/1356058.1356079) | Chen, Zhang, Sura, Tallada | ACM | CGO | C | 2008 | R | `Chen08` |
| [Stencil computation optimization and auto-tuning on state-of-the-art multicore architectures](https://doi.org/10.1109/sc.2008.5222004) | Datta, Murphy, Volkov, Williams, Carter, Oliker, Patterson, Shalf, Yelick | IEEE | SC | C | 2008 | R | `Datta08` |
| [Live-range unsplitting for faster optimal coalescing](https://doi.org/10.1145/1542452.1542462) | Blazy, Robillard | ACM | LCTES | C | 2009 | R | `Blazy09` |
| [Revisiting Out-of-SSA Translation for Correctness, Code Quality and Efficiency](https://doi.org/10.1109/cgo.2009.19) | Boissinot, Darte, Rastello, de Dinechin, Guillon | IEEE | CGO | C | 2009 | R | `Boissinot09` |
| [Register Spilling and Live-Range Splitting for SSA-Form Programs](https://doi.org/10.1007/978-3-642-00722-4_13) | Braun, Hack | Springer | CC | C | 2009 | R | `Braun09` |
| [Optimistic chordal coloring: a coalescing heuristic for SSA form programs](https://doi.org/10.1007/s10617-008-9034-y) | Brisk, Verma, Ienne | Springer | Design Automation for Embedded Systems | J | 2009 | R | `Brisk09` |
| [Optimizing control flow in loops using interval and dependence analysis](https://doi.org/10.1007/s10617-009-9043-5) | Ghodrat, Givargis, Nicolau | Springer | Design Automation for Embedded Systems | J | 2009 | R | `Ghodrat09` |
| [Parametric multi-level tiling of imperfectly nested loops](https://doi.org/10.1145/1542275.1542301) | Hartono, Baskaran, Bastoul, Cohen, Krishnamoorthy, Norris, Ramanujam, Sadayappan | ACM | ICS | C | 2009 | R | `Hartono09` |
| [SSA Elimination after Register Allocation](https://doi.org/10.1007/978-3-642-00722-4_12) | Pereira, Palsberg | Springer | CC | C | 2009 | R | `Pereira09` |
| [Compact multi-dimensional kernel extraction for register tiling](https://doi.org/10.1145/1654059.1654105) | Renganarayana, Bondhugula, Derisavi, Eichenberger, O’Brien | ACM | SC | C | 2009 | R | `Renganarayana09` |
| [Tree register allocation](https://doi.org/10.1145/1669112.1669123) | Rong | ACM | MICRO | C | 2009 | R | `Rong09` |
| [Comparison and evaluation of back-translation algorithms for static single assignment forms](https://doi.org/10.1016/j.cl.2007.03.001) | Sassa, Ito, Kohama | Elsevier | Computer Languages, Systems & Structures | J | 2009 | R | `Sassa09` |
| [Equality saturation: a new approach to optimization](https://doi.org/10.1145/1480881.1480915) | Tate, Stepp, Tatlock, Lerner | ACM | POPL | C | 2009 | R | `Tate09` |
| [Polyhedral-Model Guided Loop-Nest Auto-Vectorization](https://doi.org/10.1109/pact.2009.18) | Trifunovic, Nuzman, Cohen, Zaks, Rosen | IEEE | PACT | C | 2009 | R | `Trifunovic09` |
| [A scalable auto-tuning framework for compiler optimization](https://doi.org/10.1109/ipdps.2009.5161054) | Tiwari, Chen, Chame, Hall, Hollingsworth | IEEE | IPDPS | C | 2009 | R | `Tiwari09` |
| [A compiler-directed data prefetching scheme for chip multiprocessors](https://doi.org/10.1145/1594835.1504208) | Son, Kandemir, Karakoy, Chakrabarti | ACM | PPoPP | C | 2009 | R | `Son09` |
| [Scheduling Tasks to Maximize Usage of Aggregate Variables in Place](https://doi.org/10.1007/978-3-642-00722-4_15) | Abu-Mahmeed, McCosh, Budimlić, Kennedy, Ravindran, Hogan, Austin, Rogers, Kornerup | Springer | CC | C | 2009 | R | `AbuMahmeed09` |
| [A SIMD optimization framework for retargetable compilers](https://doi.org/10.1145/1509864.1509866) | Hohenauer, Engel, Leupers, Ascheid, Meyr | ACM | TACO | J | 2009 | R | `Hohenauer09` |
| [Taxonomy of Data Prefetching for Multicore Processors](https://doi.org/10.1007/s11390-009-9233-4) | Byna, Chen, Sun | Springer | JCST | J | 2009 | R | `Byna09` |
| [Parameterized tiling revisited](https://doi.org/10.1145/1772954.1772983) | Baskaran, Hartono, Tavarageri, Henretty, Ramanujam, Sadayappan | ACM | CGO | C | 2010 | R | `Baskaran10` |
| [Computing the correct Increment of Induction Pointers with application to loop unrolling](https://doi.org/10.1016/j.sysarc.2010.09.006) | Asher, Haj-Yihia | Elsevier | Journal of Systems Architecture | J | 2010 | R | `Asher10` |
| [The Polyhedral Model Is More Widely Applicable Than You Think](https://doi.org/10.1007/978-3-642-11970-5_16) | Benabderrahmane, Pouchet, Cohen, Bastoul | Springer | CC | C | 2010 | R | `Benabderrahmane10` |
| [Preference-Guided Register Assignment](https://doi.org/10.1007/978-3-642-11970-5_12) | Braun, Mallon, Hack | Springer | CC | C | 2010 | R | `Braun10` |
| [Unrestricted Code Motion: A Program Representation and Transformation Algorithms Based on Future Values](https://doi.org/10.1007/978-3-642-11970-5_3) | Ding, Önder | Springer | CC | C | 2010 | R | `Ding10` |
| [Split Register Allocation: Linear Complexity Without the Performance Penalty](https://doi.org/10.1007/978-3-642-11515-8_7) | Diouf, Cohen, Rastello, Cavazos | Springer | HiPEAC | C | 2010 | R | `Diouf10` |
| [Strategies for Predicate-Aware Register Allocation](https://doi.org/10.1007/978-3-642-11970-5_11) | Hoflehner | Springer | CC | C | 2010 | R | `Hoflehner10` |
| [Coloring-based coalescing for graph coloring register allocation](https://doi.org/10.1145/1772954.1772978) | Odaira, Nakaike, Inagaki, Komatsu, Nakatani | ACM | CGO | C | 2010 | R | `Odaira10` |
| [Punctual Coalescing](https://doi.org/10.1007/978-3-642-11970-5_10) | Pereira, Palsberg | Springer | CC | C | 2010 | R | `Pereira10` |
| [On minimizing register usage of linearly scheduled algorithms with uniform dependencies](https://doi.org/10.1016/j.cl.2009.12.001) | Philippidis, Shang | Elsevier | Computer Languages, Systems & Structures | J | 2010 | R | `Philippidis10` |
| [A new compilation technique for SIMD code generation across basic block boundaries](https://doi.org/10.1109/aspdac.2010.5419911) | Tanaka, Ota, Matsumoto, Hieda, Takeuchi, Imai | IEEE | ASP-DAC | C | 2010 | R | `Tanaka10` |
| [Linear scan register allocation on SSA form](https://doi.org/10.1145/1772954.1772979) | Wimmer, Franz | ACM | CGO | C | 2010 | R | `Wimmer10` |
| [Lightweight feedback-directed cross-module optimization](https://doi.org/10.1145/1772954.1772964) | Li, Ashok, Hundt | ACM | CGO | C | 2010 | R | `Li10` |
| [Software data spreading: leveraging distributed caches to improve single thread performance](https://doi.org/10.1145/1806596.1806648) | Kamruzzaman, Swanson, Tullsen | ACM | PLDI | C | 2010 | R | `Kamruzzaman10` |
| [Data Layout Transformation for Stencil Computations on Short-Vector SIMD Architectures](https://doi.org/10.1007/978-3-642-19861-8_13) | Henretty, Stock, Pouchet, Franchetti, Ramanujam, Sadayappan | Springer | CC | C | 2011 | R | `Henretty11` |
| [Register Allocation with Graph Coloring by Ant Colony Optimization](https://doi.org/10.1109/sccc.2011.32) | Lintzmayer, Mulati, da Silva | IEEE | SCCC | C | 2011 | R | `Lintzmayer11` |
| [Loop transformations: convexity, pruning and optimization](https://doi.org/10.1145/1926385.1926449) | Pouchet, Bondhugula, Bastoul, Cohen, Ramanujam, Sadayappan, Vasilache | ACM | POPL | C | 2011 | R | `Pouchet11` |
| [Efficient Spilling Reduction for Software Pipelined Loops in Presence of Multiple Register Types in Embedded VLIW Processors](https://doi.org/10.1145/2043662.2043671) | Touati, Brault, Deschinkel, Dupont de Dinechin | ACM | TECS | J | 2011 | R | `Touati11` |
| [A technique for the effective and automatic reuse of classical compiler optimizations on multithreaded code](https://doi.org/10.1145/1925844.1926457) | Joisha, Schreiber, Banerjee, Boehm, Chakrabarti | ACM | POPL | C | 2011 | R | `Joisha11` |
| [Polyhedra scanning revisited](https://doi.org/10.1145/2254064.2254123) | Chen | ACM | PLDI | C | 2012 | R | `Chen12` |
| [Polly: Performing Polyhedral Optimizations on a Low-Level Intermediate Representation](https://doi.org/10.1142/s0129626412500107) | Grosser, Groesslinger, Lengauer | World Scientific | Parallel Processing Letters | J | 2012 | R | `Grosser12` |
| [Efficient SIMD code generation for irregular kernels](https://doi.org/10.1145/2145816.2145824) | Kim, Han | ACM | PPoPP | C | 2012 | R | `Kim12` |
| [Parameterized loop tiling](https://doi.org/10.1145/2160910.2160912) | Renganarayanan, Kim, Strout, Rajopadhye | ACM | TOPLAS | J | 2012 | R | `Renganarayanan12` |
| [Demand-driven Partial Dead Code Elimination](https://doi.org/10.2197/ipsjtrans.5.79) | Takimoto | IPSJ | IPSJ Online Transactions | J | 2012 | R | `Takimoto12` |
| [SSI Properties Revisited](https://doi.org/10.1145/2180887.2180898) | Boissinot, Brisk, Darte, Rastello | ACM | TECS | J | 2012 | R | `Boissinot12` |
| [Normalisation of Loops with Covariant Variables](https://doi.org/10.1016/j.entcs.2012.11.005) | De Michiel, Bonenfan, Cassé | Elsevier | ENTCS | J | 2012 | R | `DeMichiel12` |
| [Integer affine transformations of parametric ℤ-polytopes and applications to loop nest optimization](https://doi.org/10.1145/2207222.2207224) | Seghir, Loechner, Meister | ACM | TACO | J | 2012 | R | `Seghir12` |
| [Improved loop tiling based on the removal of spurious false dependences](https://doi.org/10.1145/2400682.2400711) | Baghdadi, Cohen, Verdoolaege, Trifunović | ACM | TACO | J | 2013 | R | `Baghdadi13` |
| [Defensive loop tiling for shared cache](https://doi.org/10.1109/cgo.2013.6495008) | Bao, Ding | IEEE | CGO | C | 2013 | R | `Bao13` |
| [Optimal and Heuristic Global Code Motion for Minimal Spilling](https://doi.org/10.1007/978-3-642-37051-9_2) | Barany, Krall | Springer | CC | C | 2013 | R | `Barany13` |
| [A decoupled non-SSA global register allocation using bipartite liveness graphs](https://doi.org/10.1145/2544101) | Barik, Zhao, Sarkar | ACM | TACO | J | 2013 | R | `Barik13` |
| [From relational verification to SIMD loop synthesis](https://doi.org/10.1145/2442516.2442529) | Barthe, Crespo, Gulwani, Kunz, Marron | ACM | PPoPP | C | 2013 | R | `Barthe13` |
| [Layout-oblivious compiler optimization for matrix computations](https://doi.org/10.1145/2400682.2400694) | Cui, Yi, Xue, Feng | ACM | TACO | J | 2013 | R | `Cui13` |
| [A polynomial spilling heuristic: Layered allocation](https://doi.org/10.1109/cgo.2013.6495005) | Diouf, Cohen, Rastello | IEEE | CGO | C | 2013 | R | `Diouf13` |
| [When polyhedral transformations meet SIMD code generation](https://doi.org/10.1145/2491956.2462187) | Kong, Veras, Stock, Franchetti, Pouchet, Sadayappan | ACM | PLDI | C | 2013 | R | `Kong13` |
| [Optimal Register Allocation in Polynomial Time](https://doi.org/10.1007/978-3-642-37051-9_1) | Krause | Springer | CC | C | 2013 | R | `Krause13` |
| [Tile size selection revisited](https://doi.org/10.1145/2541228.2555292) | Mehta, Beeraka, Yew | ACM | TACO | J | 2013 | R | `Mehta13` |
| [Improved bitwidth-aware variable packing](https://doi.org/10.1145/2509420.2509427) | Nandivada, Barik | ACM | TACO | J | 2013 | R | `Nandivada13` |
| [x86 Instruction Reordering for Code Compression](https://doi.org/10.14232/actacyb.21.1.2013.13) | Paroczi | Univ. of Szeged | Acta Cybernetica | J | 2013 | R | `Paroczi13` |
| [Stochastic superoptimization](https://doi.org/10.1145/2451116.2451150) | Schkufza, Sharma, Aiken | ACM | ASPLOS | C | 2013 | R | `Schkufza13` |
| [Code optimizations using formally verified properties](https://doi.org/10.1145/2509136.2509513) | Shi, Blackham, Heiser | ACM | OOPSLA | C | 2013 | R | `Shi13` |
| [Preallocation instruction scheduling with register pressure minimization using a combinatorial optimization approach](https://doi.org/10.1145/2512432) | Shobaki, Shawabkeh, Rmaileh | ACM | TACO | J | 2013 | R | `Shobaki13` |
| [Sub-polyhedral scheduling using (unit-)two-variable-per-inequality polyhedra](https://doi.org/10.1145/2429069.2429127) | Upadrasta, Cohen | ACM | POPL | C | 2013 | R | `Upadrasta13` |
| [Intermediate representations in imperative compilers: A survey](https://doi.org/10.1145/2480741.2480743) | Stanier, Watson | ACM | CSUR | J | 2013 | R | `Stanier13` |
| [Tiling and optimizing time-iterated computations on periodic domains](https://doi.org/10.1145/2628071.2628106) | Bondhugula, Bandishti, Cohen, Potron, Vasilache | ACM | PACT | C | 2014 | R | `Bondhugula14` |
| [Register Loading via Linear Programming](https://doi.org/10.1007/s00453-014-9888-2) | Calinescu, Li | Springer | Algorithmica | J | 2014 | R | `Calinescu14` |
| [Exploiting function similarity for code size reduction](https://doi.org/10.1145/2597809.2597811) | Edler von Koch, Franke, Bhandarkar, Dasgupta | ACM | LCTES | C | 2014 | R | `EdlervonKoch14` |
| [The complexity of register allocation](https://doi.org/10.1016/j.dam.2013.03.015) | Krause | Elsevier | Discrete Applied Mathematics | J | 2014 | R | `Krause14` |
| [Combinatorial spill code optimization and ultimate coalescing](https://doi.org/10.1145/2597809.2597815) | Castañeda Lozano, Carlsson, Hjort Blindell, Schulte | ACM | LCTES | C | 2014 | R | `CastanedaLozano14` |
| [Revisiting loop fusion in the polyhedral framework](https://doi.org/10.1145/2555243.2555250) | Mehta, Lin, Yew | ACM | PPoPP | C | 2014 | R | `Mehta14` |
| [Stochastic optimization of floating-point programs with tunable precision](https://doi.org/10.1145/2594291.2594302) | Schkufza, Sharma, Aiken | ACM | PLDI | C | 2014 | R | `Schkufza14` |
| [Oil and Water Can Mix: An Integration of Polyhedral and AST-Based Transformations](https://doi.org/10.1109/sc.2014.29) | Shirako, Pouchet, Sarkar | IEEE | SC | C | 2014 | R | `Shirako14` |
| [Inter-iteration Scalar Replacement Using Array SSA Form](https://doi.org/10.1007/978-3-642-54807-9_3) | Surendran, Barik, Zhao, Sarkar | Springer | CC | C | 2014 | R | `Surendran14` |
| [Allocation folding based on dominance](https://doi.org/10.1145/2602988.2602994) | Clifford, Payer, Starzinger, Titzer | ACM | ISMM | C | 2014 | R | `Clifford14` |
| [Compiler-Directed Transformation for Higher-Order Stencils](https://doi.org/10.1109/ipdps.2015.103) | Basu, Hall, Williams, Van Straalen, Oliker, Colella | IEEE | IPDPS | C | 2015 | R | `Basu15` |
| [Studying Optimal Spilling in the Light of SSA](https://doi.org/10.1145/2685392) | Colombet, Brandner, Darte | ACM | TACO | J | 2015 | R | `Colombet15` |
| [Polyhedral AST Generation Is More Than Scanning Polyhedra](https://doi.org/10.1145/2743016) | Grosser, Verdoolaege, Cohen | ACM | TOPLAS | J | 2015 | R | `Grosser15` |
| [Is superoptimization viable for VM instruction sets?](https://doi.org/10.1002/spe.2240) | Hume, Watson | Wiley | SPE | J | 2015 | R | `Hume15` |
| [Data layout transformation for structure vectorization on SIMD architectures](https://doi.org/10.1109/snpd.2015.7176233) | Li, Zhang, Zhao, Yu | IEEE | SNPD | C | 2015 | R | `Li15` |
| [The Hybrid ColorAnt-RT Algorithms and an Application to Register Allocation](https://doi.org/10.4114/intartif.vol18iss55pp81-111) | Mulati, Lintzmayer, Da Silva | IBERAMIA | Inteligencia Artificial | J | 2015 | R | `Mulati15` |
| [PSLP: Padded SLP automatic vectorization](https://doi.org/10.1109/cgo.2015.7054199) | Porpodas, Magni, Jones | IEEE | CGO | C | 2015 | R | `Porpodas15` |
| [Throttling Automatic Vectorization: When Less is More](https://doi.org/10.1109/pact.2015.32) | Porpodas, Jones | IEEE | PACT | C | 2015 | R | `Porpodas15b` |
| [Conditionally correct superoptimization](https://doi.org/10.1145/2814270.2814278) | Sharma, Schkufza, Churchill, Aiken | ACM | OOPSLA | C | 2015 | R | `Sharma15` |
| [Color Flipping](https://doi.org/10.1007/978-3-319-24012-1_7) | Silva, Luna, Attrot | Springer | SBLP | C | 2015 | R | `Silva15` |
| [Automatic transformation of iterative loops into recursive methods](https://doi.org/10.1016/j.infsof.2014.10.001) | Insa, Silva | Elsevier | IST | J | 2015 | R | `Insa15` |
| [Cross-Loop Optimization of Arithmetic Intensity for Finite Element Local Assembly](https://doi.org/10.1145/2687415) | Luporini, Varbanescu, Rathgeber, Bercea, Ramanujam, Ham, Kelly | ACM | TACO | J | 2015 | R | `Luporini15` |
| [Loop and data transformations for sparse matrix code](https://doi.org/10.1145/2813885.2738003) | Venkat, Hall, Strout | ACM | PLDI | C | 2015 | R | `Venkat15` |
| [PLUTO+: near-complete modeling of affine transformations for parallelism and locality](https://doi.org/10.1145/2858788.2688512) | Acharya, Bondhugula | ACM | PPoPP | C | 2015 | R | `Acharya15` |
| [The Pluto+ Algorithm: A Practical Approach for Parallelization and Locality Optimization of Affine Loop Nests](https://doi.org/10.1145/2896389) | Bondhugula, Acharya, Cohen | ACM | TOPLAS | J | 2016 | R | `Bondhugula16` |
| [Automated compiler optimization of multiple vector loads/stores](https://doi.org/10.1145/2903150.2903169) | Aleen, Zakharin, Krishaniyer, Gupta, Kreitzer, Lin | ACM | CF | C | 2016 | R | `Aleen16` |
| [Mapping deviation: a technique to adapt or to guard loop transformation intuitions for legality](https://doi.org/10.1145/2892208.2892216) | Bastoul | ACM | CC | C | 2016 | R | `Bastoul16` |
| [Automatic Storage Optimization for Arrays](https://doi.org/10.1145/2845078) | Bhaskaracharya, Bondhugula, Cohen | ACM | TOPLAS | J | 2016 | R | `Bhaskaracharya16` |
| [SMO: an integrated approach to intra-array and inter-array storage optimization](https://doi.org/10.1145/2837614.2837636) | Bhaskaracharya, Bondhugula, Cohen | ACM | POPL | C | 2016 | R | `Bhaskaracharya16b` |
| [Tiling arbitrarily nested loops by means of the transitive](https://doi.org/10.1515/amcs-2016-0065) | Bielecki, Pałkowski | Univ. of Zielona Góra | International Journal of Applied Mathematics and Computer Science | J | 2016 | R | `Bielecki16` |
| [Register allocation and spilling using the expected distance heuristic](https://doi.org/10.1002/spe.2393) | Burroughs | Wiley | SPE | J | 2016 | R | `Burroughs16` |
| [Extended lattice-based memory allocation](https://doi.org/10.1145/2892208.2892213) | Darte, Isoard, Yuki | ACM | CC | C | 2016 | R | `Darte16` |
| [Register allocation and promotion through combined instruction scheduling and loop unrolling](https://doi.org/10.1145/2892208.2892219) | Domagała, van Amstel, Rastello, Sadayappan | ACM | CC | C | 2016 | R | `Domagaa16` |
| [Effective padding of multidimensional arrays to avoid cache conflict misses](https://doi.org/10.1145/2980983.2908123) | Hong, Bao, Cohen, Krishnamoorthy, Pouchet, Rastello, Ramanujam, Sadayappan | ACM | PLDI | J | 2016 | R | `Hong16` |
| [An integer programming approach to optimal basic block instruction scheduling for single-issue processors](https://doi.org/10.1016/j.disopt.2015.10.003) | Jünger, Mallach | Elsevier | Discrete Optimization | J | 2016 | R | `Junger16` |
| [The hardness of data packing](https://doi.org/10.1145/2837614.2837669) | Lavaee | ACM | POPL | C | 2016 | R | `Lavaee16` |
| [TurboTiling: Leveraging Prefetching to Boost Performance of Tiled Codes](https://doi.org/10.1145/2925426.2926288) | Mehta, Garg, Trivedi, Yew | ACM | ICS | C | 2016 | R | `Mehta16` |
| [Variable Liberalization](https://doi.org/10.1145/2963101) | Mehta, Yew | ACM | TACO | J | 2016 | R | `Mehta16b` |
| [Scaling up Superoptimization](https://doi.org/10.1145/2872362.2872387) | Phothilimthana, Thakur, Bodik, Dhurjati | ACM | ASPLOS | C | 2016 | R | `Phothilimthana16` |
| [Global load instruction aggregation based on dimensions of arrays](https://doi.org/10.1016/j.compeleceng.2015.08.020) | Sumikawa, Takimoto | Elsevier | Computers & Electrical Engineering | J | 2016 | R | `Sumikawa16` |
| [A Compiler Approach for Exploiting Partial SIMD Parallelism](https://doi.org/10.1145/2886101) | Zhou, Xue | ACM | TACO | J | 2016 | R | `Zhou16` |
| [Exploiting mixed SIMD parallelism by reducing data reorganization overhead](https://doi.org/10.1145/2854038.2854054) | Zhou, Xue | ACM | CGO | C | 2016 | R | `Zhou16b` |
| [Opening polyhedral compiler's black box](https://doi.org/10.1145/2854038.2854048) | Bagnères, Zinenko, Huot, Bastoul | ACM | CGO | C | 2016 | R | `Bagneres16` |
| [Multiversioned decoupled access-execute: the key to energy-efficient compilation of general-purpose programs](https://doi.org/10.1145/2892208.2892209) | Koukos, Ekemark, Zacharopoulos, Spiliopoulos, Kaxiras, Jimborean | ACM | CC | C | 2016 | R | `Koukos16` |
| [Instruction Selection: Principles, Methods, and Applications](https://doi.org/10.1007/978-3-319-34019-7) | Hjort Blindell | Springer | Book | B | 2016 | R | `HjortBlindell16` |
| [A Survey of Recent Prefetching Techniques for Processor Caches](https://doi.org/10.1145/2907071) | Mittal | ACM | CSUR | J | 2016 | R | `Mittal16` |
| [Software prefetching for indirect memory accesses](https://doi.org/10.1109/cgo.2017.7863749) | Ainsworth, Jones | IEEE | CGO | C | 2017 | R | `Ainsworth17` |
| [Analytical modeling of cache behavior for affine programs](https://doi.org/10.1145/3158120) | Bao, Krishnamoorthy, Pouchet, Sadayappan | ACM | PACMPL (POPL) | J | 2017 | R | `Bao17` |
| [Complete and Practical Universal Instruction Selection](https://doi.org/10.1145/3126528) | Blindell, Carlsson, Lozano, Schulte | ACM | TECS | J | 2017 | R | `Blindell17` |
| [Reducing calling convention overhead in object-oriented programming on embedded ARM thumb-2 platforms](https://doi.org/10.1145/3136040.3136057) | Caldwell, Chiba | ACM | GPCE | C | 2017 | R | `Caldwell17` |
| [GLORE: generalized loop redundancy elimination upon LER-notation](https://doi.org/10.1145/3133898) | Ding, Shen | ACM | PACMPL (OOPSLA) | J | 2017 | R | `Ding17` |
| [Insufficient Vectorization: A New Method to Exploit Superword Level Parallelism](https://doi.org/10.1587/transinf.2016edp7236) | Gao, Han, Zhao, Li, Liu | IEICE | IEICE Transactions on Information and Systems | J | 2017 | R | `Gao17` |
| [Improving the effectiveness of searching for isomorphic chains in superword level parallelism](https://doi.org/10.1145/3123939.3124554) | Huh, Tuck | ACM | MICRO | C | 2017 | R | `Huh17` |
| [Unbounded superoptimization](https://doi.org/10.1145/3133850.3133856) | Jangda, Yorsh | ACM | Onward! | C | 2017 | R | `Jangda17` |
| [Loop Quasi-Invariant Chunk Detection](https://doi.org/10.1007/978-3-319-68167-2_7) | Moyen, Rubiano, Seiller | Springer | ATVA | C | 2017 | R | `Moyen17` |
| [SuperGraph-SLP Auto-Vectorization](https://doi.org/10.1109/pact.2017.21) | Porpodas | IEEE | PACT | C | 2017 | R | `Porpodas17` |
| [TreeFuser: a framework for analyzing and fusing general recursive tree traversals](https://doi.org/10.1145/3133900) | Sakka, Sundararajah, Kulkarni | ACM | PACMPL (OOPSLA) | J | 2017 | R | `Sakka17` |
| [Locality Transformations for Nested Recursive Iteration Spaces](https://doi.org/10.1145/3037697.3037720) | Sundararajah, Sakka, Kulkarni | ACM | ASPLOS | C | 2017 | R | `Sundararajah17` |
| [Cache locality optimization for recursive programs](https://doi.org/10.1145/3140587.3062385) | Lifflander, Krishnamoorthy | ACM | PLDI | C | 2017 | R | `Lifflander17` |
| [Discovery and exploitation of general reductions: A constraint based approach](https://doi.org/10.1109/cgo.2017.7863746) | Ginsbach, O'Boyle | IEEE | CGO | C | 2017 | R | `Ginsbach17` |
| [VW-SLP: auto-vectorization with adaptive vector width](https://doi.org/10.1145/3243176.3243189) | Porpodas, Rocha, Góes | ACM | PACT | C | 2018 | R | `Porpodas18` |
| [Polyhedral auto-transformation with no integer linear programming](https://doi.org/10.1145/3192366.3192401) | Acharya, Bondhugula, Cohen | ACM | PLDI | C | 2018 | R | `Acharya18` |
| [Synthesizing an instruction selection rule library from semantic specifications](https://doi.org/10.1145/3168821) | Buchwald, Fried, Hack | ACM | CGO | C | 2018 | R | `Buchwald18` |
| [Software multiplexing: share your libraries and statically link them too](https://doi.org/10.1145/3276524) | Dietz, Adve | ACM | PACMPL (OOPSLA) | J | 2018 | R | `Dietz18` |
| [Polyhedral expression propagation](https://doi.org/10.1145/3178372.3179529) | Doerfert, Sharma, Hack | ACM | CC | C | 2018 | R | `Doerfert18` |
| [Improving on Linear Scan Register Allocation](https://doi.org/10.1007/s11633-017-1100-0) | Kananizadeh, Kononenko | Springer | International Journal of Automation and Computing | J | 2018 | R | `Kananizadeh18` |
| [DeLICM: scalar dependence removal at zero memory cost](https://doi.org/10.1145/3168815) | Kruse, Grosser | ACM | CGO | C | 2018 | R | `Kruse18` |
| [Fast-path loop unrolling of non-counted loops to enable subsequent compiler optimizations](https://doi.org/10.1145/3237009.3237013) | Leopoldseder, Schatz, Stadler, Rigger, Würthinger, Mössenböck | ACM | MPLR | C | 2018 | R | `Leopoldseder18` |
| [goSLP: globally optimized superword level parallelism framework](https://doi.org/10.1145/3276480) | Mendis, Amarasinghe | ACM | PACMPL (OOPSLA) | J | 2018 | R | `Mendis18` |
| [Look-ahead SLP: auto-vectorization in the presence of commutative operations](https://doi.org/10.1145/3168807) | Porpodas, Rocha, Góes | ACM | CGO | C | 2018 | R | `Porpodas18b` |
| [Static Instruction Scheduling for High Performance on Limited Hardware](https://doi.org/10.1109/tc.2017.2769641) | Tran, Carlson, Koukos, Sjalander, Spiliopoulos, Kaxiras, Jimborean | IEEE | TCO | J | 2018 | R | `Tran18` |
| [A polyhedral compilation framework for loops with dynamic data-dependent bounds](https://doi.org/10.1145/3178372.3179509) | Zhao, Kruse, Cohen | ACM | CC | C | 2018 | R | `Zhao18` |
| [A Practical and Aggressive Loop Fission Technique](https://doi.org/10.1007/978-3-030-05234-8_9) | Zhao, Li, Han, Zhao, Gao, Zhao, Yahyapour | Springer | ICA3PP | C | 2018 | R | `Zhao18b` |
| [Modeling the conflicting demands of parallelism and Temporal/Spatial locality in affine scheduling](https://doi.org/10.1145/3178372.3179507) | Zinenko, Verdoolaege, Reddy, Shirako, Grosser, Sarkar, Cohen | ACM | CC | C | 2018 | R | `Zinenko18` |
| [A Survey on Compiler Autotuning using Machine Learning](https://doi.org/10.1145/3197978) | Ashouri, Killian, Cavazos, Palermo, Silvano | ACM | CSUR | J | 2018 | R | `Ashouri18` |
| [Machine Learning in Compiler Optimization](https://doi.org/10.1109/jproc.2018.2817118) | Wang, O'Boyle | IEEE | Proc. IEEE | J | 2018 | R | `Wang18` |
| [Dominance-based duplication simulation (DBDS): code duplication to enable compiler optimizations](https://doi.org/10.1145/3168811) | Leopoldseder, Stadler, Würthinger, Eisl, Simon, Mössenböck | ACM | CGO | C | 2018 | R | `Leopoldseder18b` |
| [Combinatorial Register Allocation and Instruction Scheduling](https://doi.org/10.1145/3332373) | Lozano, Carlsson, Blindell, Schulte | ACM | TOPLAS | J | 2019 | R | `Lozano19` |
| [Revec: program rejuvenation through revectorization](https://doi.org/10.1145/3302516.3307357) | Mendis, Jain, Jain, Amarasinghe | ACM | CC | C | 2019 | R | `Mendis19` |
| [Super-Node SLP: Optimized Vectorization for Code Sequences Containing Operators and Their Inverse Elements](https://doi.org/10.1109/cgo.2019.8661192) | Porpodas, Rocha, Brevnov, Goes, Mattson | IEEE | CGO | C | 2019 | R | `Porpodas19` |
| [Function Merging by Sequence Alignment](https://doi.org/10.1109/cgo.2019.8661174) | Rocha, Petoumenos, Wang, Cole, Leather | IEEE | CGO | C | 2019 | R | `Rocha19` |
| [Sound, fine-grained traversal fusion for heterogeneous trees](https://doi.org/10.1145/3314221.3314626) | Sakka, Sundararajah, Newton, Kulkarni | ACM | PLDI | C | 2019 | R | `Sakka19` |
| [Exploring an Alternative Cost Function for Combinatorial Register-Pressure-Aware Instruction Scheduling](https://doi.org/10.1145/3301489) | Shobaki, Kerbow, Pulido, Dobson | ACM | TACO | J | 2019 | R | `Shobaki19` |
| [Vectorizing programs with IF-statements for processors with SIMD extensions](https://doi.org/10.1007/s11227-019-03057-4) | Sun, Gorlatch, Zhao | Springer | JSC | J | 2019 | R | `Sun19` |
| [Composable, sound transformations of nested recursion and loops](https://doi.org/10.1145/3314221.3314592) | Sundararajah, Kulkarni | ACM | PLDI | C | 2019 | R | `Sundararajah19` |
| [Flextended Tiles: A Flexible Extension of Overlapped Tiles for Polyhedral Compilation](https://doi.org/10.1145/3369382) | Zhao, Cohen | ACM | TACO | J | 2019 | R | `Zhao19` |
| [Portable Cost Modeling for Auto-Vectorizers](https://doi.org/10.1109/mascots.2019.00046) | Pohl, Cosenza, Juurlink | IEEE | MASCOTS | C | 2019 | R | `Pohl19` |
| [Survey on Combinatorial Register Allocation and Instruction Scheduling](https://doi.org/10.1145/3200920) | Lozano, Schulte | ACM | CSUR | J | 2019 | R | `Lozano19b` |
| [Tiling Optimizations for Stencil Computations Using Rewrite Rules in L ift](https://doi.org/10.1145/3368858) | Stoltzfus, Hagedorn, Steuwer, Gorlatch, Dubach | ACM | TACO | J | 2019 | R | `Stoltzfus19` |
| [BOLT: A Practical Binary Optimizer for Data Centers and Beyond](https://doi.org/10.1109/cgo.2019.8661201) | Panchenko, Auler, Nell, Ottoni | IEEE | CGO | C | 2019 | R | `Panchenko19` |
| [Effective Loop Fusion in Polyhedral Compilation Using Fusion Conflict Graphs](https://doi.org/10.1145/3416510) | Acharya, Bondhugula, Cohen | ACM | TACO | J | 2020 | R | `Acharya20` |
| [Automatic Generation of Multi-Objective Polyhedral Compiler Transformations](https://doi.org/10.1145/3410463.3414635) | Chelini, Gysi, Grosser, Kong, Corporaal | ACM | PACT | C | 2020 | R | `Chelini20` |
| [Dataflow-based pruning for speeding up superoptimization](https://doi.org/10.1145/3428245) | Mukherjee, Kant, Liu, Regehr | ACM | PACMPL (OOPSLA) | J | 2020 | R | `Mukherjee20` |
| [Effective function merging in the SSA form](https://doi.org/10.1145/3385412.3386030) | Rocha, Petoumenos, Wang, Cole, Leather | ACM | PLDI | C | 2020 | R | `Rocha20` |
| [Vectorization-aware loop unrolling with seed forwarding](https://doi.org/10.1145/3377555.3377890) | Rocha, Porpodas, Petoumenos, Góes, Wang, Cole, Leather | ACM | CC | C | 2020 | R | `Rocha20b` |
| [Optimizing the Memory Hierarchy by Compositing Automatic Transformations on Computations and Data](https://doi.org/10.1109/micro50266.2020.00044) | Zhao, Di | IEEE | MICRO | C | 2020 | R | `Zhao20` |
| [What every scientific programmer should know about compiler optimizations?](https://doi.org/10.1145/3392717.3392754) | Tan, Jiao, Chabbi, Liu | ACM | ICS | C | 2020 | R | `Tan20` |
| [Integer division by constants: optimal bounds](https://doi.org/10.1016/j.heliyon.2021.e07442) | Lemire, Bartlett, Kaser | Elsevier | Heliyon | J | 2021 | R | `Lemire21` |
| [An Experience with Code-Size Optimization for Production iOS Mobile Applications](https://doi.org/10.1109/cgo51591.2021.9370306) | Chabbi, Lin, Barik | IEEE | CGO | C | 2021 | R | `Chabbi21` |
| [VeGen: a vectorizer generator for SIMD and beyond](https://doi.org/10.1145/3445814.3446692) | Chen, Mendis, Carbin, Amarasinghe | ACM | ASPLOS | C | 2021 | R | `Chen21` |
| [Inlining for Code Size Reduction](https://doi.org/10.1145/3475061.3475081) | Damásio, Pacheco, Goes, Pereira, Rocha | ACM | SBLP | C | 2021 | R | `Damasio21` |
| [Monoparametric Tiling of Polyhedral Programs](https://doi.org/10.1007/s10766-021-00694-2) | Iooss, Alias, Rajopadhye | Springer | JPP | J | 2021 | R | `Iooss21` |
| [A practical tile size selection model for affine loop nests](https://doi.org/10.1145/3447818.3462213) | Narasimhan, Acharya, Baid, Bondhugula | ACM | ICS | C | 2021 | R | `Narasimhan21` |
| [HyFM: function merging for free](https://doi.org/10.1145/3461648.3463852) | Rocha, Petoumenos, Wang, Cole, Hazelwood, Leather | ACM | LCTES | C | 2021 | R | `Rocha21` |
| [Simplifying dependent reductions in the polyhedral model](https://doi.org/10.1145/3434301) | Yang, Atkinson, Carbin | ACM | PACMPL (POPL) | J | 2021 | R | `Yang21` |
| [egg: Fast and extensible equality saturation](https://doi.org/10.1145/3434304) | Willsey, Nandi, Wang, Flatt, Tatlock, Panchekha | ACM | PACMPL (POPL) | J | 2021 | R | `Willsey21` |
| [MLIR: Scaling Compiler Infrastructure for Domain Specific Computation](https://doi.org/10.1109/cgo51591.2021.9370308) | Lattner, Amini, Bondhugula, Cohen, Davis, Pienaar, Riddle, Shpeisman, Vasilache, Zinenko | IEEE | CGO | C | 2021 | R | `Lattner21` |
| [MLGO: a Machine Learning Guided Compiler Optimizations Framework](https://doi.org/10.48550/arxiv.2101.04808) | Trofin, Qian, Brevdo, Lin, Choromanski, Li | - | arXiv | P | 2021 | R | `Trofin21` |
| [Mutual Inlining: An Inlining Algorithm to Reduce the Executable Size](https://doi.org/10.5121/csit.2022.120601) | Ben-Asher, Faour, Shinaar | AIRCC | Embedded Systems and Applications | C | 2022 | R | `BenAsher22` |
| [All you need is superword-level parallelism: systematic control-flow vectorization with SLP](https://doi.org/10.1145/3519939.3523701) | Chen, Mendis, Amarasinghe | ACM | PLDI | C | 2022 | R | `Chen22` |
| [An SLP Vectorization Method Based on Equivalent Extended Transformation](https://doi.org/10.1155/2022/1832522) | Feng, He, Tao, Ma | Wiley | Wireless Communications and Mobile Computing | J | 2022 | R | `Feng22` |
| [RollBin: reducing code-size via loop rerolling at binary level](https://doi.org/10.1145/3519941.3535072) | Ge, Mo, Wu, Zhang, Lu | ACM | LCTES | C | 2022 | R | `Ge22` |
| [Structure Peeling Based on Link Time Optimization in the GCC compiler](https://doi.org/10.1109/ispds56360.2022.9874019) | Huang, Jiang, Gao | IEEE | ISPDS | C | 2022 | R | `Huang22` |
| [Fine-Granular Computation and Data Layout Reorganization for Improving Locality](https://doi.org/10.1145/3508352.3549386) | Kandemir, Tang, Kotra, Karakoy | ACM | ICCAD | C | 2022 | R | `Kandemir22` |
| [A Methodology for Efficient Tile Size Selection for Affine Loop Kernels](https://doi.org/10.1007/s10766-022-00734-5) | Kelefouras, Djemame, Keramidas, Voros | Springer | JPP | J | 2022 | R | `Kelefouras22` |
| [Combining Run-Time Checks and Compile-Time Analysis to Improve Control Flow Auto-Vectorization](https://doi.org/10.1145/3559009.3569663) | Liu, Laird, Tsang, Mahjour, Dehnavi | ACM | PACT | C | 2022 | R | `Liu22` |
| [Loop Rolling for Code Size Reduction](https://doi.org/10.1109/cgo53902.2022.9741256) | Rocha, Petoumenos, Franke, Bhatotia, O’Boyle | IEEE | CGO | C | 2022 | R | `Rocha22` |
| [F3M: Fast Focused Function Merging](https://doi.org/10.1109/cgo53902.2022.9741269) | Stirling, Rodrigo C. O., Hazelwood, Leather, O’Boyle, Petoumenos | IEEE | CGO | C | 2022 | R | `Stirling22` |
| [UniRec: a unimodular-like framework for nested recursions and loops](https://doi.org/10.1145/3563333) | Sundararajah, Saumya, Kulkarni | ACM | PACMPL (OOPSLA) | J | 2022 | R | `Sundararajah22` |
| [SSA-based Compiler Design](https://doi.org/10.1007/978-3-030-80515-9) | Rastello, Bouchez Tichadou | Springer | Book | B | 2022 | R | `Rastello22` |
| [Bridging Control-Centric and Data-Centric Optimization](https://doi.org/10.1145/3579990.3580018) | Ben-Nun, Ates, Calotoiu, Hoefler | ACM | CGO | C | 2023 | R | `BenNun23` |
| [Register Allocation for Compressed ISAs in LLVM](https://doi.org/10.1145/3578360.3580261) | Fried, Stemmer-Grabow, Wachter | ACM | CC | C | 2023 | R | `Fried23` |
| [Lazy Evaluation for the Lazy: Automatically Transforming Call-by-Value into Call-by-Need](https://doi.org/10.1145/3578360.3580270) | Campos Ferreira Guimarães, Quintão Pereira | ACM | CC | C | 2023 | R | `CamposFerreiraGuimaraes23` |
| [Linker Code Size Optimization for Native Mobile Applications](https://doi.org/10.1145/3578360.3580256) | Liu, Farooq, Zhao, Liu, Sun | ACM | CC | C | 2023 | R | `Liu23` |
| [HyBF: A Hybrid Branch Fusion Strategy for Code Size Reduction](https://doi.org/10.1145/3578360.3580267) | Rocha, Saumya, Sundararajah, Petoumenos, Kulkarni, O’Boyle | ACM | CC | C | 2023 | R | `Rocha23` |
| [To Pack or Not to Pack: A Generalized Packing Analysis and Transformation](https://doi.org/10.1145/3579990.3580024) | Salvador Rohwedder, Henderson, De Carvalho, Chen, Amaral | ACM | CGO | C | 2023 | R | `SalvadorRohwedder23` |
| [Global Store Statement Aggregation](https://doi.org/10.1109/paap60200.2023.10391749) | Sano, Sumikawa | IEEE | PAAP | C | 2023 | R | `Sano23` |
| [Lazy Demand-driven Partial Redundancy Elimination](https://doi.org/10.2197/ipsjjip.31.459) | Yanase, Sumikawa | IPSJ | Journal of Information Processing | J | 2023 | R | `Yanase23` |
| [Modeling the Interplay between Loop Tiling and Fusion in Optimizing Compilers Using Affine Relations](https://doi.org/10.1145/3635305) | Zhao, Xu, Di, Nie, Hu, Yi, Yang, Geng, Zhang, Li, Gan, Jin | ACM | TOCS | J | 2023 | R | `Zhao23` |
| [The algorithm and implementation of an extension to LLVM for solving the blocking between instruction sink and division-modulo combine](https://doi.org/10.1080/09540091.2023.2273219) | Zhuang, Lin, Huang | T&F | Connection Science | J | 2023 | R | `Zhuang23` |
| [Parsimony: Enabling SIMD/Vector Programming in Standard Compiler Flows](https://doi.org/10.1145/3579990.3580019) | Kandiah, Lustig, Villa, Nellans, Hardavellas | ACM | CGO | C | 2023 | R | `Kandiah23` |
| [Propeller: A Profile Guided, Relinking Optimizer for Warehouse-Scale Applications](https://doi.org/10.1145/3575693.3575727) | Shen, Pszeniczny, Lavaee, Kumar, Tallam, Li | ACM | ASPLOS | C | 2023 | R | `Shen23` |
| [Lazy Sparse Conditional Constant Propagation in the Sea of Nodes](https://doi.org/10.1145/3679007.3685059) | Aigner, Barany, Mössenböck | ACM | MPLR | C | 2024 | R | `Aigner24` |
| [A Framework for Fine-Grained Program Versioning](https://doi.org/10.1109/micro61859.2024.00024) | Chen, Amarasinghe | IEEE | MICRO | C | 2024 | R | `Chen24` |
| [PolyTOPS: Reconfigurable and Flexible Polyhedral Scheduler](https://doi.org/10.1109/cgo57630.2024.10444791) | Consolaro, Zhang, Razanajato, Lossing, Tchoulak, Susungi, Araujo Alves, Zhang, Barthou, Ancourt, Bastoul | IEEE | CGO | C | 2024 | R | `Consolaro24` |
| [Fast and Optimal Extraction for Sparse Equality Graphs](https://doi.org/10.1145/3689801) | Goharshady, Lam, Parreaux | ACM | PACMPL (OOPSLA) | J | 2024 | R | `Goharshady24` |
| [Optimistic and Scalable Global Function Merging](https://doi.org/10.1145/3652032.3657575) | Lee, Ren, Hoag | ACM | LCTES | C | 2024 | R | `Lee24` |
| [Procedural Abstraction on RISC-V Using TP Register](https://doi.org/10.1109/itnec60942.2024.10733182) | Li, Liu | IEEE | ITNEC | C | 2024 | R | `Li24` |
| [Minotaur: A SIMD-Oriented Synthesizing Superoptimizer](https://doi.org/10.1145/3689766) | Liu, Mada, Regehr | ACM | PACMPL (OOPSLA) | J | 2024 | R | `Liu24` |
| [Towards a universal and portable assembly code size reduction: a case study of RISC-V ISA](https://doi.org/10.1007/s42514-024-00190-2) | Liu, Gao, Liang, Peng, Wang | Springer | CCF Transactions on High Performance Computing | J | 2024 | R | `Liu24b` |
| [Hydra: Generalizing Peephole Optimizations with Program Synthesis](https://doi.org/10.1145/3649837) | Mukherjee, Regehr | ACM | PACMPL (OOPSLA) | J | 2024 | R | `Mukherjee24` |
| [Region-Based Data Layout via Data Reuse Analysis](https://doi.org/10.1145/3640537.3641571) | Salvador Rohwedder, L. De Carvalho, Amaral | ACM | CC | C | 2024 | R | `SalvadorRohwedder24` |
| [BitEA: BitVertex Evolutionary Algorithm to Enhance Performance for Register Allocation](https://doi.org/10.1109/access.2024.3446596) | Terci, Abdulhalik, Bayrakci, Boz | IEEE | IEEE Access | J | 2024 | R | `Terci24` |
| [Loop Unrolling Based on SLP and Register Pressure Awareness](https://doi.org/10.1109/icnc-fskd64080.2024.10702289) | Ye, Jiao | IEEE | ICNC-FSKD | C | 2024 | R | `Ye24` |
| [A Survey of General-purpose Polyhedral Compilers](https://doi.org/10.1145/3674735) | Thangamani, Loechner, Genaud | ACM | TACO | J | 2024 | R | `Thangamani24` |
| [Compiler Autotuning through Multiple-phase Learning](https://doi.org/10.1145/3640330) | Zhu, Hao, Chen | ACM | TOSEM | J | 2024 | R | `Zhu24` |
| [UJOpt: Heuristic Approach for Applying Unroll-and-Jam Optimization and Loop Order Selection](https://doi.org/10.1145/3721145.3725778) | Babalad, Shevade, Thazhuthaveetil, Govindarajan | ACM | ICS | C | 2025 | R | `Babalad25` |
| [Faster Chaitin-like Register Allocation via Grammatical Decompositions of Control-Flow Graphs](https://doi.org/10.1145/3669940.3707286) | Cai, Goharshady, Hitarth, Lam | ACM | ASPLOS | C | 2025 | R | `Cai25` |
| [Postiz: Extending Post-increment Addressing for Loop Optimization and Code Size Reduction](https://doi.org/10.1145/3696443.3708935) | Fan, Guan, Hu, Shi, Zhou, Yao | ACM | CGO | C | 2025 | R | `Fan25` |
| [Scalar Interpolation: A Better Balance between Vector and Scalar Execution for SuperScalar Architectures](https://doi.org/10.1145/3696443.3708950) | Ghanbari, Kao, De Carvalho, Amiri, Amaral | ACM | CGO | C | 2025 | R | `Ghanbari25` |
| [Maximal Simplification of Polyhedral Reductions](https://doi.org/10.1145/3704839) | Narmour, Yuki, Rajopadhye | ACM | PACMPL (POPL) | J | 2025 | R | `Narmour25` |
| [Multiple Function Merging for Code Size Reduction](https://doi.org/10.1145/3702000) | Saito, Sakamoto, Washizaki, Fukazawa | ACM | TACO | J | 2025 | R | `Saito25` |
| [REFIT: Improve Code Efficiency via Binary Level Loop Optimization](https://doi.org/10.1109/icccs65393.2025.11069474) | Zhang, Chen, Pan, Zheng, Sun, Zhang | IEEE | ICCCS | C | 2025 | R | `Zhang25` |
| [Leveraging Compilation Statistics for Compiler Phase Ordering](https://doi.org/10.1109/ipdps64566.2025.00054) | Zhao, Xia, Wang | IEEE | IPDPS | C | 2025 | R | `Zhao25` |
| [Towards Efficient Compiler Auto-tuning: Leveraging Synergistic Search Spaces](https://doi.org/10.1145/3696443.3708961) | Pan, Wei, Xing, Wu, Zhao | ACM | CGO | C | 2025 | R | `Pan25` |
| [Near-Pruned single assignment transformation of programs](https://doi.org/10.1016/j.cola.2025.101324) | Fajge, Halder | Elsevier | COLA | J | 2025 | R | `Fajge25` |
| [Exploiting Undefined Behavior in C/C++ Programs for Optimization: A Study on the Performance Impact](https://doi.org/10.1145/3729260) | Popescu, Lopes | ACM | PACMPL (OOPSLA) | J | 2025 | R | `Popescu25` |
| [Slotted E-Graphs: First-Class Support for (Bound) Variables in E-Graphs](https://doi.org/10.1145/3729326) | Schneider, Rossel, Shaikhha, Goens, Kœhler, Steuwer | ACM | PACMPL (PLDI) | J | 2025 | R | `Schneider25` |
