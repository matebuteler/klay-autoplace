

## INTERNATIONAL JOURNAL OF CIRCUIT THEORY AND APPLICATIONS
## Int. J. Circ. Theor. Appl.2005;33:487–501
Published online in Wiley InterScience (www.interscience.wiley.com). DOI: 10.1002/cta.332
A hybrid evolutionary analogue module placement algorithm
for integrated circuit layout designs
## Lihong Zhang
## 1;∗;†
## , Rabin Raut
## 1
## , Yingtao Jiang
## 2
## , Ulrich Kleine
## 3
and Yoohwan Kim
## 4
## 1
Department of Electrical and Computer Engineering;Concordia University;1455 de Maisonneuve Blvd. West;
Montreal;Canada
## 2
Department of Electrical and Computer Engineering;University of Nevada;4505 Maryland Parkway;
Las Vegas;NV;U.S.A.
## 3
Department of Electrical and Information Engineering;Otto-von-Guericke University of Magdeburg;
P.O. Box 4120;D-39016 Magdeburg;Germany
## 4
Department of Computer Science;University of Nevada;4505 Maryland Parkway;Las Vegas;NV;U.S.A.
## SUMMARY
This paper presents an integrated approach of simulated annealing (SA) and genetic algorithm (GA)
for the analogue module placement in mixed-signal integrated circuit layout designs. The proposed
algorithm follows the optimization ow of a normal GA controlled by the methodology of SA. The bit-
matrix chromosomal representation is employed to describe the location and the orientation of modules.
Compared with the conventional bit-string representation, the proposed chromosomal representation
tends to signicantly improve the search eciency. In addition, a slide-based at scheme is developed
to transform an absolute co-ordinate placement of modules to a relative placement. In this way, the
symmetry constraints imposed on analogue very large scale integration circuits can be easily fullled in
the placement run. Use of a radiation-decoder can also drastically shrink the conguration space without
degrading search opportunities. The proposed algorithm has been tested with several example circuits.
The experiments show this promising algorithm makes the better performance than the simpler SA or
GA approaches working alone, and the quality of the automatically generated layouts is comparable to
those done manually. Copyright
## ?2005 John Wiley & Sons, Ltd.
KEY WORDS: placement; genetic algorithm; simulated annealing; layout; analogue integrated circuits
## 1. INTRODUCTION
The physical design of analogue very large scale integration (VLSI) circuits is intrinsically
more dicult than that of digital counterpart due to design complexity, fallibility and low
## ∗
Correspondence to: Lihong Zhang, Department of Electrical and Computer Engineering, 1360 Barrington Street,
P.O. Box 1000, Room C 367, Dalhousie University, Halifax, NS, Canada B3J 1Z1.
## †
E-mail: lihong@ece.concordia.ca
## Received 2 June 2004
## Copyright
## ?
2005 John Wiley & Sons, Ltd.Revised 26 May 2005

## 488L. ZHANGET AL.
productivity. Thus far, most of analogue layouts are still routinely generated manually be-
cause computer-aided design tools for analogue layout designs are still in their infancy. As
a signicant stage in the analogue layout synthesis ow, the analogue module placement has
attracted great interests in industry and academia [1].
Due to certain constraints like matching requirements, it is usually preferred to build more
or less complex clusters of devices, hereafter called modules, which are parameterized for
the processed sub-circuits. The objective of the analogue placement is to position modules
appropriately so that the chip area and the total interconnection length are minimized under
certain constraints. Among many constraints, symmetry is considered extremely important in
analogue layouts to match device parameters, interconnection parasitism or thermal eects.
So far many heuristic placement strategies based on iterative improvement have been pub-
lished, such as force-directed, min-cut, passive resistive optimization, simulated annealing (SA)
[2–5] and genetic algorithm (GA) [6–8]. Among them, SA and GA are the latest and most
promising techniques. Cohnet al. [2] and Lampaertet al. [3] used SA for layout synthesis of
analogue circuits. However, to guarantee the convergence to the global minimum, an all-out
eort is required to tune the suitable denitions in SA. In contrast, GAs have been mainly
applied for the design of digital circuits [7].
Some work has been done to combine two or more stochastic techniques for placement
problems. The reported experimental results [6,8,9] have showed that the combined algo-
rithms can generate more accurate solutions and=or exhibit faster convergence. Besides the
research on GA, Handa and Kuga combined GA and Tabu Search (TS) in an entire place-
ment process [6]. This concatenation algorithm rst obtains a solution through a GA process,
and then this solution initializes a TS process with a hope that it will be improved by TS.
Esbesene and Mazumder developed a unication algorithm of GA and SA for the digital
macro-cell placement [8]. By controlling the population size and the mutation rate, the uni-
cation algorithm executes as a GA, an SA or a controllable mixture of both. In Reference [9]
an eective genetic simulated annealing algorithm for non-slicing oorplan design was devel-
oped. Its potential problem is that the sequential operations in the reproduction process tend
to make GA lose the parallelism nature. Moreover, in the SA-based local search, although
the acceptance criterion of a random move is related to temperature, the mutation operation
itself lacks the control of temperature.
In the literature, the realization of symmetry constraints in the analogue layout has been
studied following two distinct paths. The rst scheme is to employ the natural absolute
co-ordinate representation of placement congurations called Jepsen–Gelatt at model [2,3].
This approach tends to converge slowly due to the unmanageable size of the search space
containing infeasible placement congurations caused by overlapping modules. The second
scheme is to adopt topological representations, where module positions are specied based on
encoded topological relationship. In References [4,5], O-tree and B*-tree non-slicing repre-
sentations were developed to fulll symmetry constraints for the analogue module placement
problem. Although the topological representation can greatly shrink the solution space and a
variety of methods used in the classical tree=graph theory can be accordingly applied, both of
the above approaches are based on the left-bottom compact placement (i.e. admissible place-
ment [4]). This may result in one potential problem that an optimal solution could be out of
the solution space associated with the topological representations. Moreover, mapping a tree
structure to a real placement conguration requires a specic complex decoder, which may
dominate the CPU time in the search process.
Copyright?2005 John Wiley & Sons, Ltd.Int. J. Circ. Theor. Appl.2005;33:487–501

