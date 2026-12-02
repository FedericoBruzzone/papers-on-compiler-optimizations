# Papers on Compiler Optimizations: Analysis and Transformations

> [!NOTE]
> This repository is updated periodically.
> The papers up to 1994 should be almost complete. The following years are being added incrementally.
> **Contributions are welcome!**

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

Type:
- C: Conference
- J: Journal
- W: Workshop

Authors: surnames of all the authors

BibTeX: the key of the entry in [papers.bib](./papers.bib)

| Paper Title | Authors | Venue Type | Venue Name | Type | Year | Sources | BibTeX |
|---|---|---|---|---|---|---|---|
| [The problem of simplifying truth functions](https://doi.org/10.1080/00029890.1952.11988183) | Quine | T&F | AMM | J | 1952 | O | `Quine52` |
| [Minimization of Boolean functions](https://doi.org/10.1002/j.1538-7305.1956.tb03835.x) | McCluskey | Bell Labs | Bell System Tech. J. | J | 1956 | O | `McCluskey56` |
| [The FORTRAN automatic coding system](https://doi.org/10.1145/1455567.1455599) | Backus, Beeber, Best, Goldberg, Haibt, Herrick, Nelson, Sayre, Sheridan, Stern, Ziller, Hughes, Nutt | - | WJCC | C | 1957 | - | `Backus57` |
| [An algorithm for translating Boolean expressions](https://doi.org/10.1145/321119.321121) | Arden, Galler, Graham | ACM | JACM | J | 1962 | S | `Arden62` |
| [A programming language](https://doi.org/10.1145/1460833.1460872) | Iverson | ACM | AFIPS (SJCC) | C | 1962 | - | `Iverson62` |
| [High speed compilation of efficient object code](https://doi.org/10.1145/365474.365489) | Gear | ACM | CACM | J | 1965 | D | `Gear65` |
| [Peephole optimization](https://doi.org/10.1145/364995.365000) | McKeeman | ACM | CACM | J | 1965 | E | `McKeeman65` |
| [Index Register Allocation](https://doi.org/10.1145/321312.321317) | Horwitz, Karp, Miller, Winograd | ACM | JACM | J | 1966 | E | `Horwitz66` |
| [Analysis of Programs for Parallel Processing](https://doi.org/10.1109/PGEC.1966.264565) | Bernstein | IEEE | TC (TEC) | J | 1966 | O | `Bernstein66` |
| [Program optimization](https://doi.org/10.1145/68182.68200) | Allen | - | PP | C | 1966 | A, D, E, M, O, S | `Allen66` |
| [Object code optimization](https://doi.org/10.1145/362835.362838) | Lowry, Medlock | ACM | CACM | J | 1969 | A, D, E | `Lowry69` |
| [Expression optimization using unary complement operators](http://dx.doi.org/10.1145/800028.808485) | Frailey | ACM | PLDI (SCO) | C | 1970 | E | `Frailey70` |
| [Local optimizations](https://doi.org/10.1145/390013.808484) | Bagwell | ACM | PLDI (SCO) | C | 1970 | E | `Bagwell70` |
| [Detection and parallel execution of independent instructions](https://doi.org/10.1109/T-C.1970.222795) | Tjaden, Flynn | IEEE | TCO | J | 1970 | S | `Tjaden70` |
| [Global common subexpression elimination](https://doi.org/10.1145/800028.808480) | Cocke | ACM | PLDI (SCO) | C | 1970 | D, E, M | `Cocke70` |
| [The Generation of Optimal Code for Arithmetic Expressions](https://doi.org/10.1145/321607.321620) | Sethi, Ullman | ACM | JACM | J | 1970 | D, E, M | `Sethi70` |
| [Control flow analysis](https://doi.org/10.1145/390013.808479) | Allen | ACM | PLDI (SCO) | C | 1970 | D, E | `Allen70` |
| A Basis for Program Optimization | Allen | IFIP | NH | C | 1971 | A, D, E, M, O, S | `Allen71` |
| A catalogue of optimizing transformations | Allen, Cocke | - | PH | C | 1972 | A, D, E, M, O, S | `Allen72` |
| [Flow graph reducibility](https://doi.org/10.1145/800152.804919) | Hecht, Ullman | ACM | STOC | C | 1972 | D | `Hecht72` |
| [Use-definition chains with applications](https://doi.org/https://doi.org/10.1016/0096-0551(78)90009-7) | Kennedy | Elsevier | COLA (COMLAN) | C | 1972 | E | `Kennedy78` |
| A global flow analysis algorithm | Kennedy | T&F | JCM | J | 1972 | E | `Kennedy72` |
| [Safety of code motion](https://doi.org/10.1080/00207167208803056) | Kennedy | T&F | JCM | J | 1972 | O | `Kennedy72b` |
| [On the Number of Operations Simultaneously Executable in Fortran-Like Programs and Their Resulting Speedup](https://doi.org/10.1109/T-C.1972.223501) | Kuck, Muraoka, Chen | IEEE | TCO | J | 1972 | D, O | `Kuck72` |
| [Complete register allocation problems](https://doi.org/10.1145/800125.80404) | Sethi | ACM | STOC | C | 1973 | - | `Sethi73` |
| [Testing flow graph reducibility](https://doi.org/10.1145/800125.804040) | Tarjan | ACM | STOC | C | 1973 | A | `Tarjan73` |
| [A unified approach to global program optimization](https://doi.org/10.1145/512927.512945) | Kildall | ACM | POPL | C | 1973 | A, D, E, M, O, S | `Kildall73` |
| [Fast algorithms for the elimination of common subexpressions](https://link.springer.com/article/10.1007/BF00289078) | Ullman | Springer | Acta Inf. | J | 1973 | A, D, E, O | `Ullman73` |
| [Interprocedural Analysis and the Information derived by it](https://doi.org/10.1007/BF00264216) | Allen | Springer | Prog. Meth. | J | 1974 | - | `Allen74b` |
| [Register allocation via usage counts](https://doi.org/10.1145/361179.361201) | Freiburghouse | ACM | CACM | J | 1974 | A | `Freiburghouse74` |
| [Analysis of structured programs](https://doi.org/10.1145/800125.804055) | Kosaraju | ACM | STOC | C | 1974 | D | `Kosaraju73` |
| [Characterizations of Reducible Flow Graphs](https://doi.org/10.1145/321832.321835) | Hecht, Ullman | ACM | JACM | J | 1974 | D, E | `Hecht74` |
| [The parallel execution of DO loops](https://doi.org/10.1145/360827.360844) | Lamport | ACM | CACM | J | 1974 | D, O | `Lamport74` |
| [Interprocedural Data Flow Analysis](https://doi.org/10.1145/567446.567455) | Allen | - | IFIP | J | 1974 | D, O | `Allen74` |
| [Application of lattice algebra to loop optimization](https://doi.org/10.1145/512976.512977) | Fong, Kam, Ullman | ACM | POPL | C | 1975 | - | `Fong75` |
| [Program optimization - theory and practice](https://doi.org/10.1145/390015.808407) | Loveman, Faneuf | ACM | PLDI (SCC) | C | 1975 | - | `Loveman75` |
| Time and parallel processor bounds for linear recurrence systems | Chen, Kuck | IEEE | TCO | J | 1975 | S | `Chen75` |
| [A simple algorithm for global data flow analysis problems](https://doi.org/10.1145/512927.512946) | Hecht, Ullman | SIAM | SICOMP | J | 1975 | A, E, O | `Hecht75` |
| [Program improvement by source to source transformation](http://dx.doi.org/10.1145/800168.811548) | Loveman | ACM | POPL | C | 1976 | - | `Loveman76` |
| [A program data flow analysis procedure](https://doi.org/10.1145/360018.360025) | Allen, Cocke | ACM | CACM | J | 1976 | A | `Allen76` |
| [Recursion analysis for compiler optimization](https://doi.org/10.1145/360336.360341) | Walter | ACM | CACM | J | 1976 | O | `Walter76` |
| [Optimal Code Generation for Expression Trees](https://doi.org/10.1145/321958.321970) | Aho, Johnson | ACM | JACM | J | 1976 | A, D, E | `Aho76b` |
| [A Fast and Usually Linear Algorithm for Global Flow Analysis](https://doi.org/10.1145/321921.321939) | Graham, Wegman | ACM | JACM | J | 1976 | E, O | `Graham76` |
| [An efficient resource-constrained global scheduling technique for superscalar and VLIW processors](https://doi.org/10.1145/144965.145000) | Moon, Ebcioğlu | ACM | MICRO | W | 1992 | - | `Moon92` |
| [Code generation for expressions with common subexpressions](https://doi.org/10.1145/321992.322001) | Aho, Johnson, Ullman | ACM | POPL | C | 1976 | E, S | `Aho76` |
| [Global data flow analysis and iterative algorithms](https://doi.org/10.1145/321921.321938) | Kam, Ullman | ACM | JACM | J | 1976 | E, O | `Kam76` |
| [Compiler Analysis of the Value Ranges for Variables](https://doi.org/10.1109/TSE.1977.231133) | Harrison | IEEE | TSE | J | 1977 | - | `Harrison77` |
| [On Live-Dead Analysis for Global Data Flow Problems](https://doi.org/10.1145/322017.322027) | Kou | ACM | JACM | J | 1977 | A | `Kou77` |
| [Symbolic evaluation and the global value graph](https://doi.org/10.1145/512950.512961) | Reif, Lewis | ACM | POPL | C | 1977 | A | `Reif77` |
| [High-level data flow analysis](https://doi.org/10.1145/359842.359849) | Rosen | ACM | CACM | J | 1977 | A | `Rosen77` |
| [Abstract interpretation](https://doi.org/10.1145/512950.512973) | Cousot, Cousot | ACM | POPL | C | 1977 | D | `Cousot77` |
| [An algorithm for reduction of operator strength](https://doi.org/10.1145/359863.359888) | Cocke, Kennedy | ACM | CACM | J | 1977 | E | `Cocke77` |
| A transformation system for developing recursive programs | Burstall, Darlington | ACM | JACM | J | 1977 | S | `Burstall77` |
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
| [Structural analysis: A new approach to flow analysis in optimizing compilers](https://doi.org/10.1016/0096-0551(80)90007-7) | Sharir | Elsevier | COLA (COMLAN) | C | 1980 | A | `Sharir80` |
| [The design and application of a retargetable peephole optimizer](https://doi.org/10.1145/357094.357098) | Davidson, Fraser | ACM | TOPLAS | J | 1980 | E | `Davidson80` |
| [Data flow supercomputers](https://doi.org/10.1109/MC.1980.1653418) | Dennis | IEEE | Computer | J | 1980 | S | `Dennis80` |
| A composite algorithm for strength reduction and code movement optimization | Dhamdhere, Isaac | Springer | ACIS | J | 1980 | E | `Dhamdhere80` |
| High-speed multiprocessors and compilation techniques | Padua, Kuck, Lawrie | IEEE | TCO | J | 1980 | S | `Padua80` |
| [Interprocedural data flow analysis in the presence of pointers, procedure variables, and label variables](https://doi.org/10.1145/567446.567455) | Weihl | ACM | POPL | C | 1980 | A, E, O | `Weihl80` |
| [Deciding Linear Inequalities by Computing Loop Residues](https://doi.org/10.1145/322276.322288) | Shostak | ACM | JACM | J | 1981 | D | `Shostak81` |
| [A precise inter-procedural data flow algorithm](https://doi.org/10.1145/567532.567556) | Myers | ACM | POPL | C | 1981 | O, S | `Myers81` |
| [Register allocation via coloring](https://doi.org/10.1016/0096-0551(81)90025-5) | Chaitin, Auslander, Chandra, Cocke, Hopkins, Markstein | Elsevier | COLA (COMLAN) | C | 1981 | A, D, E, O, S | `Chaitin81` |
| [Reduction of operator strength](https://doi.org/10.1145/359863.359888) | Allen, Cocke, Kennedy | NJ | Program flow analysis | J | 1981 | A, E, S | `Allen81` |
| [Dependence graphs and compiler optimizatlons](https://doi.org/10.1145/567532.567555) | Kuck, Kuhn, Padua, Leasure, Wolfe | ACM | POPL | C | 1981 | O, S | `Kuck81b` |
| [On the performance enhancement of paging systems through program analysis and transformations](https://doi.org/10.1109/TC.1981.1675792) | Kuck, Lawrie | IEEE | TCO | J | 1981 | D, S | `Kuck81` |
| [Using peephole optimization on intermediate code](https://doi.org/10.1145/357153.357155) | Tanenbaum, van Staveren, Stevenson | ACM | TOPLAS | J | 1982 | - | `Tanenbaum82` |
| [Optimizing delayed branches](https://doi.org/10.1145/1014194.800941) | Gross, Hennessy | ACM | MICRO | W | 1982 | D | `Gross82` |
| A composite hoisting-strength reduction transformation for global program optimization part i | Joshi, Dhamdhere | T&F | JCM | J | 1982 | E | `Joshi82` |
| [Optimization of range checking](https://doi.org/10.1145/800230.806986) | Markstein, Cocke, Markstein | ACM | PLDI (SCC) | C | 1982 | E | `Markstein82` |
| [Register allocation and spilling via graph coloring](https://doi.org/10.1145/872726.806984) | Chaitin | ACM | PLDI | C | 1982 | A, D, E, M, O, S | `Chaitin82` |
| [Smallest-last ordering and clustering and graph coloring algorithms](https://doi.org/10.1145/2402.322385) | Matula, Beck | ACM | JACM | J | 1983 | - | `Matula83` |
| [Experience with the SETL optimizer](https://doi.org/10.1145/357195.357197) | Freudenberger, Schwartz, Sharir | ACM | TOPLAS | J | 1983 | S | `Freudenberger83` |
| [Postpass Code Optimization of Pipeline Constraints](https://doi.org/10.1145/2166.357217) | Hennessy, Gross | ACM | TOPLAS | J | 1983 | A, E | `Hennessy83` |
| [Conversion of control dependence to data dependence](https://doi.org/10.1145/567067.567085) | Allen, Kennedy, Porterfield, Warren | ACM | POPL | C | 1983 | O, S | `Allen83` |
| [Code selection through object code optimization](https://doi.org/10.1145/1780.1783) | Davidson, Fraser | ACM | TOPLAS | J | 1984 | - | `Davidson84c` |
| [Register allocation and exhaustive peephole optimization](https://doi.org/10.1145/364995.365000) | Davidson, Fraser | Wiley | SPE | J | 1984 | E | `Davidson84b` |
| [Automatic generation of peephole optimizations](https://doi.org/10.1145/364995.365000) | Davidson, Fraser | Springer | CC | C | 1984 | E | `Davidson84` |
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
| [Efficient compilation of linear recursive functions into object level loops](https://doi.org/10.1145/12276.13332) | Harrison, Khoshnevisan | ACM | PLDI (SCC) | C | 1985 | - | `Harrison86` |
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
| [Automatic inference and fast interpretation of peephole optimization rules](https://doi.org/10.1145/364995.365000) | Davidson, Fraser | Wiley | SPE | J | 1987 | E | `Davidson87` |
| [Compiler Algorithms for Synchronization](https://doi.org/10.1109/TC.1987.5009499) | Midkiff, Padua | IEEE | TCO | J | 1987 | O | `Midkiff87` |
| [Automatic decomposition of scientific programs for parallel execution](https://doi.org/10.1145/41625.41631) | Allen, Callahan, Kennedy | ACM | POPL | C | 1987 | O | `Allen87b` |
| [Guided Self-Scheduling: A Practical Scheduling Scheme for Parallel Supercomputers](https://doi.org/10.1109/TC.1987.5009495) | Polychronopoulos, Kuck | IEEE | TCO | J | 1987 | S | `Polychronopoulos87b` |
| Loop coalescing: A compiler transformation for parallel machines | Polychronopoulos | ACM | ICPP | C | 1987 | S | `Polychronopoulos87` |
| Strategies for cache and local memory management by global program transformation | Gannon, Jalby, Gallivan | Springer | ICS | C | 1987 | S | `Gannon87` |
| [The program dependence graph and its use in optimization](https://doi.org/10.1145/24039.24041) | Ferrante, Ottenstein, Warren | ACM | TOPLAS | J | 1987 | A, E, M, O | `Ferrante87` |
| [Automatic translation of Fortran programs to vector form](https://doi.org/10.1145/41625.41631) | Allen, Kennedy | ACM | TOPLAS | J | 1987 | D, O, S | `Allen87` |
| [Safety consideration for storage allocation optimizations](https://doi.org/10.1145/53990.53991) | Chase | ACM | PLDI | C | 1988 | - | `Chase88` |
| [Efficient and correct execution of parallel programs that share memory](https://doi.org/10.1145/42190.42277) | Shasha, Snir | ACM | TOPLAS (LOPES) | C | 1988 | - | `Shasha88` |
| [On the control dependence in the program dependence graph](https://doi.org/10.1145/322609.322862) | Natour | ACM | CSC | C | 1988 | - | `Natour88` |
| [Resource requirements of dataflow programs](https://dl.acm.org/doi/10.5555/52400.52417) | Culler, Arvind | ACM | ISCA | C | 1988 | - | `Culler88` |
| [Incremental data flow analysis via dominator and attribute update](http://dx.doi.org/10.1145/73560.73584) | Carroll, Ryder | ACM | POPL | C | 1988 | - | `Carroll88` |
| [An efficient approach to data flow analysis in a multiple pass global optimizer](https://doi.org/10.1145/960116.54006) | Jain, Thompson | ACM | PLDI | C | 1988 | A | `Jain88` |
| [A solution to a problem with Morel and Renvoise's ``Global optimization by suppression of partial redundancies''](https://doi.org/10.1145/359060.359069) | Drechsler, Stadel | ACM | TOPLAS | J | 1988 | E | `Drechsler88` |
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
| [Interprocedural side-effect analysis in linear time](https://doi.org/10.1145/62116.62125) | Cooper, Kennedy | ACM | PLDI | C | 1988 | A, E, O | `Cooper88` |
| A mathematics of arrays | Mullin | Syracuse | PhD Thesis | W | 1988 | - | `Mullin88` |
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
| [On optimal parallelization of arbitrary loops](https://doi.org/10.1016/0743-7315(91)90118-S) | Schwiegelshohn, Gasperoni, Ebcioğlu | Elsevier | JPDC | J | 1991 | - | `Schwiegelshohn91` |
| [On the adequacy of dependence-based representations for programs with heaps](https://doi.org/10.1007/3-540-54415-1_55) | Pfeiffer, Selke | Springer | TACS | C | 1991 | - | `Pfeiffer91` |
| [Program optimization and parallelization using idioms](http://dx.doi.org/10.1145/99583.99597) | Pinter, Pinter | ACM | POPL | C | 1991 | - | `Pinter91` |
| [Automatic construction of sparse data flow evaluation graphs](http://dx.doi.org/10.1145/99583.99594) | Choi, Cytron, Ferrante | ACM | POPL | C | 1991 | - | `Choi91` |
| [Compiler optimizations for Fortran D on MIMD distributed-memory machines](https://doi.org/10.1145/125826.125886) | Hiranandani, Kennedy, Tseng | ACM | SC | C | 1991 | - | `Hiranandani91` |
| [Register allocation via hierarchical graph coloring](https://doi.org/10.1145/113446.113462) | Callahan, Koblenz | ACM | PLDI | C | 1991 | A | `Callahan91` |
| [Circular scheduling: a new technique to perform software pipelining](https://doi.org/10.1145/113445.113464) | Jain | ACM | PLDI | C | 1991 | A | `Jain91` |
| [Efficient DAG construction and heuristic calculation for instruction scheduling](https://doi.org/10.1145/123465.123482) | Smotherman, Krishnamurthy, Aravind, Hunnicutt | ACM | MICRO | W | 1991 | E | `Smotherman91` |
| [Efficiently computing static single assignment form and the control dependence graph](https://doi.org/10.1145/115372.115320) | Cytron, Ferrante, Rosen, Wegman, Zadeck | ACM | TOPLAS | J | 1991 | M | `Cytron91b` |
| [Software prefetching](https://doi.org/10.1145/106972.106979) | Callahan, Kennedy, Porterfield | ACM | ASPLOS | C | 1991 | O | `Callahan91b` |
| [Compiling global name-space parallel loops for distributed execution](https://doi.org/10.1109/71.97901) | Koelbel, Mehrotra | IEEE | TPDS | J | 1991 | O | `Koelbel91` |
| An implementation of interprocedural bounded regular section analysis | Havlak, Kennedy | ACM | TPDS | J | 1991 | O | `Havlak91` |
| Limits of instruction-level parallelism | Wall | ACM | ASPLOS | C | 1991 | S | `Wall91` |
| [Uniform techniques for loop optimization](https://doi.org/10.1145/109025.109108) | Pugh | ACM | ICS | C | 1991 | S | `Pugh91` |
| [A data locality optimizing algorithm](https://doi.org/10.1145/113445.113449) | Wolf, Lam | ACM | PLDI | C | 1991 | A, D, M, O | `Wolf91b` |
| [Constant propagation with conditional branches](https://doi.org/10.1145/103135.103136) | Wegman, Zadeck | ACM | TOPLAS | J | 1991 | A, E, M, O, S | `Wegman91` |
| [Efficient and exact data dependence analysis](https://doi.org/10.1145/113446.113447) | Maydan, Hennessy, Lam | ACM | PLDI | C | 1991 | A, D, O | `Maydan91` |
| [Efficiently computing static single assignment](https://doi.org/10.1145/115372.115320) | Cytron, Ferrante, Rosen, Wegman, Zadeck | ACM | TOPLAS | J | 1991 | A, D, E, O | `Cytron91` |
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
| [Access normalization: loop restructuring for NUMA compilers](https://doi.org/10.1145/143371.143541) | Li, Pingali | ACM | ASPLOS | C | 1991 | - | `Li92b` |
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
| Some efficient solutions to the affine scheduling problem. I. One-dimensional time | Feautrier | Elsevier | JPP | J | 1992 | D | `Feautrier92` |
| [Some efficient solutions to the affine scheduling problem. Part II. Multidimensional time](https://doi.org/10.1007/BF01379404) | Feautrier | Springer | JPP | J | 1992 | D | `Feautrier92b` |
| [Avoiding unconditional jumps by code replication](https://doi.org/10.1145/143095.143144) | Mueller, Whalley | ACM | PLDI | C | 1992 | E | `Mueller92` |
| [Rematerialization](https://doi.org/10.1145/143103.143143) | Briggs, Cooper, Torczon | ACM | PLDI | C | 1992 | E | `Briggs92b` |
| [Coloring register pairs](https://doi.org/10.1145/143103.143135) | Briggs, Cooper, Torczon | ACM | TOPLAS (LOPLAS) | J | 1992 | E | `Briggs92` |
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
| [The power test for data dependence](https://doi.org/10.1109/71.159042) | Wolfe, Tseng | IEEE | TCO | J | 1992 | A, S | `Wolfe92` |
| [Eliminating branches using a superoptimizer and the GNU C compiler](https://doi.org/10.1145/143095.143146) | Granlund, Kenner | ACM | PLDI | C | 1992 | E, S | `Granlund92` |
| [Design and evaluation of a compiler algorithm for prefetching](https://doi.org/10.1145/143371.143488) | Mowry, Lam, Gupta | ACM | ASPLOS | C | 1992 | D, O | `Mowry92` |
| [Data dependence and data-flow analysis of arrays](https://doi.org/10.1007/3-540-57502-2_63) | Maydan, Amarasinghe, Lam | Springer | LCPC | C | 1992 | - | `Maydan93b` |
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
| [Enabling unimodular transformations](https://doi.org/10.1109/SUPERC.1994.344341) | Sass, Mutka | ACM | SC | C | 1994 | - | `Sass94` |
| [Compiler optimizations for improving data locality](https://doi.org/10.1145/195470.195557) | Carr, McKinley, Tseng | ACM | ASPLOS | C | 1994 | - | `Carr94c` |
| [The revival transformation](https://doi.org/10.1145/174675.178043) | Feigen, Klappholz, Casazza, Xue | ACM | PLDI | C | 1994 | - | `Feigen94` |
| [The range test: a dependence test for symbolic, non-linear expressions](https://dl.acm.org/doi/10.5555/602770.602858) | Blume, Eigenmann | ACM | SC | C | 1994 | - | `Blume94` |
| [Link-time optimization of address calculation on a 64-bit architecture](https://doi.org/10.1145/178243.178248) | Srivastava, Wall | ACM | PLDI | C | 1994 | A | `Srivastava94` |
| [Effective partial redundancy elimination](https://doi.org/10.1145/178243.178257) | Briggs, Cooper | ACM | PLDI | C | 1994 | A | `Briggs94b` |
| [Partial dead code elimination](https://doi.org/10.1145/773473.178256) | Knoop, Rüthing, Steffen | ACM | PLDI | C | 1994 | A | `Knoop94` |
| [A general data dependence test for dynamic, pointer-based data structures](https://doi.org/10.1145/178243.178262) | Hummel, Hendren, Nicolau | ACM | PLDI | C | 1994 | A | `Hummel94` |
| Instruction scheduling over regions: A framework for scheduling across basic blocks | Mahadevan, Ramakrishnan | Springer | CC | C | 1994 | A | `Mahadevan94` |
| [Value dependence graphs: representation without taxation](https://doi.org/10.1145/174675.177907) | Weise, Crew, Ernst, Steensgaard | ACM | POPL | C | 1994 | A | `Weise94` |
| [Zero-cost range splitting](https://doi.org/10.1145/773473.178420) | Kurlander, Fischer | ACM | PLDI | C | 1994 | E | `Kurlander94` |
| [Reducing branch costs via branch alignment](https://doi.org/10.1145/381792.195553) | Calder, Grunwald | ACM | OSR | J | 1994 | E | `Calder94` |
| [Improving the ratio of memory operations to floating-point operations in loops](https://doi.org/10.1145/197320.197366) | Carr, Kennedy | ACM | TOPLAS | J | 1994 | M | `Carr94b` |
| [Optimizing multi-method dispatch using compressed dispatch tables](https://doi.org/10.1145/191081.191117) | Amiel, Gruber, Simon | ACM | OOPSLA | C | 1994 | M | `Amiel94` |
| [Improving the accuracy of static branch prediction using branch correlation](https://doi.org/10.1145/381792.195549) | Young, Smith | ACM | ASPLOS | C | 1994 | M | `Young94` |
| [A compiler framework for restructuring data declarations to enhance cache and TLB effectiveness](https://dl.acm.org/citation.cfm?id=782188) | Bacon, Chow, Ju, Muthukumar, Sarkar | IEEE | CASCON | C | 1994 | S | `Bacon94b` |
| [False sharing and spatial locality in multiprocessor caches](https://doi.org/10.1109/12.286299) | Torrellas, Lam, Hennessy | IEEE | TCO | J | 1994 | S | `Torrellas94` |
| Reassociation and strength reduction | Markstein, Markstein, Zadeck | ACM | SCO | C | 1994 | S | `Markstein94` |
| The alignment-distribution graph | Chatterjee, Gilbert, Schreiber | Springer | LCPC | W | 1994 | S | `Chatterjee94` |
| [Improvements to graph coloring register allocation](https://doi.org/10.1145/177492.177575) | Briggs, Cooper, Torczon | ACM | TOPLAS | J | 1994 | A, E, M | `Briggs94` |
| [Context-sensitive interprocedural points-to analysis in the presence of function pointers](https://doi.org/10.1145/178243.178264) | Emami, Ghiya, Hendren | ACM | PLDI | C | 1994 | D, E | `Emami94` |
| [Interprocedural may-alias analysis for pointers: beyond k-limiting](https://doi.org/10.1145/178243.178263) | Deutsch | ACM | PLDI | C | 1994 | A, E | `Deutsch94` |
| [Scalar replacement in the presence of conditional control flow](https://doi.org/10.1002/spe.4380240104) | Carr, Kennedy | Wiley | SPE | J | 1994 | E, O | `Carr94` |
| [A unifying framework for iteration reordering transformations](https://doi.org/10.1109/ICAPP.1995.472180) | Kelly, Pugh | IEEE | ICA3PP | C | 1995 | - | `Kelly95` |
| Corpus-based static branch prediction | Calder, Grunwald, Lindsay, Martin, Mozer, Zorn | ACM | PLDI | C | 1995 | A | `Calder95` |
| [Resource-Constrained Software Pipelining](https://doi.org/10.1109/71.476167) | Aiken, Nicolau, Novack | IEEE | TPDS | J | 1995 | A | `Aiken95` |
| [Elimination of redundant array subscript range checks](https://doi.org/10.1145/223428.207160) | Kolte, Wolfe | ACM | PLDI | C | 1995 | A | `Kolte95` |
| [Improving balanced scheduling with compiler optimizations that increase instruction-level parallelism](https://doi.org/10.1145/223428.207132) | Lo, Eggers | ACM | PLDI | C | 1995 | A | `Jack95` |
| [Accurate static branch prediction by value range propagation](https://doi.org/10.1145/207110.207117) | Patterson | ACM | PLDI | C | 1995 | A | `Patterson95` |
| [Tile size selection using cache organization and data layout](https://doi.org/10.1145/207110.207162) | Coleman, McKinley | ACM | PLDI | C | 1995 | E | `Coleman95` |
| [Combining analyses, combining optimizations](https://doi.org/10.1145/201059.201061) | Click, Cooper | ACM | TOPLAS | J | 1995 | E | `Click95b` |
| [Global code motion/global value numbering](https://doi.org/10.1145/207110.207154) | Click | ACM | PLDI | C | 1995 | E | `Click95` |
| [A linear time algorithm for placing φ-nodes](https://doi.org/10.1145/199448.199464) | Sreedhar, Gao | ACM | POPL | C | 1995 | O | `Sreedhar95` |
| [Points-to analysis in linear time](https://doi.org/10.1145/237721.237727) | Steensgaard | ACM | POPL | C | 1996 | D | `Steensgaard96` |
| Aggressive loop unrolling in a retargetable, optimizing compiler | Davidson, Jinturkar | Springer | CC | C | 1996 | E | `Davidson96` |
| [Iterated register coalescing](https://doi.org/10.1145/229542.229546) | George, Appel | ACM | TOPLAS | J | 1996 | E, M | `George96` |
| [Improving data locality with loop transformations](https://doi.org/10.1145/233561.233564) | McKinley, Carr, Tseng | ACM | TOPLAS | J | 1996 | E, O | `McKinley96` |
| [Maximizing parallelism and minimizing synchronization with affine transforms](https://doi.org/10.1145/263699.263719) | Lim, Lam | ACM | POPL | C | 1997 | D | `Lim97` |
| [Fast and accurate flow-insensitive points-to analysiS](https://doi.org/10.1145/263699.263703) | Shapiro, Horwitz | ACM | PLDI | C | 1997 | E | `Shapiro97` |
| Register promotion in C programs | Lu, Cooper | ACM | PLDI | C | 1997 | E | `Lu97` |
| [Efficient procedure mapping using cache line coloring](https://doi.org/10.1145/258916.258931) | Hashemi, Kaeli, Calder | ACM | PLDI | C | 1997 | E | `Hashemi97` |
| [Spill code minimization via interference region spilling](https://doi.org/10.1145/258916.258941) | Bergner, Dahl, Engebretsen, O'Keefe | ACM | PLDI | C | 1997 | E | `Bergner97` |
| Aggressive inlining | Ayers, Schooler, Gottlieb | ACM | PLDI | C | 1997 | E | `Ayers97` |
| [Optimal weighted loop fusion for parallel programs](https://doi.org/10.1145/258492.258520) | Megiddo, Sarkar | ACM | SPAA | C | 1997 | O | `Megiddo97` |
| [Near-optimal intraprocedural branch alignment](https://doi.org/10.1145/258915.258932) | Young, Johnson, Smith, Karger | ACM | PLDI | C | 1997 | E, M | `Young97` |
| [Value numbering](https://doi.org/10.1145/207110.207154) | Briggs, Cooper, Simpson | Wiley | SPE | J | 1997 | A, E | `Briggs97` |
| [A new algorithm for scalar register promotion based on SSA form](https://doi.org/10.1145/277650.277656) | Sastry, Ju | ACM | PLDI | C | 1998 | E | `Sastry98` |
| [Register promotion by sparse partial redundancy elimination of loads and stores](https://doi.org/10.1145/277650.277659) | Lo, Chow, Kennedy, Liu, Tu | ACM | PLDI | C | 1998 | E | `Lo98` |
| [Cost-optimal code motion](https://doi.org/10.1145/295656.295664) | Hailperin | ACM | TOPLAS | J | 1998 | E | `Hailperin98` |
| International Conference on Compiler Construction | Cooper, Simpson | Springer | CC | C | 1998 | E | `Cooper98` |
| [Complete removal of redundant expressions](https://doi.org/10.1145/277652.277653) | Bodík, Gupta, Soffa | ACM | PLDI | C | 1998 | E | `Bodik98` |
| [Using integer sets for data-parallel program analysis and optimization](https://doi.org/10.1145/277652.277721) | Adve, Mellor-Crummey | ACM | PLDI | C | 1998 | O | `Adve98` |
| [Bidirectional data flow analysis: myths and reality](https://doi.org/10.1145/606666.606676) | Khedker, Dhamdhere | ACM | SIGPLAN Notices | J | 1999 | A | `Khedker99` |
| [An affine partitioning algorithm to maximize parallelism and minimize communication](https://doi.org/10.1145/305138.305197) | Lim, Cheong, Lam | ACM | SC | C | 1999 | D | `Lim99` |
| [Interprocedural pointer alias analysis](https://doi.org/10.1145/325478.325519) | Hind, Burke, Carini, Choi | ACM | TOPLAS | J | 1999 | E | `Hind99` |
| [Dominators in linear time](https://doi.org/10.1137/S0097539797317263) | Alstrup, Harel, Lauridsen, Thorup | SIAM | SICOMP | J | 1999 | E | `Alstrup99` |
| [Scalable context-sensitive flow analysis using instantiation constraints](https://doi.org/10.1145/358438.349332) | Fähndrich, Rehof, Das | ACM | PLDI | C | 2000 | D | `Fahndrich00` |
| Unification-based pointer analysis with directional assignments | Das | ACM | PLDI | C | 2000 | E | `Das00` |
| [Fast greedy weighted fusion](https://doi.org/10.1145/335231.335244) | Kennedy | ACM | ICS | C | 2000 | O | `Kennedy00` |
| [Monotonic evolution: an alternative to induction variable substitution for dependence analysis](https://doi.org/10.1145/377792.377809) | Wu, Cohen, Hoeflinger, Padua | ACM | ICS | C | 2001 | D | `Wu01` |
| [Blocking and array contraction across arbitrarily nested loops using affine partitioning](https://doi.org/10.1145/568014.379586) | Lim, Liao, Lam | ACM | PPoPP | C | 2001 | D | `Lim01` |
| [Ultra-fast Aliasing Analysis using CLA: A Million Lines of C Code in a Second](https://doi.org/10.1145/381694.378855) | Heintze, Tardieu | ACM | PLDI | C | 2001 | D | `Heintze01` |
| [A simple, fast dominance algorithm](https://www.cs.tufts.edu/~nr/cs257/archive/keith-cooper/dom14.pdf) | Cooper, Harvey, Kennedy | Wiley | SPE | J | 2001 | E, O | `Cooper01b` |
| [Operator Strength Reduction](https://doi.org/10.1145/504709.504710) | Cooper, Simpson, Vick | ACM | TOPLAS | J | 2001 | A, E | `Cooper01` |
| [An Efficient Semi-Hierarchical Array Layout](https://doi.org/10.1007/978-1-4757-3337-2_2) | Drakenberg, Lundevall, Lisper | Springer | ICCA | C | 2001 | - | `Drakenberg01` |
| [Symbolic pointer analysis](https://doi.org/10.1145/996893.996860) | Zhu | IEEE | ICCAD | C | 2002 | D | `Zhu02` |
| [Cloning-based context-sensitive pointer alias analysis using binary decision diagrams](https://doi.org/10.1145/996841.996859) | Whaley, Lam | ACM | PLDI | C | 2004 | D | `Whaley04` |
| [Symbolic pointer analysis Revisited](https://doi.org/10.1145/996893.996860) | Zhu, Calman | ACM | PLDI | C | 2004 | D | `Zhu04` |
| [A generalized algorithm for graph-coloring register allocation](https://doi.org/10.1145/996893.996875) | Smith, Ramsey, Holloway | ACM | PLDI | C | 2004 | E | `Smith04` |
| [Optimistic register coalescing](https://doi.org/10.1145/1011508.1011512) | Park, Moon | ACM | TOPLAS | J | 2004 | E | `Park04` |
| [Context-sensitive program analysis as database queries](https://doi.org/10.1145/1065167.1065169) | Lam, Whaley, Livshits, Martin, Avots, Carbin, Unkel | ACM | PODS | C | 2005 | D | `Lam05b` |
| [Improving software security with a C pointer analysis](https://doi.org/10.1145/1062455.1062520) | Avots, Dalton, Livshits, Lam | IEEE | ICSE | C | 2005 | D | `Avots05` |
| [Register allocation via coloring of chordal graphs](https://doi.org/10.1007/11575467_21) | Pereira, Palsberg | Springer | APLAS | C | 2005 | E | `Pereira05` |
| Polynomial time graph coloring register allocation | Brisk, Dabiri, Macbeth, Sarrafzadeh | ACM | PLDI | C | 2005 | E | `Brisk05` |
| [Optimal register allocation for SSA-form programs in polynomial time](https://doi.org/10.1016/j.ipl.2006.01.008) | Hack, Goos | Elsevier | IPL | J | 2006 | E | `Hack06` |
