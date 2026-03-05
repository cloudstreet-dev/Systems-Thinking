# Chapter 2: The First Formalizations — From Natural Philosophy to General Systems Theory

The observation that things influence each other in complex, looping ways is ancient. The formalization of that observation into something mathematically tractable took until the twentieth century. In between lies a long history of incomplete attempts, productive mistakes, and the gradual accumulation of the conceptual vocabulary without which the formal theory could not have been built.

## 2.1 Before Formalization: Systems Intuitions in Ancient Thought

Ancient thinkers grappled with what we would now call systemic phenomena without the tools to analyze them formally. The Hippocratic corpus (c. 400 BCE) treats health as a balance of interacting humors — a homeostatic conception, structurally similar to a negative feedback model, even if the specific variables were wrong. Aristotle's concept of teleology — that systems move toward their natural states — is an early attempt to describe goal-directed behavior, which is precisely what feedback mechanisms produce.

The Chinese intellectual tradition developed the concept of *wuxing* (five phases) as a framework for understanding cyclical interactions among fire, water, wood, metal, and earth. The generation and control cycles encoded in wuxing diagrams are, stripped of their metaphysical content, explicit models of positive and negative feedback among interacting variables. This is not to claim that ancient Chinese natural philosophy was a systems theory in disguise; it is to note that the underlying conceptual problems — how do interacting elements produce stable or cyclical behaviors? — were recognized very early.

What was missing was mathematics. Without mathematics, these frameworks could describe qualitative patterns but could not generate predictions, and could not be tested.

## 2.2 The Scientific Revolution and Mechanical Reductionism

The scientific revolution of the sixteenth and seventeenth centuries produced extraordinary progress in understanding isolated mechanisms — planetary motion, optics, fluid dynamics, mechanics. Its characteristic method was reductionism: decompose a system into its parts, analyze the parts in isolation, and reconstruct the behavior of the whole from the behavior of the parts.

This method is extraordinarily powerful and remains the workhorse of most of science and engineering. It also has a specific domain of applicability: it works when interactions between components are weak relative to the properties of the components themselves, when the behavior of the whole is approximately the sum of the behaviors of the parts, and when feedback is either absent or negligible.

These conditions hold for a significant fraction of physical systems and a small fraction of biological, ecological, and social systems. The history of the twentieth century can partly be told as the history of recognizing where those conditions fail.

Newton's mechanics was explicitly a theory of systems — planetary systems, mechanical systems — but the interactions in those systems are governed by simple force laws with no feedback that modifies the elements themselves. Planets do not adjust their mass in response to gravitational interactions. This is what makes celestial mechanics tractable by the methods of classical analysis.

Biological and social systems adjust. This is the distinction that matters.

## 2.3 Thermodynamics and the First Hint of Something Else

The development of thermodynamics in the nineteenth century introduced a concept that would later become central to systems thinking: the relationship between a system and its environment.

Classical mechanics dealt with isolated or conservative systems. Thermodynamics forced attention to open systems — systems that exchange energy with their environment. The second law, in its canonical statement, says that the entropy of a closed system tends to increase. Living systems appear to violate this: they maintain and increase internal order. Erwin Schrödinger, in *What Is Life?* (1944), noted that organisms maintain themselves by importing negative entropy — *negentropy* — from their environment.

This is not a violation of thermodynamics; it is a consequence of the system being open. But it introduced a distinction that classical mechanics had elided: the difference between a system that merely exchanges matter, energy, and information with its environment, and a system that uses those exchanges to maintain its own organization against the tendency toward disorder.

This distinction — between isolated, closed, and open systems — is foundational to what came next.

## 2.4 Ecology and the Discovery of Population Dynamics

The quantitative study of ecology in the early twentieth century produced some of the first genuinely systemic mathematical models of natural phenomena. The Lotka-Volterra equations (1925–1926), independently derived by Alfred Lotka and Vito Volterra, describe predator-prey dynamics:

```
dN/dt = αN - βNP
dP/dt = δNP - γP
```