## HYBRID EVOLUTIONARY ANALOGUE MODULE PLACEMENT ALGORITHM489
This paper presents a genetic approach with simulated annealing (GASA) for analogue
module placement in VLSI layout designs. As a trade-o between the above two placement
representations, we have developed a scheme that employs absolute co-ordinates in the GA=SA
search followed by a slide-based post-processing step. This scheme can be sure to cover
all the possible congurations and ease the implementation of symmetry constraints without
compromising the search eciency. This paper is organized as follows. Section 2 gives the
denition of analogue module placement problem. Section 3 describes the GASA algorithm.
Section 4 explains the applied cost function and implementation of symmetry constraints.
Section 5 shows experimental results and the conclusion is drawn nally.
## 2. DEFINITION OF ANALOGUE MODULE PLACEMENT PROBLEM
## 2.1. Denitions
The denitions of some terms, which are used in this paper, are given as follows:
Analogue circuit: An analogue circuitCis represented as a four-tupleC=(
## A;M;P;N),
where
Ais the placement area,Mis the set of modules,Pis the set of pins, andNis the
netlist dening the interconnections among the pins.
Pin and netlist: Each pinp
∈Phas a relative position within its modulem∈M. This is
denoted by the oset of the pinpwithinm. The netlist
Nis dened as a partition of the
pins
P, such that every pinp∈Pis part of exactly one netn∈N.
Module orientation: Depending on the restrictions from the layout style and the fabrication
technology, modules may be allowed to change their orientations. Here, we will allow modules
to be rotated in steps of 90
## ◦
and to be reected around theX- and theY-axis. This gives a
total of eight dierent orientations for each module.
Topological or relative placement: A module is positioned related to other modules.
A slicing structure [10] and a left-bottom compact structure [4,5] are two typical styles.
Normally, overlap among modules is intrinsically avoided by the structure used in the
topological placement.
Flat or absolute placement: Also called Jepsen–Gelatt style at placement. Absolute co-
ordinates are used to locate modules. Intermediate states of the evolving layout can have arbi-
trary overlaps among modules. Finally, the undesirable overlaps among modules are avoided
by the large penalty in the cost function.
2.2. Formulation of the analogue module placement problem
Based on Section 2.1, we can dene the formulation of the analogue module placement
problem. For a given analogue circuitC, it is to nd a placement that satises the following
constraints:
## •{BR
m
## 1
## ∩BR
m
## 2
## =?|m
## 1
## ;m
## 2
## ∈M}(1)
whereBR
m
means the bounding-box rectangle enclosing the modulem. This constraint
is to ensure that no pairs of modules overlap each other;
•Min(A
whole
## +A
## NWELL
## +A
## PWELL
## +A
analogue
## +A
digital
## )(2)
Copyright?2005 John Wiley & Sons, Ltd.Int. J. Circ. Theor. Appl.2005;33:487–501

## 490L. ZHANGET AL.
whereA
whole
## ,A
## NWELL
## ,A
## PWELL
## ,A
analogue
andA
digital
dene the areas of the bounding-box
rectangles enclosing the whole layout, the NWELL, the PWELL, the analogue and the
digital regions, respectively;
•Min{
## ∑
## L
## N
i
## |N
i
## ∈N}(3)
whereL
## N
i
is the interconnection length of a netN
i
belonging to the set ofN. This is
to ensure that the interconnection length of nets is minimized to suppress the parasitic
eects;
•Min(|BR
whole
## −BR
predened
## |)(4)
This is to ensure that the bounding-box rectangleBR
whole
has a predened horizontal
width or aspect ratio;
•Special requirements, such as device matching, symmetry, orientation, etc., have to be
satised.
## 3. GENETIC PLACEMENT APPROACH WITH SIMULATED ANNEALING
3.1. Genetic representation and operators
The conventional chromosomal representation of GAs is based on bit-string [7]. Chanet al.
developed a exible bit-matrix chromosomal representation for digital circuit placement [7],
where a chromosome is obtained by rearranging genes from bit-string to a two-dimensional
array. This scheme allows GA to generate new congurations faster without degrading its
search eciency. The same idea with some modications is adopted in this study [11].
Each cell is represented by a binary vector, whose normal formulation is
## {X
## 1
## ;X
## 2
## ;:::;X
## N
## X
## ;Y
## 1
## ;Y
## 2
## ;:::;Y
## N
## Y
## ;O
## 1
## ;O
## 2
## ;O
## 3
## }(5)
•The binary expression of the tuples (X
## 1
## ;X
## 2
## ;:::;X
## N
## X
## ), (Y
## 1
## ;
## 2
## ;:::;Y
## N
## Y
) and (O
## 1
## ;O
## 2
## ;O
## 3
## ),
respectively, representsX-,Y-dimensional positions and 8 possible orientations (i.e. ro-
tation and reection) of each module.
## •
Dierent module vectors are packed together to form a row-major matrix. That is, an
m-module conguration described by such a matrix has a dimension ofm
## ×(N
## X
## +N
## Y
## +3).
•The bit lengths ofX- andY-co-ordinates should be determined by evaluating the trade-
o between the resolution and the search eciency. Thus, they are treated as variables
to be set by the designers.
Figure 1shows one example of a 4-cell placement with 3 bits used to representX- and
Y-dimensional position of each module, wherein Parent-A, module-1 is atX(4) andY(5)
with orientation 5, module-2 is atX(3) andY(4) with orientation 1, etc.
The crossover operation is based on two chosen parents using the random cut lines de-
picted in Figure 1 as the bold lines. The combination of (i) the left-top and right-bottom
parts in one parent and (ii) the right-top and left-bottom parts in the homologous result
from the other parent produces an ospring. The cut lines can be located at any position to
Copyright?2005 John Wiley & Sons, Ltd.Int. J. Circ. Theor. Appl.2005;33:487–501

## HYBRID EVOLUTIONARY ANALOGUE MODULE PLACEMENT ALGORITHM491
## X
## 2
## X
## 1
## X
## 0
## Y
## 2
## Y
## 1
## Y
## 0
## O
## 2
## O
## 1
## O
## 0
## (X:Y:O)
## M
## 1
## 1     0     0     1     0     1     1     0      1     (4:5:5)
## M
## 2
## 0     1     1     1     0     0     0     0      1     (3:4:1)
## M
## 3
## 0     1     0     0     0     0     1     1      1     (2:0:7)
## M
## 4
## 1     0     1     0     1     0     1     1      0     (5:2:6)
## Y
## 0
## X
## 1
## X
## 2
## O
## 1
## Y
## 1
## X
## 0
## O
## 2
## Y
## 2
## O
## 0
## (X:Y:O)
## M
## 4
## 0     1     1     1     0     0     1     0     1      (6:0:7)
## M
## 2
## 0     0     1     0     0     1     1     0     1      (5:0:5)
## M
## 3
## 0     1     0     1     0     1     1     1     0      (3:4:6)
## M
## 1
## 1     1     0     0     1     1     1     0     0      (3:3:4)
## X
## 2
## X
## 1
## X
## 0
## Y
## 2
## Y
## 1
## Y
## 0
## O
## 2
## O
## 1
## O
## 0
## (X:Y:O)
## M
## 1
## 0     1     1     0     1     1     1     0     0      (3:3:4)
## M
## 2
## 1     0     1     0     0     0     1     0     1      (5:0:5)
## M
## 3
## 0     1     1     1     0     0     1     1     0      (3:4:6)
## M
## 4
## 1     1     0     0     0     0     1     1     1      (6:0:7)
## X
## 2
## X
## 1
## X
## 0
## Y
## 2
## Y
## 1
## Y
## 0
## O
## 2
## O
## 1
## O
## 0
## (X:Y:O)
## M
## 1
## 1     0     0     1     0     1     1     0     0      (4:5:4)
## M
## 2
## 0     1     1     1     0     0     1     0     1      (3:4:5)
## M
## 3
## 0     1     0     0     0     0     1     1     0      (2:0:6)
## M
## 4
## 1     1     0     0     0     0     1     1     0      (6:0:6)
## (a)(b)
## (c)(d)
Figure 1. Genetic representation and crossover operation of 4 module placement
congurations: (a) Parent A; (b) Parent B; (c) homologous result from Parent B;
and (d) ospring after crossover operation.
increase the presence possibility of new states. Because of the involved inversion operations,
the homologous processing should be performed prior to the crossover operation. In Figure 1,
for instance, parent B is processed to be homologous to parent A (i.e. only changing the format
of parent B to be identical to that of parent A without altering the bit value in parent B).
The mutation operator inverses one bit at random in the bit-matrix, which provides a way to
widen the range of genes in a population to ensure that no gene permanently disappears from
the population. The inversion operator shues the arrangement of genes in a chromosome by
exchanging its rows and columns randomly, which weakens the linkage among genes in the
chromosome. The inversion operation only changes the chromosome (i.e. genotype) instead
of the real placement (i.e. phenotype).
3.2. Algorithm description
The general GA normally employs a xed mutation rate that is quite small. Some work,
such as [6,8], has been done to combine two or more stochastic techniques for placement
problems. Nonetheless, these combination methods have changed the nature of GA, i.e. the
population evolution. Thus, the nal solution tends to be a local minimum.
Therefore, we have designed a variant mutation operation strategy. A simple linear decre-
ment of the mutation rate is insucient for this purpose because the acceptance of any
mutated result should also be regulated along dierent evolution stages. The inherent features
of SA make it particularly suited to ll this gap because random chromosomal changes in
GAs could be considered as random moves in SA. Thus, the mutation rate can be controlled
by a temperature following a certain cooling schedule. In this way, the random chromo-
somal change of GA is greater in the initial phase and becomes less and less until the
Copyright?2005 John Wiley & Sons, Ltd.Int. J. Circ. Theor. Appl.2005;33:487–501

## 492L. ZHANGET AL.
search nally converges. Since only one parameter is involved, a Cauchy cooling schedule is
applied [12].
Inspired by natural phenomena, the similarity between two mating parents is checked so
that the mating of two similar parents is avoided. The similarity check is performed by
calculating the Hamming Distance between two solutions. If the percentage of the dierent
bits in two solutions is less than a certain percentage (e.g. 15% used in our experiments),
they are considered to be too similar.
Moreover, the similarity between an ospring and each of its parents has also to be checked
to foster diversity in the new generation. Under such a scenario, the ospring replaces the
similar parent directly if its cost is smaller than that of the parent. In this way, the ospring
and its similar parent shall not appear in the new generation simultaneously. As a result, the
prematurity can be mitigated.
The algorithm outline of GASA is listed in Figure 2.
•The function stopCriterion() sets the conditions to terminate the evolution process. If
no improvement has been observed for a predened number of consecutive generations
(such as 200 in our experiments), or if a xed number of generations (1500 by default)
have been generated, the program terminates.
•The function innerLoopCriterion() determines a xed number of generations (such as 5
in our experiments) as a local equilibrium.
•The function similarity1() checks whether the two chosen parents are similar to each
other. It happens when the current checking iteration is within a predened number (e.g.
the population size divided by 10).
•The function similarity2() checks whether the ospring is too similar to the parent that
has greater tness. Here tness is the reciprocal of the corresponding cost for a placement
solution:
Fitness=1=Cost(6)
where Cost is determined by Equation (9) formally explained in Section 4.1.
•The Boolean function accept() outputs logic TRUE if a mutated state is acceptable. It
follows the Metropolis’ procedure [12]. Assume C=Cost()
−Cost() whereis one
member in the population,is its corresponding mutated result and Cost is determined
by the formula formally explained in Section 4.1
=ifU(0;1)
## 6e
## (−C=T)
## (7)
whereU(0;1) is a uniform random generator andTis the temperature (i.e. the control
factor during the placement evolution process).
•The function update() is used to periodically adjust the mutation rate and temperature.
The update of mutation rate follows:
## MR
n
## =MR
init
## 
n
## (8)
where MR
init
is the initial mutation rate, MR
n
is the mutation rate of thenth stage,
is the attenuation factor of mutation rate. The update of temperature follows the
Copyright?2005 John Wiley & Sons, Ltd.Int. J. Circ. Theor. Appl.2005;33:487–501

## HYBRID EVOLUTIONARY ANALOGUE MODULE PLACEMENT ALGORITHM493
Algorithm GASA
// Input: (N: predefined population size.)
// Output: (the optimal placement solution)
// Symbol: (α, β: variables for a member. T: temperature.)
## Begin
1 input the module geometry and the net-list;
2 initialize the first population randomly and sample several random placement configurations to setup T;
3 evaluate the fitness, i.e. the reciprocal of the corresponding cost; // Eqs. (6) and (9).
4 while not (stopCriterion())
5 while(innerLoopCriterion())
6 foreach (N * crossover-rate)
7 while(similarity1(two chosen parents))
8 choose the first parent using the rank selection [7];
9 choose the second parent randomly;
10 endwhile
11 do crossover to generate one offspring;
12 do inversion on the generated offspring based on the inversion-rate;
13 if (similarity2(offspring and each parent))
14 replace the similar parent with the offspring;
15 endif
16 endfor
17 choose  the  best  N  members  among  the  former  members  &  newly  generated  offspring,  and  set  them  as  the
new generation;
18 foreach (N/2)
19 do mutation on the clone (β) of one member (α) based on the mutation-rate;
20 if (accept(Cost(α), Cost(β), T))
## 21
α = β
## ; // Eq. (7)
22 endif
23 endfor
24 endwhile
25 update(mutation-rate and T); // Eq. (8)
26 endwhile
27 output the best member;
## End
Figure 2. Outline of GASA.
Cauchy cooling schedule [12]. The crossover-rate and the inversion-rate are xed. The
parameters are determined using the fractional factorial experiments [11] and meta-GA
[7]. In our experiment, their values are: MR
init
=1,=0:963, crossover-rate=0:240,
inversion-rate=0:315.
Copyright?2005 John Wiley & Sons, Ltd.Int. J. Circ. Theor. Appl.2005;33:487–501

## 494L. ZHANGET AL.
## 4. COST FUNCTION AND SLIDE-BASED FLAT PLACEMENT
4.1. Cost function
The cost function is a weighted function of three components,C
area
## ,C
nets
## ,C
size
, as given in
## Equation (9),
## C=
area
## C
area
## +
nets
## C
nets
## +
size
## C
size
## (9)
where
## ∗
is the weight factor for the corresponding costC
## ∗
. The weight factors tend to
balance the importance of all the possible considerations according to dierent design
requirements.
The rst component in Equation (9),C
area
, is the area cost that is made up of the whole
area, NWELL and PWELL region areas, and analogue and digital region areas
## C
area
## =
allarea
## C
allarea
## +
## Narea
## C
## Narea
## +
## Parea
## C
## Parea
## +
## Aarea
## C
## Aarea
## +
## Darea
## C
## Darea
## (10)
The area cost is used to decrease the entire area. Moreover, it could make NWELL and
PWELL regions relatively concentrated to ease the fabrication. In addition, analogue and
digital regions are isolated from each other as required in mixed-signal circuits.
The second component in Equation (9),C
nets
, is the net-length cost, in which priority co-
ecient can be specied for each net. In analogue circuits, the signicance of dierent nets
varies. Some sensitive nets, such as the dierential input signal nets, should be made as
short as possible to minimize the parasitic capacitance and the crosstalk eect. Therefore,
more sensitive nets require higher priority coecients. Two possible mathematical operations
(Equations (11) and (12)) can be applied on the net priority
## C
net
## =
## ∑
i
p
i
## ∗NL
i
## (11)
## C
net
## =
## ∑
i
## NL
p
i
i
## (12)
whereC
net
is the cost of nets,p
i
is the priority coecient of theith net, andNL
i
is the
length of theith net. Equation (11) shows a linear assignment while Equation (12) gives
an exponential operation. The latter one can impose greater impact on more sensitive nets.
Five approaches, including half-perimeter, centre-of-mass, complete graph, minimum spanning
tree and minimum Steiner tree, are employed for the net-length estimation [13]. Designers
can choose any of the appropriate approaches taking into account the trade-o between the
accuracy and the computation eciency. If the minimum Steiner tree approach is applied, the
channel congestion and the parasitic eect of nets can be regarded at a price of additional
computation time.
The third component in Equation (9),C
size
, is the size cost, which is used to control the
shape of the nal layout. Designers can dene either the ideal width-length ratio (i.e. aspect
ratio) or the exact width value. Larger variations of the real layout shape from the ideal
denition result in larger penalties reected as a high cost in Equation (9). The main graphic
input window of the cost function is depicted in Figure 3.
Copyright?2005 John Wiley & Sons, Ltd.Int. J. Circ. Theor. Appl.2005;33:487–501

## HYBRID EVOLUTIONARY ANALOGUE MODULE PLACEMENT ALGORITHM495
Figure 3. The graphic input window of the cost function.
4.2. Slide-based at placement
The eciency of a placement algorithm is strongly aected by the applied representation.
As a trade-o between the topological and the at representations, here we have developed
a scheme based on a radiation decoder called moduleRadiation (see Figure 4). The absolute
co-ordinate representation is still employed in the GASA search. The moduleRadiation does
not externally disturb the genetic operations of GASA and serves as a post-processing step
for only evaluating the cost. Since overlaps among modules generate no penalty in the cost
function and can be adapted by the moduleRadiation, we can accordingly reduce the scope
of the specied placement sphere. Thus, the actual search space is shrunk and attened. In
addition to the complexity reduction, this approach can also fulll the symmetry constraints
simultaneously.
This scheme is dierent from the approach that depends on the penalty items in the cost
function to satisfy symmetry constraints. The moduleRadiation is to determine the relative
positions of the modules after they have been absolutely placed. During the sliding process,
overlaps among modules are avoided so that the relative position instead of the absolute co-
ordinates becomes the ultimate focus of the search. To satisfy the symmetry constraints, any
self-symmetric modules are placed on their symmetry axes in advance and later can only
slide along the axes. For a symmetric pair, two modules have to slide simultaneously. The
outline of the moduleRadiation is listed in Figure 4. The time complexity of this algorithm
is dominated by the two nested loops to sort the placedSet, and thus the algorithm has a
complexity ofO(n
## 2
), wherenis the number of the modules to be placed.
To illustrate the algorithm outlined in Figure 4, one example is provided in Figure 5, where
the original conguration is given on the left and the conguration after the module slide on
the right. Here we assume that (i) ModuleAis the xed self-symmetric module that is used
as the reference; (ii) ModulesBandCare a symmetric pair; (iii) ModuleDis self-symmetric
and (iv)Y-axis is the common symmetry axis. The number inside each module block indicates
the shift sequence, while the arrows show the shift directions.
Copyright?2005 John Wiley & Sons, Ltd.Int. J. Circ. Theor. Appl.2005;33:487–501

## 496L. ZHANGET AL.
AlgorithmmoduleRadiation
// Symbol: (placedSet: the set of the modules having been placed. unplacedSet: the set of the modules not
having been placed yet.)
## Begin
1 choose the reference module among all the modules;
2 determine and record the axes for symmetry constraints;
3 placedSet       {the reference module}, unplacedSet       {the rest of modules};
4 sortunplacedSet incrementally according to the distance to the reference module;
5 while (unplacedSet is non-empty)
6 choose the first member in unplacedSet as the current module;
7 if (the current module is self-symmetric)
8 slide the current module towards its symmetry axis to be self-symmetric;
9 endif
10 foreach (placedSet)
11 slide  the  current  module  in  the  minimum  shifting  distance  to  avoid  overlap  with  any  module  in
placedSet under the symmetry constraints;
12 endfor
13 add the current module into placedSet and remove it from unplacedSet;
14 update to sort placedSet incrementally according to the distance to the reference module;
15 endwhile
16 output all the modules in placedSet;
## End
Figure 4. Outline of the moduleRadiation.
4.3. Comparison of dierent representations
The topological and Jepsen–Gelatt style at representations have distinct features. Although
the topological representations may benet from the great reduction of the search space,
theoretically they cannot cover all the possible congurations. Some cases are depicted in
Copyright?2005 John Wiley & Sons, Ltd.Int. J. Circ. Theor. Appl.2005;33:487–501

## HYBRID EVOLUTIONARY ANALOGUE MODULE PLACEMENT ALGORITHM497
## X
## Y
## 0
## 2
## 1
## 3
## D
## A
## B
## E
## 1'
## C
## X
## Y
## D
## A
## B
## E
## C
## (a)(b)
Figure 5. Example of ve modules’ slide operation: (a) before module slide; and (b) after module slide.
(a)                                    (b)                                    (c)
Figure 6. Comparison among distinct placement strategies: (a) a left-bottom compact placement which
is not a slicing-structure; (b) a slicing-structure which is not a left-bottom compact placement; and (c)
a general placement which is neither a left-bottom compact placement nor a slicing-structure but can be
realized by our slide-based at scheme.
Figure 6, which clearly shows its disadvantages. Neither left-bottom compact scheme nor
slicing-structure can fulll the topology of Figure 6(c), but our slide-based at scheme can
make it. Moreover, for the topological representation, certain complex decoders are normally
required to map a coding system to a real conguration. In contrast, the operation of the
moduleRadiation given in Figure 4 is relatively simpler.
On the other hand, the least eort is normally required to construct the placement congura-
tion or evaluate the corresponding cost when using the Jepsen–Gelatt style at representation.
However, overlaps allowed among dierent modules tend to signicantly increase the com-
plexity of the search space. Figure 7 depicts one example to show the dierence between
the search conguration spaces of the Jepsen–Gelatt style at scheme and our slide-based
at scheme. We study the position relationship between two modules (i.e.M
## 1
andM
## 2
## ).
To simplify the analysis, we only allow the alignment of modules on the grids depicted in
Figure 7(a). We calculate the area of the bounding-box rectangle enclosing two modules
as the cost function. For the Jepsen–Gelatt style at scheme, the overlap between the two
modules contributes penalty to the cost function. Similar to [2], we take the quadratic op-
eration on the overlapping area of two modules. The generated conguration spaces of the
Jepsen–Gelatt style at scheme and our slide-based at scheme are depicted in Figures 7(b)
and (c), respectively. The horizontal and vertical grids in Figure 7(a) are represented by
Copyright?2005 John Wiley & Sons, Ltd.Int. J. Circ. Theor. Appl.2005;33:487–501

## 498L. ZHANGET AL.
## M1
## M2
## 0
## 123 45
## 1
## 2
## 3
## 4
## 5
## 67
## 6
## 7
## 0
## 2
## 4
## 6
## 8
## 10
## 0
## 2
## 4
## 6
## 8
## 10
## 35
## 40
## 45
## 50
## 55
## 60
## 65
## 70
## 75
## X
## Y
## Z
## 0
## 2
## 4
## 6
## 8
## 10
## 0
## 2
## 4
## 6
## 8
## 10
## 30
## 40
## 50
## 60
## 70
## 80
## X
## Y
## Z
(a)                                       (b)                                       (c)
Figure 7. Comparison between two conguration spaces: (a) the scenario of two modules
and their grid system, the conguration spaces of; (b) the Jepsen–Gelatt style at scheme;
and (c) our slide-based at scheme.
X- andY-axes in Figures 7(b) and (c), while the values of the cost function are repre-
sented byZ-axis. In Figures 7(b) and (c), the lowest point (i.e. the cost value of 35 in the
Z-dimension for both the cases) is the global minimum that the optimization engine should
pinpoint. The depicted conguration spaces clearly show that our slide-based at scheme can
greatly reduce the complexity of the search space without comprising the search accuracy.
## 5. EXPERIMENTAL RESULTS
The placement algorithm described in this paper has been implemented in C++ and integrated
into an automated layout tool ALADIN [14]. Three other approaches coded in C++ on the
same platform have been included for comparison: (i) CA, one optimization using simulated
annealing with the Cauchy cooling schedule [12], which is currently mostly used in the
placement problems of digital and analogue circuits; (ii) SGA, a simpler GA that follows
the optimization ow as Chan’s algorithm [7] and employs the radiation decoder proposed in
Section 4; (iii) N-GASA that employs GASA optimization ow but no radiation decoder (i.e.
using the conventional Jepsen–Gelatt style at representation [2]). All the experiments were
executed under UNIX SunOS 5.8 in a Sun Ultra-10 workstation with 440MHz and 256MB
memory. Each algorithm was executed ten times and the mean and standard deviation have
been used for evaluation. In the following experiments, we chose
wholearea
## =2,
## Parea
## =0:2,
## 
## Narea
## =0:2,
## Aarea
## =0:2,
## Darea
## =0:2,
nets
## =10,
size
## =5.
Since widely accepted analogue benchmark circuits are still unavailable for synthesis pur-
poses in both industry and academia, our test circuits include two operational transconductance
ampliers (OTA), two operational ampliers (Opamp) and one analogue comparator. The ex-
perimental results are given in Table Iincluding the normalized percentages of mean cost and
mean execution time. As a whole, GASA outperforms CA by 16.8%, SGA by 13.2% and
N-GASA by 37.2% in layout quality, while running faster than CA by 19.7%, than SGA by
18.6%, than N-GASA by 11.9%. The typical convergence schedule is depicted in Figure 8.
Since the costs of GASA are the best cost in each generation, the variance amplitude is
smoother than CA in the whole view. The slide-based at scheme applied in GASA or SGA
improves the searching eciency so that the search need not cover a wide scope as N-GASA
Copyright?2005 John Wiley & Sons, Ltd.Int. J. Circ. Theor. Appl.2005;33:487–501

## HYBRID EVOLUTIONARY ANALOGUE MODULE PLACEMENT ALGORITHM499
Table I. Comparison among dierent algorithms. Absolute values of the cost and CPU time are given
only for the GASA, the rest of C
norm
and T
norm
being displayed as the relative values compared to
the values in the last two columns.
## CASGAN-GASAGASA
## C
norm
## (%)T
norm
## (%)C
norm
## (%)T
norm
## (%)C
norm
## (%)T
norm
## (%)  Cost  Time (s)
## OTA1109.7    106.1    112.5    121.4    134.6    110.0   529817
## OTA2111.9    110.6    112.7    111.5    136.7    110.5   493290
## Opamp1118.5    130.0    107.6    114.4    136.8    119.9   231511   414
## Opamp2121.5    130.3    119.5    111.8    134.7    108.5   77787   336
## Comparator  122.2    121.7    113.7    133.9    143.3    111.0   17259    46
## Average116.8    119.7    113.2    118.6    137.2    111.9
## 0200400600800100012001400160018002000
## 0.5
## 1
## 1.5
## 2
## 2.5
## 3
x 10
## 5
## NG−ASA
## CA
## SGA
## GASA
## Generations (or Accepted States)
## Cost
Figure 8. Convergence schedules of dierent algorithms.
but with more accuracy. Moreover, the convergence feature of GASA is even better than that
of SGA.
Figure 9(a) shows the schematic of a source degeneration operational transconductance
amplier [15] (see OTA1 in Table I). As a comparison, a manual layout including the nal
routing, whose corresponding size is 154
m∗55m, is depicted in Figure 9(b). The place-
ment layout result, which is obtained using GASA, is depicted in Figure 9(c). Its correspond-
ing size is 40
m∗41m. The PWELL and NWELL regions are, respectively, concentrated
and separated from each other. In addition, the symmetry and the proximity constraints are
satised.
Copyright?2005 John Wiley & Sons, Ltd.Int. J. Circ. Theor. Appl.2005;33:487–501

## 500L. ZHANGET AL.
Figure 9. (a) Schematic; (b) a manual layout including the nal routing; and (c) the
placement solution from GASA of OTA1.
Figure 10. (a) Schematic; and (b) the placement solution from GASA of Opamp1.
Figure 10(a) shows the schematic of a low noise operational amplier [16] (see Opamp1
in Table I). The placement layout result, which is obtained using GASA, is depicted in
Figure 10(b). Because in ALADIN the placement phase is followed by a compaction-based
constructive detailed routing phase that automatically minimizes the channel space [14], the
placement output is an abutting structure of modules. The input dierential pair and its active
load are placed symmetrically based on the same axis. The PWELL and NWELL regions
are, respectively, concentrated and separated. The post-layout simulation results show the
conformance to the original design specications.
## 6. CONCLUSIONS
In this paper, a new scheme, which combines the features of simulated annealing and ge-
netic algorithm, has been developed to solve the analogue module placement problem. It em-
ploys a two-dimensional bit-matrix chromosomal representation plus exible genetic operators.
Copyright?2005 John Wiley & Sons, Ltd.Int. J. Circ. Theor. Appl.2005;33:487–501

## HYBRID EVOLUTIONARY ANALOGUE MODULE PLACEMENT ALGORITHM501
A slide-based at scheme is proposed to combine the features of the conventional Jepsen–
Gelatt style at and the topological representations. It has a time complexity ofO(n
## 2
) and
works as a post-processing step in the optimization to evaluate the cost of each conguration.
It can dramatically improve the search quality and the eciency by shrinking and attening
the conguration space. Moreover, it eases the implementation of the symmetry constraints
that are critical for analogue integrated circuits. The experimental results show that this algo-
rithm contributes to high design eciency with the satisfactory result comparable to manual
placement. The proposed approach is particularly suitable for a hierarchical design ow to
eciently and eectively handle large analogue or mixed-signal integrated circuit designs.
## ACKNOWLEDGEMENTS
The authors would like to thank Prof. Georges Gielen at the Katholieke Universiteit Leuven in Belgium
for his kind provision of experimental circuits and Prof. Rob A. Rutenbar at the Carnegie Mellon
University in U.S.A. for his help during this research.
## REFERENCES
- Gielen G, Rutenbar RA. Computer-aided design of analog and mixed-signal integrated circuits.Proceedings of
the IEEE2000;88:1825–1852.
- Cohn JM, Garrod DJ, Rutenbar RA, Carley LR.Analog Device-level Layout Automation. Kluwer Academic
## Publishers: Boston, 1994.
- Lampaert K, Gielen G, Sansen W.Analog Layout Generation for Performance and Manufacturability. Kluwer
## Academic Publishers: Boston, 1999.
- Pang Y, Balasa F, Lampaert K, Cheng C. Block placement with symmetry constraints based on the O-tree
non-slicing representation.Proceedings of the IEEE=ACM Design Automation Conference2000; 464–467.
- Balasa F, Maruvada S, Krishnamoorthy K. On the exploration of the solution space in analog placement with
symmetry constraints.IEEE Transactions on Computer-Aided Design2004;23(2):177–191.
- Handa K, Kuga S. Polycell placement for analog LSI chip designs by genetic algorithms and Tabu search.
Proceedings of the IEEE Conference on Evolutionary Computation1995;2:716–721.
- Mazumder P, Rudnick EM.Genetic Algorithms(for VLSI Design;Layout & Test Automation). Prentice-Hall
PTR: New York, 1999.
- Esbensen H, Mazumder P. SAGA: a unication of the genetic algorithm with simulated annealing and its
application to macro-cell placement.Proceedings of the 7th International Conference on VLSI Design1994;
## 211–214.
- Koatsuku S, Kang M, Dai WM. Genetic simulated annealing and application to non-slicing oorplan design.
Proceedings of the 5th ACM=SIGDA Physical Design Workshop1996; 134–141.
- Wong DF, Liu CL. A new algorithm for oorplan design.Proceedings of the 23rd ACM=IEEE Design
## Automation Conference1986; 101–107.
- Zhang L, Raut R, Jiang Y. A placement algorithm for implementation of analog LSI=VLSI systems.Proceedings
of the IEEE International Symposium on Circuits and Systems2004;V:77–80.
- Ingber L. Simulated annealing: practice versus theory.Mathematical and Computer Modeling1993;18:29–57.
- Sait SM, Youssef H.VLSI Physical Design Automation(Theory and Practice). McGraw-Hill: Columbus,
## 1995.
- Zhang L, Kleine U. A novel analog layout synthesis tool.Proceedings of the IEEE International Symposium
on Circuits and Systems2004;V:101–104.
- Lopez-Martinez A, Antonio-Chavez R. A full CMOS 150 MHz OTA-C 7th order linear phase lter.Proceedings
of the IEEE 2nd Dallas CAD Workshop on Low Power=Low Voltage Mixed-Signal Circuits and Systems
## 2001; 11–14.
- Salzwedel K, Kleine U, Roewer F. Analoge integrierte interfaceschaltungen fur sensoren.Proceedings of the
10th Symposium‘Maritime Elektronik’ 2001; 31–34.
## Copyright
?2005 John Wiley & Sons, Ltd.Int. J. Circ. Theor. Appl.2005;33:487–501