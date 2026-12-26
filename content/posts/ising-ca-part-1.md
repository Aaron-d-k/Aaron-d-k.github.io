---
title: 'The Ising Model and CA, Part I: Thermodynamics in CA'
date: 2025-09-23T00:07:56+05:30
draft: false
tags: ['All', 'Cellular Automata', 'Technical']
---

> <span style="color: gray;">Can thermodynamics be applied to a cellular automaton? Can we use it to create a cellular automaton that reproduces the Ising model phase transition?</span>


**This is a multipart series. Read the others here:**

**[Part I: Thermodynamics in CA](/posts/ising-ca-part-1/)**

**[Part II: The Ising CA](/posts/ising-ca-part-2/)**


### Introduction
The [Ising model](https://en.wikipedia.org/wiki/Square_lattice_Ising_model) is a famous model of phase transition in a ferromagnetic material. It can be simulated using many methods, famously MCMC methods, leading to pretty looking simulations like this one:

![A simulation of the Ising model using the Metropolis Algorithm, Starting below T_c and finishing above it](/generated-content/ising.gif)

This basically uses a randomized method that ensures that the generated grid is sampled from the probability distribution we would get if we coupled such a system to a heat bath. The Ising model doesn’t really have any inherent dynamics. The only fixed thing is the energy of each state and the Boltzmann distribution. The main problem with directly trying to port such a simulation to a cellular automaton is that we do not have any way to do a probabilistic action as CA's are completely deterministic. Also, this system does not really conserve energy, and if I really wanted to do physics using CA, I want it to at least try and imitate real life physics.

### Thermodynamics? In my cellular automata?

Well, thermodynamics usually makes no sense in a CA context. What is energy? Temperature? The stereotypical example of a CA, Conway’s Game of Life, has pretty much no conserved quantities. It also doesn’t have time reversibility. So it is a pretty bad model of physics and so thermodynamics makes no sense here.

In order to actually have a sensible notion of thermodynamics, we will have to design a CA with these properties:

- Time reversibility
- Presence of some conserved quantity
- Chaotic behavior

Lucky for us there already exists a CA with these properties… behold! the [HPP lattice gas](https://en.wikipedia.org/wiki/HPP_model)! 
<meta name="LifeViewer" content="viewer textarea 30 hide limit /rules/ .rule">
<script src="/js/lv-plugin.js"></script>


<div class="viewer">
    <textarea style="width: 100%; max-width: 100%;" rows="5">
#C [[ ZOOM 30 THEME 19 ICONS GPS 5 ]]
x = 14, y = 10, rule = HPP
7PX6P$P8.HA2.P$PA4.2D.AH.AP$P.A.D2.2DB3.P$P2.F6.F2.P$PH.ABDA3.H.DP$P
2.H3.B5.P$P5.D5.DP$P12.P$PR8PR3P!
</textarea>
    <br>
    <canvas width="560" height="400"><canvas>
</div>

If you have heard of HPP before, you might be thinking that this makes no sense. HPP is a model of a fluid, and since all particles have the exact same average kinetic energy, you might think that every configuration would have the exact same temperature. 

In order to tackle these problems, we will have to properly define and reinterpret things. In the following sections, we will think of each particle of the HPP gas as an ‘energy packet’. Hence, conservation of energy just becomes equivalent to the conservation of particle number. We shall consider one particle to be one unit of energy.

The HPP lattice gas happens to be its own time reversal under a simple state transformation, which proves its reversibility. And visually, it seems chaotic at high enough densities.

### Calculating Thermodynamic Variables

#### Entropy

Now, consider a box with some volume and with some number of energy packets. In this context, now how do we define temperature? To do this, let us introduce another important concept in Statistical mechanics: Entropy.

Entropy, using the most basic definition is this:
$$ S=\sum_{i}{-p_i\ln{(p_i)}} $$

where \(p_i\) represents the probability of a certain state \(i\).

Now, I will be taking a huge leap of faith and assuming the following: HPP behaves completely randomly after a small amount of time, i.e. every possible state with the same energy is equally probable.
There are a few reasons why this isn’t completely unjustified (like reversibility) but as of now, I have no idea how to prove it in a fully satisfactory way and I am not sure if it is even true. But making this assumption will help us simplify our calculations.

Taking the above statement as a postulate, we get the following expression for entropy of a  \(V=4NM\) (as each square holds at most 4 particles) board with \(\rho V\) particles (I will be ignoring edge effects and assuming \(V\gg1\))

$$ N_{possible states}={V\choose{\rho V}}=\frac{V!}{(\rho V)!(V-\rho V)!} $$
$$ p_i=\frac{1}{N_{possible states}}=\frac{(\rho V)!(V-\rho V)!}{V!} $$
$$ S=\sum_{i}{-p_i\ln{(p_i)}}=\ln{\frac{V!}{(\rho V)!(V-\rho V)!}}\approx V(-\rho\ln(\rho)-(1−\rho)\ln(1−\rho)) $$

#### The Second Law Of Thermodynamics

Now, we may ask, does this entropy have the same behaviour as in our world? Does total entropy of a system always increase with time? 

As a thought experiment, consider connecting two boxes with different densities. Let us take the total entropy to be the sum of the entropies of the two boxes. With time, we should expect the density of both boxes to go to the same equilibrium value.

<div class="viewer">
    <textarea style="width: 100%; max-width: 100%;" rows="5">
#C [[ ZOOM 20 THEME 19 ICONS GPS 10 ]]
x = 31, y = 10, rule = HPP
14P3.3P2X2PXP2XPXP$P10.D.P3.PEHLG.IJFIFADP$P.D9.BP3.TEK.IFODLB2CLQ$P
7.FH3.3PXpDBFJ2I.ALHCHGQ$P11.H3.KECH2JN2M.HGI.Q$PA2.D5.D2.3PRV2C.L.BC
EIDHMP$P12.P3.TDBKJNOACDO.LP$PD6.JH3.P3.TICLIGED.JH2BQ$P7.D.A2.P3.PMD
BHEMOAF2AFP$14P3.PR2P3RP5RP!
</textarea>
    <br>
    <canvas width="560" height="400"><canvas>
</div>

A straightforward calculation will tell us that the completely uniform state happens to be the maximal entropy state. Hence the second law of thermodynamics seems to hold here! This should not actually be surprising if we understand what entropy is measuring and why it always increases in a system. 


Consider there are \(k\) boxes, each with entropy  \(S_i\). Assume that we do not know anything else about our system, hence the total set of possibilities \(X\) has cardinality
$$ n(X)=e^{S_{X}}=e^{\sum{S_i}} $$

Imagine that after some fixed, but large number of steps, it almost surely results in some state \(Y \) with some entropy \(S_Y \). Since we assumed that all that the elements of \(X \) result in some element of \(Y \), hence the evolution of \(X \) for \(T \) steps is a subset of \(Y \). Because the dynamics of HPP are bijective, this means that
$$ evolve^T(X) \subseteq Y \implies n(evolve^T(X))\leq n(Y) \implies n(X) \leq n(Y) \implies \sum {S_i}=S_X \leq S_Y $$

Hence, we have shown that entropy cannot decrease in all the cases. This derivation can be adapted to bound the exact maximum probability of a certain entropy decreasing transition.


Interestingly, due to the reversibility of HPP, it is actually very easy to construct specific magic states that actually violate the second law, for example  (The magic happens around \(t=180\)):

<div class="viewer">
    <textarea style="width: 100%; max-width: 100%;" rows="5">
#C [[ ZOOM 20 THEME 19 ICONS GPS 50 ]]
x = 31, y = 10, rule = HPP
PXP3X3PX4P3.P2X2PXP3X2PXP$PILDACG.2HIODQ3.P2H.BNDBA2.CNQ$PA.BKBCBJBEN
BP3.PKBCEHDF.F.GCP$POLHMECFL.EDF5PGJI.2BMFNH2BQ$TGIGNDHBLFLDB4D.FLDOD
FBH.B.LQ$PA2BAGMEDAJGB4PTLH.BMGDIEKJGQ$TABLAKA.AFHDJQ3.PONFAF2.AOB.HQ
$TIA.A.GCENHNCP3.TBIHI2A.HAM2BQ$P.J.BANJH3AJQ3.P.HAOG2.EKENFQ$2PRPR4P
RP2RP3.2PR2PR8P!
</textarea>
    <br>
    <canvas width="560" height="400"><canvas>
</div>

But this does not contradict our derivation, because our results should hold only if we know nothing about the system other than its macroscopic properties. An analogous result holds for the real world, there do exist such weird states in classical mechanics but due to chaos theory it is pretty much impossible to build such a second law violator in real life.

#### Temperature

Now, we can move on to define temperature. The most fundamental definition of temperature is the amount of energy needed to change the entropy of the system by one unit. To me, this is a very beautiful definition as it immediately makes it clear why energy must always flow from a hot body to a cold one: due to the second law! Let us consider a volume V container with density \(\rho\) as before. Imagine one packet of energy is inserted, i.e. \(\Delta{Q}=1\). Then,

$$ \Delta{S} = \ln{V\choose{\rho V+1}}-\ln{V\choose{\rho V}}=\ln{\frac{V−\rho V}{\rho V+1}}\approx\ln\frac{1-\rho}{\rho} $$

So the temperature,

$$ T=\frac{\Delta{Q}}{\Delta{S}} = \frac{1}{\ln\frac{1-\rho}{\rho}} $$

Which is interesting as it only depends on the density. On reflection, this should make sense: Temperature is an intensive variable, so it shouldn’t depend on the size, only on the density of the chaos.

One funny thing you might notice is that temperature here isn’t actually strictly positive: when the density exceeds 50%, entropy decreases with gain in energy. This concept of [negative temperature](https://en.wikipedia.org/wiki/Negative_temperature) is actually well known, but is very rare in real life. And these states behave as if they are hotter than infinite temperature. For this reason, in some places, I will prefer to use thermodynamic beta instead, which is much nicer to work with and is just the reciprocal of temperature in natural units.

## How is the HPP gas relevant to the Ising model?

In order to set up a CA we need a heat bath. So why not use this as a heat bath? Unlike the Ising model, we have an extremely simple formula to calculate the temperature, so we can try and couple it with the Ising CA and use it to calculate temperature. The key insight is that the laws of thermodynamics must hold regardless of the exact details of the coupling, as long as we respect reversibility and energy conservation.

This is extremely vague for now, I will expand upon more details of how exactly we are going to simulate the Ising model and how the coupling works in my next posts. For now, you can play around with final rule and try to figure out how it works.

<div class="viewer">
    <textarea style="width: 100%; max-width: 100%;" rows="5">
#C [[ ZOOM 2.5 THEME 19 ICONS GPS 50 ]]
x = 126, y = 122, rule = ising_temp
28.pHpIpH5.pH13.pHpI6.pHpIpHpIpHpI2.pHpI.pI14.pHpIpHpI6.pHpI$23.pH5.pH
pIpH9.pH8.pIpH9.pHpIpHpIpHpIpHpIpH3.pH10.pIpHpI10.pH.pH$10.pH10.pI7.pI
pHpI4.pHpI12.pHpI2.pH5.pHpIpHpIpHpIpHpIpH4.pI3.pI5.pIpH2.pIpH4.pI.pI.
pI.pIpH$7.pH13.pH26.pIpHpIpH2.pIpH4.pIpHpIpHpIpHpIpHpIpHpIpHpIpHpIpHpI
pH5.pH2.pIpH10.pI$4.pHpIpH7.pH11.pHpI3.pIpH4.pIpH9.pHpIpHpI.pIpH7.pHpI
pHpIpH.pHpIpHpIpHpIpHpIpHpIpH8.pIpH2.pI$4.pIpH3.pH20.pIpHpI14.pHpI.pI
pHpI.pI.pIpH9.pHpIpHpIpHpIpHpIpH.pHpI5.pIpHpIpH.pHpIpH3.pHpIpH$4.pHpI
pHpI9.pIpHpIpH.pH10.pIpH.pH.pHpI2.pHpIpHpIpHpIpH.pHpIpHpIpH.pHpIpHpI
6.pHpIpHpIpHpIpHpIpHpI3.pI3.pIpHpIpHpI.pIpH.pH2.pIpHpIpH$5.pHpIpH6.pI
pHpIpHpIpHpIpHpI4.pH4.pIpHpI5.pI.pIpHpIpH4.pI7.pI7.pIpHpIpHpIpHpIpH.pH
pIpHpIpHpI2.pHpIpHpIpHpIpHpI5.pIpH.pH$12.pHpI.pIpHpI3.pIpH10.pIpH5.pH
pIpHpIpHpIpH18.pIpHpIpH.pHpIpH2.pI2.pH4.pIpHpIpHpIpHpI3.pIpHpIpHpIpHpI
pH$12.pIpH.pHpIpHpI2.pHpIpHpIpH2.pIpH3.pHpIpH4.pIpHpIpHpI2.pHpIpH14.pI
pHpIpH2.pIpHpIpH2.pIpH.pHpIpHpIpH.pHpIpHpIpHpIpH2.pIpHpIpH.pH$5.pI2.pH
pIpH.pHpIpH.pHpI4.pHpI2.pHpI4.pHpIpHpIpH.pH8.pIpHpI6.pHpI7.pIpHpIpHpI
pHpIpHpI2.pHpIpHpIpHpIpHpIpHpIpHpIpHpIpHpI4.pHpI$7.pHpIpHpI2.pHpIpHpI
4.pHpIpH2.pIpHpIpH.pH2.pIpHpIpHpI3.pI5.pIpH13.pH.pHpIpHpIpH.pHpIpHpI.
pIpHpIpHpIpHpIpHpIpHpIpHpIpHpIpH3.pHpIpHpI$5.pIpH2.pIpH.pHpIpHpI4.pHpI
pHpI2.pHpIpHpI2.pHpIpHpIpHpIpHpIpH12.pI4.pH2.pIpHpI3.pIpHpI.pI2.pH.pH
pIpHpIpHpI.pIpHpIpHpIpHpI.pI.pIpHpIpH.pH$6.pIpH.pHpIpHpIpHpIpHpI.pI.pI
pHpIpHpIpHpIpHpIpH5.pHpIpHpI9.pIpHpI3.pI5.pIpHpIpH.pHpI.pIpHpIpH3.pHpI
pHpIpHpIpHpIpHpIpHpIpHpI2.pHpIpHpIpHpIpHpI$8.pHpIpHpIpHpIpHpIpHpIpHpI
pHpIpHpIpH.pHpIpHpIpHpI3.pIpHpIpH3.pHpIpHpI2.pHpI2.pH4.pIpH.pH4.pI.pI
pHpIpH3.pHpIpH.pHpIpHpIpHpIpHpIpHpIpH2.pIpHpIpHpIpHpIpH$3.pH4.pIpHpIpH
.pHpIpHpIpHpIpHpIpHpIpHpIpHpIpH2.pI4.pHpIpHpI5.pIpH4.pI.pI.pIpH.pHpI
6.pH.pHpIpH4.pIpHpIpHpIpHpIpHpIpHpIpHpI.pI3.pIpHpIpHpIpH$3.pI2.pH.pH.
pHpIpHpIpHpIpHpIpH.pHpIpHpIpHpI10.pH5.pHpIpH6.pI2.pH3.pH.pH3.pH4.pIpH
pI2.pHpIpHpIpHpIpHpIpHpIpH.pHpI4.pHpI.pIpHpI.pIpH$2.pIpH2.pI3.pI.pI.pI
pHpIpHpIpHpIpHpIpHpI2.pHpIpH6.pI4.pHpIpHpIpHpI3.pIpHpIpHpI9.pI2.pH.pH
pI.pI.pIpHpIpHpIpHpIpHpIpHpIpHpI.pIpHpIpH.pH.pHpIpHpI.pI$.pIpHpIpH.pH
pI.pIpHpIpHpI.pIpHpIpHpIpH4.pI2.pHpI.pIpH5.pH5.pHpIpH3.pHpIpHpIpH10.pI
pHpIpHpI.pIpHpIpHpIpHpIpHpIpHpIpHpIpHpI12.pHpIpH$.pH.pHpI.pIpH2.pIpHpI
pHpIpHpIpHpI.pIpHpI.pI.pIpHpIpHpIpHpIpHpI.pI6.pHpIpHpI2.pHpIpHpIpHpIpH
7.pHpIpHpIpHpI2.pHpIpHpIpH.pHpIpHpIpHpI$3.pI5.pIpHpIpHpIpHpIpHpIpHpIpH
pIpHpIpHpIpHpIpHpIpHpIpHpIpH6.pI.pI9.pIpHpI4.pH4.pIpHpIpH.pHpIpHpI2.pH
pI.pI.pIpH11.pH$.pH.pH3.pHpIpHpIpHpIpH4.pIpHpIpHpIpHpIpHpIpHpIpH2.pIpH
7.pHpIpHpI.pI.pI.pI2.pHpI4.pHpIpH.pH2.pIpH2.pIpHpIpHpIpHpIpH3.pHpIpHpI
10.pHpI$.pIpHpI.pIpHpIpHpIpHpIpHpIpH2.pIpHpIpHpIpHpIpH2.pIpHpI6.pH6.pI
pHpI3.pIpH3.pHpI5.pI.pI2.pHpIpHpIpHpIpHpIpH.pHpIpH.pHpI.pIpHpIpHpI6.pH
pI$.pHpIpHpI.pIpH.pHpIpH.pHpI3.pIpHpIpHpIpHpI2.pHpI14.pHpIpHpI5.pI.pI
7.pI2.pHpIpHpIpHpIpHpIpHpI.pI.pI2.pH.pHpIpHpIpH3.pH$.pIpHpIpH.pHpIpHpI
pH2.pI3.pIpHpI.pIpHpIpHpI7.pI3.pI3.pI.pIpH.pHpI2.pH5.pHpI.pI5.pIpHpIpH
pI.pI2.pH3.pHpI3.pI2.pHpI2.pH7.pH$.pHpI3.pIpHpIpHpI2.pH2.pIpHpIpHpIpH
pIpHpIpHpI3.pI3.pIpHpI4.pH.pH.pHpIpHpI11.pIpH7.pHpIpHpIpH2.pIpH.pHpIpH
pIpH.pHpI.pI.pIpHpI5.pIpH$.pIpHpI2.pHpI2.pH3.pH2.pIpHpI.pIpHpIpHpIpH
2.pIpH4.pIpHpIpHpI.pIpHpIpHpI.pIpH3.pH6.pIpHpI9.pIpHpIpH.pHpI.pIpH.pH
pI.pIpHpIpH2.pIpH2.pI$.pHpIpHpIpHpIpH4.pIpHpIpHpIpHpIpHpIpHpIpHpI.pI
2.pHpI.pI.pIpHpIpHpI.pIpHpIpHpIpHpI5.pI.pI11.pI3.pIpHpIpHpIpHpIpHpIpH
pI.pIpHpIpHpIpHpI.pIpH$.pI2.pH.pHpIpHpIpH.pHpIpHpIpH2.pIpHpIpHpIpHpIpH
2.pIpHpIpHpIpHpIpH.pH3.pHpI.pI.pI4.pH2.pI12.pH.pHpI.pI.pIpHpIpHpIpHpI
pHpIpHpIpHpIpHpIpHpIpHpI$5.pHpIpHpIpHpI.pIpH.pHpIpH.pHpIpHpIpH5.pHpI
2.pHpIpHpI3.pIpHpIpH11.pHpIpHpIpHpIpHpI5.pI.pIpHpI3.pIpHpIpHpIpHpI.pI
pHpIpHpIpHpIpHpIpH$2.pHpI2.pHpIpHpIpHpI3.pI4.pHpIpH3.pH3.pH.pHpI.pIpH
4.pIpHpIpH12.pIpHpIpHpIpHpI5.pIpHpIpHpI2.pH2.pIpH2.pIpHpIpHpIpHpIpHpI
.pI4.pH$2.pI.pI2.pHpIpH5.pH7.pHpIpHpI3.pIpHpIpH3.pH4.pIpH3.pHpI10.pHpI
pHpIpH6.pIpHpIpH.pH3.pHpIpHpIpHpIpHpIpHpIpHpIpHpIpH2.pIpHpI$3.pIpHpI.
pIpHpI3.pIpHpIpHpIpH4.pIpHpIpHpIpHpI2.pH4.pIpHpI3.pI2.pHpIpH7.pHpI3.pI
3.pI4.pHpIpHpI.pI.pI.pI.pIpHpIpHpIpHpIpHpIpH6.pIpH$3.pHpIpH.pHpIpH2.pI
pHpIpHpIpHpIpHpI2.pH.pHpI2.pH7.pHpIpHpIpH4.pIpHpIpHpI13.pIpH2.pI.pIpH
.pHpIpHpI.pIpH.pHpIpH2.pIpHpI7.pIpHpI$4.pHpI.pIpHpIpHpIpHpIpHpIpHpIpH
.pH4.pIpHpI.pI3.pI3.pIpHpIpHpI5.pI.pI6.pH7.pHpI.pIpHpIpHpI.pIpHpIpHpI
pHpIpHpIpH3.pHpIpH7.pHpIpHpI$8.pI3.pIpHpIpHpIpH16.pI2.pH2.pIpH3.pH.pH
pIpHpI2.pHpIpHpI.pIpHpI3.pIpHpIpH2.pI8.pHpIpHpI6.pH7.pHpIpHpI$.pI.pI
4.pHpIpHpIpHpIpH.pHpIpH9.pH4.pIpH.pHpI4.pH.pHpI.pIpHpIpHpIpH3.pH2.pI
11.pI3.pIpHpIpHpIpH2.pI.pIpH5.pH5.pHpI$6.pI.pI.pIpHpIpHpIpHpIpHpIpHpI
6.pHpI.pI4.pHpIpH3.pHpIpHpIpH5.pH.pH6.pIpH9.pH4.pIpHpIpHpI2.pH.pHpI
11.pIpH$6.pH3.pHpIpH.pHpIpHpIpH8.pI7.pIpH.pH2.pIpHpIpHpI7.pI3.pIpHpIpH
pI9.pI5.pI.pI6.pH2.pIpH.pHpIpHpI2.pH$2.pI5.pI2.pHpIpHpIpHpIpHpIpH4.pI
pH3.pHpI2.pH.pH2.pI2.pHpIpHpIpHpI8.pHpI.pIpH6.pI2.pHpIpHpI4.pH6.pIpHpI
4.pHpIpH2.pIpHpI$8.pHpIpHpIpHpIpHpIpH6.pIpHpIpH.pHpI3.pIpHpI7.pIpH3.pH
6.pI2.pHpIpH5.pHpIpHpIpHpIpHpI4.pHpIpH4.pIpH4.pIpHpI.pIpHpIpH$.pH5.pH
pIpH.pHpIpHpI.pI2.pHpI.pIpHpIpH2.pIpHpI3.pIpHpI4.pHpI.pIpH.pHpIpHpIpH
pIpHpIpH10.pIpHpIpHpIpHpIpHpI3.pIpH5.pH3.pH5.pHpIpH$.pI6.pHpI.pIpHpIpH
4.pIpHpIpHpIpH3.pHpIpHpI3.pIpH2.pIpHpIpHpI3.pIpHpIpHpIpHpIpHpI8.pHpIpH
pIpH10.pIpHpIpH2.pIpHpIpHpIpHpIpHpI2.pHpI.pIpH$7.pHpI.pIpHpIpHpIpH.pH
pIpHpIpHpIpHpI3.pIpH.pH.pH2.pIpHpIpHpIpHpI2.pHpIpH.pH2.pIpHpIpH6.pIpH
pIpHpIpH2.pIpH3.pHpIpH3.pH2.pIpHpIpHpI2.pHpIpH$.pI2.pH2.pI2.pHpIpHpIpH
pI2.pHpIpHpIpHpI4.pHpI6.pHpIpHpIpH3.pHpIpHpI.pI3.pIpH6.pIpHpIpHpIpHpI
2.pHpI.pIpHpIpHpI.pI3.pIpHpIpH.pHpIpH$4.pI3.pIpHpIpHpIpHpIpHpIpHpIpHpI
7.pIpH3.pH4.pIpHpI5.pIpHpI.pI8.pHpIpHpIpHpIpHpIpH2.pIpH2.pIpHpIpHpIpH
.pH2.pIpHpI.pIpH$2.pHpIpH2.pIpHpI3.pIpHpIpHpI.pI7.pIpH3.pH2.pIpH.pHpI
pH2.pIpHpIpHpIpH.pH.pH.pHpI2.pHpIpHpIpHpIpHpIpH2.pIpHpIpHpIpHpIpHpIpH
pIpHpIpHpIpHpIpHpIpHpI7.pI$4.pI.pIpHpIpHpI3.pIpH.pH3.pH3.pHpIpH.pHpI
8.pHpI3.pIpHpI3.pIpHpIpHpIpH2.pIpHpI.pIpHpI5.pI3.pIpHpIpHpIpHpIpHpIpH
pI.pIpHpIpHpI6.pH2.pI$4.pH3.pHpIpHpI.pIpHpIpH2.pIpH6.pI.pI.pI4.pH2.pI
pH.pHpIpH3.pHpIpH3.pHpIpH2.pIpHpIpHpIpHpI2.pH5.pHpIpH2.pI2.pHpIpHpIpH
pIpH$4.pIpH2.pIpHpI2.pHpIpHpI9.pI9.pI3.pI3.pIpH.pHpIpHpIpHpIpHpIpHpIpH
pIpHpIpH.pHpIpH.pHpI3.pIpHpIpH.pH.pHpI2.pHpIpHpIpH5.pH$.pKpJpKpJpKpJpK
pJpKpJpKpJpKpJpKpJpKpJpKpJpKpJpKpJpKpJpKpJpKpJpKpJpKpJpKpJpKpJpKpJpKpJ
pKpJpKpJpKpJpKpJpKpJpKpJpKpJpKpJpKpJpKpJpKpJpKpJpKpJpKpJpKpJpKpJpKpJpK
pJpKpJpKpJpKpJpKpJpKpJpKpJpKpJpKpJpKpJpKpJpKpJ$PDH2IA.MHNAK2JH.O2.CJA
ELIMK.KJOAOGB2ACMDOCGJE3.LIAKD.DBIHDAHLDGM.DH.F.GDOAKD2COFLBLCBH2AJFI
FIMBA.D.BP$PF.FDNFJB.INFMKAJCIB.NDHEG2KDAHIBHDHNLFH3BCAJAJIAKIG2A.C2.
N.LN.DJGFBHL2E.ALJ.BDBDCIBLFCJHB.FIDJHLBABP$PK.ADAHDFG.2JNLOFH2AM.EIB
MDJIAHFMLDHEIBJLBHLHLIH2EBHMAFNOCB2A2DA.LFMHAJD2JAGJFIMNGFMEIBDFEBJDM
.FLB.ANP$P.C.AHCKABIFILILC.GKN.DEMHI.B.AJABFBFLHNB.AJFLDH.H.F.DFNHCLN
O.D.HJN.GCDL.D2K.GH.JHMD.DMBEHLANI.BGCDJDP$PGDC.GODAINDH.ADLAFOBNDOCG
.CABA.JB2HLF.KANMFCB.ANHCLMOBK2CEH.J.EAJML.J.ELFLIDKLH.A2B3DK2.DMBAJO
IEH.EP$PI2CFEHBCLHAI.B.HDILMI.GNJHCDJEJB2KN2CA3HDFO2.ADCHKCIECBGHDJHJ
BMKHJAKL.LHFDICGFCAOLADB2IDBLEC2B2.JMGP$PDE.H.DCKMKDJDGICMCKA.2CH.CID
HEKDFE.DAFOMBDGHIM.D.MOBADAJIEJ2AJD.OBLDJCI.NCLFKCLH2ABK2BNENMIHIKNJ.
DIJP$PKNIHFK.DALCN2CBN.LKMDIM2NBD.2EACEA.2BC.IDB2AL2.LAMOLCD.ILFIAEAK
OC.F.HJAJ.NEDEA2.E.ABJF.C.HEF.KHOGBHIP$PFIGOCKMLB.LEFIHENABNEC.L2.OH.
NHD2LDK.BABAHBDM2HIJ.2L.A2L2.MIE.NONK2BO.N2LBL.HAL.GKCEC2.AMCDKGBDAGF
BMP$PG.DEKNA.KDI.DHEMDJC2I.MA.IHALALEBFDLK.HLCDAG.E.IKO.LNHA2IADFHF2B
D.NDHCIBMFCEDG.HKJCHCAJ.ADFKALAGEHG.P$PL.AHAC.AEJIBNFI.HJEHOJ2B2AJKBO
JLAB.HBJEJI.EM.2CKBIAKLBKDHKGNBEA2HDBD2AJDHFB2.CLK.FK.BLCAIEAEILDAJ2E
.P$PH2GFA2LA.EHLB.JA.MIMLEBCBNANJ.C.AJIBGACD2M.CBJDLAFNHJHJ.L2.IOK.B.
LGLOM.IF.JH2FIBLD.IKG.H.KCJ2OHDBKMAP$PIHNH2.E2.LN2MALADLADCBHB2CA2DAG
LN2GEALHC3.AGLGE.A.EHLIAFOEMG.DK.HGH2LJFNDBHDHKMBAJDILKHFC2.B.HMFBGJP
$PDEF.BECLJBHNGB.HF2.JB.FBFI2.AKHLBCEDLJ.D.CBIDJCDK.NOHDFE.HB2ABM2JKE
LBC.DAHGABFNFJMABIEIADFBHDIK.CBO.P$PBLGELBCFHCF.D2.KBABDCF2DBJBAGA2.A
J.IDJBFH.IBECB.O.BJFAHFA.B.DN.DA.HI.FDI.H2JBA.IFCLAJN.BM.EH.ILKB2GIP$
PEMBDBD3.AHC2LB.BFGNIHABEJBHEJONMHJFEA.IJHL.O.DGIH.CJEKEHJ2BFDAH2LIAD
BILK2.H.BCFNHBNIJDBA2LBIBGMHLKLP$P.AODFCJLBH.DE.LF.2AHBHKIAMDF.BJBFOJ
.MH2.2AD2ADMAED2F.GHLBCELBJ2HEJBOAK2IJHIL.ACK2CFLJFN2DHK2MCDI.2MEP$PM
KDGCOBJG.HMAN.BJMGLBE.I2F.2I.BEFANLCO.C.BFHJCGBFIGBLILBHMBLB.AGE.A2.M
2CJONCHJLFJ2B.EHAE2.F2BLDBM2FHP$PAF.AFKLHEKAI.FLJMAJBME2DGAE2D.BDALIF
AEJCNEGEGD2KH.BAIF.DCHIAEABFN2.LOJBCNLKDELJ.IDIKNFALDIDGEAL.B.K.P$PGN
KAIKION2.NFHLBF2.H2J.BHBIDKM.L.AFJCMIH.CHMIABH.MDJ.H.BA.EIBMLIEIDBDCN
F.HJFI2ANM2NO.2D.HA.LDEHFEGD.P$P.HBNMGNGDKA.FE2H.LE2BOCJI.2FKAOMGBGBJ
ODCOMF.AB.EHIBJL.ICN.HN3DKDHEKFMI2AOCLC.LBGO.KECNI2.GLK.ALDJAMP$PHO.D
K2.MBINADJH2BEL.DBLD2BD.EA.2EGDGH2JGO.JKDG.KFJL2I.OLEDIAGHJACLH2B3DJ.
DOAO.M.MIDIDINDIKAIDC2NDMFP$PD.HAKA2.CDEA.2DN2.OE.DFLN.AIBCHLCIJ.O.OG
ILJA.HEB2.DE2C.JBI.2JMD2KHJKBFHCBILGNILJI2HMC.HELDJBE.NDGHFDP$PBFB2DF
EBM.AD.2HJ.DNFHFKJ.FB2DJBNEF.AL2HFHLCGFCOLNCFDAE.IL2.ML3D.DIAHBHFNIFL
B2.H2BIFAG2HADIMJCHCMBHJP$PNDB2.JADNGMEILNA2DCFBI.HE.EBFD2BMCH2.KCJNB
NBJBHBK.IH.EHK.BEDJEFJ2.FOIGJCH.MFEOHKICEC.HNKA.OLNKHALCM.P$PNG.EACL
2NHCFN2LF.FBDFD2.2LK2.F.BEK2CFJCB.GB.F2.BIBOD2.I2NI.GOJ.NLFHCFC.I.HMK
EIDFCEHALJCEDNDI.EFGICECP$PCJDM.O.DJDBMN2.OJHOAH2.F2.C.I.BMCDKMHCKHNI
C2JBHADFNCADLI.J2EHCKBHA3.CDHJI.2H.A.IC2GAGHL.JFEHJEL.DJAP$PA.ACGBHJD
FGC.OF2.GCDAE2BHCFJKBJFHLM2BK2JGAIH2FHCGHALHGHALHMLDHEHG3LIFBKGIBC.DH
IEMIBIOAHIKFMJL.2HMHDP$PCLJALA2.BAEGI3KENHEOJNDJMKLIFNFGHDKAH2.H2FIHJ
AFCEHK2DHK.HD2COAIKMIMEDAHFMI2ABD.N.IFAICF.ELBFAIKL.2FP$P2.HCAFMBFAB
2.BMNCMBLHJB.G.N.CHFLF.F.BDKE2LJDAMKNJBC.DB.D.DBCJLHL2D.CKM.BI.LM2HLF
JHA2C.KIGCHAOBHMK.C.P$P2FMCJEL.GHJNBH2F2BLJAE.A.C.HA.AE3A.MJMICBEDFL
2HFB2.LANEFEHLCHMLG.JADAHOCBFDNHIC2DFH.HM.A.J.IGFEHNF.P$PBCGDFOH.FA.D
EBCNDH3EB2.FMBLHBLKH2AJ2AJ.HF.CGAJLE2ADHEGEJFLEBEH.JL.OLNIC.E2HAJC.BJ
C.D.FD.GABC2MCMIABP$PBHN.CFAJ.HLOEKEBLMFICIECHIJI2HJ2HDJ.F.IDND2BEH2N
DAM.EFHBLCFJC.HE.BHB.HLILJDG.EAKDKGNJCLFGEAHEKDK.KACP$PNAF.BLA.AKBFH.
JFNLHLF.EFKCOIHCJAFLNECAOBKHFIJLAFH.BNAFLADJ2.2COAH.KALDJALCEDKLIGAFN
OAHGI.G3IEB.HLHMP$P2FANDJ2HABMJGLACEA.DBMNAEN2.LBA3BCBMHLFMLK2.JKFHIG
IEJDLCJFBH.FJDMIN2G2HIDHO2CJOJL2EMIN.AKD.A.BLE.DGP$PNDBDH.ADJB2KCHIAH
DGH2BHJ.IHNAB2.KCE.J.OBKI.L.BM.CHDBKDEDADHCFAJFBJCD.HL2CHJDAFCANECLI
2K2JKJBOIMHK2ANP$PJC3DFDLNKALCGAKHJDABA.CHM.JBDB2DFKIFDF2AKCACNHE2MAE
MCH.IBCMDF2.G.BHCM.B.C.JHEADFIBC2.EDNHFDF2GL.2AFP$PGLHIKIEOF.L.L2.OJ
3.AMCJHL.LHF2HC.ILDHGHLA2HNE.B.AHG.EBLHCB.LBHJN.B2IALABGEAIDCEIEHF.JK
ID2LHC.HFLM2LP$P.GAJKALBFIHDL.LJM.D2EIEBNDCLDGACFBIDMJK.ID.FMJL.I2L.H
CA.2BOE2J.2ALOAJ.DFDLHKBK2F.AC.CEHCIKAEL.FINEFAP$P.AM2KAJB.GKEBKEI.NI
B.B2.NE.GJF.IB2H.DF.EHIHI.HDG.MHBHJBJ2L.ABHMHAB.2KAFB2.HCHJHJB.E2HL2H
.HL2A.2AHKAHP$PGBA3JDAHE2DA.DJFNHNJID.J2CFE.NGAKFLKI.LIED.EBHIOKAEFC.
HCI.HLANB.ADKEINANAHC.JHE2DEBH2A2.LACF2ECHKEHP$PBAIAHLMA.2E.2CE2DA.KJ
D2BFHI.BDHNEAHEFIHFOF2HNBHB.CJGH2JK2IAG.BHBGEI.NB.DIANJDLO2FEHCA2CDLJ
MABAFABGKDP$PH2A2BFHAM3ACGDHDOJH2DI2BC.CAIND.HOG2KLJDFKHJ2.CA.BJ.G2CJ
NJE2.FLNE3BKNKBA.CAIODEDACA.IELBLHMBHBDBJFP$PCAOIBHNOKEKN.NFGDHKBGHKA
2CEJL.A2DCFH.HA3BHBAHCLJNACFKCAL.GFD.NHIJM2IM2F.DH.AGFALKHK2CDFKANHEB
.IFBJLP$P.I.GNM.BDM.JBALID2.LAN.KEKB2DIA.ANFADHBLMF.BLK2.JHFMAEOBDIAC
A2.EG2.F.M.BM.J.CAD2AGEJC2D2.D2ECHDJMBALP$PAIB.FKBJ.HI.AHJLA.NHE.GHJE
ALM.KJLB.ICDL.L2J2.B2DBJC2NMBD2HEBHBKNCBH.MJKAGBLD2.NBKGFEDKBGF.IKBIL
FM.A.P$PF.LD.A.ALFICD2JLFEDABHLE2HCK.DNJLHD.2A.BG3BEMDIAML2AL2HIAL.LB
F.DLHA2FAHJILIEB.ICLALE.CL.BHMACELEBNKX5PX2P2X6P$POI2D2AIEHLBLBHBC.ID
.E.ECE2BG.KLJMODGNLFMB2.AB.A.EHBEIACBEMBFCMJEMALK.HGDJENJ.AIE.O.F2CAH
MFMKB2IELEHD3.K2NAJD2.2AD2.P$POBDCECLILO.MBDGDE.LEICKHF2ANCFHBH.A.NA.
BLIFNCEOJF2JNI2FHJBGABIEA.MILH.DCBNE.2M.D.K2NL2.OM.H2KDBKBDJER4P.R2P
2R6P$PCBHLD.BE.LNL3DKMLEGNAMLHCAJO.N2.DBMAMACOB.A.HBEF2LA.EDAMCHCG2.B
FNA2H2.J.FHM2HAMN.NBFDJ.2HD.HN2HIANBP3.TMQ$.101P3.PBP$105.PHP$105.TBQ
PXPXPX4PX2PX3P$105.PLKJEDEJCDJ2AE4.NP$105.THQPRPRPB4PR2PR3P$105.PJP4.
P.P$105.PJP4.PGP$105.PGP4.THQ$105.P.P4.PB3P2X$105.P.P4.PDKJEAE6.pI$
105.T.Q4.PJ3P2R$105.P.P4.PBP$105.THQ4.PJP$105.P.P4.PBP$105.3P4.PGP$
112.PJP$112.PHP$112.PBP$112.PJP$112.T.Q$112.3P!
</textarea>
    <br>
    <canvas width="560" height="400"><canvas>
</div>