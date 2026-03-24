

## Author's Accepted Manuscript
An Exact Algorithm for Wirelength Optimal
Placements in VLSI Design
## J. Funke, S. Hougardy, J. Schneider
## PII:S0167-9260(15)00080-2
DOI:http://dx.doi.org/10.1016/j.vlsi.2015.07.001
Reference:VLSI1133
To appear in:INTEGRATION, the VLSI journal
Received date: 20 December 2014
Revised date:  3 July 2015
Accepted date: 3 July 2015
Cite this article as: J. Funke, S. Hougardy, J. Schneider, An Exact Algorithm for
Wirelength Optimal Placements in VLSI Design,INTEGRATION, the VLSI journal,
http://dx.doi.org/10.1016/j.vlsi.2015.07.001
This is a PDF file of an unedited manuscript that has been accepted for
publication. As a service to our customers we are providing this early version of
the manuscript. The manuscript will undergo copyediting, typesetting, and
review of the resulting galley proof before it is published in its final citable form.
Please note that during the production process errors may be discovered which
could affect the content, and all legal disclaimers that apply to the journal
pertain.
www.elsevier.com/locate/vlsi

An Exact Algorithm for Wirelength Optimal Placements in VLSI Design
## J. Funke
a,1
## , S. Hougardy
b,2
## , J. Schneider
b,3,∗
a
Lehrstuhl f ̈ur Logistik, University of Bremen, Wilhelm-Herbst-Str. 5, 28359 Bremen, Germany
b
Research Institute for Discrete Mathematics, University of Bonn, Lenn ́estr. 2, 53113 Bonn, Germany
## Abstract
We present a new algorithm designed to solve floorplanning problems optimally. More precisely, the algorithm finds
solutions to rectangle packing problems which globally minimize wirelength and avoid given sets of blocked regions. We
present the first optimal floorplans for 3 of the 5 intensely studied MCNC block packing instances and a significantly
larger industrial instance with 27 rectangles and thousands of nets. Moreover, we show how to use the algorithm to
place larger instances that cannot be solved optimally in reasonable runtime.
Keywords:Floorplanning, Placement, Rectangle Packing, Wirelength Minimization, Exact Algorithm
## 1. Introduction
In this paper we consider thefloorplanning(orfacility lay-
out/placement) problem [1, 31], which asks for optimal
positions for a given set of rectangles (the circuits) within
a facility (the chip area), such that the rectangles do not
overlap.  The objective is to minimize distances, in our
case the weighted half-perimeter wirelength, between some
specified subsets of the rectangles. In the VLSI context the
wirelength is a measure for the amount of metal needed to
connect the circuits in a way that ensures the function-
ality of the chip. In some floorplanning approaches, the
problem instances consist of so-calledsoftrectangles, i.e.,
rectangles varying in their height and width. Then, find-
ing optimal values for the rectangles’ widths and heights
is also a part of the problem. However, in the following
we only takehardrectangles into account, i.e., rectangles
having a fixed outline.
Even without the optimization aspect the problem of pack-
ing given rectangles in a rectangular area isNP-complete,
and it staysNP-complete under very strong restrictions
like requiring the rectangular region to be larger by any
factor than the area covered by the circuits themselves [30].
Thus there is no hope for a polynomial-time algorithm that
solves the floorplanning problem optimally.
As a consequence, approaches looking for exact solutions
usually consider the packing problem: What is the small-
est rectangle into which a given set of smaller rectangles
can be packed?  On the other hand, floorplanning algo-
rithms that consider a target function like wirelength are
usually heuristics without provable guarantees on the qual-
ity of their solutions.
## ∗
Corresponding author
## 1
jfunke@uni-bremen.de
## 2
hougardy@or.uni-bonn.de
## 3
schneid@or.uni-bonn.de, Tel. +44 782 454 1170
In this paper, both aspects are combined: We extend the
exact packing algorithm by Moffitt and Pollack [32] so
that it optimizes wirelength, resulting in an algorithm that
finds provably optimal solutions to wirelength minimiza-
tion problems.  Moreover, we present a framework that
uses this method as a subroutine to solve larger instances
for which no optimal solution can be found in reasonable
runtime.
The remaining paper is organized as follows: After revis-
iting previous work in Section 2, Section 3 provides some
basic definitions and notation used throughout this paper.
In Section 4, we review theContainmentalgorithm from
[32], a method to pack a set of rectangles and which will
serve as the basis for our extensions discussed in Section
- These extensions enable the algorithm to solve an op-
timization problem, namely the wirelength minimization
problem.  Finally, Section 6 presents computational re-
sults on widespread MCNC benchmarks, additional syn-
thetic benchmarks and real-world instances provided by
IBM, and Section 7 summarizes our contributions.
## 2. Related Work
The problem of arranging multiple rectangles disjointly
into a larger region, usually another rectangle, is known as
rectangle packing. As a fundamental geometric problem,
it has been studied for many decades [33].  Algorithmic
advances were made in the context of VLSI design, where
arrangements of rectangles are represented with certain
structures, for example sequence pairs [34], bounded slice-
line grids [35], Q-sequences [50] or B*-trees [41], that can
be improved by heuristics like simulated annealing.  To
compute wirelength optimal placements a floorplan rep-
resentation is needed that allows to represent placements
of floorplans in general position. Good surveys on these
floorplan representations can be found in [48] and [3].
Preprint submitted to ElsevierJuly 9, 2015