Where N is prey population, P is predator population, and α, β, δ, γ are parameters describing growth rates, predation efficiency, and natural mortality.

These equations encode a feedback structure: prey grow in the absence of predators, predators grow when prey is abundant, prey decline under predation pressure, predators decline when prey is scarce. The interaction produces oscillatory dynamics — the classic predator-prey cycle observed in lynx-hare data, fish-shark population data, and dozens of other systems.

What is significant about Lotka-Volterra is not the specific equations but the conceptual move they represent: the behavior of the system — oscillation — is not a property of either component in isolation but emerges from the feedback structure connecting them. Neither prey populations alone nor predator populations alone oscillate in this model. The oscillation is a property of the relationship.

This point is more important than the math. It is the insight that systems thinking keeps rediscovering in new domains: **structure produces behavior**.

The Lotka-Volterra framework was extended through the twentieth century into fuller ecological models incorporating multiple species, trophic levels, nutrient cycles, and spatial structure. Each extension made the models more realistic and the analysis harder, but the fundamental insight remained: you cannot understand the population dynamics of a species by studying that species in isolation.

## 2.5 Bertalanffy and General Systems Theory

Ludwig von Bertalanffy, an Austrian biologist, was the first person to explicitly recognize that the same structural patterns — feedback, homeostasis, equifinality, hierarchical organization — appeared across radically different domains: biology, psychology, economics, sociology, engineering. He proposed, in a series of papers beginning in the 1930s and consolidated in *General System Theory* (1968), that there was a meta-science waiting to be built: a theory of systems as such, independent of the specific material substrate.

Bertalanffy's central observation was that open systems — systems that maintain themselves through exchange with environments — share properties that closed systems do not have:

**Equifinality.** An open system can reach the same final state from different initial conditions, and by different paths. A mechanical system reaches the state determined by its initial conditions and the forces applied; an open system can compensate for different starting points by adjusting its internal dynamics. This is why organisms can develop normally from embryos damaged in various ways, and why organizations can achieve similar outputs through very different processes.

**Steady-state maintenance.** Open systems can maintain internal states far from thermodynamic equilibrium, sustained by continuous flows of energy and matter. The temperature of a mammal, the concentration of key metabolites in a cell, the organizational structure of a functioning firm — all are maintained far from what thermodynamics would predict for an isolated system.

**Hierarchical organization.** Complex open systems are organized as hierarchies of subsystems, each operating on its own timescale and with its own feedback structure, coupled to adjacent levels. This hierarchical organization is itself a phenomenon requiring explanation, not merely description.

Bertalanffy's General Systems Theory was more a program than a theory — a vision of what an integrated science of systems might look like, rather than a specific formal apparatus. Its direct technical contributions were modest. But its influence on the people who would build the actual formalism — the cyberneticists, the systems dynamicists, the complexity theorists — was substantial. It provided a shared vocabulary and, crucially, the conviction that cross-domain patterns were not mere analogies but pointed toward genuine structural isomorphisms.

## 2.6 The Problem of Formalism

The limitation of General Systems Theory as Bertalanffy conceived it was that identifying structural isomorphisms across domains does not automatically provide the mathematical tools to analyze them. The vocabulary of "feedback," "homeostasis," and "equifinality" is clarifying, but vocabulary is not a theory in the technical sense.

What was needed was a mathematical framework for specifying feedback structures precisely enough to derive their behavioral implications — to say not just "this system has feedback" but "this feedback structure, with these parameters, will produce oscillation / convergence / divergence / chaos under these conditions."

That framework arrived from an unexpected direction: the engineering of control systems and communication systems in the context of World War II.

---

*It is worth pausing to note what had been accomplished by approximately 1950. The basic conceptual vocabulary was in place: open systems, feedback, stocks and flows, hierarchical organization, emergence of system-level behavior from component interactions. The mathematical tools for analyzing simple feedback loops were being developed in the engineering community. What was missing was the synthesis — someone who could see that the engineering mathematics and the biological and social concepts were describing the same class of phenomena, and who had the standing and the intellectual breadth to say so convincingly. That person was Norbert Wiener.*
