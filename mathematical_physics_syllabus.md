# Mathematical Physics Self-Study Syllabus

## General Relativity, Quantum Field Theory, and Their Intersection

- **Pacing:** Self-paced, milestone-based (designed for ~2 hours per week, variable over time)
- **Level:** Graduate mathematical physics, designed for a physics PhD returning to GR and QFT after a break
- **Rigor style:** Geometric and conceptual mathematical physics (rigorous structures, clear definitions and theorem hypotheses, and key derivations without grinding through technical PDE existence proofs)

---

## Context and purpose

This is a self-paced syllabus for rebuilding general relativity (GR) and quantum field theory (QFT) from a mathematical-physics perspective, focused on reaching their meeting point: **QFT on curved spacetime (QFTCS)**, **semiclassical gravity**, and **effective field theory (EFT) of quantum gravity**.

The learner holds a theoretical physics PhD (with graduate coursework in GR and QFT, including scalar fields, renormalization, basic gauge theory, and supersymmetry), now works in machine learning research and engineering focused on statistical methods and evaluation, and learns best visually. The syllabus assumes graduate physics maturity, allows for rust after a break, prioritizes conceptual and geometric clarity over exhaustive analytic proofs, and integrates short, math-expressive Python visualization and symbolic-check exercises directly into the trajectory wherever they illuminate geometry, singularities, or mode dynamics.

The intellectual progression is:

**Differential and bundle geometry -> Lorentzian geometry and GR -> Analysis and mathematical QFT -> Algebraic QFT -> QFT on curved spacetime and semiclassical gravity -> EFT of quantum gravity.**

There are no fixed weekly deadlines. Progress is tracked by **22 understanding checkpoints (`C1` to `C22`)**. Each checkpoint marks a coherent mathematical and physical milestone. Parts I, II, and III start with short **diagnostic checks** so you can compress or skip material that returns quickly from graduate coursework and spend your time on new mathematical structures.

Broader directions (CFT, AdS/CFT, string theory, perturbative algebraic QFT, deeper pure mathematics, and nonperturbative quantum gravity) live in the staged **Appendix: Further study**, each keyed to the core checkpoints that unlock it.

### Learning objectives

By completing the core checkpoints, you should be able to:

1. Work fluently with manifolds, vector and principal bundles, connections, differential forms, symplectic geometry, and Lorentzian causal structure.
2. Formulate GR geometrically, including global hyperbolicity, singularity theorems, the constrained initial-value problem, classical black hole mechanics, and spinors on curved spacetime.
3. Frame QFT in terms of unbounded operators, distributions, covariant phase space, Wilsonian EFT, gauge geometry, and quantum anomalies, and explain why the interaction picture fails rigorously (Haag's theorem).
4. Explain the algebraic formulation of QFT (observable algebras, states, GNS representations, Haag-Kastler axioms, and the Reeh-Schlieder theorem).
5. Follow the full construction of a free quantum field on a globally hyperbolic spacetime: causal propagators, symplectic solution spaces, CCR algebras, wavefront sets, and the Hadamard condition.
6. Derive and explain the Unruh effect, Hawking radiation, Hadamard point-splitting for the renormalized stress-energy tensor, the trace anomaly, and the limits of semiclassical gravity.
7. Explain how GR works as a predictive low-energy quantum effective field theory despite perturbative non-renormalizability.

### Study method for ~2 hours per week

Low-frequency self-study fails when every session starts with 30 minutes of re-orientation or book-juggling. These habits prevent stall-outs:

- **One spine per part:** Follow the designated primary text for each part; open supplements only for the specific structures cited.
- **End-of-session re-entry note:** Spend the last 5 minutes of every session writing 3 lines in your notebook: where you stopped, the next derivation or question to tackle, and the exact section or page to open next time.
- **Read at geometric/conceptual rigor:** Read definitions, theorem statements, hypotheses, and the geometric or algebraic mechanism of proofs. Treat long analytic estimates (such as local PDE existence proofs via Riesz distributions) as black boxes unless you explicitly want to dive into them.
- **Use diagnostics aggressively:** If you can answer a part's diagnostic prompts cleanly on scratch paper, skim the corresponding checkpoints and move straight to the new material.
- **Maintain a single concise notebook:** Keep distilled notes in plain Markdown with `$...$` math (for example, `notes/c01.md`) alongside scratch derivations on paper or tablet. Record key definitions, main theorem statements with their hypotheses, your derivations, counterexamples, and exported plots.
- **Visual and computational exercises as core trajectory:** Most checkpoints include a short **Computational / visual** exercise (typically 20 to 40 lines of Python using `numpy`, `scipy`, `sympy`, and `matplotlib`, with minimal plumbing). Treat these as first-class parts of the checkpoint to build geometric and analytic intuition alongside pen-and-paper derivations. Purely axiomatic or power-counting checkpoints (`C8`, `C14`, `C16`, `C20`, `C21`) stay pen-and-paper.

---

## 1. Core reference library

Each entry is tagged `[book]` (purchase or library) or `[open access]` (freely available via arXiv). Read selectively; no text below is meant to be read cover to cover.

### Geometry and general relativity

- **Tu:** Loring W. Tu, *An Introduction to Manifolds*, 2nd edition (Springer, Universitext, 2011). `[book]`
- **HM:** Mark J. D. Hamilton, *Mathematical Gauge Theory: With Applications to the Standard Model of Particle Physics* (Springer, Universitext, 2017). `[book]`
- **W (Part II spine):** Robert M. Wald, *General Relativity* (University of Chicago Press, 1984). `[book]`
- **TG (optional GR refresher):** David Tong, "Lectures on General Relativity" (Cambridge Part III). `[open access]` <https://www.damtp.cam.ac.uk/user/tong/gr.html>

### Analysis and mathematical QFT

- **H:** Brian C. Hall, *Quantum Theory for Mathematicians* (Springer, GTM 267, 2013). `[book]`
- **S:** Robert S. Strichartz, *A Guide to Distribution Theory and Fourier Transforms* (World Scientific, 2003; originally CRC Press, 1994). `[book]`
- **Du (Part III spine):** Anthony Duncan, *The Conceptual Framework of Quantum Field Theory* (Oxford University Press, 2012). `[book]`
- **B:** Cliff P. Burgess, "Introduction to Effective Field Theory," *Annual Review of Nuclear and Particle Science* 57 (2007), 329 to 362. `[open access]` <https://arxiv.org/abs/hep-th/0701053>

### Algebraic QFT

- **FR (Part IV spine):** Christopher J. Fewster and Kasia Rejzner, "Algebraic Quantum Field Theory: An Introduction" (2019). `[open access]` <https://arxiv.org/abs/1904.04051>

### QFT on curved spacetime and semiclassical gravity

- **W94 (Part V spine):** Robert M. Wald, *Quantum Field Theory in Curved Spacetime and Black Hole Thermodynamics* (University of Chicago Press, 1994). `[book]`
- **HW (Part V modern companion):** Stefan Hollands and Robert M. Wald, "Quantum fields in curved spacetime," *Physics Reports* 574 (2015), 1 to 35. `[open access]` <https://arxiv.org/abs/1401.2026>
- **BDH:** Christian Brouder, Nguyen Viet Dang, and Frédéric Hélein, "A smooth introduction to the wavefront set," *Journal of Physics A: Mathematical and Theoretical* 47 (2014), 443001. `[open access]` <https://arxiv.org/abs/1404.1778>

### Effective field theory of quantum gravity

- **D12 (Part VI spine):** John F. Donoghue, "The Effective Field Theory Treatment of Quantum Gravity" (2012). `[open access]` <https://arxiv.org/abs/1209.3511>
- **D22:** John F. Donoghue, "Quantum General Relativity and Effective Field Theory," in *Handbook of Quantum Gravity* (Springer, 2023). `[open access]` <https://arxiv.org/abs/2211.09902>

---

## 2. Self-paced checkpoints (`C1` to `C22`)

### Part I: Geometric foundations (`C1` to `C3`)

The goal is to lock in the coordinate-free language used across GR, gauge theory, and QFTCS without turning prerequisites into a year-long detour.

#### Diagnostic check (Part I)

Try these before starting `C1`:

1. Define a tangent vector at a point $p \in M$ as a derivation without choosing coordinates, and relate it to the coordinate basis $\partial/\partial x^\mu$.
2. Compute the Lie derivative $\mathcal{L}_X \omega$ of a 1-form $\omega$ using Cartan's magic formula and compare with the coordinate formula.
3. Write Maxwell's equations in terms of the field strength 2-form $F$ and Hodge star $\star$, and explain where the metric enters.
4. Explain the difference between a vector bundle, a principal $G$-bundle, and an associated vector bundle.

If (1) and (2) feel effortless, skim `C1` and start at `C2`. If (3) is also solid, review only symplectic geometry in `C2` and focus on `C3`.

#### C1: Smooth manifolds, vector bundles, flows, and Lie derivatives

- **Prerequisites:** None.
- **Reading:** `Tu` Ch. 2 to 4 and Ch. 5 (§20, Lie derivatives) for clean manifold foundations; `W` Ch. 2 and App. C for abstract index notation; `HM` Ch. 4 (vector bundle basics).
- **Core structures and results:**
  - Smooth manifolds, atlases, smooth maps, diffeomorphisms, and submanifolds.
  - Tangent and cotangent bundles ($TM$, $T^*M$), general vector bundles, sections, tensor bundles, and Wald's abstract index notation.
  - Pushforwards, pullbacks, integral curves, flows, Lie brackets $[X, Y]$, and Lie derivatives $\mathcal{L}_X$ of tensor fields.
- **Active work:**
  - Verify that the commutator $[X, Y]$ of two derivations is a derivation, and show it equals $\mathcal{L}_X Y$.
  - Derive the transformation of a $(0, 2)$ tensor field (such as a metric) under a one-parameter family of diffeomorphisms and show that $\mathcal{L}_X g = 0$ defines an isometry generator (Killing vector).
  - Translate three familiar index equations from physics into coordinate-free bundle/abstract-index statements.
  - **Computational / visual:** Choose two non-commuting vector fields on $\mathbb{R}^2$ or $S^2$ (such as generators of rotations about the $x$ and $y$ axes), integrate their flows forward and backward around a small square of side $\epsilon$, and plot the non-closure vector against $\epsilon^2 [X, Y]$.
- **Milestone checkpoint:** You can distinguish intrinsic manifold structure from coordinate choices, work comfortably in abstract index notation, and explain Lie derivatives as infinitesimal diffeomorphisms.

#### C2: Differential forms, Stokes' theorem, and symplectic geometry

- **Prerequisites:** `C1`.
- **Reading:** `Tu` Ch. 5 (Differential Forms) and Ch. 6 (Integration and Stokes' theorem); `H` Ch. 21 (Hamiltonian Mechanics on Manifolds, symplectic geometry).
- **Core structures and results:**
  - Exterior algebra, differential $k$-forms, exterior derivative $d$ ($d^2 = 0$), pullback of forms, interior product, and Cartan's magic formula $\mathcal{L}_X = d \circ \iota_X + \iota_X \circ d$.
  - Orientation, integration on manifolds, and the generalized Stokes' theorem $\int_M d\omega = \int_{\partial M} \omega$.
  - Symplectic manifolds $(P, \Omega)$ (closed, non-degenerate 2-form), Darboux's theorem (statement), Hamiltonian vector fields, Poisson brackets, and the canonical symplectic form on $T^*Q$.
- **Active work:**
  - Derive Maxwell's equations ($dF = 0$, $d\star F = \star J$) and show how charge conservation follows from $d^2 = 0$.
  - Show that the canonical 1-form $\theta = p_i dq^i$ on $T^*Q$ is coordinate-independent, compute $\Omega = -d\theta$, and derive Hamilton's equations from $\iota_{X_H}\Omega = dH$.
  - Prove Liouville's theorem ($\mathcal{L}_{X_H}\Omega = 0$) in two lines using Cartan's magic formula.
  - **Computational / visual:** Evolve a small cloud of initial conditions in phase space for a nonlinear pendulum using a symplectic integrator (leapfrog / Störmer-Verlet) vs. explicit Euler, and plot the evolving phase-space area to visualize $\mathcal{L}_{X_H}\Omega = 0$.
- **Milestone checkpoint:** You can manipulate differential forms fluently and formulate classical phase space and Hamiltonian dynamics geometrically on a symplectic manifold.

#### C3: Principal bundles, connections, and gauge geometry

- **Prerequisites:** `C1`, `C2`.
- **Reading:** `HM` Ch. 1 to 2 (quick Lie group/algebra review as needed), Ch. 4 (Fibre Bundles), and Ch. 5 (Connections and Curvature).
- **Core structures and results:**
  - Lie groups, Lie algebras, adjoint action, and group actions on manifolds.
  - Principal $G$-bundles $P \to M$, frame bundles, and associated vector bundles $P \times_\rho V$.
  - Ehresmann connections (horizontal distributions), Lie-algebra-valued connection 1-forms $\omega$, local gauge potentials $A$, gauge transformations, curvature 2-form $\Omega = d\omega + \frac{1}{2}[\omega, \omega]$, and the Bianchi identity $D\Omega = 0$.
  - Induced covariant derivatives on associated vector bundles and parallel transport.
- **Active work:**
  - Derive the inhomogeneous gauge transformation law $A' = g^{-1} A g + g^{-1} dg$ from pulling back a global connection 1-form $\omega$ along two local sections.
  - Derive the Yang-Mills field strength $F = dA + A \wedge A$ and show it transforms covariantly ($F' = g^{-1} F g$) even though $A$ does not.
  - Explain how a linear connection on $TM$ corresponds to a connection on the frame bundle $GL(M)$ (setting up metric connections in `C4` and spin connections in `C9`).
  - **Computational / visual:** Numerically parallel-transport a tangent vector around closed spherical triangles on $S^2$ (an $SO(2)$ frame bundle over $S^2$) and plot the resulting holonomy rotation angle against the enclosed solid angle (integrated curvature $\int F$).
- **Milestone checkpoint:** You can explain gauge fields and affine connections as instances of the same geometric structure (connections on principal bundles) and derive gauge transformations and curvature from bundle geometry.

---

### Part II: General relativity and global Lorentzian geometry (`C4` to `C9`)

Primary spine: **Wald (`W`)**. The goal is to rebuild GR around curvature, global causal structure, black hole mechanics, and spinors so that every piece needed for QFTCS is in place.

#### Diagnostic check (Part II)

Try these before starting `C4`:

1. Derive the Bianchi identities from the commutator of covariant derivatives $[\nabla_a, \nabla_b]$ and deduce $\nabla^a G_{ab} = 0$.
2. Sketch the Penrose diagram of maximally extended Schwarzschild spacetime and label the horizons, singularities, and $\mathscr{I}^\pm$.
3. State the definition of a Cauchy hypersurface and give an example of a spacetime that is not globally hyperbolic.
4. Define surface gravity $\kappa$ for a Killing horizon and state the four laws of black hole mechanics.

If (1) and (2) come back smoothly, compress `C4` and `C5` to the variational boundary term and Kerr geometry, and invest your time in `C6` through `C9`.

#### C4: Lorentzian geometry, curvature, Einstein's equation, and variational principle

- **Prerequisites:** `C1`, `C3`.
- **Reading:** `W` Ch. 3, Ch. 4, and App. E (Lagrangian formulation); `TG` Ch. 3 to 5 as an optional warmer physics refresher.
- **Core structures and results:**
  - Lorentzian metrics, Levi-Civita connection (metric-compatible, torsion-free), parallel transport, and geodesics.
  - Riemann curvature tensor from $(\nabla_a \nabla_b - \nabla_b \nabla_a)\omega_c$, algebraic and differential Bianchi identities, Ricci tensor, scalar curvature, and geodesic deviation.
  - Einstein's equation, stress-energy conservation, Newtonian limit, and linearized gravity.
  - Einstein-Hilbert action, metric variation, the Gibbons-Hawking-York boundary term, and diffeomorphism invariance as a Noether identity.
- **Active work:**
  - Prove existence and uniqueness of the Levi-Civita connection (Koszul formula).
  - Vary the Einstein-Hilbert action $\int_M R \sqrt{-g}\, d^4x$ with respect to $g^{ab}$, isolate the total-derivative term $g^{ab}\delta R_{ab}$, and explain why the boundary term is needed for a well-posed variational principle with fixed boundary metric.
  - Derive the linearized Einstein equations in harmonic (de Donder) gauge and verify they reduce to wave equations.
  - **Computational / visual:** Write a ~25-line `sympy` script that takes a symbolic metric $g_{\mu\nu}(x)$ and computes the Christoffel symbols, Riemann tensor, Ricci tensor, Ricci scalar, and Einstein tensor; verify your hand calculations on $S^2$ and the Schwarzschild metric.
- **Milestone checkpoint:** You can derive Einstein's equation both geometrically and variationally, explain the role of boundary terms, and linearize GR around a background metric.

#### C5: Exact spacetimes: Schwarzschild, Kerr, and FLRW

- **Prerequisites:** `C4`.
- **Reading:** `W` Ch. 5 (FLRW cosmology), Ch. 6 (Schwarzschild), and Ch. 12 (Kerr geometry sections); `TG` Ch. 6 as an optional warmer refresher on Schwarzschild and Kerr.
- **Core structures and results:**
  - FLRW cosmological spacetimes: spatial homogeneity/isotropy, scale factor $a(t)$, cosmological horizons, and conformal time (key background for particle creation in `C18`).
  - Schwarzschild spacetime: Birkhoff's theorem, coordinate vs. curvature singularities (Kretschmann scalar), tortoise and Eddington-Finkelstein coordinates, and the Kruskal-Szekeres maximal extension.
  - Kerr spacetime: stationary vs. static, ergosphere, Killing horizons, and frame dragging.
- **Active work:**
  - Construct the Kruskal-Szekeres extension of Schwarzschild and verify that the metric is regular at $r = 2M$ while $R_{abcd}R^{abcd}$ diverges as $r \to 0$.
  - Rewrite a spatially flat FLRW metric in conformal time $\eta$ to show it is conformally flat ($g_{ab} = a(\eta)^2 \eta_{ab}$).
  - Identify the two Killing vectors of Kerr spacetime and find the linear combination that becomes null on the event horizon.
  - **Computational / visual:** Plot future light cones tilting across $r = 2M$ in Schwarzschild coordinates vs. ingoing Eddington-Finkelstein and Kruskal-Szekeres coordinates, and numerically integrate and plot a few null and timelike geodesics (including the photon sphere at $r = 3M$ and an infalling trajectory crossing the horizon).
- **Milestone checkpoint:** You can analyze the local curvature, symmetries, and horizon geometry of the standard black hole and cosmological spacetimes that serve as QFTCS testbeds.

#### C6: Global causal structure and asymptotic flatness

- **Prerequisites:** `C4`, `C5`.
- **Reading:** `W` Ch. 8 (Causal Structure) and Ch. 11 (Asymptotic Flatness).
- **Core structures and results:**
  - Time-orientability, chronological and causal futures/pasts $I^\pm(S)$, $J^\pm(S)$, achronal sets, and domains of dependence $D^\pm(S)$.
  - Cauchy hypersurfaces, Cauchy horizons, and global hyperbolicity (including Geroch's / Bernal-Sánchez's splitting theorem $M \cong \mathbb{R} \times \Sigma$, statement).
  - Conformal compactification, null infinity $\mathscr{I}^\pm$, spatial infinity $i^0$, timelike infinity $i^\pm$, and Penrose diagrams.
- **Active work:**
  - Construct the Penrose diagrams for Minkowski space, de Sitter space, and maximally extended Schwarzschild spacetime.
  - Give two distinct counterexamples to global hyperbolicity (for example, Minkowski space minus a point, Anti-de Sitter space, or a spacetime with closed timelike curves) and explain how each breaks well-posed Cauchy evolution.
  - Compute how the wave operator $\Box_g - \xi R$ transforms under a conformal rescaling $\tilde{g}_{ab} = \Omega^2 g_{ab}$ and identify the conformal coupling $\xi = \frac{d-2}{4(d-1)}$.
  - **Computational / visual:** Generate a quantitative Penrose diagram of Minkowski space by mapping curves of constant $t$ and constant $r$ via $u_\pm = \arctan(t \pm r)$, and overlay the causal future/past $J^\pm(p)$ of a point and the domain of dependence $D(\Sigma)$ of a partial spacelike slice.
- **Milestone checkpoint:** You can explain why global hyperbolicity is the geometric prerequisite for causal field evolution and read/construct Penrose diagrams for standard spacetimes.

#### C7: Singularity theorems and the initial-value formulation

- **Prerequisites:** `C6`.
- **Reading:** `W` Ch. 9 (Singularities), Ch. 10 (Initial Value Formulation), and App. E (Hamiltonian / ADM formulation).
- **Core structures and results:**
  - Geodesic congruence expansion, shear, and twist; the Raychaudhuri equation; energy conditions (null and strong); conjugate points and trapped surfaces.
  - Hypotheses and conceptual proof architecture of the Penrose and Hawking singularity theorems (geodesic incompleteness vs. curvature blow-up).
  - The $3+1$ ADM decomposition (lapse $N$, shift $N^i$, induced metric $h_{ij}$, extrinsic curvature $K_{ij}$), Hamiltonian and momentum constraints, and why Einstein's equation is a constrained hyperbolic system.
- **Active work:**
  - Derive the Raychaudhuri equation for an affinely parametrized null geodesic congruence and explain how the null energy condition forces focusing past a trapped surface.
  - Outline the proof of Penrose's singularity theorem as a logical contradiction between global hyperbolicity (non-compact Cauchy surface), a trapped surface, and null geodesic completeness.
  - Show why the $G_{0\mu}$ components of Einstein's equation contain no second time derivatives of $h_{ij}$ and therefore act as constraints on initial data rather than evolution equations.
  - **Computational / visual:** Numerically integrate the Raychaudhuri equation $\frac{d\theta}{d\lambda} = -\frac{1}{2}\theta^2 - \sigma^2 - R_{ab}k^a k^b$ for an initially converging null congruence ($\theta_0 < 0$) and plot $\theta(\lambda)$ blowing up to $-\infty$ (caustic formation) in finite affine parameter $\lambda \le 2/|\theta_0|$.
- **Milestone checkpoint:** You can distinguish local evolution equations, initial-value constraints, and global obstructions to geodesic completeness.

#### C8: Classical black hole mechanics

- **Prerequisites:** `C5`, `C6`, `C7`.
- **Reading:** `W` Ch. 12 (Black Holes); `W94` Ch. 6 (Classical Black Hole Thermodynamics).
- **Core structures and results:**
  - Event horizons vs. Killing horizons, bifurcation surfaces, and surface gravity $\kappa$ defined via $\chi^a \nabla_a \chi^b = \kappa \chi^b$.
  - The zeroth law (constancy of $\kappa$ on a stationary Killing horizon), Hawking's area theorem (second law), and the first law $\delta M = \frac{\kappa}{8\pi} \delta A + \Omega_H \delta J$.
  - Komar mass/angular momentum and the conceptual link between horizon area and entropy (setting up `C19`).
- **Active work:**
  - Compute the surface gravity $\kappa = \frac{1}{4M}$ directly for the Schwarzschild horizon using the Killing vector $\xi = \partial_t$ (converted to regular Eddington-Finkelstein or Kruskal coordinates).
  - Verify the first law $\delta M = \frac{\kappa}{8\pi} \delta A$ explicitly for a Schwarzschild black hole ($A = 16\pi M^2$).
  - Explain why classical black hole mechanics looks formally like thermodynamics yet fails classically to be true thermodynamics (classical black holes have zero temperature, $T = 0$).
- **Milestone checkpoint:** You can derive surface gravity, state the four laws of black hole mechanics and their assumptions, and articulate the puzzle that Hawking radiation resolves.

#### C9: Tetrads, spin structures, and spinors on curved spacetime

- **Prerequisites:** `C3`, `C4`.
- **Reading:** `W` Ch. 13 (Spinors); `HM` Ch. 6 (Spinors).
- **Core structures and results:**
  - Orthonormal frames (tetrads/vielbeins $e^a_\mu$), local Lorentz transformations $SO^+(1,3)$, and the spin connection $\omega_\mu{}^{ab}$.
  - Clifford algebras, the double cover $\mathrm{Spin}^+(1,3) \cong SL(2,\mathbb{C}) \to SO^+(1,3)$, and Weyl/Dirac spinor representations.
  - Spin structures on a Lorentzian manifold (lifting the orthonormal frame bundle from $SO^+(1,3)$ to $\mathrm{Spin}^+(1,3)$), the topological obstruction ($w_2(M) = 0$, statement only), and the curved-space Dirac operator.
- **Active work:**
  - Express the metric $g_{\mu\nu} = \eta_{ab} e^a_\mu e^b_\nu$ in terms of a tetrad and derive the zero-torsion Cartan structure equation $de^a + \omega^a{}_b \wedge e^b = 0$.
  - Write down the covariant derivative $\nabla_\mu \psi$ of a Dirac spinor using the spin connection and show it transforms covariantly under local Lorentz transformations.
  - Explain why scalar and vector fields need only the metric $g_{\mu\nu}$ (associated to the $GL(4,\mathbb{R})$ frame bundle), whereas fermions require an orthonormal frame bundle and a spin structure.
  - **Computational / visual:** Extend your `sympy` script from `C4` to compute the spin connection 1-forms $\omega^a{}_b$ for the Schwarzschild orthonormal tetrad via Cartan's structure equation $de^a + \omega^a{}_b \wedge e^b = 0$, and verify that the curvature 2-form $R^a{}_b = d\omega^a{}_b + \omega^a{}_c \wedge \omega^c{}_b$ reproduces your Riemann tensor.
- **Milestone checkpoint:** You can couple fermions to curved spacetime via tetrads and spin connections and explain the geometric and topological distinction between tensor fields and spinor fields in GR.

---

### Part III: Analytic foundations and mathematical QFT (`C10` to `C14`)

Primary spine: **Duncan (`Du`)**, supported just-in-time by **Hall (`H`)**, **Strichartz (`S`)**, and **Burgess (`B`)**. Analysis and distributions appear here, right where QFT uses them, rather than sitting unused through GR.

#### Diagnostic check (Part III)

Try these before starting `C10`:

1. Explain the difference between a symmetric operator and a self-adjoint operator on a Hilbert space, and why Stone's theorem requires self-adjointness.
2. Quantize a free real scalar field on Minkowski space and compute the unequal-time commutator $[\phi(x), \phi(y)]$ (Pauli-Jordan distribution).
3. Explain Wilsonian renormalization: why non-renormalizable (irrelevant) operators are suppressed by powers of $E/\Lambda$ at low energies.
4. State why Faddeev-Popov ghosts appear in non-Abelian gauge fixing and what an anomaly is in QFT.

If (2) comes back easily, skim the standard Fock-space algebra in `C11` and concentrate on the distributional formulation, Wald's symplectic reformulation, Haag's theorem (`C12`), EFT (`C13`), and anomalies (`C14`).

#### C10: Unbounded operators, spectral theory, and distributions

- **Prerequisites:** `C2`.
- **Reading:** `H` Ch. 6 to 7 (overview of spectral theorem), Ch. 9 (Unbounded Self-Adjoint Operators), and Ch. 11 (Stone-von Neumann Theorem); `S` Ch. 1 to 4 (Distributions and Fourier Transforms).
- **Core structures and results:**
  - Hilbert spaces, dense domains, adjoints, symmetric vs. self-adjoint operators, deficiency indices (conceptual), and the spectral theorem.
  - Stone's theorem (one-parameter unitary groups and self-adjoint generators) and the Stone-von Neumann theorem (uniqueness of CCR representations for finitely many degrees of freedom, and why its hypotheses fail in field theory).
  - Test functions $\mathcal{D}(\mathbb{R}^n)$ and Schwartz space $\mathcal{S}(\mathbb{R}^n)$, distributions $\mathcal{D}'$ and tempered distributions $\mathcal{S}'$, distributional derivatives, convolutions, Fourier transforms, and distributional fundamental solutions of linear PDEs.
- **Active work:**
  - Show that the momentum operator $-i\frac{d}{dx}$ on $L^2([0,1])$ has a family of self-adjoint extensions parametrized by boundary conditions $\psi(1) = e^{i\theta}\psi(0)$, and is not self-adjoint on $L^2([0,\infty))$.
  - Compute the distributional derivatives of the Heaviside step function and $\ln|x|$, and compute the Fourier transform of $\delta$ and $1$.
  - Verify that multiplying two distributions (such as $\delta(x)^2$) is ill-defined in general (previewing why UV divergences and wavefront sets appear in `C12` and `C18`).
  - **Computational / visual:** Plot a narrowing sequence of smooth nascent delta functions alongside their broadening Fourier transforms, and compute/plot the discrete spectrum of $-i\frac{d}{dx}$ on $[0, 1]$ as a function of the self-adjoint boundary phase $\theta$ in $\psi(1) = e^{i\theta}\psi(0)$.
- **Milestone checkpoint:** You can explain why domains and self-adjointness matter in quantum physics, why Stone-von Neumann fails for fields, and how distributions formalize singular propagators and fields.

#### C11: Relativistic symmetry, free quantum fields, and covariant phase space

- **Prerequisites:** `C2`, `C10`.
- **Reading:** `Du` Ch. 5 (Relativistic Quantum Mechanics), Ch. 6 (Locality and Microcausality), and Ch. 7 (Construction of Local Covariant Fields), read selectively; `W94` Ch. 2 and Ch. 3 (symplectic reformulation of flat-space QFT).
- **Core structures and results:**
  - Poincaré group, universal cover $SL(2,\mathbb{C}) \ltimes \mathbb{R}^{1,3}$, and Wigner's classification of unitary irreducible representations (mass and spin/helicity).
  - Free Klein-Gordon and Dirac fields, bosonic/fermionic Fock spaces, operator-valued distributions $\phi(f) = \int \phi(x) f(x)\, d^4x$, Wightman two-point function, Pauli-Jordan commutator distribution, Feynman propagator, microcausality, and spin-statistics.
  - Wald's reformulation (`W94` Ch. 3): classical solution space as a symplectic vector space $(\mathcal{S}, \Omega)$, splitting into positive/negative frequency subspaces, and constructing the one-particle Hilbert space $\mathcal{H}$ directly from $(\mathcal{S}, \Omega)$ plus a choice of inner product (complex structure).
- **Active work:**
  - Derive the Wightman two-point function $W(x, y) = \langle 0 | \phi(x)\phi(y) | 0 \rangle$ for a free scalar field and show that its imaginary part gives the Pauli-Jordan commutator $\Delta(x - y)$, which vanishes at spacelike separation.
  - Explain why $\phi(x)$ at a single spacetime point cannot be an operator on Fock space (infinite norm of $\phi(x)|0\rangle$) and must be smeared with a test function $f \in C_0^\infty(\mathbb{R}^{1,3})$.
  - Follow `W94` Ch. 3 to express the free Minkowski scalar field via the symplectic form $\Omega(\phi_1, \phi_2) = \int_\Sigma (\phi_2 \nabla_n \phi_1 - \phi_1 \nabla_n \phi_2)\, d\Sigma$ and identify exactly where Poincaré invariance enters to pick out the vacuum.
  - **Computational / visual:** Numerically evaluate and plot the massive free scalar Pauli-Jordan commutator $\Delta(t, x)$ and Wightman function $W(t, x)$ in $1+1$ dimensions across the $(t, x)$ plane, visualizing the light-cone singularity, spacelike exponential decay of $W$, and exact vanishing of $\Delta$ outside the light cone.
- **Milestone checkpoint:** You can construct free scalar and Dirac fields as operator-valued distributions and re-express free flat-space quantization in Wald's covariant symplectic language.

#### C12: Interacting QFT, Haag's theorem, and perturbative renormalization

- **Prerequisites:** `C11`.
- **Reading:** `Du` Ch. 9 (Interacting Fields: General Aspects), Ch. 10 (Perturbative Aspects, especially Sec. 10.5 on Haag's theorem), and Ch. 17 (Perturbatively Renormalizable Field Theories), read selectively; `FR` Sec. 3 (Case study: the van Hove model).
- **Core structures and results:**
  - Interaction picture, Dyson series, Wick's theorem, time-ordered products, Feynman rules, and LSZ reduction.
  - **The van Hove model and Haag's theorem:** why free and interacting fields live in unitarily inequivalent Hilbert-space representations in infinite volume, making the interaction picture mathematically heuristic (motivating AQFT in Part IV).
  - UV divergences as ill-defined products of distributions at coincident points, regularization (cutoff, dimensional regularization), counterterms, superficial degree of divergence, and perturbative renormalization in $\phi^4$ theory.
- **Active work:**
  - Work through the van Hove model (`FR` Sec. 3: free scalar field coupled to a static classical source) and check the exact condition under which the shifted vacuum fails to lie in the original Fock space.
  - Perform the one-loop self-energy or four-point calculation in $\phi^4$ theory (in dimensional regularization or cutoff) and separate bare parameters, counterterms, and physical renormalized observables.
  - Explain conceptually why the UV divergence of $\phi(x)^2$ is a distributional product problem rather than merely a bad integral.
  - **Computational / visual:** Discretize the van Hove model in a 1D periodic box of length $L$ with UV mode cutoff $\Lambda$ and plot the squared vacuum overlap $|\langle 0_{\text{free}} | 0_{\text{shifted}} \rangle|^2 = \exp\left(-\frac{1}{2}\sum_k |j_k|^2 / \omega_k^3\right)$ as $L \to \infty$ (for a translation-invariant source) or $\Lambda \to \infty$, watching unitary equivalence collapse directly.
- **Milestone checkpoint:** You can execute basic perturbative renormalization, explain Haag's theorem via a concrete model, and see why algebraic methods are needed once a preferred Fock space disappears.

#### C13: Functional integrals, Wilsonian RG, and effective field theory

- **Prerequisites:** `C12`.
- **Reading:** `Du` Sec. 10.3 (Path-integral formulation), Ch. 16 (Scale Sensitivity and Effective Field Theories), and Ch. 18 (Short-distance Structure / RG); `B` (`arXiv:hep-th/0701053`, Introduction to Effective Field Theory).
- **Core structures and results:**
  - Gaussian functional integrals, generating functionals $Z[J]$ and $W[J]$, the quantum effective action $\Gamma[\phi]$, and the relation between path integrals and operator correlation functions.
  - Wilsonian renormalization group: integrating out high-momentum modes above a scale $\Lambda$, RG flow, relevant/marginal/irrelevant operators, and decoupling of heavy physics.
  - Effective field theory paradigm: organizing interactions by dimension and symmetry, power counting in $E/\Lambda$, matching, and predictive power of non-renormalizable theories below the cutoff.
- **Active work:**
  - Derive the generating functional $Z_0[J]$ for a free scalar field and obtain the 2-point and 4-point time-ordered functions (Wick's theorem) by functional differentiation.
  - Carry out a toy integrating-out calculation (for example, integrating out a heavy scalar field of mass $M$ coupled to a light field at energies $E \ll M$) to produce a tower of local non-renormalizable operators suppressed by powers of $1/M^2$.
  - Contrast the old view of renormalizability ("non-renormalizable theories are inconsistent") with the Wilsonian EFT view (preparing directly for `C21` and `C22`).
  - **Computational / visual:** Plot the 2D Wilsonian RG flow phase portrait (streamlines of beta functions) near a fixed point (for instance, the 1-loop $(r, u)$ flow in $\phi^4$ theory in $d = 4 - \epsilon$ dimensions), highlighting relevant vs. irrelevant directions and how distinct UV couplings flow onto the same low-energy IR manifold.
- **Milestone checkpoint:** You can derive correlation functions from generating functionals and explain how scale separation makes non-renormalizable effective field theories predictive at low energies.

#### C14: Gauge fields, BRST structure, and quantum anomalies

- **Prerequisites:** `C3`, `C12`, `C13`.
- **Reading:** `Du` Ch. 15 (Local Symmetries in Field Theory: gauge fixing, BRST, and Sec. 15.5 on Anomalies); `HM` Ch. 7 (Classical Lagrangians of Gauge Theories).
- **Core structures and results:**
  - Yang-Mills action from bundle curvature, gauge redundancy in the path integral, Faddeev-Popov gauge fixing and ghosts, and Ward / Slavnov-Taylor identities.
  - Conceptual structure of BRST symmetry ($s^2 = 0$, physical states as cohomology classes of the BRST charge $Q_B$).
  - Quantum anomalies: classical symmetries broken by quantization/regularization (chiral/axial anomaly and, especially for QFTCS, the **conformal / Weyl trace anomaly** $\langle T^\mu{}_\mu \rangle \neq 0$ for classically conformally invariant fields).
- **Active work:**
  - Derive the Yang-Mills equations $D_\mu F^{\mu\nu} = 0$ from the curvature action $-\frac{1}{4}\int \mathrm{tr}(F \wedge \star F)$ using the bundle framework of `C3`.
  - Follow the Faddeev-Popov insertion in the path integral for Yang-Mills theory and show why ghosts decouple in Abelian QED in linear gauges but interact in non-Abelian Yang-Mills.
  - Explain the difference between a gauge anomaly (which renders a theory inconsistent) and a global or conformal/trace anomaly (which produces physical effects, including in curved spacetime in `C20`).
- **Milestone checkpoint:** You can connect bundle geometry to perturbative gauge quantization, explain the cohomological role of BRST symmetry, and state what a quantum anomaly is and why trace anomalies matter in curved spacetime.

---

### Part IV: Algebraic quantum field theory (`C15` to `C16`)

Primary spine: **Fewster and Rejzner (`FR`, `arXiv:1904.04051`)**. The goal is to separate the algebra of local observables from the choice of state and Hilbert space, which is the exact conceptual move that makes QFT on curved spacetime possible.

#### C15: Observable algebras, states, and the GNS construction

- **Prerequisites:** `C10`, `C12`.
- **Reading:** `FR` Sec. 2 (Algebraic Quantum Mechanics) and Sec. 3 (van Hove model revisit); `W94` Sec. 4.5 (The Algebraic Approach).
- **Core structures and results:**
  - Unital $*$-algebras and $C^*$-algebras, algebraic states (positive, normalized linear functionals $\omega: \mathcal{A} \to \mathbb{C}$), pure vs. mixed states.
  - The Gelfand-Naimark-Segal (GNS) theorem: every algebraic state $\omega$ determines a Hilbert space $\mathcal{H}_\omega$, a representation $\pi_\omega$, and a cyclic vector $\Omega_\omega$ such that $\omega(A) = \langle \Omega_\omega, \pi_\omega(A) \Omega_\omega \rangle$.
  - Unitarily inequivalent representations and Fell's theorem (physical equivalence on finitely many observables to finite accuracy).
- **Active work:**
  - Work through the proof of the GNS theorem step by step (left ideal $\mathcal{N}_\omega = \{A \in \mathcal{A} : \omega(A^* A) = 0\}$, quotient pre-Hilbert space $\mathcal{A}/\mathcal{N}_\omega$, completion, and uniqueness up to unitary equivalence).
  - Construct the GNS representation explicitly for a pure state and for a mixed state (density matrix $\rho$) on the $2 \times 2$ matrix algebra $M_2(\mathbb{C})$, and observe how a mixed state becomes a pure vector in a doubled Hilbert space (purification / GNS doubling).
  - Explain how the algebraic viewpoint dissolves the crisis of unitarily inequivalent vacua seen in the van Hove model (`C12`) and in curved spacetime (`C18`).
  - **Computational / visual:** Implement the GNS construction for a $2 \times 2$ mixed density matrix $\rho$ on $M_2(\mathbb{C})$ in ~15 lines of `numpy`: build the Gram inner product $\langle A, B \rangle_\rho = \mathrm{tr}(\rho A^\dagger B)$, verify $\mathrm{tr}(\rho A) = \langle \Omega_\rho, \pi_\rho(A)\Omega_\rho \rangle$ for random observables, and inspect how the rank of $\rho$ controls the GNS dimension (purification).
- **Milestone checkpoint:** You can prove the GNS theorem, construct explicit GNS representations, and explain why separating the observable algebra from states solves the no-preferred-vacuum problem.

#### C16: Local nets, Haag-Kastler axioms, and the Reeh-Schlieder theorem

- **Prerequisites:** `C15`.
- **Reading:** `FR` Sec. 4 (Algebraic QFT) and Sec. 5 (The Spectrum Condition and Reeh-Schlieder Theorem).
- **Core structures and results:**
  - Nets of local algebras $\mathcal{O} \mapsto \mathcal{A}(\mathcal{O})$ and the Haag-Kastler axioms: isotony, Einstein causality (spacelike commutativity), Poincaré covariance, and the time-slice axiom.
  - Algebraic construction of the free scalar field via the Weyl / CCR algebra and characterization of quasifree (Gaussian) states by their two-point functions.
  - The spectrum condition and the **Reeh-Schlieder theorem**: the Minkowski vacuum $|0\rangle$ is cyclic and separating for any local algebra $\mathcal{A}(\mathcal{O})$ with nonempty causal complement.
- **Active work:**
  - Verify how the Weyl relations $W(f) W(g) = e^{-\frac{i}{2}\Omega(f, g)} W(f + g)$ encode the canonical commutation relations without unbounded-operator domain issues.
  - Check how the Haag-Kastler axioms map onto familiar flat-space free scalar field properties (especially how microcausality becomes Einstein causality and hyperbolic evolution becomes the time-slice axiom).
  - State the Reeh-Schlieder theorem and explain both why it implies pervasive vacuum entanglement across spacelike regions and why it does *not* violate relativistic causality (no faster-than-light signaling).
- **Milestone checkpoint:** You can state the Haag-Kastler axioms, construct the algebraic CCR/Weyl algebra for a free field, and explain the physical meaning of the Reeh-Schlieder theorem.

---

### Part V: QFT on curved spacetime and semiclassical gravity (`C17` to `C20`)

Primary spine: **Wald 1994 (`W94`)** paired with **Hollands and Wald (`HW`, `arXiv:1401.2026`)**, with **Brouder-Dang-Hélein (`BDH`)** as the wavefront-set primer. This is the core destination where GR and QFT meet.

#### C17: Wave equations, causal propagators, and algebraic quantization

- **Prerequisites:** `C6`, `C11`, `C16`.
- **Reading:** `W94` Sec. 4.1 and Sec. 4.2; `HW` (`arXiv:1401.2026`, sections on global hyperbolicity, Green operators, covariant phase space, and local covariance).
- **Core structures and results:**
  - Normally hyperbolic operators $P = \Box_g + m^2 + \xi R$ on globally hyperbolic spacetimes $(M, g)$.
  - Well-posedness of the Cauchy problem and existence/uniqueness of global advanced and retarded Green operators $E^\pm: C_0^\infty(M) \to C^\infty(M)$ with causal support $\mathrm{supp}(E^\pm f) \subset J^\pm(\mathrm{supp}\, f)$.
  - The causal propagator (commutator distribution) $E = E^- - E^+$, the covariant symplectic space of classical solutions $(\mathcal{S}, \Omega) \cong (C_0^\infty(M)/\ker E, E)$, and the abstract CCR/Weyl algebra $\mathcal{A}(M, g)$ satisfying local covariance.
- **Active work:**
  - Show that the symplectic form $\Omega(\phi_1, \phi_2) = \int_\Sigma (\phi_2 \nabla_n \phi_1 - \phi_1 \nabla_n \phi_2)\, d\Sigma$ is independent of the choice of Cauchy surface $\Sigma$ using the divergence theorem and the Klein-Gordon equation.
  - Verify the equivalence between the Cauchy-surface symplectic form on solutions and the covariant spacetime pairing $\Omega(Ef, Eg) = \int_M f (Eg)\, d\mathrm{vol}_g$.
  - Show that the algebraic commutation relation $[\phi(f), \phi(g)] = i E(f, g)\mathbf{1}$ automatically enforces Einstein causality whenever $\mathrm{supp}(f)$ and $\mathrm{supp}(g)$ are spacelike separated.
  - **Computational / visual:** Numerically solve the $1+1$D Klein-Gordon equation $(\partial_t^2 - c(x)^2 \partial_x^2 + m^2)\phi = f(t, x)$ using leapfrog finite differences for a localized compactly supported source $f(t, x)$ and plot the retarded response $E^+ f$ in the $(t, x)$ plane, verifying its support lies strictly inside the curved causal future $J^+(\mathrm{supp}\, f)$.
- **Milestone checkpoint:** You can trace the complete chain from a globally hyperbolic Lorentzian manifold through causal Green operators and covariant symplectic phase space to the algebraic quantization of a free field, without ever picking a vacuum.

#### C18: Quantum states, wavefront sets, and the Hadamard condition

- **Prerequisites:** `C10`, `C17`.
- **Reading:** `W94` Sec. 4.3 to 4.5; `BDH` (`arXiv:1404.1778`, wavefront set primer); `HW` (`arXiv:1401.2026`, sections on Hadamard states and the microlocal spectrum condition).
- **Core structures and results:**
  - Quasifree states on $\mathcal{A}(M, g)$, Fock representations, Bogoliubov transformations between different positive-frequency splits, and the Shale-Stinespring unitary equivalence criterion.
  - Why stationary spacetimes admit a natural ground state (`W94` Sec. 4.3), whereas time-dependent cosmological spacetimes (FLRW, de Sitter) have no unique particle notion and exhibit gravitational particle creation.
  - **Wavefront sets** $\mathrm{WF}(u) \subset T^*M \setminus \{0\}$: encoding both the location and the cotangent directions of singularities of a distribution, and Hörmander's criterion for multiplying distributions.
  - **The Hadamard condition and Radzikowski's theorem:** equivalence between the geometric short-distance Hadamard expansion of $\omega_2(x, y)$ and the microlocal spectrum condition $\mathrm{WF}(\omega_2) = \{ (x, k_x; y, -k_y) : (x, k_x) \sim (y, k_y),\, k_x \triangleright 0 \}$ (singularities propagate along null geodesics with positive frequency only).
- **Active work:**
  - Compute the wavefront set of $\delta(x)$ and the Heaviside function $\theta(x)$ on $\mathbb{R}$, and check Hörmander's multiplication criterion on $\theta(x)\cdot\delta(x)$ vs. two distributions whose singular directions do not sum to zero.
  - For a free scalar field in a spatially flat FLRW universe (`C5`) that is static in the asymptotic past and future, compute the Bogoliubov coefficients $\alpha_k, \beta_k$ conceptually and derive the expected number of created particles $\langle N_k \rangle = |\beta_k|^2$.
  - Explain why a Hadamard state is the curved-spacetime analogue of "short-distance behavior matching the Minkowski vacuum" and why non-Hadamard states have divergent energy densities.
  - **Computational / visual (two-part lab):** (a) *Wavefront set:* take a 2D light-cone edge $\theta(t - |x|)$, multiply by a smooth Gaussian bump localized at a point $p$ on the edge, take the 2D FFT, and plot $|\widehat{\chi u}(k_t, k_x)|$ on a log scale to watch slow decay concentrate strictly along the normal covector direction in $\mathrm{WF}(u)$. (b) *Gravitational particle creation:* solve the 1D mode ODE $\ddot{\chi}_k + \omega_k(\eta)^2 \chi_k = 0$ across a smooth $\tanh$ expansion $a(\eta)$ in conformal time and plot the resulting created particle spectrum $|\beta_k|^2$ vs. $k$.
- **Milestone checkpoint:** You can explain the geometric meaning of wavefront sets, state Radzikowski's microlocal characterization of Hadamard states, and explain why particle number is state- and observer-dependent in curved spacetime.

#### C19: The Unruh effect and Hawking radiation

- **Prerequisites:** `C8`, `C18`.
- **Reading:** `W94` Ch. 5 (The Unruh Effect) and Ch. 7 (The Hawking Effect); `W` Ch. 14 as a concise cross-check.
- **Core structures and results:**
  - Rindler coordinates on the right wedge of Minkowski space, boost Killing vector, Rindler vs. Minkowski vacua, Bogoliubov transformation, and the Unruh temperature $T_U = \frac{a}{2\pi}$.
  - KMS (Kubo-Martin-Schwinger) characterization of thermal equilibrium states in algebraic QFT (Bisognano-Wichmann theorem, conceptually).
  - Gravitational collapse to a Schwarzschild black hole, tracing modes backward through the collapsing geometry near the horizon, exponential redshift, and the Hawking thermal spectrum at $T_H = \frac{\kappa}{2\pi} = \frac{1}{8\pi M}$.
  - Comparison of the three canonical states on eternal Schwarzschild spacetime: Boulware, Unruh, and Hartle-Hawking states (and where each is Hadamard).
  - Completion of classical black hole mechanics (`C8`) into genuine thermodynamics: Bekenstein-Hawking entropy $S_{BH} = \frac{A}{4G}$ and the generalized second law.
- **Active work:**
  - Derive the Rindler metric from Minkowski space, identify the boost Killing field and its surface gravity $\kappa = a$, and verify how restricting the Minkowski vacuum to the right Rindler wedge yields a thermal (KMS) state at $T_U = \frac{a}{2\pi}$.
  - Follow `W94` Ch. 7 to derive the logarithmic phase accumulation of modes peeling off the event horizon of a collapsing black hole and obtain the Planckian spectrum at $T_H = \frac{\kappa}{2\pi}$.
  - Compare the physical behavior and regularity (Hadamard property) of the Boulware, Unruh, and Hartle-Hawking states at the future horizon, past horizon, and spatial infinity.
  - **Computational / visual:** Plot the Rindler wedge (hyperbolas of constant acceleration and lines of constant Rindler time inside Minkowski space), and plot the exponential peeling of outgoing null rays near a Schwarzschild horizon alongside the Planckian Hawking spectrum $|\beta_\omega|^2 = (e^{2\pi\omega/\kappa} - 1)^{-1}$ across different black hole masses.
- **Milestone checkpoint:** You can derive the Unruh and Hawking temperatures from QFTCS, explain both effects cleanly in the algebraic/KMS language, and connect Hawking radiation to black hole thermodynamics.

#### C20: Renormalized stress-energy tensor, trace anomaly, and semiclassical gravity

- **Prerequisites:** `C14`, `C18`, `C19`.
- **Reading:** `W94` Sec. 4.6 (The Stress-Energy Tensor) and Sec. 4.7 (Other Linear Fields, brief read); `HW` (`arXiv:1401.2026`, sections on Wick polynomials, stress-energy renormalization, and trace anomaly).
- **Core structures and results:**
  - Why $\langle T_{\mu\nu}(x) \rangle$ is quadratically/quartically UV-divergent in the coincidence limit $y \to x$.
  - **Hadamard point-splitting:** subtracting the state-independent local Hadamard parametrix $H(x, y)$ from $\omega_2(x, y)$ before taking $y \to x$, leaving a smooth, finite expectation value.
  - **Wald's uniqueness axioms** for $\langle T_{\mu\nu} \rangle$ (covariant conservation, causality/locality, agreement with normal ordering in Minkowski space) and the exact finite renormalization ambiguity (local conserved curvature tensors obtained by varying $\int (\alpha R^2 + \beta R_{\mu\nu}R^{\mu\nu})\sqrt{-g}\, d^4x$).
  - **The conformal (trace) anomaly:** why enforcing $\nabla^\mu \langle T_{\mu\nu} \rangle = 0$ forces $\langle T^\mu{}_\mu \rangle \neq 0$ even for a classically conformally invariant field.
  - The semiclassical Einstein equation $G_{\mu\nu} = 8\pi G \langle T_{\mu\nu} \rangle$, black hole evaporation backreaction, and why semiclassical gravity fails when metric fluctuations become large.
- **Active work:**
  - Verify that subtracting a symmetric, state-independent local Hadamard bidistribution $H(x, y)$ makes the difference of $\langle T_{\mu\nu} \rangle$ between any two Hadamard states completely finite and unambiguous.
  - Explain how the local curvature counterterms in Wald's uniqueness theorem correspond to higher-derivative terms in the gravitational action (creating a direct bridge to `C21`).
  - Give a concrete physical example where semiclassical gravity breaks down (for example, a macroscopic superposition of two distinct mass distributions).
- **Milestone checkpoint:** You can explain Hadamard point-splitting, state Wald's uniqueness theorem and its local curvature ambiguities, explain the trace anomaly, and diagnose the domain of validity of semiclassical gravity.

---

### Part VI: Effective field theory of quantum gravity (`C21` to `C22`)

Primary spine: **Donoghue (`D12`, `arXiv:1209.3511` and `D22`, `arXiv:2211.09902`)**. Here the metric itself is quantized perturbatively at low energies, uniting GR (`C4`), Wilsonian EFT (`C13`), gauge fixing (`C14`), and higher-curvature counterterms (`C20`).

#### C21: Perturbative gravity, gravitons, and non-renormalizability

- **Prerequisites:** `C4`, `C13`, `C14`, `C20`.
- **Reading:** `D12` (introductory and quantization sections); `D22` (sections on gravitational EFT and power counting).
- **Core structures and results:**
  - Expanding the metric around a background $g_{\mu\nu} = \bar{g}_{\mu\nu} + \kappa h_{\mu\nu}$ (with $\kappa^2 = 32\pi G$), diffeomorphism invariance as a gauge symmetry, harmonic/background-field gauge fixing, and gravitational Faddeev-Popov ghosts.
  - The spin-2 graviton propagator and infinite tower of derivative self-interaction vertices.
  - Power counting: why the negative mass dimension of $\kappa \sim M_{\mathrm{Pl}}^{-1}$ forces new higher-curvature counterterms ($R^2$, $R_{\mu\nu}R^{\mu\nu}$, $R^3$, ...) at every loop order (Goroff-Sagnotti at two loops in pure gravity).
  - Organizing the general covariant gravitational effective action in a derivative expansion $S_{\mathrm{eff}} = \int d^4x \sqrt{-g} \left[ -\Lambda + \frac{2}{\kappa^2} R + c_1 R^2 + c_2 R_{\mu\nu}R^{\mu\nu} + \dots \right]$.
- **Active work:**
  - Perform the dimensional power-counting argument for a graviton loop diagram with $L$ loops and show that each additional loop increases the number of derivatives in the required counterterm by two.
  - Derive the de Donder gauge-fixed quadratic action for $h_{\mu\nu}$ around Minkowski space and read off the tensor structure of the graviton propagator.
  - Explain why the $c_1 R^2 + c_2 R_{\mu\nu}R^{\mu\nu}$ terms appearing here are the exact same local curvature terms that appeared as renormalization ambiguities of $\langle T_{\mu\nu} \rangle$ in `C20`.
- **Milestone checkpoint:** You can expand GR perturbatively as a gauge theory of spin-2 gravitons, prove by power counting why it is perturbatively non-renormalizable, and organize the gravitational effective action by energy scales.

#### C22: Low-energy quantum gravitational predictions and limits of EFT

- **Prerequisites:** `C21`.
- **Reading:** `D12` (gravitational scattering and quantum potential sections); `D22` (low-energy predictions and UV completion outlook).
- **Core structures and results:**
  - Separation of scales in gravitational loops: UV-divergent **local** terms (polynomials in $q^2$, absorbed into the unknown coefficients $c_i$ of higher-curvature operators) vs. UV-finite **non-analytic** terms (such as $\sqrt{-q^2}$ and $\ln(-q^2)$ from massless graviton/photon propagation over long distances).
  - Unambiguous, model-independent quantum gravitational predictions: the leading quantum correction to the Newtonian potential $V(r) = -\frac{G m_1 m_2}{r}\left(1 + 3\frac{G(m_1+m_2)}{r c^2} + \frac{41}{10\pi}\frac{G\hbar}{r^2 c^3}\right)$ (understanding its structure and origin from $\ln(-q^2)$ loops, not memorizing numerical prefactors).
  - Conceptual comparison of semiclassical gravity (`C20`) vs. perturbative EFT of quantum gravity (`C21` to `C22`), and where EFT breaks down ($E \sim M_{\mathrm{Pl}}$, black hole interiors, nonperturbative information puzzles).
- **Active work:**
  - Compute the 3D Fourier transform of the non-analytic momentum-space terms $1/\mathbf{q}^2$, $1/|\mathbf{q}|$, and $\ln(\mathbf{q}^2/\mu^2)$ to verify they produce the $1/r$ (Newtonian), $1/r^2$ (classical post-Newtonian), and $1/r^3$ (quantum $\hbar G/r^3$) terms in $V(r)$, whereas analytic terms $c_0 + c_1 \mathbf{q}^2$ produce only contact terms $\delta^{(3)}(\mathbf{r})$ and $\nabla^2\delta^{(3)}(\mathbf{r})$.
  - Explain why any UV completion of quantum gravity (string theory, holography, or another approach) must reproduce the exact same long-distance $\ln(-q^2)$ quantum correction at energies $E \ll M_{\mathrm{Pl}}$.
  - Write a 1-page synthesis contrasting what is solved by QFTCS + EFT of gravity and what genuinely requires a UV-complete theory of quantum gravity.
  - **Computational / visual:** Numerically compute the 3D radial Fourier transform (via discrete sine transform) of a UV-regulated analytic term $e^{-q^2/\Lambda^2}$ vs. the non-analytic loop term $e^{-q^2/\Lambda^2}\ln(q^2/\mu^2)$, plotting on a log-log scale how analytic terms decay rapidly near $r \sim \Lambda^{-1}$ (contact terms) while $\ln(q^2)$ produces a clean, cutoff-independent $1/r^3$ long-distance tail.
- **Milestone checkpoint:** You can distinguish UV-sensitive counterterms from model-independent long-distance quantum gravity predictions and state precisely where EFT stops and UV quantum gravity begins.

---

## 3. Optional capstone synthesis

Whenever you finish Part V or Part VI, pick one synthesis project and write a self-contained 8 to 12 page mathematical-physics exposition (definitions, main theorems with hypotheses, derivations, physical interpretation, and limitations). Treat this as a capstone milestone with no fixed deadline.

1. **Free quantum scalar field on curved spacetime:** Construct the theory end to end from a globally hyperbolic spacetime $(M, g)$ through causal propagators, covariant symplectic phase space, CCR algebra, GNS representations, and Radzikowski's Hadamard condition.
2. **Unruh effect, Hawking radiation, and black hole thermodynamics:** Connect Killing horizons and surface gravity (`C8`) to Rindler KMS states and black hole evaporation (`C19`), comparing the Boulware, Unruh, and Hartle-Hawking states.
3. **Stress-energy renormalization and the trace anomaly:** Present Hadamard point-splitting, Wald's uniqueness axioms, the emergence of higher-curvature ambiguities, and the conformal anomaly on curved backgrounds (`C20`).
4. **Gravity as a quantum effective field theory:** Derive the structure of the graviton propagator, power counting, higher-curvature counterterms, and the separation of local vs. non-analytic loop effects in the quantum-corrected Newtonian potential (`C21` to `C22`).

---

## 4. Appendix: Staged further study

Once the core checkpoints are complete (or whenever a specific question grabs you), use these staged tracks. Each lists how it connects to the QFT + GR intersection, which core checkpoints unlock it, and verified starting references.

### Track A: Conformal field theory (2D and higher-dimensional CFT)

- **Connection to QFT + GR:** Conformal symmetry governs RG fixed points, Weyl/trace anomalies on curved backgrounds (`C20`), 2D models of Hawking radiation, worldsheet string theory (Track C), and the boundary side of AdS/CFT holography (Track B).
- **Unlocked after:** `C13`, `C14` (plus `C6` for conformal geometry).
- **Verified starting references:**
  - Paul Ginsparg, "Applied Conformal Field Theory" (Les Houches 1988). `[open access]` <https://arxiv.org/abs/hep-th/9108028> (2D CFT, Virasoro algebra, central charge, modular invariance).
  - David Simmons-Duffin, "TASI Lectures on the Conformal Bootstrap" (2016). `[open access]` <https://arxiv.org/abs/1602.07982> (modern $d \ge 3$ CFT, radial quantization, OPE, conformal blocks).
  - Philippe Di Francesco, Pierre Mathieu, and David Sénéchal, *Conformal Field Theory* (Springer, 1997). `[book]` (comprehensive reference).

### Track B: Holography (AdS/CFT) and black hole information

- **Connection to QFT + GR:** Arguably the deepest nonperturbative bridge between quantum gravity and QFT, connecting bulk gravity on Anti-de Sitter space to a boundary CFT, and reframing black hole entropy (`C8`, `C19`) via quantum entanglement and the Page curve.
- **Unlocked after:** `C6`, `C19`, and Track A (basic CFT).
- **Verified starting references:**
  - Daniel Harlow, "Jerusalem Lectures on Black Holes and Quantum Information," *Rev. Mod. Phys.* 88 (2016), 015002. `[open access]` <https://arxiv.org/abs/1409.1231> (black hole information paradox, entanglement, firewalls, holography).
  - João Penedones, "TASI lectures on AdS/CFT" (2016). `[open access]` <https://arxiv.org/abs/1608.04948> (QFT in AdS, embedding space, bulk-boundary dictionary).

### Track C: String theory (starting with worldsheet Einstein equations)

- **Connection to QFT + GR:** One of the most striking derivations at the QFT/GR intersection is obtaining the vacuum Einstein field equations $R_{\mu\nu} = 0$ from requiring 1-loop Weyl invariance ($\beta^G_{\mu\nu} = 0$) of the 2D string worldsheet sigma model.
- **Unlocked after:** `C4`, `C13`, `C14`, and 2D CFT basics (Track A).
- **Verified starting references:**
  - David Tong, "Lectures on String Theory" (Cambridge Part III, 2009). `[open access]` <https://arxiv.org/abs/0908.0333> (compact, high-yield path through the bosonic string to the worldsheet beta-function derivation of Einstein's equations).
  - Joseph Polchinski, *String Theory*, Vols. 1 and 2 (Cambridge University Press, 1998). `[book]` (full treatment including superstrings and D-branes).

### Track D: Perturbative algebraic QFT (pAQFT) and the BV formalism

- **Connection to QFT + GR:** Extends Part IV and Part V from free fields to *interacting* QFT and perturbative gauge/gravity theories on general curved spacetimes using Epstein-Glaser causal perturbation theory, deformation quantization, and Batalin-Vilkovisky (BV) cohomology.
- **Unlocked after:** `C14`, `C17`, `C18`, `C20`, `C21`.
- **Verified starting references:**
  - Stefan Hollands and Robert M. Wald, "Quantum fields in curved spacetime," *Physics Reports* 574 (2015), interacting QFTCS sections. `[open access]` <https://arxiv.org/abs/1401.2026>
  - Kasia Rejzner, *Perturbative Algebraic Quantum Field Theory: An Introduction for Mathematicians* (Springer, 2016). `[book]`
  - Christian Gérard, *Microlocal Analysis of Quantum Fields on Curved Spacetimes* (EMS, 2019). `[open access preprint]` <https://arxiv.org/abs/1901.10175>

### Track E: Deeper pure mathematics (PDEs, microlocal analysis, symplectic geometry, operator algebras, topology)

- **Connection to QFT + GR:** Fills in the hard analytic proofs and deeper geometric structures intentionally bypassed in the core track.
- **Unlocked after:** Any corresponding core checkpoint (`C2`, `C10`, `C16`, `C17`, `C18`).
- **Verified starting references:**
  - Hyperbolic PDE existence proofs (normally hyperbolic operators, Hadamard parametrix, and Riesz distributions): Christian Bär, Nicolas Ginoux, and Frank Pfäffle, *Wave Equations on Lorentzian Manifolds and Quantization* (EMS, 2007). `[open access]` <https://arxiv.org/abs/0806.1036>
  - Exhaustive smooth and Lorentzian geometry references: John M. Lee, *Introduction to Smooth Manifolds*, 2nd edition (Springer, 2013) and *Introduction to Riemannian Manifolds*, 2nd edition (Springer, 2018); Barrett O'Neill, *Semi-Riemannian Geometry with Applications to Relativity* (Academic Press, 1983). `[book]`
  - Mathematician's survey of QFT: Gerald B. Folland, *Quantum Field Theory: A Tourist Guide for Mathematicians* (AMS, 2008). `[book]`
  - Sobolev spaces and microlocal analysis: `S` Ch. 8; Lars Hörmander, *The Analysis of Linear Partial Differential Operators*, Vol. I (Springer). `[book]`
  - Symplectic geometry: Ana Cannas da Silva, *Lectures on Symplectic Geometry* (Springer, LNM 1764). `[book]`
  - Operator algebras and advanced AQFT: Rudolf Haag, *Local Quantum Physics*, 2nd edition (Springer, 1996). `[book]`
  - Gauge-theory and topology intuition: John Baez and Javier Muniain, *Gauge Fields, Knots and Gravity* (World Scientific, 1994). `[book]`

### Track F: Nonperturbative and canonical quantum gravity

- **Connection to QFT + GR:** Explores background-independent quantization starting from the Hamiltonian/ADM formulation (`C7`) and connection variables (`C3`).
- **Unlocked after:** `C3`, `C7`, `C9`.
- **Verified starting references:**
  - Carlo Rovelli, *Quantum Gravity* (Cambridge University Press, 2004). `[book]`

---

## 5. Maintenance notes and changelog

### Maintenance notes

- Preserve the central progression (geometry -> GR -> QFT -> AQFT -> QFTCS -> EFT of quantum gravity) and the geometric/conceptual rigor balance unless study priorities explicitly change.
- Keep the syllabus milestone-based (no rigid calendar), keep book-juggling minimal (one spine per part), and keep computational exercises short, visual, and math-expressive (no forced code on purely axiomatic checkpoints).
- Before adding or modifying any reference, verify edition, exact chapter/section numbering, open-access status, and stable arXiv/DOI links. Never invent chapter or exercise numbers.
- Record substantive revisions in the changelog below.

### Changelog

- **Version 2.2 (21 December 2026):**
  - Integrated 17 short, math-expressive Python visualization and symbolic-check exercises (`numpy`, `scipy`, `sympy`, `matplotlib`) directly into the core checkpoint trajectory (`C1` to `C7`, `C9` to `C13`, `C15`, `C17` to `C19`, `C22`) to support visual learning, while keeping purely axiomatic or power-counting checkpoints pen-and-paper.
  - Updated study method guidance to reflect the hybrid Markdown + scratch-paper/tablet + short Python script workflow.
- **Version 2.1 (21 December 2026):**
  - Replaced inherited "classic" math-dept/tourist texts in the core library with tighter pedagogical fits for a returning physics PhD at ~2 hr/week: Loring Tu (`Tu`, *An Introduction to Manifolds*) for Lee, Anthony Duncan (`Du`, *The Conceptual Framework of Quantum Field Theory*) for Folland, and David Tong's open-access GR notes (`TG`) as an optional warmer refresher alongside Wald in `C4` to `C5`.
  - Moved Lee, O'Neill, Folland, and Bär-Ginoux-Pfäffle into Further Study (Track E) to keep the core shelf lean (7 books + 7 open-access notes/reviews).
  - Recorded learner background details explicitly in "Context and purpose" so the syllabus is fully self-contained for future readers or agents.
- **Version 2.0 (21 December 2026):**
  - Replaced the rigid 52-week, 6 to 8 hr/week schedule with 22 self-paced checkpoints (`C1` to `C22`) tailored to ~2 hr/week variable cadence, plus low-frequency study habits and diagnostic skip-ahead checks for Parts I to III.
  - Eliminated duplication between geometric foundations and GR, and moved functional analysis and distributions just-in-time to the start of Part III (`C10`).
  - Filled core blindspots: principal bundles and gauge connections (`C3`), symplectic/covariant phase space (`C2`, `C11`, `C17`), classical black hole mechanics (`C8`), tetrads and spinors on curved spacetime (`C9`), Haag's theorem via the van Hove model (`C12`), Wilsonian EFT (`C13`), BRST and trace anomalies (`C14`, `C20`), and a wavefront-set primer (`BDH` in `C18`).
  - Added Wald (1994) (`W94`) and Hollands & Wald (`HW`, `arXiv:1401.2026`) as the Part V spine, re-scoping `BGP` to theorem statements and causal propagator structure so technical PDE existence proofs do not stall progress.
  - Fixed all off-by-one chapter references to Folland (`F` Ch. 1 to 8), replaced Gérard's personal-site URL with `arXiv:1901.10175`, added verified arXiv links for `BGP`, `D22`, `B`, `BDH`, `HW`, and all Further Study tracks.
  - Relegated pAQFT/BV, CFT, AdS/CFT, string theory, deeper pure mathematics, and canonical quantum gravity to a staged Further Study appendix keyed to core checkpoint prerequisites.
  - Replaced the verbose AI agent prompt (former Section 6) with concise maintenance notes and cleaned up Markdown list formatting.
- **Version 1.0 (24 November 2026):** Initial 52-week draft covering differential geometry, GR, QFT, AQFT, QFTCS, and optional perturbative/algebraic quantum gravity.
