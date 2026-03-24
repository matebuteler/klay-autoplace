IET Circuits, Devices & Systems
Research Article
Placement and routing method for analogue
layout generation using modified cuckoo
optimisation algorithm
ISSN 1751-858X
Received on 20th March 2017
Revised 19th December 2017
Accepted on 27th January 2018
E-First on 26th June 2018
```
doi: 10.1049/iet-cds.2017.0111
```
www.ietdl.org
Seyed Mahmoud Anisheh1, Hossein Shamsi1
1Faculty of Electrical Engineering, K. N. Toosi University of Technology, Tehran, Iran
E-mail: shamsi@eetd.kntu.ac.ir
```
Abstract: This study presents a new placement and routing method for analogue integrated circuit layout generation based on
```
an evolutionary algorithm, which is called modified cuckoo optimisation algorithm. Layout parasitic effects are taken into account
to ensure that the performance of the circuit is not deteriorated. In order to verify the performance of the proposed method,
layouts of three different circuits including differential to single-ended amplification stage, two-stage and three-stage operational
```
amplifiers (op-amps) are automatically generated in a 0.18 μm CMOS process with a 1.8 V supply voltage. The simulation
```
results show the efficiency of the proposed algorithm in the analog layout generation.
1௑Introduction
At the present time, the progress in the VLSI technology is moving
towards the full integration of analogue and digital circuits. The
analogue part of a complex mixed signal system is often smaller
than the digital part. However, the design of the analogue circuits is
often more time-consuming and challenging than its digital
counterpart because there are no helpful computer-aided design
```
(CAD) tools for electronic design automation in analogue domain,
```
and that analogue circuits must inevitably be implemented in
emerging CMOS technologies, which are optimised only for digital
circuits. Given the economic pressure for high-quality cheap
electronics and challenging time-to-market constraints, there is an
urgent need for CAD tools that increase the analogue designers’
productivity and improve the quality of integrated
circuits.Therefore, developing reliable automatic tools in the design
of analogue circuits layout can be very useful [1–3].
Analogue circuit design can be divided into three steps [4]:
topology selection, parametric optimisation and layout generation.
First, the designer selects an appropriate circuit topology among
various possible topologies for a particular application. The second
step is device sizing, in which width and length values of MOS
transistors, resistors and capacitors, bias voltages and currents are
determined. Finally, the layout is drawn from optimised circuit.
In the layout generation step, the geometrical layout of the
circuit blocks is drawn [5]. Device placement and net routing are
performed in consideration of manufacturing design rules. After
layout generation, layout parasitic elements can be extracted and
```
modelled. This includes both device and interconnects (routing)
```
parasitics. Finally, verification of the generated layout should be
carried out. Design rules verification and layout extraction can be
performed using tools such as CALIBRE [6], Hercules [7] and
Assura [8].
There are a number of analogue layout generation tools in the
literature. The maze routing algorithm is one of the earliest
algorithms for wire routing [9, 10]. The maze router begins with
numbering every grid point which is started from the source. The
wave consisting of increasing numbers is propagated until the
wavefront reaches the target. Then, the route is obtained by back-
tracing the numbers. However, its application to large circuits
requires extremely large memory structures as well as having time
complexity. KOAN/ANAGRAM II is a placer/router tool for
analogue CMOS circuits [11]. KOAN is a simulated annealing
placer using flat non-slicing annealing model. ANAGRAM II uses
line-expansion routing technique. However, the line-expansion
algorithms become more cumbersome as the routing becomes more
complicated. This means that the memory and computation time
requirements may even surpass those of the maze router. In another
technique [12, 13], an analogue layout generator based on NSGA-
II optimisation algorithm is proposed. In this method, a designer
has to define some operators for wiring process. Furthermore,
initial wires have to be given in the routing step. A two-stage
framework at the placement stage is suggested in [14] which
considers layout routability. However, it needs post-optimisations
to improve the routing quality. In deterministic approach [15],
designers’ perspective is included to reflect the schematic
topologies in the placement. It enumerates all placements of each
sub-circuit and B*-tree representation is used to maintain the entire
hierarchy. However, wiring symmetry is neglected in this work. In
[16, 17], variations of the classic maze algorithm are suggested for
the routing step. In these methods, if the optimisation techniques
are used, they are applied only after deterministic algorithms. In
[18], multiple floorplan templates are utilised to minimise the
placement area. The main drawback of this method is that layout
parasitics are not considered explicitly. A parasitic-aware
optimisation is introduced in [19]. The accuracy of the method is
close to the accuracy of the commercial tools. In [20], a parasitic-
aware optimisation flow has been suggested which employs
manually or semi-automatically estimated parasitic bounds to
constrain the corresponding geometric expressions in the layout
retargeting. However, this method is time-consuming and can be
inaccurate in generating parasitic bounds [21]. Some commercial
tools are also provided for layout generation [22–24].
In this paper, an automated technique is proposed for placement
and routing in layout generation. Layout parasitics are considered
to avoid performance degradation. Modified cuckoo optimisation
```
algorithm (MCOA) is used for analogue circuit layout generation.
```
This paper is organised as follows: The MCOA is explained in
Section 2. The proposed method is provided in Section 3.
Simulation results are given in Section 4. Section 5 summarises our
conclusions.
2௑Modified cuckoo optimisation algorithm
The optimisation can be implemented by an evolutionary technique
that is inspired by the evolution concept in nature to find the best
solution of a problem. Various evolutionary algorithms have so far
been proposed in the literatures. One of them is the genetic
```
algorithm (GA) [25] where a number of solutions are considered as
```
candidates. These are called individuals which are used to evolve
optimisation process towards better solutions. Each candidate
```
solution has a set of properties (its chromosomes or genotype),
```
IET Circuits Devices Syst., 2018, Vol. 12 Iss. 5, pp. 532-541
© The Institution of Engineering and Technology 2018
532
which can be mutated and changed. Usually, solutions are shown in
binary as strings of 0 and 1 s, but other types of encodings are also
possible. The evolution often begins from a population of
randomly generated individuals. Then, the process is repeated with
the population in each iteration which is called a generation. The
fitness of every individual in the population is evaluated in each
generation. The fittest individuals are randomly selected from the
current population and then each individual's genome is modified
```
(recombined and possibly randomly mutated) to form a new
```
generation. These are used in the next iteration of the algorithm.
Commonly, the algorithm ends when either maximum number of
generations is produced or a desired population fitness level is
reached. Another evolutionary algorithm is particle swarm
```
optimisation (PSO) which is stemmed from the behavior of a flock
```
of birds or school of fishes or the social behavior of a group of
people [26]. Each individual flies in search space with a velocity
which is dynamically adjusted by its own and companions’ fly
experiences. This is different from other evolutionary operators
that employ manipulation of individuals.
```
Cuckoo optimisation algorithm (COA) is a new evolutionary
```
method, which comes from lifestyle of cuckoo birds [27]. It starts
with an initial population of cuckoos which lay some eggs in host
birds’ nests. Those are similar to the host bird's eggs have the
chance to grow up and become adult cuckoos. Other eggs are
detected by the host birds and are assassinated. The grown chicks
show the suitability of the nests in that area. The more the survived
chicks in an area, the more profit is assigned to the area. So the
position in which more eggs survive will be the goal that COA will
target to optimise.
The values of problem variables in COA are called ‘habitat’.
```
For example, the ith habitat is represented as xi = (xi, 1, xi, 2, …, xi, d)
```
in the d-dimensional space. Then, some randomly produced
number of eggs is assumed for each of these initial cuckoo
populations. Real cuckoos lay eggs at a maximum distance from
```
their habitat, which is called ‘egg laying radius (ELR)’. The ELR is
```
```
defined as follows: (see (1)) where α is an integer to handle the
```
maximum value of ELR, varh is the upper limit and varl is the
lower limit of the problem interval.
After some iterations, all the cuckoo population moves to one of
the best habitat with maximum similarity of eggs to the host birds
and also with the maximum food resources. This habitat will
produce the maximum profit ever.
This employed optimisation algorithm can be summarised as
```
follows:
```
1. Initialise cuckoo habitats with random points on the profit
function
2. Dedicate some eggs to each cuckoo
3. Define ELR for each cuckoo
4. Laying some eggs by cuckoos in their ELR
5. Host bird kill some detected eggs
6. Let eggs hatch and chicks grow
7. Evaluate the habitat of each newly grown cuckoo
8. Limit the maximum number of cuckoos
9. Cluster cuckoos and find best group
10. Migration of the cuckoos towards best group
11. Stop when stop condition is satisfied, unless go to step ii
The comparison of COA with standard versions of PSO and GA
showed the superiority of COA in fast convergence and global
optima achievement [27]. In another research [28], MCOA has
been introduced. The main aim of MCOA is to gradually reduce
```
the ELR parameter defined in (1). This method has been applied to
```
engineering optimisation problems such as pressure vessel design
problem and welded beam design problem. Simulation results
indicate the superiority of MCOA compared to conventional COA.
3௑Proposed method
The flowchart of the proposed method is shown in Fig. 1. This
architecture is illustrated in detail as follows.
3.1 Inputs
Symmetry, proximity and common centroid constraints, device
sizes and design rules are inputs of the placement stage. Design
rules, terminal-to-terminal connectivity, sensitivity and current-
```
ELR = α × number of current cuckoo′s eggstotal number of eggs × (varh − varl) (1)
```
Fig. 1௒ Flowchart of the proposed method
IET Circuits Devices Syst., 2018, Vol. 12 Iss. 5, pp. 532-541
© The Institution of Engineering and Technology 2018
533
```
17518598, 2018, 5, Downloaded from https://ietresearch.onlinelibrary.wiley.com/doi/10.1049/iet-cds.2017.0111 by CochraneArgentina, Wiley Online Library on [24/03/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
```
density constraints are applied to the routing stage. The device
sizes, terminal-to-terminal connectivity and sensitivity constraints
are extracted from the netlist.
3.2 Placement
In the placement stage, a compact floorplan is generated and a set
of constraints is satisfied. In analogue layout design, it is required
to place devices with symmetry and proximity to reduce parasitic
coupling effects and to improve circuit performance. In addition,
common centroid layout improves the matching between two
transistors. In this paper, absolute representation is used for
floorplan. The placement constraints are explained as follows.
3.2.1 Symmetry constraints: In order to reduce the effect of
parasitic mismatches and circuit sensitivity to thermal gradients or
process variations that are exists in analogue circuits, some pairs of
modules should be placed symmetrically with respect to a common
axis. Also, the symmetric modules are preferred to be placed at
closest proximity to achieve better electrical properties. The
symmetry constraints can be formulated in terms of symmetry
groups, symmetry pairs and self-symmetric modules [9]. A self-
symmetric module whose internal structure is self-symmetric
should have its centre placed at the symmetry axis. Let
```
S = {S1, S2, …, Sm} be a set of m symmetry groups whose
```
```
coordinate(s) of the symmetry axis (axes) is (are) denoted by
```
```
(x^i, y^i), 1 ≤ i ≤ n:
```
```
Si = (M1, M′1), (M2, M′2), …, (Mp, M′p), M1s, M2s, . . . , Mqs (2)
```
```
This group consists of p symmetry pairs (Mj, Mj′) with coordinates
```
```
centres (xj, yj) and (xj′, yj′) and q self-symmetric modules Mks with
```
```
coordinate centre (xsk, ysk). Equations set (3)–(5) are the conditions
```
for symmetry group with vertical symmetric axis, and equations set
```
(6)–(8) are for those with horizontal axis
```
```
xj + xj′ = 2 × x^i, ∀ j = 1, 2, …, p . (3)
```
```
yj = yj′, ∀ j = 1, 2, …, p . (4)
```
```
xsk = x^i, ∀k = 1, 2, …, q . (5)
```
```
xj = xj′, ∀ j = 1, 2, …, p . (6)
```
```
yj + yj′ = 2 × y^i, ∀ j = 1, 2, …, p (7)
```
```
ysk = y^i, ∀k = 1, 2, …, q (8)
```
3.2.2 Proximity constraints: In [9], mismatch between MOS
transistors with various electrical parameters has been reported as a
```
function of device areas, distances and orientations. According to
```
[9], the difference of an electrical parameter P between two
rectangular devices is modelled by the standard deviation as
```
σ2(ΔP) = AP
```
2
WL + SP
```
2 Dx2 (9)
```
where AP is the area proportionality constant for P, W and L are the
respective width and length of the device, and SP is the variation of
P under the device spacing Dx. From the above equation, larger
distance between the symmetry pair will result in greater
differences between their electrical properties. Therefore, it is
important to place the symmetry group together as close as
possible. Proximity constraint for two modules Mj and Mj′ can be
described as follows:
```
Mj(x, y) − M′j(x′, y′) < Dx, max (10)
```
where Dx, max is the maximum allowable distance between the
modules.
3.2.3 Common centroid constraints: For two groups of
modules, A and B, a common centroid constraint can be described
as [15]
∑
i ∈ A
xi + ωi2 = ∑
j ∈ B
```
xj + ωj2 (11)
```
∑
i ∈ A
yi + hi2 = ∑
j ∈ B
```
yj + hj2 (12)
```
```
where (x, y) and (ω, h) represent the lower left coordinates and the
```
width and height of the modules, respectively.
3.2.4 Placement procedure: In the proposed method, the area of
floorplan is minimised by simultaneous consideration of symmetry,
proximity and common centroid constraints. In addition, design
rules should be satisfied by the proposed placement method. The
MCOA is utilised for minimisation. In the MCOA, the following
parameters should be adjusted:
1. Number of initial population
2. Minimum number of eggs for each cuckoo
3. Maximum number of eggs for each cuckoo
4. Maximum iterations of the Cuckoo algorithm
5. Number of clusters that we want to make
6. Lambda variable in MCOA
7. Maximum number of cuckoos that can live at the same time
8. Control parameter of egg laying
9. Population variance that cuts the optimisation.
During the past two decades, methods such as penalty function
have been proposed to solve constrained optimisation. The idea in
penalty function is to transform the constrained optimisation
problem into an unconstraint one by adding a certain value to the
objective function value based on the constraint violations
presenting in a solution [29–31]. This method has been widely used
due to its convenience and effectiveness. Hence, the penalty
```
function is adopted in this paper. For placement step, the following
```
penalty method is used to transform the constrained placement
problem into an unconstraint optimisation problem [29]
```
costplacement = f (x, y) + w1 × (sum_viol) + w2 × num_viol (13)
```
```
where f (x, y) is the area of the floorplan, w1 and w2 are penalty
```
factors, sum_viol denotes the sum of all the amounts by which the
constraints are violated, and num_viol denotes the number of
constraints violations.
3.3 Routing
The main objective of the routing is to electrically connect
terminals of the layout modules which consist of transistors,
capacitors, differential pairs etc. Before describing the proposed
routing, the parasitics of the layout due to the routing step and the
related constrains are considered.
3.3.1 Parasitics extraction: Interconnect parasitics involve wire
resistance, wire substrate capacitance and wire coupling
```
capacitance. Parasitic resistance and capacitance (RC) for a tile on
```
a layer can be mathematically represented with its length and width
as [20, 21, 32]
```
R = ρsh × (length/width) (14)
```
```
Csub = Ca × (length × width) + Csw × (2 × length) (15)
```
```
Ccoup = Cc × (length/distance) (16)
```
where ρsh is the sheet resistance per unit length, Ca is the substrate
capacitance per unit area, Csw is the substrate capacitance per unit
534 IET Circuits Devices Syst., 2018, Vol. 12 Iss. 5, pp. 532-541
© The Institution of Engineering and Technology 2018
```
17518598, 2018, 5, Downloaded from https://ietresearch.onlinelibrary.wiley.com/doi/10.1049/iet-cds.2017.0111 by CochraneArgentina, Wiley Online Library on [24/03/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
```
length, Cc is the coupling capacitance per unit length, and distance
is the space between two tiles. In this paper, an RC π model is used
to represent net RC [21].
3.3.2 Sensitivity computation: Performance sensitivity is utilised
to quantify the dependence of circuit performance with respect to
parasitics. The sensitivity of performance Wi with respect to
parasitic pj can be defined as [20, 21, 32]
```
Si j = ∂Wi/∂pj (17)
```
Sensitivity calculation by this method is strongly dependent on the
implementation of the used simulator itself and has high
computation complexity. In order to obtain accurate performance
sensitivity around a parasitic value, the central-difference
sensitivity computation method has been employed [21]. Then, the
sensitivity-based performance constraints can be expressed as
```
∑Sres, j × Rj + ∑Scap, j × Cj ≤ ΔWmax (18)
```
where Rj and Cj are parasitic RC, respectively. Sres, j and Scap, j
represent performance sensitivities for RC, respectively. ΔWmax
denotes the maximum allowed performance deviation due to
parasitics. It should be noted that the routing constraints are
handled by the way similar to placement step.
3.3.3 Routing procedure: In this method, each wire is made of a
number of segments. A segment can be in up, down, left and right
directions either in layer 1 or in layer 2. Therefore, every segment
can be in eight possible positions. Each wire is divided into L
segments described as follows:
```
wirei = (segmenti1, segmenti2, …, segmentiL) (19)
```
Fig. 2a shows the above wire segmentation. Sample wires are
illustrated in Figs. 2b and c. In Fig. 2b, positions of segments are
up, right and up sequentially in layer 1. In Fig. 2c, positions of
segments 1, 2, 3 and 4 are up in layer 1, left in layer 2, left in layer
2 and up in layer 1.
Segment width can be determined by current–density
constraints. Segment length is defined by a designer and depends
on the minimum required length of a wire. Positions of the
segments are adjusted automatically in order to minimise the length
of the wire between terminals. The cost function that is minimising
the length of the wire is defined as follows:
```
costrouting = w1 f 1(n) + w2 f 2(n) + w3 f 3(n) (20)
```
```
f 1(n) = ∑Lstart, n (21)
```
```
f 2(n) = (xgoal − xn)2 + (ygoal − yn)2 + (zgoal − zn)2 (22)
```
In the above equation, wi is the weight coefficient of every
```
objective, n is the last point on the path, f 1(n) represents the length
```
```
of the path from the starting point-to-point n, and f 2(n) represents
```
the heuristic estimated cost from point n to the goal point. In this
```
paper, euclidean distance (straight line distance) is employed for
```
```
f 2(n). This is illustrated in Fig. 3. It is worth to mention that
```
```
w1 f 1(n) + w2 f 2(n) can be considered as the weighted form of A*
```
```
algorithm [33–35]. f 3(n) is defined as the number of segment
```
transitions between two layers or number of vias. It is used to avoid
```
unnecessary transition between layers. The cost function in (20) is
```
minimised using another MCOA separated from the MCOA used
in placement step. Example of progress of the routing between
terminals T1, T2 during 30 iterations is demonstrated in Fig. 4. As
can be seen from the figure, the process converges to the best result
after 30 iterations to find the best route.
3.4 Termination conditions
The algorithm can be stopped when desired performance of the
circuits is obtained. Otherwise, the algorithm can be terminated
when a maximum number of iterations or a maximum number of
iterations without improvements is reached. The main steps of
proposed method are presented in Fig. 5 as a pseudo-code.
Fig. 2௒ Wires representation:
```
(a) Representation of a wire with all possible segment positions, (b) Wire with three segments in layer 1, (c) Wire with two segments in layers 1 (cyan) and two segments in layer 2
```
```
(yellow)
```
IET Circuits Devices Syst., 2018, Vol. 12 Iss. 5, pp. 532-541
© The Institution of Engineering and Technology 2018
535
```
17518598, 2018, 5, Downloaded from https://ietresearch.onlinelibrary.wiley.com/doi/10.1049/iet-cds.2017.0111 by CochraneArgentina, Wiley Online Library on [24/03/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
```
4௑Performance evaluation
The design automation of the analogue circuits layout is performed
in a 0.18 μm, 1.8 V CMOS technology. For this purpose, a
MATLAB toolbox is written. The proposed method has been
```
implemented in MATLAB R2016b and is here tested on Intel(R)
```
core™ i5-4460 CPU @ 3.2 GHz with 16 GB RAM. In this
research, the following MCOA parameters are used for both
placement and routing steps:
1. Number of initial population = 10
2. Minimum number of eggs for each cuckoo = 5
3. Maximum number of eggs for each cuckoo = 10
4. Maximum iterations of the cuckoo algorithm = 100
5. Number of clusters that we want to make = 3
6. Lambda variable in MCOA = 2
7. Maximum number of cuckoos that can live at the same time =
80
8. Control parameter of egg laying reduced from 200 to 5
9. Population variance that cuts the optimisation = 1e−13.
The above parameters are chosen such that there is a compromise
between speed and accuracy of the algorithm.
4.1 Differential to single-ended amplification stage
Fig. 6 shows the schematic of the differential to single-ended
```
amplification stage. The sizes of transistors (width and length) and
```
bias voltages are reported in Table 1. The DC-gain of the circuit is
25 dB and the power dissipation is 0.5 mW. The length of the wire
segments is chosen 0.36 μm in routing stage, which is defined by
the designer. The layout of Fig. 7a was automatically generated by
the proposed method for the differential to single-ended
amplification stage of Fig. 6. Layout area of the circuit is
10 × 12 μm. Area utilisation of the layout is 84%. The result
```
indicates that the devices (M1, M2) and (M3, M4) form a symmetry
```
group and also placed at close proximity to each other. The number
of wires produced in the routing step equals 9. Cyan wire in Fig. 7a
represents metal 1.
In order to verify the result, the layout generated by the
proposed method has also been drawn by a layout drawing
Fig. 3௒ Illustration of the cost function minimising the length of the wire
Fig. 4௒ Example of the progress of routing between terminals T1, T2 during 30 iterations
```
(a) Generated wire after one iteration, (b) Generated wire after five iterations, (c) Generated wire after 15 iterations, (d) Generated wire after 30 iterations
```
536 IET Circuits Devices Syst., 2018, Vol. 12 Iss. 5, pp. 532-541
© The Institution of Engineering and Technology 2018
```
17518598, 2018, 5, Downloaded from https://ietresearch.onlinelibrary.wiley.com/doi/10.1049/iet-cds.2017.0111 by CochraneArgentina, Wiley Online Library on [24/03/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
```
software shown in Fig. 7b. Then, it has been validated in terms of
DRC, and also layout-versus schematic. Minimisation of the
```
proposed cost functions, which are described in (13) and (20), are
```
shown in Fig. 8 for some generated wires.
4.2 Two-stage op-amp
```
Operational amplifiers (op-amps) are used in many mixed-mode
```
systems [36–39]. The schematic of the two-stage op-amp is shown
```
in Fig. 9a. The size of transistors (width and length), passive
```
components, bias voltages and the circuit specifications of the two-
stage op-amp are given in Tables 2 and 3, respectively. Fig. 9b
shows the layout generated by the proposed method. Table 4 shows
layers colour guideline used in Fig. 9b. Layout area of the two-
```
stage op-amp is 17 × 29 μm. (M1, M2), (M3, M4) and M5 are placed
```
symmetrically by considering proximity constraints. Common
```
centroid constraint is satisfied by (M1, M2). For wire A, a transition
```
happened between two layers. The total number of wires generated
by the proposed router is 14. Performance sensitivity is conducted
to quantify the dependence of circuit performance with respect to
parasitics. For simplicity, only the performance of DC-gain has
been considered with maximum allowable deviation of 5%. By
conducting sensitivity analysis, it can be concluded that the
resistances of wire B and wire C have the most significant effects
on the DC-gain and these resistances should be less than 20 Ω. The
results show that the resistances of these wires in the generated
layout are about 4 Ω which satisfies the sensitivity constraints. The
magnitude of the open loop frequency response of the op-amp after
performing post-layout simulation is shown in Fig. 9c. The results
show that the DC-gain of the proposed op-amp is 53.4 dB. Table 3
also reports the comparison of post-layout simulation results of the
proposed method and an existing method [12]. The proposed
method and the existing method are applied on the same circuits
with the same technology and the results are compared here. Two
main advantages of the proposed method compared with the
Fig. 5௒ Pseudo-code for the proposed method
Fig. 6௒ Differential to single-ended amplification stage
IET Circuits Devices Syst., 2018, Vol. 12 Iss. 5, pp. 532-541
© The Institution of Engineering and Technology 2018
537
```
17518598, 2018, 5, Downloaded from https://ietresearch.onlinelibrary.wiley.com/doi/10.1049/iet-cds.2017.0111 by CochraneArgentina, Wiley Online Library on [24/03/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
```
```
existing method are as follows: (i) segment positions are found
```
automatically in routing stage. However, in [12], it is necessary to
```
define initial wires and some operators for wiring process. (ii) The
```
parasitic effects are taken into account during the layout generation
using sensitivity analysis. The results show that the proposed
method is almost better than the existing method. The total
executing time for the proposed algorithm is 545 s. The increased
Table 1 Size of transistors for the differential amplifier
Parameter Value
```
(W/L)1, 2 4 × 2 μm/0.18 μm
```
```
(W/L)3, 4 8 × 3 μm/0.18 μm
```
```
(W/L)5, 6 4 × 2 μm/0.18 μm
```
Vb1 0.5 V
Vb2 0.7 V
Vcm, in 1 V
Fig. 7௒ Differential to single-ended amplification stage layout generated by
```
(a) Proposed method, (b) Layout drawing software
```
Fig. 8௒ Cost functions of the proposed method after 100 iterations for
```
(a) Placement stage, (b) Wire 1 and wire 2, (c) Wire 3 and wire 4 in Fig. 7a
```
538 IET Circuits Devices Syst., 2018, Vol. 12 Iss. 5, pp. 532-541
© The Institution of Engineering and Technology 2018
```
17518598, 2018, 5, Downloaded from https://ietresearch.onlinelibrary.wiley.com/doi/10.1049/iet-cds.2017.0111 by CochraneArgentina, Wiley Online Library on [24/03/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
```
execution time is due to automatic wires generation process in the
routing step.
Fig. 9௒ Two-stage op-amp layout generation:
```
(a) CMOS two-stage op-amp, (b) Two-stage op-amp layout generated by the proposed method, (c) Magnitude of the open loop frequency response
```
Table 2 Size of transistors, passive components, and bias voltages for the two-stage op-amp
Parameter Value
```
(W/L)1, 2 4 × 7.5 μm/0.18 μm
```
```
(W/L)3, 4, 5, 8 4 × 7.5 μm/0.18 μm
```
```
(W/L)6 16 × 6.5 μm/0.36 μm
```
```
(W/L)7 4 × 7.5 μm/0.36 μm
```
CC 2.5 pF
RC 220 Ω
CL 1 pF
Vcm, in 1.2 V
IBIAS 1 mA
Table 3 Specifications of the two-stage op-amp
No. Specifications Schematic-level simulation Post-layout performance
This work [12]
1 DC gain, dB 53.8 53.4 53.1
2 unity gain bandwidth, MHz 250 248 245
3 slew rate, V, μs 400 400 388
4 phase margin, ° 68 68 68
5 power dissipation, mW 4.8 4.9 4.9
6 total runtime, s — 545 486
7 layout area, mm2 — 0.00049 0.00052
8 area utilisation, % — 93 87
Table 4 Layers color guideline
No. Colour Symbolic
1 cyan metal 1
2 yellow metal 2
3 blue poly
IET Circuits Devices Syst., 2018, Vol. 12 Iss. 5, pp. 532-541
© The Institution of Engineering and Technology 2018
539
```
17518598, 2018, 5, Downloaded from https://ietresearch.onlinelibrary.wiley.com/doi/10.1049/iet-cds.2017.0111 by CochraneArgentina, Wiley Online Library on [24/03/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
```
4.3 Three-stage op-amp
The schematic of the three-stage op-amp is shown in Fig. 10a [40].
```
The size of transistors (width and length) and bias voltages of the
```
three-stage op-amp are reported in Table 5. The layout is generated
automatically by the proposed method and the result is depicted in
Fig. 10b. The area of the layout is 31 × 41 μm. The total number of
wires generated by the proposed router is 26. A 0.4 V step voltage
is applied to the op-amp and the 1% settling time of 4.5 ns is
measured. In the following, the performance of the settling time
has been considered with maximum allowable deviation of 10% by
sensitivity analysis. The step response of the op-amp is shown in
Fig. 10c, which confirms 1% settling time of 4.9 ns after post-
layout simulation. Table 6 reports the comparisons of post-layout
simulation results of the proposed method with the existing method
```
[12] and a hand-drawn layout (Fig. 10d) provided by an expert
```
designer. The results indicate the better performance of the hand-
drawn layout compared to the proposed method and the existing
method. However, it should be mentioned that the proposed
method is promising for automatic layout generation.
5௑Conclusions
In this paper, a new placement and routing method for analogue
layout generation based on MCOA has been presented.
Compacting the floorplan as well as satisfying a set of constraints
has been performed in placement. In addition, a routing procedure
has been introduced that can generate wires automatically. Layout
Fig. 10௒ Three-stage op-amp layout generation:
```
(a) CMOS three-stage op-amp, (b) Three-stage op-amp layout generated by the proposed method, (c) Three-stage op-amp step response, (d) Hand-drawn layout
```
540 IET Circuits Devices Syst., 2018, Vol. 12 Iss. 5, pp. 532-541
© The Institution of Engineering and Technology 2018
```
17518598, 2018, 5, Downloaded from https://ietresearch.onlinelibrary.wiley.com/doi/10.1049/iet-cds.2017.0111 by CochraneArgentina, Wiley Online Library on [24/03/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
```
parasitics have been regarded to avoid performance deviation. The
MCOA has been utilised for optimisation in both placement and
routing steps. To evaluate the effectiveness of the proposed
method, several simulations have been carried out and the results
highlighted the efficiency of the proposed method in CMOS
analogue layout design.
6௑Acknowledgment
```
The authors thank Dr. Hamed Abbasizadeh (hamed@skku.edu)
```
from Sungkyunkwan University, Seoul, South Korea to provide
hand-drawn layout.
7௑References
[1] Wu, P.H., Lin, M.P.H., Chen, T.C., et al.: ‘A novel analog physical synthesismethodology integrating existent design expertise’, IEEE Trans. Comput.-
```
Aided Des. Integr. Circuits Syst., 2015, 34, (2), pp. 199–212[2] Khalil, N., Ahmed, R., Abulseoud, R., et al.: ‘An intelligent technique for
```
```
generating equivalent gyrator circuits using genetic algorithm’, Microelectron.J., 2015, 46, (11), pp. 1060–1068
```
[3] Mallick, S., Kar, R., Mandal, D., et al.: ‘Optimal sizing of CMOS analogcircuits using gravitational search algorithm with particle swarm
```
optimization’, Int. J. Mach. Learn. Cybern., 2017, 8, (1), pp. 309–331[4] Lourenco, N., Martins, R., Canelas, A., et al.: ‘AIDA: layout-aware analog
```
circuit-level sizing with in-loop layout generation’, Integr. VLSI J., 2016, 55,pp. 316–329
[5] Gielen, G.G.E., Rutenbar, R.A.: ‘Computer-aided design of analog andmixed-signal integrated circuits’. Proc. IEEE, 2000, pp. 1825–1852
[6] Calibre user manual, 2017, Release 3.7.0. Available at https://manual.calibre-
ebook.com/calibre.pdf[7] Hercules user reference guide, 2007, version 3, release 07. Available at
www.hercules-390.org/HerculesUserReference.pdf[8] Spectre circuit simulator user guide, 2004, version 5.0. Available at http://
```
www.cadence.com[9] Graeb, H.E.: ‘Analog layout synthesis’ (Springer, New York, NY, USA, 2011)
```
[10] Ozdal, M.M., Hentschke, R.F.: ‘Maze routing algorithms with exact matchingconstraints for analog and mixed signal designs’. IEEE/ACM Int. Conf.
```
Computer-Aided Design (ICCAD), 2012, pp. 130–136[11] Cohn, J.M., Garrod, D.J., Rutenbar, R.A., et al.: ‘KOAN/ANAGRAM II: new
```
```
tools for device-level analog placement and routing’, IEEE J. Solid-StateCircuits, 1991, 26, (3), pp. 330–342
```
[12] Martins, R., Lourenco, N., Horta, N.: ‘LAYGEN II — automatic layoutgeneration of analog integrated circuits’, IEEE Trans. Comput.-Aided Des.
```
Integr. Circuits Syst., 2013, 32, (11), pp. 1641–1654[13] Martins, R., Lourenco, N., Horta, N.: ‘Generating analog IC layouts with
```
```
LAYGEN II’ (Springer-Verlag, Berlin Heidelberg, 2013)[14] Lin, C.W., Lu, C.C., Lin, J.M., et al.: ‘Routability-driven placement algorithm
```
for analog integrated circuits’. Proc. ISPD, 2012, pp. 71–78[15] Strasser, M., Eick, M., Grab, H., et al.: ‘Deterministic analog circuit
placement using hierarchically bounded enumeration and enhanced shapefunctions’. IEEE/ACM Int. Conf. Computer-Aided Design, 2008, pp. 306–
313[16] Yilmaz, E., Dundar, G.: ‘Analog layout generator for CMOS circuits’, IEEE
```
Trans. Comput.-Aided Des. Integr. Circuits Syst., 2009, 28, (1), pp. 32–45[17] Habal, H., Graeb, H.: ‘Constraint-based layout-driven sizing of analog
```
```
circuits’, IEEE Trans. Computer-Aided Des. Integr. Circuits Syst., 2011, 30,(8), pp. 1089–1102
```
[18] Lourenço, N., Canelas, A., Póvoa, R., et al.: ‘Floorplan-aware analog ICsizing and optimization based on topological constraints’, Integr. VLSI J.,
2015, 48, pp. 183–197[19] Berkol, G., Unutulmaz, A., Afacan, E., et al.: ‘A two-step layout-in-the-loop
design automation tool’. IEEE 13th NEWCAS, 2015, pp. 1–4[20] Zhang, L., Jangkrajarng, N., Bhattacharya, S., et al.: ‘Parasitic-aware
optimization and retargeting of analog layouts: a symbolic-templateapproach’, IEEE Trans. Comput.-Aided Des. Integr. Circuits Syst., 2008, 27,
```
(5), pp. 791–829[21] Zhang, L., Liu, Z.: ‘Directly performance-constrained template-based layout
```
```
retargeting and optimization for analog integrated circuits’, Integr. VLSI J.,2011, 44, (1), pp. 1–11
```
[22] Commercial tool pulsic-animate from pulsic. Available at ‘www.pulsic.com’[23] Commercial tool sysnopsis custom compiler. Available at, https://
www.synopsys.com/content/dam/synopsys/implementation&signoff/datasheets/custom-compiler-ds.pdf
```
[24] The Berkeley analog generator (BAG) for circuit layout that uses theapproach of procedural circuit generation. Available at https://
```
www2.eecs.berkeley.edu/Pubs/TechRpts/2014/EECS-2014-195.html[25] Sivanandam, S.N., Deepa, S.N.: ‘Introduction to genetic algorithms’
```
(Springer-Verlag, Berlin, Heidelberg, 2013)[26] Eberhart, R.C., Kennedy, J.: ‘A new optimizer using particle swarm theory’.
```
Proc. ISMMHS, 1995, pp. 39–43[27] Rajabioun, R.: ‘Cuckoo optimization algorithm’, Appl. Soft Comput., 2011,
```
11, (8), pp. 5508–5518[28] Kahramanli, H.A.: ‘Modified cuckoo optimization algorithm for engineering
```
```
optimization’, Int.J. Future Comput. Commun., 2012, 1, (2), pp. 199–201[29] He, Q., Wang, L.: ‘An effective co-evolutionary particle swarm optimization
```
for constrained engineering design problems’, Eng. Appl. Artif. Intell., 2007,20, pp. 89–99
```
[30] Datta, R., Deb, K.: ‘Evolutionary constrained optimization’ (Springer, India,2015)
```
```
[31] Ray, T., Sarker, R., Li, X.: ‘Artificial life and computational intelligence’(Springer International Publishing, Switzerland, 2016)
```
```
[32] Vai, M.M.: ‘VLSI design’ (CRC Press, New York, USA, 2001)[33] Wang, H., Zhou, J., Zheng, G., et al.: ‘HAS: hierarchical A-star algorithm for
```
```
big map navigation in special areas’. 5th Int. Conf. Digital Home (ICDH),2014, pp. 222–225
```
[34] Fernandes, F., Costa, P., Lima, J., et al.: ‘Towards an orientation enhancedastar algorithm for robotic navigation’. IEEE Int. Conf. Industrial Technology
```
(ICIT), 2015, pp. 3320–3325[35] Duchon, F., Babinec, A., Kajan, M., et al.: ‘Path planning with modified a star
```
algorithm for a mobile robot’, Proc. Eng.., 2014, 96, pp. 59–69[36] Anisheh, S.M., Shamsi, H., Mirhassani, M.: ‘Positive feedback technique and
```
split-length transistors for DC-gain enhancement of two stage op-amps’, IETCircuits Dev. Syst.., 2017, 11, (6), pp. 605–612
```
```
[37] Anisheh, S.M., Shamsi, H.: ‘Two-stage class-AB OTA with enhanced DCgain and slew rate’, Int. J. Electron. Lett., 2016, 5, (4), pp. 438–448
```
[38] Mirzaie, M., Shamsi, H., Byun, G.S.: ‘Yield-aware sizing of pipeline ADCusing a multiple-objective evolutionary algorithm’, Int. J. Circuit Theory
```
Appl., 2016, 45, (6), pp. 744–763[39] Abbasizadeh, H., Hayder, A.S., Lee, K.Y.: ‘Highly accurate capacitor-free
```
```
LDO with sub-1 V − 120 dB PSRR bandgap voltage eference’, Electron. Lett.,2016, 52, (15), pp. 1323–1325
```
[40] Nguyen, R., Murmann, B.: ‘The design of fast-settling three-stage amplifiersusing the open-loop damping factor as a design parameter’, IEEE Trans.
```
Circuits Syst. I: Regul. Pap., 2010, 57, (6), pp. 1244–1254
```
Table 5 Size of transistors and bias voltages for the three-stage op-amp
Parameter Value
```
(W/L)1, 2, 9, 10 8 × 12.5 μm/0.18 μm
```
```
(W/L)3, 4, 5, 6, 7, 8 8 × 6.25 μm/0.18 μm
```
```
(W/L)11, 12 16 × 12.5 μm/0.18 μm
```
```
(W/L)13, 14 8 × 25 μm/0.18 μm
```
```
(W/L)15, 16 8 × 5 μm/0.18 μm
```
Vb1, 3, 5 1.1 V
Vb2, 4 0.6 V
Table 6 Specifications of the three-stage op-amp
No. Specifications Schematic-level simulation Post-layout performance
This work [12] Hand-drawn layout
1 1% settling time, ns 4.5 4.9 5.2 4.8
2 total runtime, s — 1266 1134 —
3 layout area, mm2 — 0.0013 0.0014 0.0011
4 area utilisation, % — 82 76 88
IET Circuits Devices Syst., 2018, Vol. 12 Iss. 5, pp. 532-541
© The Institution of Engineering and Technology 2018
541
```
17518598, 2018, 5, Downloaded from https://ietresearch.onlinelibrary.wiley.com/doi/10.1049/iet-cds.2017.0111 by CochraneArgentina, Wiley Online Library on [24/03/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
```