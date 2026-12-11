# Geometric-hashes
Polytope Associative Memory Architecture
A multidimensional experimental memory system combining hypercube topology, token-based retrieval, continuous geometric transformations, amplitude propagation, learnable associations, and sparse simplicial structures.
Overview
This project explores an experimental associative-memory architecture built around a discrete hypercube address space.
The central idea is to represent stored information through multiple interacting mechanisms rather than relying on a single representation or retrieval method.
The architecture combines:
Binary hypercube addressing.
Token-based memory indexing and retrieval.
Continuous geometric representations.
Angular and circular geometric transformations.
Scalar amplitude propagation across a hypercube.
Learnable weighted associations between neighboring vertices.
A secondary reference-weight mechanism that modifies association learning.
A sparse simplicial overlay for higher-order relationships and sequence structures.
The system investigates how discrete memory addresses, continuous transformations, local connectivity, activation dynamics, and higher-order relationships can coexist within an associative-memory framework.
This is an ongoing experimental project focused on exploring alternative memory structures and associative computation.
1. Hypercube Addressing
The foundation of the architecture is an N-dimensional binary hypercube.
For a system with (n) dimensions, the address space contains:
[ V=2^n ]
Each vertex represents a binary address.
For example, with 12 dimensions:
[ V=2^{12}=4096 ]
The system uses hash-based encoding to map input values and textual features into this address space.
The bit_hash mechanism uses BLAKE2b hashing and combines word-level and character-trigram information to generate a bit-voting address.
This creates a compact discrete addressing mechanism for stored information.
The hypercube also provides a defined topology: two vertices are directly connected when their Hamming distance is one.
Hamming Geometry
The Hamming distance measures the number of differing binary coordinates between two addresses:
[ d_H(a,b)=\operatorname{popcount}(a\oplus b) ]
This gives the architecture a discrete geometric structure through which local relationships and propagation can be explored.
2. Token-Based Memory
The architecture includes a tokenizer and token-based retrieval mechanism.
Stored memories retain their associated tokens, allowing retrieval to operate independently of the geometric address distance.
This provides a lexical retrieval pathway alongside the hypercube representation.
The system can retrieve memories using token overlap and similarity, making it possible to compare lexical retrieval against geometric retrieval.
The memory system also includes bounded face-based registers, providing a sliding-window storage mechanism.
This allows individual memory registers to retain a limited number of entries rather than growing indefinitely.
3. Continuous Polytope Geometry
The PolytopeManifoldBridge provides a continuous geometric representation of discrete hypercube addresses.
Binary coordinates are mapped into a signed coordinate system:
[ 0\rightarrow -1 ]
[ 1\rightarrow +1 ]
This produces continuous vectors associated with discrete memory addresses.
The bridge supports:
Euclidean distance.
Manhattan distance.
Cosine distance.
Continuous interpolation.
Geometric transformations.
Coordinate rotations.
An important property of this architecture is that continuous coordinates can be modified without changing the original discrete memory address.
This allows the system to explore continuous movement and geometric deformation while retaining the original discrete identity of a memory.
The continuous representation is a separate mechanism that works alongside the discrete memory system.
It is not intended to replace the hypercube addressing structure.
4. Angular Polytope Geometry
The AngularPolytopeBridge introduces another geometric representation.
Integer addresses are mapped onto a unit circle:
[ \theta(a)=\frac{2\pi a}{2^n} ]
The corresponding coordinates are:
[ x=\cos(\theta) ]
[ y=\sin(\theta) ]
This provides a circular geometric interpretation of the address space.
The angular mechanism supports:
Angular distance.
Chord distance.
Single-bit angular transformations.
Partial bit deformation.
Multiple-bit deformation.
Stored-memory angular deformation.
Angular retrieval.
Unlike the multidimensional signed-coordinate representation, this mapping uses the numerical ordering of integer addresses.
It therefore provides a different geometric perspective on the same discrete address space.
5. Polytope Amplitude Field
The PolytopeAmplitudeField introduces dynamic scalar amplitudes over the hypercube vertices.
Each vertex maintains an amplitude value and associated source information.
The field supports amplitude evolution through local hypercube connectivity.
Its mechanisms include:
Scalar amplitude evolution.
Velocity calculation.
Decay.
Coupling between neighboring vertices.
Weighted diffusion.
Source injection.
Amplitude statistics.
Neighbor propagation inspection.
The basic field allows activation to spread through the hypercube rather than remaining restricted to the initially activated vertices.
The architecture can therefore explore how local propagation produces broader activation patterns across a discrete geometric space.
6. Learnable Hypercube Associations
The architecture includes a learnable edge-weight system.
Each hypercube edge can maintain an adjustable association weight.
The main association layer uses a Hebbian-style update:
[ W_{uv}\leftarrow W_{uv} +\eta a_u a_v -\lambda W_{uv} ]
Where:
(W_{uv}) is the edge association weight.
(a_u) and (a_v) are vertex amplitudes.
(\eta) is the learning rate.
(\lambda) is the decay parameter.
This allows relationships between neighboring vertices to change according to their activation.
Reference Weight Layer
A second edge-weight layer maintains reference weights.
These weights are updated separately from the main association weights.
The reference layer is used in a modified main-weight update:
[ W_{uv}\leftarrow W_{uv} +\eta a_u a_v -\lambda W_{uv} -\gamma R_{uv} ]
Where:
(R_{uv}) is the reference weight.
(\gamma) controls the reference penalty.
The reference mechanism provides an additional adaptive influence over the main association layer.
It is a separate learning mechanism operating over the same hypercube edges, rather than a replacement for the main association system.
Association Paths
The architecture also supports weighted shortest-path retrieval.
Edge weights are converted into traversal costs, allowing the system to calculate paths between addresses.
This makes it possible to investigate how learned edge weights influence routes through the hypercube.
7. Sparse Simplicial Overlay
The sparse simplicial overlay introduces a higher-order relational structure alongside the existing hypercube mechanisms.
The hypercube itself contains vertices and edges, but the overlay allows relationships involving multiple vertices to be represented explicitly.
It is designed as an additive structure rather than a replacement for the original memory architecture.
Pairwise Symmetry and Bit-Axis Analysis
Every hypercube edge changes exactly one bit.
This gives each edge a corresponding bit axis.
The overlay tracks aggregate activity across these axes using axis weights.
It also maintains directional skew information for edges, allowing the system to investigate differences between directional and symmetric association behavior.
The purpose is to examine whether collective patterns across parallel hypercube edges reveal structural information that individual edge weights do not capture.
Square Completion
Two independent bit flips define a four-vertex square:
[ u ]
[ u\oplus 2^i ]
[ u\oplus 2^j ]
[ u\oplus 2^i\oplus 2^j ]
These four vertices form a square in the hypercube.
The overlay includes square-completion analysis to investigate whether three sufficiently strong sides can provide evidence for a missing fourth relationship.
This explores higher-order structural regularities using the existing hypercube topology.
Trigram Triangle Layer
The overlay also introduces ordered trigram triangles.
A sequence of three tokens can be represented as:
[ (u,v,w) ]
Each token corresponds to a vertex, and the ordered triple is registered as a higher-order relational structure.
These triangles are nonlocal overlay objects: they do not need to be ordinary three-edge cycles in the hypercube.
The overlay tracks:
Ordered token triples.
Their corresponding vertex addresses.
Triangle weights.
Triangle activation events.
Hamming distances between vertices.
Geometric classifications.
Triangle Geometry
Triangle configurations are classified according to their three pairwise Hamming distances.
The classifications include:
Equilateral.
Isosceles.
Scalene.
This provides a way to examine the geometric relationships between the vertices participating in an ordered higher-order association.
Simplicial Amplitude Pumping
The overlay includes an activation mechanism through which a registered triangle can contribute activation to its participating vertices.
This creates an additional route for associative activation beyond ordinary nearest-neighbor hypercube propagation.
The objective is to investigate whether higher-order relationships can influence memory activation even when their associated vertices are separated by substantial Hamming distances.
8. Multiple Mechanisms Working Together
An important architectural principle is that the system is not based on one unified geometric or computational subsystem.
Instead, it contains distinct mechanisms that work alongside one another.
These include:
Mechanism
Primary role
Hypercube addressing
Discrete memory identity
Token retrieval
Lexical association
Continuous geometry
Coordinate movement and transformations
Angular geometry
Circular address representation
Amplitude field
Dynamic activation propagation
Main edge weights
Learnable local associations
Reference weights
Additional influence on association learning
Simplicial overlay
Higher-order relational structures
Each mechanism has its own representation and operations.
Their interaction creates an experimental architecture in which memory can be explored through multiple forms of structure and association.
9. Experimental Demonstrations
The current experiments demonstrate several implemented operations.
Memory storage and retrieval
The system stores text and numeric inputs and retrieves memories through:
Hamming distance.
Euclidean distance.
Manhattan distance.
Cosine distance.
Token similarity.
Angular distance.
Chord distance.
Continuous transformations
Stored memory coordinates can be moved and rotated while preserving the original discrete address.
Angular transformations
Individual bits and combinations of bits can be used to produce angular deformation.
Amplitude evolution
The system initializes sources, evolves the amplitude field, measures activation statistics, and inspects neighboring vertex propagation.
Association learning
The system trains main and reference edge weights using coactivation and examines resulting edge weights and shortest paths.
Simplicial experiments
The overlay registers ordered trigram triangles, calculates their geometric classifications, tracks axis-level statistics and directional skew, evaluates square-completion candidates, and performs simplicial activation and retrieval experiments.
10. Design Goals
The project explores several broader questions:
Can multiple independent representations cooperate within one memory architecture?
Can discrete hypercube topology support useful associative propagation?
Can continuous geometric transformations coexist with fixed discrete memory identity?
Can separate reference-weight dynamics influence the formation of associations?
Can higher-order simplicial structures represent relationships that are not naturally expressed as ordinary hypercube edges?
Can sparse higher-order structures provide additional associative pathways without requiring dense multidimensional tensors?
Can geometric and relational mechanisms be combined while retaining separate computational roles?
An important implementation goal is resource awareness.
The architecture explores sparse registries and bounded structures, particularly for higher-order relationships, with the intention of keeping the system practical for constrained hardware.
11. Current Development Status
This is an experimental research implementation.
The current code contains working demonstrations of its individual memory, geometry, amplitude, association, and simplicial mechanisms.
However, the architecture is still being investigated.
In particular, further testing is needed to establish:
Whether bit-axis statistics reveal meaningful structure.
Whether directional skew provides useful information beyond ordinary edge weights.
Whether square completion can reliably identify missing relationships.
Whether higher-order triangle activation improves retrieval.
Whether activation can consistently resolve to intended stored memories.
How the mechanisms behave at larger address dimensions.
How to reduce the computational and memory cost of full hypercube edge operations.
The results should therefore be understood as experimental observations rather than claims of established semantic understanding or production-ready performance.
12. Project Vision
The long-term direction is to explore a memory architecture in which information is represented and manipulated through multiple interacting structural mechanisms.
Rather than treating memory as only a collection of vectors or a conventional graph, this project investigates a combination of:
Discrete topology.
Continuous geometry.
Dynamic fields.
Adaptive edge relationships.
Reference-based learning dynamics.
Higher-order simplicial associations.
Token-sequence structures.
The broader objective is to investigate whether these different forms of structure can produce richer associative behavior while remaining modular, inspectable, and computationally manageable.
Polytope Associative Memory is an ongoing exploration of geometric, topological, and higher-order associative memory.