A series of papers by Korf et al., e.g. [21, 22, 18], present
optimal algorithms that find minimum-area rectangles into
which a given set of rectangles can be packed. They present
solutions up ton=32forabenchmarkproblemwheren
squaresofsize1tonhave to be packed into a smallest
possible rectangle. In some cases, for example when most
or all of the available area must be covered by rectangles,
even larger instances can be solved [16]. Moffitt and Pol-
lack [32] introduced a branch and bound method for the
rectangle packing problem that we extend in the following
chapters to compute wirelength optimal rectangle pack-
ings.
Most papers concerned with target functions like wire-
length do not present algorithms that guarantee to find
an optimal solution. The approaches used often rely on
heuristics similar to the methods that are also applied for
area minimization. For example, Tang and Sebastian [43]
use a genetic algorithm to optimize over O-trees, Fernando
and Katkoori [11] use sequence pairs, and Lin et al. [28] use
B*-trees. Yan and Chu [47] use generalized slicing trees
in combination with local operations to optimize the wire-
length. Sutanthavibul, Shragowitz, and Rosen [42] present
an approach that allows to bound the length of each net in-
dividually. Onodera, Taniguchi, and Tamaru [36] present
an algorithm for computing netlength optimal rectangle
placements. Their branch-and-bound algorithm is based
on the enumeration of all 4
## (
n
## 2
## )
possible relations that can
exist betweennrectangles. The largest instance that they
present in their paper with an optimal solution had 6 rect-
angles.
A more extensive survey on floorplanning literature is pre-
sented by Bortfeldt [2].
## 3. Preliminaries
We start by formalizing the notions used throughout this
paper.  Unless otherwise noted the problem instance al-
ways consists ofnaxis-parallel rectanglesR={r
## 1
## ,...,r
n
## }
having integer widthsw
i
and heightsh
i
, for 1≤i≤n,and
two integersWandHrepresenting the size of the rectan-
gular box in whichRmust be packed. We always assume
thatw
i
≤Wandh
i
≤Hfor 1≤i≤nand that rotation
of the rectangles is not allowed.
We call a rectangler
i
placedif there is a location (x
i
## ,y
i
## )
assigned to it. In this case, the rectangle is identified with
the set [x
i
## ,x
i
## +w
i
## ]×[y
i
## ,y
i
## +h
i
] such that (x
i
## ,y
i
## )canbe
seen as the lower left corner ofr
i
.Wealsowritex(r
i
## )
instead ofx
i
andy(r
i
) instead ofy
i
.  An assignment of
locations to a subset ofRis aplacementor, if locations
are assigned to allnrectangles, acomplete placement.A
placement islegalif both of the following conditions hold:
1.Containment constraints: All placed rectangles lie
within the outer box, i.e. 0≤x
i
≤W−w
i
and
## 0≤y
i
≤H−h
i
hold for every indexiof a placed
rectangle.
2.Non-overlap constraints: The placed rectangles are
pairwise interior-disjoint. More formally, for all dis-
tinct indicesiandjof placed rectangles at least one
of the following inequalities holds:x
i
## +w
i
## ≤x
j
## ,
x
j
## +w
j
## ≤x
i
## ,y
i
## +h
i
## ≤y
j
## ,ory
j
## +h
j
## ≤y
i
## .
To simplify the notation, we will replace the constraints of
the second condition by the symbols
i
## H
j
## (r
i
isto the left
ofr
j
## ),
j
## H
i
## (r
i
isto the right ofr
j
## ),V
j
i
## (r
i
isbelowr
j
## ),
andV
i
j
## (r
i
isabover
j
## ).
Since the algorithms presented in the following chapters
do not directly look for placements but rather describe
the relative positions of placed rectangles, we introduce
the notion of relative placements. Letρbe a function that
maps pairs of distinct rectangles to relative positions of
these pairs, in other wordsρ(r
i
## ,r
j
## )∈{
i
## H
j
## ,
j
## H
i
## ,V
j
i
## ,V
i
j
## },
then we callρarelative placement, or, if all pairs of distinct
rectangles are in its domain, acomplete relative placement.
We say a placementsatisfiesρif it satisfies all inequalities
in the image ofρ, and a relative placement is calledcon-
sistentif there exists a complete placement that satisfies
ρ. In the former sections we start to compute a solution
to thecontainment problem, i.e. the problem of deciding
for a setRof rectangles and numbersWandHif there
exists a legal complete placement.
As the aim of this paper is not only to produce placements
of rectangles, but also to minimize wirelength, we move on
to definitions that are used in the field of VLSI design.
Definition 1.Anetlistis an instance (R,W,H)ofthe
containment problem together with a setP(thepins), an
assignmentγ:P→R∪{}, pin offsetsx
offs
:P→Zand
y
offs
:P→Z, a partition of the pinsN={N
## 1
## ,...,N
k
## }
(thenets), i.e.P=N
## 1
## ̇
## ∪...
## ̇
## ∪N
k
,andnet weightsw:N→
## R
## +
## .
Given a netlist and a complete placement ofR,theloca-
tionof a pinp∈Pis given byx(p):=x(γ(p)) +x
offs
## (p)
ifγ(p)=andx(p):=x
offs
(p) otherwise. Vertical coor-
dinates are defined analogously. In VLSI design, the rect-
angles correspond to circuits that have to be arranged on
the rectangular chip area. Pins are the positions where the
circuits have to be connected by wires, and nets are sets of
pins that have to be connected electrically. The goal is to
minimize the expected length of these connections, often
modeled by the size of the smallest box containing all pins
of a net.
Definition 2.Let (x, y) be a complete placement of a
netlist. Then theweighted half-perimeter wirelengthis de-
fined as
HPWL(x, y):=
## 
## N∈N
w(N)·
## 
max
p∈N
x(p)−min
p∈N
x(p)+
max
p∈N
y(p)−min
p∈N
y(p)
## 
## .
Herexandydenote vectors containing the coordinates
of the placed rectangles. Using this notion of wirelength,
## 2

the(fixed-outline) floorplanningproblem, also calledplace-
mentproblem, is the following: Given a netlist and a legal
placement ofR, find a legal complete placement (x, y)ex-
tending it that minimizes HPWL(x, y) or decide that no
such placement exists.  The rectangles that are already
placed in the input are calledblockages.
If all rectangle sizesw
i
andh
i
andallpinoffsetsx
offs
and
y
offs
are integers, then we call the instance of the floor-
planning problemnearly integral. When we speak about
the floorplanning problem we only consider nearly integral
instances as an input within this paper.
As many of our results are obtained on graphs, some nota-
tions of graphs conclude this section. When we talk about
agraphG=(V,E), then we always assume thatGis di-
rected. Its node set is denoted byVand its edge set by
E.WealsowriteV(G) to indicate its nodes andE(G)to
indicate its edges instead.
Definition 3.A directed graphG=(V,E) together with
capacitiesuand costscon its edges, i.e.,u, c:E→
Rand balancesb:V→Ron its nodes is callednet-
work.Ab-flowis a functionf:E→R
## +
, such that
0≤f(e)≤u(e) holds for alle∈Eand the flow con-
servation
## 
(v,w)∈E
f(v,w)−
## 
(w,z)∈E
f(w,z)=b(w)is
satisfied for allw∈V.
If a network (G, u, b, c)isgiven,theMinimum Cost Flow
Problemasks for ab-flow of minimum costs where the cost
of a flowfis defined asc(f):=
## 
e∈E
f(e)·c(e).
- Solving the Containment Problem
In this section, we consider the packing aspect of floor-
planning. We present an algorithm that extends the core
routine ofBlueBlockerfrom Moffitt and Pollack [32]
and solves the containment problem. Similar to a method
of Taniguchi et al. [36] theContainmentalgorithm iter-
atively generates a relative placementρ, starting with the
trivial mapping that does not assign any relative positions.
In a branch and bound approach, subsequently assigning
relations to pairs without a relation in such a way thatρ
remains consistent.
Algorithm 1 shows the recursive formulation of the algo-
rithm. Hereρ[◦] denotes the relative placement which is
obtained fromρby mapping (r
i
## ,r
j
)to◦. When extend-
ingρby, say, mapping the pair (r
i
## ,r
j
## )to
i
## H
j
## ,itisalways
possible to implicitly map (r
j
## ,r
i
## )to
j
## H
i
## ,too. Thisisa
simple consequence from the symmetry of the inequalities.
As soon as this approach leads to a complete relative place-
ment which is consistent, the algorithm stops.  Observe
that in this case, by definition, a legal placement exists. If
on the other hand the algorithm fails, no legal placement
exists.
## 4.1. The Consistency Check
In every step theContainmentalgorithm needs to check
whether the extended relative placement is still consistent.
Input: A finite rectangle setR, positive numbers
WandH, and a consistent relative
placementρ.
Output: SUCCESS, if there exists a legal complete
placement ofRthat satisfies the
assignments ofρ, FAILURE otherwise.
1ifρis completethen
2Return SUCCESS;
## 3end
4Choose pair (r
i
## ,r
j
)withi=jwhich is not in the
domain ofρ;
## 5for◦∈{
i
## H
j
## ,
j
## H
i
## ,V
j
i
## ,V
i
j
## }do
6ifρ[◦]is consistentthen
7ifContainment(R,W,H,ρ[◦])then
8return SUCCESS;
## 9end
## 10end
## 11end
12return FAILURE;
Algorithm 1:Containmentalgorithm
In order to do so, two so-calleddistance graphsG
hor
and
## G
ver
—one for each direction—are used.G
hor
containsn
verticesv
## 1
## ,...,v
n
and a directed arc (v
j
## ,v
i
) of weight−w
i
ifρ(r
i
## ,r
j
## )=
i
## H
j
.  We also include nodesv
## 0
andv
n+1
representing the lower left and upper right corners of the
placement box. ThenG
hor
contains arcs (v
i
## ,v
## 0
) of weight
0 and arcs (v
n+1
## ,v
i
) of weight−w
i
for 1≤i≤n.It
also contains a special arce
## 
## =(v
## 0
## ,v
n+1
) of weightW.
Analogously,G
ver
is defined on the same vertex set and has
an arc (v
j
## ,v
i
) of weight−h
i
ifρ(r
i
## ,r
j
## )=V
j
i
## ,arcs(v
i
## ,v
## 0
## )
of weight 0 and (v
n+1
## ,v
i
) of weight−h
i
for 1≤i≤n,and
an arce
## 
## =(v
## 0
## ,v
n+1
) of weightH.
Shostak [40], Liao and Wong [26] and Leiserson and Saxe
[25] showed that these graphs can be used to determine
the consistency of a placement.
Lemma 4.Arelativeplacementρis consistent if and only
ifG
hor
andG
ver
have no negative cycles.
Using this lemma we can check in polynomial time whether
a given relative placement is consistent.
Lemma 5.Given distance graphsG
hor
andG
ver
## ,itcan
be checked in timeO(n
## 2
)whether the associated relative
placement is consistent.
Proof.First we can check in linear time whetherG
hor
## −e
## 
andG
ver
## −e
## 
are acyclic. If one of them contains a cycle,
Lemma 4 implies that the relative placement is not con-
sistent. Otherwise, we have to check if the distance from
v
n+1
tov
## 0
is less than−Wrespective−H.Thiscanbe
done in linear time in an acyclic graph. The lemma fol-
lows from the observation thatG
hor
andG
ver
haveO(n
## 2
## )
edges.
## 3

## 4.2. The Bounding Strategies
In general, Algorithm 1 solves the containment problem in
## O(4
## (
n
## 2
## )
## ·n
## 2
) steps. Jerrum [19] showed how to encode all
complete relative placements that are consistent forW=
H=∞with two permutations of the set{1,2,...,n},
therefore bounding their number byn!
## 2
. His attempt leads
to an algorithm that can solve the containment problem
inO(n!
## 2
## ·n
## 2
## )≈O((
n
e
## )
## 2n
## ·n
## 2
), which seems to be much
faster than the technique we use.
However, in this section we will mention and extend some
of the powerful bounding strategies from [32] that en-
able theContainmentalgorithm to outperform Jerrum’s
method in practice.
4.2.1. Transitive closure
Dechter et al. showed in [10] that for given all-pairs short-
est path matrices of the distance graphsG
hor
andG
ver
one
can easily extract a complete placement satisfyingρ.But
those matrices are also useful for another reason: When ex-
tending the relative placement within theContainment
algorithm, more relations might be implied directly. For
example, ifr
i
is to the left ofr
j
and we add the relation
thatr
j
is to the left ofr
k
, then we also know thatr
i
has to
be to the left ofr
k
. When maintaining all-pairs shortest
path matrices, these implied relations are available imme-
diately:
Lemma 6.The implied relations can be directly deduced
from the all-pairs shortest path matrices:
dist
## G
hor
## (v
j
## ,v
i
## )≤−w
i
## ⇔
i
## H
j
holds in every placement satisfyingρ
dist
## G
ver
## (v
j
## ,v
i
## )≤−h
i
## ⇔
## V
j
i
holds in every placement satisfyingρ
Here we use dist
## G
(v,w) to denote the length of the short-
est path fromvtowinG, with dist
## G
(v,w)=∞if no
such path exists. Consequently, we can add those implied
relations toρdirectly after computing the new all-pairs
shortest path matrices ofG
hor
andG
ver
## ,whichcanbe
obtained in runtimeO(n
## 3
) with the algorithm of Floyd
and Warshall [12, 46, 17], leading to a much smaller depth
of the branch and bound tree. For this reason we com-
pute all-pairs shortest path matrices instead of using the
algorithm suggested by Lemma 5.  If we want to check
consistency of a given relative placement we only have to
look for negative entries on the diagonal of those matrices.
## 4.2.2. Semantic Branching
An important technique to speed up Algorithm 1 is called
semantic branching.  Assume that the algorithm chose
## (r
i
## ,r
j
) as the current rectangle pair and started by ex-
tendingρwith
i
## H
j
, i.e.x
i
## +w
i
## ≤x
j
.  Further assume
that the algorithm fails to find a legal complete placement
using this assignment. Then we know that in all solutions
that might be found in the current branch of the branch
and bound tree, the rectangler
i
isnotto the left ofr
j
## ,or
x
i
## +w
i
## >x
j
. The following lemma enables us to slightly
strengthen this constraint.
Lemma 7.If all widths and heights in the instance are
integral and a complete legal placement exists, there also
exists a complete legal placement where allx
i
andy
i
are
integral.
Proof.Starting with a complete legal placement, the pro-
cess of iteratively moving rectangles to the lower left as
far as possible will end in a placement with the required
property.
Since we assume all numbers in the instance to be integral,
we can restrict the search to placements where all rectan-
gles have integer coordinates. Thus the condition “r
i
is
not to the left ofr
j
” can be written asx
i
## +w
i
## ≥x
j
## +1,
which translates to an edge (v
i
## ,v
j
) of weightw
i
## −1in
## G
hor
.  By introducing such edges, the algorithm always
stores the negation of an inequality when failing to find a
legal complete placement satisfying this constraint.
## Inthefollowing,wecalldistancegraphswhichhavebeen
extended by arcs representing such negationsextended dis-
tance graphsand denote them by
## 
## G
hor
and
## 
## G
ver
## . Observe
that Lemma 4 still holds for extended distance graphs and
that by computing all-pairs shortest path matrices one can
verify the consistency of their underlying relative place-
ments. One should also note that because the weights of
the arcs of the negated relations are positive, we cannot
useLemma5anymore.
When the negation of a constraint is added to the distance
graphs, other constraints might be implied in the same way
as before. Fortunately, those can also be deduced from the
all-pairs shortest path matrices immediately.
Lemma 8.Let
## 
## G
hor
and
## 
## G
ver
be the extended distance
graphs, then:
dist
## ̃
## G
hor
## (v
j
## ,v
i
## )<w
i
## ⇔
i
## H
j
does not hold in any placement satisfyingρ
dist
## ̃
## G
ver
## (v
j
## ,v
i
## )<h
i
## ⇔
## V
j
i
does not hold in any placement satisfyingρ
A third way to determine implied relations uses the outer
placement box. For example, if
i
## H
j
would require that a
set of rectangles have to lie next to each other, but the
sum of the widths of these rectangles is larger thanW,
then the negation of
i
## H
j
can be assumed in the current
branch.  This can also be checked in constant time for
each rectangle pair when all-pairs shortest path matrices
are available.
Lemma 9.Let
## 
## G
hor
and
## 
## G
ver
be extended distance graphs,
## 4

then:
dist
## ̃
## G
hor
## (v
n+1
## ,v
j
## )−w
i
## +dist
## ̃
## G
hor
## (v
i
## ,v
## 0
## )<−W⇔
i
## H
j
does not hold in any placement satisfyingρ
dist
## ̃
## G
ver
## (v
n+1
## ,v
j
## )−h
i
## +dist
## ̃
## G
ver
## (v
i
## ,v
## 0
## )<−H⇔
## V
j
i
does not hold in any placement satisfyingρ
4.2.3. Sorting the Rectangle Pairs
The branching rule, i.e. the order in which the rectan-
gle pairs in step 4 in Algorithm 1 are chosen, can have a
big impact on the algorithm’s runtime in practice. If one
assigns relations between huge rectangles first, arrange-
ments between those and others can become impossible.
Thus Moffitt and Pollack [32] propose an ordering of the
rectangles that considers their size. As the areas of both
rectangles should be relevant for the branching rule, the al-
gorithm processes the pairs in descending order according
to the maxmin function of their volumes
max
i=j
min{w
i
h
i
## ,w
j
h
j
## }.
This function determines the base ordering of the rectangle
pairs.  However, if at any point in the algorithm there
exists a rectangle pair (r
i
## ,r
j
## )∈R
## 2
that already has three
negated relations assigned to it, the next branching step
adds the unique missing relation toρ(r
i
## ,r
j
## ).
## 5. Finding Optimal Floorplans
In the previous chapter we described a powerful tool to
enumerate all legal complete placements, mainly due to
Moffitt and Pollack [32]. Now we want to apply this tool to
optimally solve the floorplanning problem, a task originat-
ing in VLSI design which adds an optimization component
to the packing aspect discussed so far.
## 5.1. Basic Algorithm
When we talk about the floorplanning problem, we only
consider nearly integral instances.  During the course of
this section, it will be pointed out why we take this re-
striction into account.  We use the notationB⊂Rfor
the blockages, i.e. the rectangles that have already fixed
positions in the input.
Algorithm 2 outlines the structure of our method, called
Spark, to solve the floorplanning problem. A preliminary
versionofthemethodisdescribedin[13]. Besidesanearly
integral placement instance and a relative placement, it
expects a legal placementfand a values∈R∪ {∞}
as input parameters. WhenSparkis called for the first
time,fshould contain a legal complete placement ofB
andsshould be set to∞. The return values constitute
of these two parameters: Whilefis extended to obtain a
legal complete placement ofRwith minimum wirelength,
without changing the locations ofB,andsshould be equal
to its weighted half-perimeter wirelength. If no legal com-
plete placement exists,fandswill not be modified.
Input: A nearly integral floorplanning problem
instanceI, a consistent relative placement
ρofR∪B, a legal placementfofR∪B
and a values∈R∪ {∞}.
Output:Apair(f
## ∗
## ,s
## ∗
## )withf
## ∗
is a legal complete
placement ofR∪Bands
## ∗
is the minimal
weighted half-perimeter wirelength ofI
induced byf
## ∗
, if such a placement ofI
exists ands=∞otherwise.
1ifρis completethen
2ifHPWL(ρ)<sthen
3Update (f,s);
## 4end
## 5return (f,s);
## 6end
7Choose pair (r
i
## ,r
j
)withi=jwhich is not in the
domain ofρ;
## 8for◦∈{
i
## H
j
## ,
j
## H
i
## ,V
j
i
## ,V
i
j
## }do
9ifρ[◦]is consistentthen
10ifHPWL(ρ)<sthen
11Set (f,s)toSpark(I,ρ,f,s);
## 12end
## 13end
## 14end
## 15return (f,s);
Algorithm 2:SparkAlgorithm
Compared to Algorithm 1,Sparkis changed regarding
two main aspects: On the one hand, it does not abort
in line 11, when the first solution is found – instead the
whole branch and bound tree is traversed in order to find a
global optimum. On the other hand, a new bounding rule
is integrated, measuring the wirelength of the current rel-
ative placementρ.WithinSpark,HPWL(ρ) denotes the
minimal weighted half-perimeter wirelength of the netlist
satisfying the relations ofρ.  In other words, whenever
a consistent relative placement is computed,sandfare
updated in line 3 to HPWL(ρ) and a placement obtain-
ing HPWL(ρ) that satisfies the relations ofρ,ifHPWL(ρ)
is better than the best known value for the wirelength.
In line 10 those branches are bounded, the current rela-
tive placement includes a larger wirelength than the best
known wirelength.
Only small changes are needed to modifySparksuch that
it is able to prove the optimality of a given complete le-
gal placement. A further deduction is that there might be
large improvements in terms of the practical runtime of
Sparkifsis set to the wirelength of a known legal com-
plete placement, e.g. a placement obtained by heuristics.
The subsequent content of this section explains how to ex-
tend Algorithm 1 that it is able to deal with blockages and
a netlist.
## 5

5.2. Handling of Blockages
From now on, we distinguish between two sets of rect-
angles:  placed rectanglesB(also called blockages) and
non-placed rectanglesR.  Due to Section 3, a blockage
b
i
∈Bhas assigned a location (x
i
## ,y
i
), while a rectangle in
Rhas not and thus there is a need of optimization: The
aim of this section is to compute a complete legal place-
ment ofRwithin the outer box, additionally satisfying
the non-overlap constraints ofR∪B.Inotherwords,we
are only interested in the region that is not covered by
blockages, not in the blockages themselves.  We can as-
sume that blockages are pairwise interior-disjoint because
overlaps could not be resolved by the algorithm.
Lemma 10.Letρbe a relative placement ofR∪B,we
can check whetherρis consistent inO(n
## 2
)time, where
stilln=|R|holds.
Proof.We consider the weighted distance graphs (G
hor
## ,
w
hor
)and(G
ver
## ,w
ver
) for the instance (R,W,H). In the
following, we only define new weight functionsw
## 
hor
## /w
## 
ver
onthearcsofG
hor
## /G
ver
, while the set of nodes and arcs
stay the same. By doing that, we obtain weighted distance
graphs (G
hor
## ,w
## 
hor
## )/(G
ver
## ,w
## 
ver
), in which the handling of
blockages is included. The remaining proof is restricted to
## G
hor
only, but it can be applied toG
ver
analogously. We
define weights according to
## ∀w
## 
hor
((i, j)) :=
## ⎧
## ⎨
## ⎩
## −R
i
## ,j=0,i=n+1
## L
j
−W,  j=0,i=n+1,
w
hor
(i, j),otherwise.
## (1)
for all (i, j)∈E(G
hor
), whereby
## R
i
:= max{x
j
## +w
j
## |b
j
∈B,ρ((r
i
## ,b
j
## )) =
j
## H
i
## },
## L
j
:= min{x
i
## |b
i
∈B,ρ((r
j
## ,b
i
## )) =
j
## H
i
## }−w
j
## ,
with min∅:=Wand max∅:= 0.
These weights are achieved, by eliminating redundancies
of constraints referring to one of the two borders first and
building arcs following Equation (1) afterwards. The con-
straints related to the left border are the following:
## ∀r
i
∈R:x
## 0
## ≤x
i
## ∀r
i
∈R,∀b
j
∈B:ρ((r
i
## ,b
j
## )) =
j
## H
i
## :x
## 0
## +(x
j
## +w
j
## )≤x
i
While the former set of constraints refer to the contain-
ment constraints, the latter refers to the non-overlap con-
straints of rectangles with blockages.  These constraints
are set in relation to the left border of the outer box rep-
resented byx
## 0
. Obviously it holds, that a rectangle that is
placed to the right of the right most blockage is also placed
to the right of the other blockages and additionally, it is
placed to the right of the left corner of the outer box. The
second implication follows as we assume that all blockages
are placed legally within the outer box.
The constraints related to the right border of the outer
box are the following (again, by eliminating redundancies
w
## 
is obtained):
## ∀r
i
∈R:x
i
## +w
i
## ≤x
n+1
## ∀b
i
∈B,∀r
j
∈R:ρ((r
j
## ,b
i
## )) =
j
## H
i
## :
x
j
## +w
j
+(W−x
i
## )≤x
n+1
As the constants of the left-hand side of all constraints
have non-negative values and the number of the arcs of
the distance graphs does not change, the proof for the
runtime follows by the proof of Lemma 5.
To achieve good practical runtimes, it is important to en-
ableSparkto use the bounding strategies from [32]. First,
we will show that it is possible to obtaintransitive relations
regarding relations between rectangles and blockages. As
we compute shortest paths originating atv
n+1
within the
proof of Lemma 10, we obtain a placement, in which the
rectangles are placed as right/high as possible satisfying all
constraints. The current placement of a rectangler
i
## ∈R
can be deduced by considering the distance ofv
n+1
tov
i
## :
x
i
=W+dist
## G
hor
## (v
n+1
## ,v
i
## ),y
i
=H+dist
## G
ver
## (v
n+1
## ,v
i
## )
Thus, we can draw conclusions regarding the transitive
closure, if a rectangler
i
∈Ris placed to the left/below
of a blockageb
j
∈Bwithin the current placement that is
oriented towards the right/top:
## W+dist
## G
hor
## (v
n+1
## ,v
i
## )≤x
j
## ⇔
i
## H
j
holds in every placement satisfyingρ
## H+dist
## G
ver
## (v
n+1
## ,v
i
## )≤y
j
## ⇔
## V
j
i
holds in every placement satisfyingρ
## W+dist
## ̃
## G
hor
## (v
n+1
## ,v
i
## )<x
j
## +w
j
## ⇔
j
## H
i
does not hold in any placement satisfyingρ
## H+dist
## ̃
## G
ver
## (v
n+1
## ,v
i
## )<y
j
## +h
j
## ⇔
## V
i
j
does not hold in any placement satisfyingρ
The missing relations are obtained by reversing the arcs
of the distance graphs.  Meaning we want to create a
placement of the rectangles, in which they are placed as
left/below as possible satisfying all constraints by comput-
ing the shortest paths originating atv
## 0
## .
Definition 11.LetG=(V,E) be a digraph.  Then
## G
## ∗
## := (V,E
## ∗
), withE
## ∗
:={(u, v)|(v,u)∈E}is called its
reverse. We define weightsw
## ∗
## :E
## ∗
→Rbyw
## ∗
(u, v):=
c(v,u).
AsG
## ∗
hor
andG
## ∗
ver
contain all relations ofρin form of
arcs, a placement satisfyingρis obtained when computing
shortest paths in the reverse order than withinG
hor
and
## G
ver
. Then, the current placement of a rectangler
i
## ∈R
can be deduced by considering the distance ofv
## 0
tov
i
## :
x
i
## =|dist
## G
## ∗
hor
## (v
## 0
## ,v
i
## )|,y
i
## =|dist
## G
## ∗
ver
## (v
## 0
## ,v
i
## )|
## 6

The missing relations can be extracted from the current
placement as follows:
x
j
## +w
j
## ≤|dist
## G
## ∗
hor
## (v
## 0
## ,v
i
## )|⇔
j
## H
i
holds in every placement satisfyingρ
y
j
## +h
j
## ≤|dist
## G
## ∗
ver
## (v
## 0
## ,v
i
## )|⇔
## V
i
j
holds in every placement satisfyingρ
x
j
## <|dist
## ̃
## G
## ∗
hor
## (v
## 0
## ,v
i
## )|⇔
i
## H
j
does not hold in any placement satisfyingρ
y
j
## <|dist
## ̃
## G
## ∗
ver
## (v
## 0
## ,v
i
## )|⇔
## V
j
i
does not hold in any placement satisfyingρ
Assemantic branchingonly means to include the nega-
tion of a constraint, that will not hold for any placement
within the current branch, to the set of constraints, it is
no problem to apply this technique to a setting containing
blockages.
Thus, the last thing that is missing concerning the han-
dling of blockages withinSparkis thesequenceof rectan-
gle pairs, in which they are processed in line 8 ofSpark.
We keep the order of the non-placed rectangle pairs as
it is introduced in Section 4.2.3.  But, whenever a pair
## (r
i
## ,r
j
## )∈R
## 2
is chosen,Sparkcontinues by processing all
blockages and the rectangle of the pair that has the larger
volume. Afterwards, (r
i
## ,r
j
) is chosen to get assigned rela-
tions. And, at the end the smaller rectangle gets assigned
relations to all blockages.  Then, it is proceeded like in
Section 4.2.3 with choosing the next rectangle pair non-
overlap constraints should be applied to.  The rectangle
pair is treated as mentioned before by also including rela-
tions with blockages to it.
## 5.3. Minimizing Wirelength
Vygen [45] demonstrates how to extract from a given con-
sistent relative placementρa placement having minimum
wirelength that satisfies all relations indicated byρ.To
achieve this, he formulates the problem as a linear pro-
gram. In the following, we use his results to implement
HPWL(ρ) that is called in lines 3 and 10 ofSpark.
We are given an instanceIof the floorplanning problem
together with a legal relative placementρ, then two deci-
sion variablesx
i
andy
i
are introduced for each rectangle
r
i
∈R. These decision variables correspond to the lower
left corner ofr
i
. Additionally, each netN∈Ninduces
four decision variablesx
## +
## N
## ,x
## −
## N
## ,y
## +
## N
andy
## −
## N
representing
the smallest axis-parallel rectangle [x
## −
## N
## ,x
## +
## N
## ]×[y
## −
## N
## ,y
## +
## N
## ]that
covers all pins ofN. The following formulation arises:
min
## ∑
## N∈N
w(N)·(x
## +
## N
## −x
## −
## N
## +y
## +
## N
## −y
## −
## N
## )(2)
∀N∈N,P∈N,γ(P)=:
x
## −
## N
## ≤x
γ(P)
+x(P),x
γ(P)
+x(P)≤x
## +
## N
## ,
y
## −
## N
## ≤y
γ(P)
+y(P),y
γ(P)
+y(P)≤y
## +
## N
## ,
∀N∈N,P∈N,γ(P)=:
x
## −
## N
≤x(P),x(P)≤x
## +
## N
## ,
y
## −
## N
≤y(P),y(P)≤y
## +
## N
## ,
## ∀r
i
## ∈R:
## 0≤x
i
## ,x
i
## +w
i
## ≤W,
## 0≤y
i
## ,y
i
## +h
i
## ≤H.
## ∀r
i
## ,r
j
∈R∪B,r
i
## =r
j
## :
x
i
## +w
i
## ≤x
j
ifρ(r
i
## ,r
j
## )=
i
## H
j
## ,
x
j
## +w
j
## ≤x
i
ifρ(r
i
## ,r
j
## )=
j
## H
i
## ,
y
i
## +h
i
## ≤y
j
ifρ(r
i
## ,r
j
## )=V
j
i
## ,
y
j
## +h
j
## ≤y
i
ifρ(r
i
## ,r
j
## )=V
i
j
## ).
While the objective is to minimize the weighted wire-
length, the former two sets of constraints model the bound-
ing boxes of the pins of the nets and the last two sets of
constraints are restricted to observe the containment, as
well as non-overlap constraints.
By introducing an auxiliary variablev
## 0
, whose value should
be equal to zero, all constraints can be written in the form
v
j
## −v
i
## ≥a
ij
## ,wherea
ij
is a constant andv
i
## ,v
j
are vari-
ables. The dual of this linear program is of the form
max
## 
i,j
a
ij
f
ij
## (3)
## ∀j:
## 
i
f
ij
## −
## 
k
f
jk
## =
## ⎧
## ⎨
## ⎩
w(N),v
j
## ∈{x
## −
(N),y
## −
## (N)}
−w(N),v
j
## ∈{x
## +
(N),y
## +
## (N)}
## 0,otherwise.
As this linear program models aMaximum Cost Flow Prob-
lemin a digraph [45], it can be solved in polynomial time.
Anyway, due to practical reasons, we chose the Network
Simplex Algorithm to obtain solutions to it.  In Section
5.5.2 it is discussed how to time saving do that.  As in
literature the term Minimum Cost Flow Problem is used
more frequently than Maximum Cost Flow Problem, in the
following we also say that a Minimum Cost Flow Problem
has to be solved to compute a wirelength optimal place-
ment out of the relations of a relative placement. Such an
instance can be obtained by negating the weights of the
instance.
## 5.4. Optimality
The results of Section 5.3 directly imply an important
lemma.
Lemma 12.Every feasible, nearly integral instance of the
floorplanning problem has an optimum solution where all
coordinates are integral.
Proof.As the dual of the linear program that minimizes
wirelength for a given relative placement is a Minimum
Cost Flow Problem, it exists an integral optimum solution,
if the input is integral [9].
## 7

This lemma also is reason to the fact, why we restrict the
instances ofSparkto be nearly integral, now we can proof
Spark’s optimality:
Corollary 13.Sparkcomputes an optimal solution of
the floorplanning problem.
Proof.The former lemma proves that we can restrict the
solution space ofSparkto only include integral place-
ments.  Thus, it is shown that the constraints that are
included in Section 4.2.2 for branching are really the nega-
tions of the non-overlap constraints. As these constraints
are again of the formv
j
## −v
i
## ≥a
ij
## ,witha
ij
is a constant
andv
i
## ,v
j
are decision variables, the dual of the linear pro-
gram definition stays a Minimum Cost Flow Problem.
## 5.5. Runtime
WhileSparkis not a polynomial-time algorithm, it can be
shown that it stops after a finite number of steps, whereby
each step can be implemented to run in polynomial time.
Theorem 14.Sparkterminates after4
## (
n
## 2
## )
## ·4
|B|n
steps
andasinglestepcanbeimplementedinO(plogm(m+
plogp)),wherep=O(|N|+n)andm=O(n
## 2
## +|P|).
Proof.The branch and bound approach branches at most
## 4
## (
n
## 2
## )
## ·4
|B|n
times. A single step of the algorithm refers to
oneofthethreeoperations:
•The consistency check that can be implemented with
the algorithm of Floyd and Warshall [12, 46, 17] to
run inO(n
## 3
## ),
•The computation of the transitive closure, which again
is implemented with a runtime ofO(n
## 3
## )usingtheal-
gorithm of Floyd and Warshall,
•The determination of the wirelength optimal place-
ment satisfying the current relative placement, i.e.,
solving a Minimum Cost Flow Problem. This can be
done with the algorithm of Orlin [37] in a runtime of
## O(plogm(m+plogp)).
The rest of this section is dedicated to techniques that will
speed up the runtime of single steps.
5.5.1. Simplification of the Netlist
By Theorem 14 the runtime ofSparkdepends on both the
number of pins and the number of nets. Decreasing these
numbers will lead to a reduced runtime of the algorithm
in practice.
WhenSparkis called within the framework of our place-
ment tool, usually small sections of the whole chip area
are processed. Section 6.4 provides an overview over such
a flow. As a result, many pins of the netlist are located
outside of these regions and therefore contribute the same
amount to the wirelength no matter how the placement
within this section changes and thus do not have an im-
pact on the wirelength optimal solution. This motivates
the simplification of the netlist as it is done in the follow-
ing. First of all, two definitions are needed.
Definition 15.For a netN∈Nwe define itscoreIO(N)
to be the bounding box of the IO pins ofN,andR(N):=
IO(N)∩C,whereC:= [0,W]×[0,H] denotes the section
of the chip area a placement should be computed for.
Definition 16.Given a netlistN, we define thereduced
netlistN’ as the netlist obtained fromNby iterating each
of the following three steps until no step can be applied
anymore:
•If a netN∈Nconsists of more than two IO pins,
then replace its IO pins by two pins in the lower left
and upper right corners ofR(N).
•If there exists a netN∈NwithR(N)=C,then
removeNfrom the netlist.
•If there exist two netsN
## 1
## ,N
## 2
∈Nand a bijection
σ:N
## 1
## →N
## 2
withγ(p)=γ(σ(p)),x(p)=x(σ(p)),
y(p)=y(σ(p)), andR(N
## 1
## )=R(N
## 2
), then remove
## N
## 2
from the netlist and set the weight fromN
## 1
to
c(N
## 1
)+c(N
## 2
## ).
Obviously it holds:
Lemma 17.LetIandI
## 
be instances of the floorplanning
problem such thatI
## 
results fromIby replacing the netlist
by the reduced netlist. ThenIandI
## 
have got the same
sets of optimum solutions.
As replacing the netlist of an instance of the floorplanning
problem by its reduced netlist does not influence the op-
timum solution ofSpark, the steps of Definition 16 are
implemented in a preprocessing step that is executed be-
fore callingSpark.
5.5.2. Integration of the Network Simplex Algorithm
This section focuses on the function HPWL(ρ)thatis
called in lines 3 and 10 ofSpark. In this step, a Min-
imum Cost Flow Problem has to be solved. Although the
algorithm of Orlin [37] achieves the best known theoreti-
cal runtime, we prefer for practical reasons theNetwork
Simplex Algorithmof Cunningham and Dantzig [7], [8]
in our implementation.  WithinSpark,theNetwork
Simplex Algorithmshould be incrementally invoked,
such that the special structure of our instances resulting
from the underlying branch and bound method is com-
bined with the properties of theNetwork Simplex Al-
gorithm. Experimental results have proved that the ap-
proach to incrementally invoke theNetwork Simplex
Algorithmcompared to a normal call of it improves the
runtime ofSparkon instances consisting of many rectan-
gles about a factor of 16 and more. We first repeat some
important definitions following the notations of [23] that
## 8

are needed afterwards to show how the output of theNet-
work Simplex Algorithmcan be reused as an input
for the next time it is invoked withinSpark. Throughout
this section, we assume that each graph is connected. This
property is included in the following definitions.
Definition 18.Let (G, u, b, a) be an instance of the Mini-
mum Cost Flow Problem. Ab-flowfin (G, u, b, a) is called
spanning tree solution,if
H:= (V(G),{e∈E(G):0<f(e)<u(e)})
does not contain any cycle. A triple (r, T, f) is calledfea-
sible spanning tree solution,if:
•r∈V(G),
•T⊆E(G) such that (V(G),T) is a spanning tree,
•fis ab-flow.
An edgee=(v,w)∈E(T)issaidtobeadownwardedge,
ifvbelongs to the undirectedr-w-path inT. Otherwise we
sayeis anupward
edge. A feasible spanning tree solution
is calledstrongly feasible,if:
•0<f(e) holds for downward edges,
•f(e)<u(e) holds for upward edges.
The recursive defined functionπ:V(G)→R
π(w):=
## ⎧
## ⎨
## ⎩
## 0,forw=r,
π(v)+c((v,w)),for (v,w)∈E(T),
π(v)−c((w,v)),for (w,v)∈E(T).
is calledpotential associated with the spanning tree struc-
ture(r, T, f).
Besides an instance of a Minimum Cost Flow Problem, the
Network Simplex Algorithmexpects a strongly feasi-
ble spanning tree structure as an input. Then, its output
comprises of a strongly feasible spanning tree structure
(r, T, f), withfis an optimumb-flow. In the following,
it is shown how to incrementally invoke theNetwork
Simplex Algorithmfor a network (G, u, b, a) that is ob-
tained by considering the dual of the linear program for-
mulation of the floorplanning problem given in Section 5.3.
Thus, we first recall the structure of the network (G, u, b, a).
It contains a node  ̄v
## 0
associated to the auxiliary variable
v
## 0
of the Linear Program 3, and four nodesx
## −
## N
## ,x
## +
## N
## ,y
## −
## N
andy
## +
## N
associated to the left, right, lower and upper bor-
der of a netN∈N, each rectangler
i
∈Rinduces two
nodesx
r
i
## ,y
r
i
referring to its lower left corner. While the
capacity is unrestricted, i.e.,u≡∞, the balance value of
anodev∈Vis set according to:
b(v):=
## ⎧
## ⎨
## ⎩
w(N),v∈{x
## −
(N),y
## −
## (N)}
−w(N),v∈{x
## +
(N),y
## +
## (N)}
## 0,otherwise.
Let us come back to the input theNetwork Simplex
Algorithmexpects, i.e., how to obtain a strongly feasi-
ble spanning tree structure for a network (G, u, b, a). It
is well-known, that every graphGcan easily be modified
such that an initial spanning tree structure is obtained by
inserting|V(G)|auxiliary edges and one auxiliary node.
The following Lemma demonstrates how such a spanning
tree structure can be obtained for our specific network
without inserting nodes or edges.
Lemma 19.LetIbe an instance of the floorplanning
problem and let(G, u, b, a)denote the appropriate Mini-
mum Cost Flow Problem instance, i.e., the dual of the
floorplanning problem formulation. A strongly feasible span-
ning tree structure forGcan be computed with a runtime
ofO(n+|P|).
Proof.The problem decomposes for horizontal and verti-
cal dimensions. This proof is restricted to the horizontal
dimension, but it can be applied analogously to the verti-
cal dimension. Let (G
hor
,u,b,a) be the network contain-
ing only horizontal relations. Then, the setT⊆E(G
hor
## )
is defined as follows:
## T:=T
## 1
## ∪T
## 2
with
## T
## 1
## :={(x
r
i
## , ̄v
## 0
## )|r
i
## ∈R}
## T
## 2
## :={(x
γ(P)
## ,x
## −
## N
## ),(x
## +
## N
## ,x
γ(P)
## )|
N∈N:∃P∈N:γ(P)∈R}
Furthermore we define a functionf:E(G
hor
## )→R
## +
ac-
cording to:
f((v,w)) :=


w(N),ifw=x
## −
## N
orv=x
## +
## N
forN∈N
## 0,otherwise.
## Claim 20.( ̄v
## 0
,T,f)is a strongly feasible spanning tree
structure.
Proof.First we show thatTis a spanning tree.  This
statement follows as (V(G),T) is connected and|T|=
n+2|N|=|V(G)|−1.
The functionfis chosen in such a way that it is ab-flow.
Thus, it has to be shown that
- 0<f(e) holds for downward edges,
2.f(e)<u(e) holds for upward edges.
Becauseu≡∞andf(e)>0fore∈T
## 2
,fsatisfies this
properties onT
## 2
. As per definitionT
## 1
is chosen such that
it only contains upward edges. The claim follows asf


## T
## 1
## ≡
## 0.
(Claim)
## 
The setTcan be computed in a runtime ofO(n+|P|)and
fcan be computed in a runtime ofO(n+|N|).
(Lemma)
## 
Figure 1 shows an initial tree solution due to Lemma 19 for
an instance containing three rectanglesr
## 1
## ,r
## 2
## ,r
## 3
and two
netsN
## 1
## ,N
## 2
,wherebyN
## 1
contains a pin located onr
## 1
and
## N
## 2
a pin located onr
## 3
. Whilefon the consistent lines
## 9

x
r
## 1
x
## +
## N
## 1
x
## −
## N
## 1
x
r
## 2
x
r
## 3
x
## +
## N
## 2
x
## −
## N
## 2
## ̄v
## 0
Figure 1: The strongly feasible spanning tree structure that is con-
structed in Lemma 19.
equals zero, the dashed lines are related to arcs having a
positive, non-zero flow.
Due to Lemma 19 an initial spanning tree solution is ob-
tained for the first time theNetwork Simplex Algo-
rithmis called. Afterwards, we can incrementally invoke
theNetwork Simplex AlgorithmwithinSparkby
using the output of a former step as an input for the next
branching step. As every branching step only adds more
constraints to the instance, what creates more edges and
thus does not destroy the property of the former output
to be a strongly feasible spanning tree structure. Only if
it is backtraced withinSpark, edges are deleted through
removing constraints. Thus, only in case of a backtrack, in
which an edge is deleted that is part of the former span-
ning tree solution, it has to be thrown away and a new
initial spanning tree structure has to be computed (as it
is shown by Lemma 19) to call theNetwork Simplex
Algorithmin the next step.
A placement forIcan be extracted out of the solution of
theNetwork Simplex Algorithmas follows:
Remark 21.Let( ̄v
## 0
,T,f)be the output of a call of the
Network Simplex Algorithmand letπdenote the po-
tential associated with the spanning tree structure. If all
rectanglesr
i
∈Rare assigned to locations(π(x
r
i
## ),π(y
r
i
## )),
this leads to a wirelength optimal placement.
A further simple conclusion can be drawn regarding in-
stances all pins have the same offsets:
Corollary 22.Let( ̄v
## 0
,T,f)be the strongly feasible span-
ning tree structure as it is constructed in Lemma 19.fis
optimal, if all pin offsets are equal.
Proof.The solution of Lemma 19 places the rectangles on
the lower left corner ofC. The wirelength of this solution
equals zero and therefore is minimal. We get the statement
by the duality theorem of [44, 15].
## 6. Experimental Results
6.1. MCNC Benchmarks
The most common benchmark instances for floorplanning
problems are the MCNC block packing instances [24]. The
set contains five block packing instances, the details of
which are given in Table 1.
Three of these instances are sufficiently small so that our
algorithm computes provably optimal solutions in reason-
able time. Figure 2 shows wirelength optimal packings of
the three smallest instances apte, xerox, and hp, optimal
wirelengths and runtimes are given in Table 2. The table
also includes the results of a second version of the same
instances for which rescaling of the die sizes is allowed. In
this version, one looks for the scaled die, which includes
scaled positions of the IO pads, for which the minimum
wirelength is as small as possible. We were able to find
optimal solutions to this problem as well, details are given
in [14].  Rotation or flipping of blocks is not allowed in
these benchmarks.
Our experiments show that often wirelengths are reported
in the literature which are either much larger or even
smaller than the optimum. Reasons for the inconsisten-
cies in these reports include contradictory numbers in the
original data as well as problems with the conversion of the
original data into more recent file formats. An extensive
analysis of these benchmarks is given in [14].
## 6.2. Synthetic Benchmarks
While we are not aware of any synthetic benchmarks used
in the literature to test exact floorplanning tools, we gen-
erated a class of instances based on the square benchmarks
regularly used to evaluate rectangle packing methods. The
instanceSQnconsists of thensquares with edge lengths
1,...,nandn−1 nets connecting the lower left corners of
the squares with edge lengthswandw+1for1≤w<n.
The regions available for the placement are the minimum-
area boxes reported in [32]. The runtimes needed to find
optimal solutions for these instances are stated in Table 3.
## 6.3. Industrial Testcase
The largest real-life instance that has been solved with
our algorithm is depicted in Figure 3. It is an actual VLSI
instance provided by our industry partners at IBM and
contains 27 rectangles, 6 of which are fixed (dark gray),
with 8837 pins and 3661 nets. However, to find an optimal
solution additional information was used on the instance’s
structure. In particular, the bin-like structure of the block-
ages were exploited by enumerating assignments of mov-
able blocks to the five regions between the blockages. The
depicted floorplan provably optimizes the half-perimeter
wirelength.
## 10

instancenumber ofdie areablock area  whitespace
blocks  IO-pads  pins  nets
apte973   214    97  10,500×10,500  46,561,62857.77%
xerox102   696   203   5,831×6,412  19,350,29648.25%
hp1145   264    83   4,928×4,200   8,830,58457.34%
ami333342   480   123   2,058×1,463   1,156,44961.59%
ami494922   931   408   7,672×7,840  35,445,42441.07%
Table 1: Characteristics of the MCNC block instances. Areas are given inμm
## 2
## .
cc_11
cc_12
cc_13
cc_14
cc_21
cc_22
cc_23
cc_24
clk
## BLKB
## BLKD
## BLKLL
## BLKLR
## BLKP
## BLKRC
## BLKRS
## BLKT
## BLKUL
## BLKUR
clkc
clkd
cmp1
cmp2
cmp3
cntd
cntu
npd
nps
ppd
pps
aptexeroxhp
Figure 2: Wirelength optimal block packings ofapte,xerox, andhpwith placement area, pin locations (green dots), and IO-pad locations
(red dots) as defined in the originalyalfiles. Rotation or flipping of blocks is not allowed.
Figure 3: Optimal floorplan for an IBM core macro with 27 circuits,
including 6 blockages.
## 6.4. Larger Floorplans
AsSparkis designed to find optimal solutions, it is un-
able to find solutions for large instances in reasonable run-
time. While it is possible to specify a runtime limit and
return the best solution that is encountered until the limit
is reached, not much can be said about the quality of
the output in this case.  For large instances—and thus
for most of the applications occurring in practical VLSI
design—we therefore propose a flow, calledBonnMacro,
that uses the presented algorithm as a subroutine to place
local groups of circuits optimally.
The first step ofBonnMacrois to generate a wirelength-
optimal placement that ignores the non-overlap constraints,
for example by solving a linear program. After this step,
overlaps will occur that have to be resolved.  To do so,
aroutinePlace(R) is called for everyR∈Rand set
Foffixedcircuits is maintained that is initially empty.
Placechooses a group of circuits includingRand some
additional circuits inRin its proximity.  This group is
then placed usingSparkpresented above, but in addition
to the blockages specified in the input, all fixed circuits
are also considered as blockages. Furthermore, the region
available for the placement is restricted to a local neigh-
borhood ofRso that the number of blockages is restricted.
Then,Ris added to the set of fixed circuits. In cases where
Sparkfails, a fallback mechanism moves single rectangles
to the closest available position.
AfterPlacehas been called for everyR∈R, the circuits
have been legalized in the sense that no pair of circuits
overlaps with their interiors (unless the algorithm failed in
some step). Afterwards, a post-optimization phase chooses
local groups of circuits and finds optimal solutions with
Spark, treating all non-chosen circuits as blockages. This
procedure does not introduce overlaps and might improve
the wirelength. An example of a unit processed byBonn-
Macrois shown in Figure 4.
While in theory no statements can be made about the
## 11

Instancefixed outlinerescaling allowed
original size  wirelength  runtime    optimal size  wirelength  runtime
apte10,500×10,500513,06113 s  6,372×7,608404,5102 s
xerox5,831×6,412370,99348 s  3,808×6,139370,9302 s
hp4,928×4,200153,328102 s  4,263×3,108143,302100 s
Table 2: Optimal wirelengths forapte,xerox, andhpfor the original die size and when rescaling of the die is allowed. Runtimes were measured
on an Intel X5680 CPU at 3.33 GHz and refer to the instances with the given die sizes.
InstanceSQ11SQ12SQ13SQ14SQ15SQ16SQ17SQ18SQ19SQ20
Box size   19×27  23×29  22×38  23×45  23×55  27×56  39×46  31×69  47×53  34×85
Runtime0 s0 s0 s1 s1 s25 s15 s521 s   1,392 s   7,669 s
Table 3: Runtimes to find optimal floorplans usingSparkfor the syntheticSQnbenchmarks. Runtimes were measured on an Intel X5680
CPU at 3.33 GHz and refer to the instances with the given die sizes.
Figure 4: Floorplan for a real-life IBM core macro with 210 circuits,
including 21 blockages.
quality of the algorithm’s output, and it may even fail in
cases where feasible solutions exist, it performs very well
in practice. On real-life instances provided by our indus-
try partner IBM, the method almost always finds solutions
which are very competitive. The tool is in regular use dur-
ing the design of ASICs and server chips at IBM. Details
of an earlier version ofBonnMacroare provided in [39].
6.5. ami33 and ami49
The two MCNC benchmarks that are too large to be solved
optimally with our algorithm areami33andami49.To
test the applicability ofSparkin such cases, we processed
them with the tool described in the previous section. Even
though the MCNC instances are frequently used by the
rectangle packing and floorplanning community, we only
found two papers, [29] and [38], that contained compara-
ble wirelengths—and one of them included solutions with
overlaps.  TheBonnMacroplacements are depicted in
Figure 5, wirelength comparisons are given in Table 4.
The runtime required to generate these placements was
13 seconds forami33and 73 seconds forami49on an In-
tel E5-2667 CPU at 3.30 GHz.
The small number of comparisons has several reasons. Many
works present packing algorithms and do not discuss wire-
length minimization.  Moreover, works that do address
wirelength most often do not use the original die area but
scale or completely change it in order to reduce whitespace
[4, 5, 6, 11, 20, 28, 43, 49]. In these cases it is usually not
clear how the locations of the original IO pads are adjusted
or if they are included at all. Among the few papers that
do use the fixed outline from the original MCNC files, one
allowed rotation of the blocks and is thus incomparable,
too [27]. In some cases, placement objects are considered
soft, meaning that their aspect ratio may be altered from
the original shape, and, lastly, some authors only consider
slicing floorplans—a restriction that we do not impose.
## 7. Conclusion
In this paper, we present a powerful algorithm to com-
pute wirelength-optimal floorplans. This approach differs
from most available literature in the sense that existing ap-
proaches either try to solve the rectangle packing problem
optimally, leaving out the wirelength optimization aspect,
or use heuristics to solve large instances without finding
optimal solutions (or giving bounds for the quality of their
solutions at all). The largest reported result for a provably
optimal solution of the floorplanning problem that we are
aware of has only 6 rectangles [36].
Our algorithm, however, is able to solve synthetic floor-
planning instances with up to 20 rectangles in roughly
2 hours and, with some instance-specific tuning, a real-
world chip with 27 rectangles, 6 of which are blockages,
and thousands of nets. Moreover, we were able to gener-
ate the first provably netlength optimal floorplans for 3 of
the 5 MCNC block packing instances that are frequently
discussed in the related literature.
## 12

bk1
bk10a
bk10b
bk10c
bk11
bk12
bk13
bk14a
bk14b
bk14c
bk15a
bk15b
bk16
bk17a
bk17b
bk18
bk19
bk2
bk20
bk21
bk3
bk4
bk5a
bk5b
bk5c
bk6
bk7
bk8a
bk8b
bk9a
bk9b
bk9c
bk9d
## M001
## M002
## M003
## M004
## M005
## M006
## M007
## M008
## M009
## M010
## M011
## M012
## M013
## M014
## M015
## M016
## M017
## M018
## M019
## M020
## M021
## M022
## M023
## M024
## M025
## M026
## M027
## M028
## M029
## M030
## M031
## M032
## M033
## M034
## M035
## M036
## M037
## M038
## M039
## M040
## M041
## M042
## M043
## M044
## M045
## M046
## M047
## M048
## M049
ami33ami49
Figure 5: Block packings ofami33andami49. Rotation or flipping of blocks is not allowed.
Paperaptexeroxhp   ami33ami49Remarks
this513,061  370,993  153,328  58,627    640,509  Packings forapte,xerox,andhpare optimal
## [29]614,602  404,278  253,366  96,205  1,070,010  –
[38]545,136  755,410  155,463  63,125    871,128  Packings forhp,ami33,andami49have overlaps
Table 4: Wirelengths for MCNC benchmark instances.
Finally, we propose a framework in which our optimal al-
gorithm can be used to find solutions to instances which
are too large to be solved optimally. This framework is in
constant use at our industry partner IBM and generates
good solutions in practice.  It is able to generate place-
ments for the 2 large MCNC instances that have shorter
wirelengths than any previous comparable result.
## 8. Acknowledgements
The authors wish to express their gratitude towards the
anonymous reviewers for their valuable comments and sug-
gestions and further thank IBM Corporation, the industry
partner of the Research Institute for Discrete Mathemat-
ics, and in particular Peter Verwegen for the opportunity
to integrate the algorithm in an industrial tool and an
overall successful and constructive collaboration.
## 9. Bibliography
[1] M.F. Anjos and A. Vannelli. An attractor-repeller approach to
floorplanning.Mathematical Methods of Operations Research,
## 56(1):3–27, 2002.
[2] A. Bortfeldt.  A reduction approach for solving the rectangle
packing area minimization problem.European Journal of Op-
erational Research, 224(3):486–496, 2013.
[3] Tung-Chieh C. and Yao-Wen C.  Handbook of algorithms for
physical design automation.  In Charles J. Alpert, Dinesh P.
Mehta, and Sachin S. Sapatnekar, editors,Packing Floorplan
Representations, pages 203–238. CRC Press, 2009.
[4] H.H. Chan and I.L. Markov. Practical slicing and non-slicing
block-packing without simulated annealing. InGLSVLSI ’04:
Proceedings of the 14th ACM Great Lakes symposium on VLSI,
pages 282–287, New York, 2004. ACM.
[5] G. Chen, W. Guo, and Y. Chen. A pso-based intelligent decision
algorithm for vlsi floorplanning.Soft Computing, 14(12):1329–
## 1337, 2010.
[6] X. Chen, J. Hu, and N. Xu. Regularity-constrained floorplan-
ning for multi-core processors. InProceedings of the 2011 In-
ternational Symposium on Physical Design, ISPD ’11, pages
99–106, New York, 2011. ACM.
[7] W.H. Cunningham. A network simplex method.Mathematical
## Programming, 11:105–116, 1976.
[8] G.B. Dantzig. Application of the simplex method to a trans-
portation problem.Activity Analysis of Production and Allo-
cation, pages 359–373, 1951.
[9] G.B. Dantzig and D.R. Fulkerson. On the max flow min cut the-
orem of networks. InLinear Inequalities and Related Systems,
pages 215–221. Princeton University Press, 1956.
[10] R. Dechter, I. Meiri, and J. Pearl.  Temporal constraint net-
works.Artificial Intelligence, 49:61–95, 1991.
[11] P. Fernando and S. Katkoori. An elitist non-dominated sorting
based genetic algorithm for simultaneous area and wirelength
minimization in vlsi floorplanning. In21st International Con-
ferenceonVLSIDesign, pages 337–342, 2008.
[12] R.W. Floyd. Algorithm 97: Shortest path.Communications of
the ACM, 5(6):345, 1962.
[13] J. Funke.  Netzl ̈angenoptimale Platzierung von VLSI-Chips.
Diploma thesis, University of Bonn, 2011.
[14] J. Funke, S. Hougardy, and J. Schneider. Wirelength optimal
rectangle packings. InProceedings of the fourth International
Workshop on Bin Packing and Placement Constraints, Nantes,
## France, 2012.
[15] D. Gale, H.W. Kuhn, and A.W. Tucker. Linear programming
and the theory of games.  InActivity Analysis of Production
and Allocation, pages 317–329, New York, 1951. Wiley.
[16] S. Hougardy. A scale invariant algorithm for packing rectangles
perfectly. InProceedings of the fourth International Workshop
on Bin Packing and Placement Constraints, Nantes, France,
## 2012.
[17] Stefan Hougardy. The floyd–warshall algorithm on graphs with
negative cycles.Information Processing Letters, 110(8):279–
## 13

## 281, 2010.
[18] E. Huang and R.E. Korf. Optimal rectangle packing: An abso-
lute placement approach.CoRR, abs/1402.0557, 2014.
[19] M. Jerrum. Complementary partial orders and rectangle pack-
ing.  Technical Report CSR-190-85, University of Edinburgh,
Department of Computer Science, 1985.
[20] Y. Kimura and K. Ida. Improved genetic algorithm for vlsi floor-
plan design with non-slicing structure.Computers&Industrial
## Engineering, 50(4):528–540, 2006.
[21] R.E. Korf. Optimal rectangle packing: Initial results. InPro-
ceedings of the13th International Conference on Automated
Planning and Scheduling, 2003.
[22] R.E. Korf, M.D. Moffitt, and M.E. Pollack. Optimal rectangle
packing.Annals of Operations Research, 179(1):261–295, 2010.
[23] B. Korte and J. Vygen.Combinatorial Optimization: The-
ory and Algorithms (Algorithms and Combinatorics). Springer,
Berlin, 5th edition, 2012.
[24] K. Ko ́zmi ́nski.  Benchmarks for layout synthesis — evolution
and current status.  In28th ACM/IEEE Design Automation
Conference, pages 265–270, 1991.
[25] C.E. Leiserson and J.B. Saxe. A mixed-integer linear program-
ming problem which is efficiently solvable.Journal of Algo-
rithms, 9(1):114–128, 1988.
[26] Y.-Z. Liao and C.-K. Wong.  An algorithm to compact a vlsi
symbolic layout with mixed constraints.  InProceedings of
the 20th Design Automation Conference, pages 107–112. IEEE
## Press, 1983.
[27] J.-M. Lin and Y.-W. Chang. Tcg: A transitive closure graph-
based representation for general floorplans.Very Large Scale
Integration (VLSI) Systems, IEEE Transactions on, 13(2):288–
## 292, 2005.
[28] P.-H. Lin, Y.-W. Chang, and S.-C. Lin.  Analog placement
based on symmetry-island formulation.Computer-Aided De-
sign of Integrated Circuits and Systems, IEEE Transactions
on, 28(6):791–804, 2009.
[29] W. Liu and A. Nannarelli. Net balanced floorplanning based on
elastic energy model. InNORCHIP, pages 258–263, 2008.
[30] J. Maßberg and J. Schneider. Rectangle packing with additional
restrictions.Theoretical Computer Science, 412(50):6948–6958,
## November 2011.
[31] R.D. Meller and K.-Y. Gau. The facility layout problem: recent
and emerging trends and perspectives.Journal of manufactur-
ing systems, 15(5):351–366, 1996.
[32] M.D. Moffitt and E. Pollack.  Optimal rectangle packing:  A
meta-csp approach. InICAPS, pages 93–102, 2006.
[33] J.W. Moon and L. Moser.  Some packing and covering theo-
rems. InColloquium Mathematicae, volume 17, pages 103–110.
Institute of Mathematics Polish Academy of Sciences, 1967.
[34] H.  Murata,  K.  Fujiyoshi,  S.  Nakatake,  and  Y.  Kajitani.
Rectangle-packing-based module placement.  InInternational
Conference on Computer-Aided Design. Digest of Technical Pa-
pers, pages 472–479. IEEE/ACM, 1995.
[35] S. Nakatake, K. Fujiyoshi, H. Murata, and Y. Kajitani. Module
placement on bsg-structure and ic layout applications. InPro-
ceedings of the1996 IEEE/ACM International Conference on
Computer-aided Design, ICCAD ’96, pages 484–491, Washing-
ton, D.C., 1996. IEEE Computer Society.
[36] H. Onodera, Y. Taniguchi, and K. Tamaru. Branch-and-bound
placement for building block layout. InProceedings of the 28th
ACM/IEEE Design Automation Conference
, DAC ’91, pages
433–439, New York, 1991. ACM.
[37] J. Orlin. A faster strongly polynomial minimum cost flow al-
gorithm. InSTOC ’88: Proceedings of the20th annual ACM
symposium on Theory of computing, pages 377–387, New York,
## 1988. ACM.
[38] M. Samaranayake, H. Ji, and J. Ainscough. Development of a
force directed module placement tool.  InResearch in Micro-
electronics and Electronics, pages 152–155, 2009.
[39] J. Schneider. Macro placement in vlsi design. Diploma thesis,
University of Bonn, 2009.
[40] R. Shostak.  Deciding linear inequalities by computing loop
residues.Journal of the ACM, 28:769–779, 1981.
[41] T.-Y. Sun, S.-T. Hsieh, H.-M. Wang, and C.-W. Lin.  Floor-
planning based on particle swarm optimization. InProceedings
of the IEEE Computer Society Annual Symposium on Emerg-
ing VLSI Technologies and Architectures, ISVLSI ’06, page 7,
Washington, D.C., USA, 2006. IEEE Computer Society.
[42] S. Sutanthavibul, E. Shragowitz, and J.B. Rosen. An analytical
approach to floorplan design and optimization.IEEE Transac-
tions on Computer-Aided Design, 10:761–769, 1991.
[43] M. Tang and A. Sebastian. A genetic algorithm for vlsi floor-
planning using o-tree representation. InApplications of Evolu-
tionary Computing, volume 3449 ofLecture Notes in Computer
Science, pages 215–224. Springer Berlin Heidelberg, 2005.
[44] J. von Neumann. Discussion of a maximum problem. Working
Paper. Published in: John von Neumann, Collected Works; Vol
VI (A.H. Taub, ed.), Pergamon Press, Oxford 1963, 1947.
[45] J. Vygen.Platzierung im VLSI-Design und ein zweidimension-
ales Zerlegungsproblem. Dissertation, University of Bonn, 1996.
[46] T. Warshall. A theorem on boolean matrices.Journal of the
## ACM, 9:11–12, 1962.
[47] Jackey Z Yan and Chris Chu. Defer: deferred decision making
enabled fixed-outline floorplanning algorithm.Computer-Aided
Design of Integrated Circuits and Systems, IEEE Transactions
on, 29(3):367–381, 2010.
[48] E.F.Y. Young. Floorplan representations. In Charles J. Alpert,
Dinesh P. Mehta, and Sachin S. Sapatnekar, editors,Handbook
of Algorithms for Physical Design Automation, pages 185–202.
CRC Press, 2009.
[49] S. Zhou, S. Dong, C.-K. Cheng, and J. Gu. Ecbl: An extended
corner block list with solution space including optimum place-
ment. InProceedings of the 2001 International Symposium on
Physical Design, ISPD ’01, pages 150–155, New York, 2001.
## ACM.
[50] C. Zhuang, K. Sakanushi, L. Jin, and Y. Kajitani. An enhanced
q-sequence augmented with empty-room-insertion and paren-
thesis trees. InDesign, Automation and Test in Europe Con-
ference and Exhibition, 2002. Proceedings, pages 61–68, 2002.
Julia   Funkefinished  her  Diploma  in
mathematics at the Research Institute for
Discrete Mathematics, Bonn, in 2011. She
then worked at INFORM in Aachen until
-  Since then, she is working on her
Ph.D. degree at the Chair of Logistics of
Bremen’s University where her research in-
terests include vehicle routing and other
transportation problems.
Stefan  Hougardyreceived his Ph.D. in
computer science in 1995 and his habilita-
tion in 2004 at the Humboldt-University in
Berlin.  From 2002 to 2007 he worked as
a project leader at DFG Research Center
Matheon and as visiting / assistant profes-
sor in Berlin.  Since 2007, he is a profes-
sor at the Research Institute for Discrete
Mathematics at the University of Bonn.
Jan  Schneiderfinished his Diploma in
mathematics at the Research Institute for
Discrete Mathematics, Bonn, in 2009 and
received his Ph.D. in mathematics at the
same institute in 2014 for his work on
transistor-level layout in VLSI design. He
currently works at Google UK.
## 14