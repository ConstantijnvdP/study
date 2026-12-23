# Quantum Gravity Self-Study Syllabus

## General Relativity, Quantum Field Theory, QFT on Curved Spacetime, and Beyond

- **Pacing**: Self-paced and milestone-based (~2 hours per week as a rough, variable baseline; no fixed calendar deadlines).
- **Level**: Graduate mathematical physics, designed for a physics PhD returning to GR and QFT with rusty spots.
- **Pedagogy**: Physics intuition first to spark momentum, with pure-math precision woven in throughout rather than front-loaded.

## Context and Purpose

This syllabus rebuilds general relativity (GR) and quantum field theory (QFT) from a geometric and mathematical-physics foundation to reach their intersection: **QFT on curved spacetime (QFTCS)**, **semiclassical gravity**, and two parallel capstone branches beyond it: **effective field theory (EFT) of quantum gravity** and **2D conformal field theory (CFT) with a bridge to string theory**.

It assumes graduate physics maturity (intro GR, graduate scalar QFT with renormalization, some self-taught gauge theory and supersymmetry, strong statistics and Python background) while allowing for rust. Every stage pairs physical intuition with mathematical rigor so that nothing stays a black box, without bogging down in long PDE existence proofs. Short, math-expressive Python labs (`numpy`, `scipy`, `sympy`, `matplotlib`) are integrated directly into the checkpoints wherever computation illuminates geometry, singularities, sampling, or mode dynamics.

### Guiding Architecture

The syllabus uses an **intuition-then-rigor spiral**, especially at the heart of QFTCS:

1. Build geometric intuition (`Baez & Muniain`) and anchor it in manifold and principal-bundle rigor (`Lee`, `Hamilton`), with a short symplectic taster upfront (`Hall`).
2. Rebuild GR geometrically (`Tong GR`, `Hartman`, `Wald GR`), including curved-space spinors so the syllabus is not limited to scalar fields.
3. Build the analytic backbone of quantum physics (`Hall` on unbounded operators, `Strichartz` on distributions), then refresh and upgrade core QFT through scalar, Yukawa, and Abelian QED (`Schwartz`, `Duncan`, `Tong SFT`, `Laine & Vuorinen`, `Burgess`), keeping non-Abelian Yang-Mills and BRST (`N1`) cleanly decoupled from the QFTCS spine.
4. **The QFTCS spiral**: First experience particle creation, Unruh radiation, Hawking radiation, and Euclidean black hole entropy through hands-on calculations (`Mukhanov & Winitzki`, `Jacobson`, `Hartman`). Once you feel why Fock space fails, step into **Algebraic QFT** (`Fewster & Rejzner`), then return to QFTCS at full microlocal and algebraic rigor (`Wald 94`, `Hollands & Wald`, `Brouder-Dang-Hélein`) for causal propagators, wavefront sets, Hadamard states, KMS thermodynamics, and stress-tensor renormalization.
5. Choose either or both parallel capstones after QFTCS: **EFT of Quantum Gravity** (`Donoghue`) and **2D CFT / Worldsheet String Bridge** (`Tong`, `Ginsparg`).

## Dependency Map

```mermaid
flowchart TD
    P1["Part I: Geometry, Forms, Symplectic Taster, Bundles (C1-C3)"]
    P2["Part II: Global GR, Black Holes, and Spinors (C4-C8)"]
    P3["Part III: Operators, Distributions, and Core QFT - Scalar, Yukawa, QED (C9-C13)"]
    P4["Part IV: QFTCS I - Bogoliubov, Unruh, Hawking (C14-C15)"]
    P5["Part V: Algebraic QFT - GNS, Haag-Kastler, Reeh-Schlieder (C16-C17)"]
    P6["Part VI: QFTCS II - Microlocal, KMS, Stress Tensor (C18-C20)"]
    MNA["Standalone Module: Non-Abelian Yang-Mills and BRST (N1)"]
    P7["Part VII (Branch A): EFT of Quantum Gravity (C21-C22)"]
    P8["Part VIII (Branch B): 2D CFT and String Bridge (C23-C24)"]

    P1 --> P2
    P1 --> P3
    P2 --> P4
    P3 --> P4
    P4 --> P5
    P5 --> P6
    P3 --> MNA
    P6 --> P7
    P6 --> P8
    MNA --> P7
    MNA --> P8
```

Parts II and III can be taken in either order (or alternated) after Part I. The standalone Non-Abelian Yang-Mills and BRST module (`N1`) is decoupled from the QFTCS core: take it right after Part III if you want the Lie-group and bundle payoff early, or defer it until before Part VII or Part VIII. Parts VII and VIII are independent after Part VI and `N1`.

### Learning Objectives

By completing the core checkpoints (`C1` to `C20`), the standalone non-Abelian gauge module (`N1`), and chosen capstone branches (`C21` to `C24`), you should be able to:

1. Work comfortably with smooth manifolds, differential forms, principal bundles, connections, curvature, and symplectic manifolds.
2. Formulate GR geometrically, including global hyperbolicity, Penrose diagrams, singularity theorems, classical black hole mechanics, and curved-space spinors via tetrads and spin structures.
3. Frame core QFT (scalar, Yukawa, and QED) using unbounded self-adjoint operators, distributions, covariant phase space, Haag's theorem, Wilsonian RG and EFT, Euclidean thermal QFT, Ward identities, and quantum anomalies, and extend gauge quantization to non-Abelian Yang-Mills, Faddeev-Popov ghosts, and BRST (`N1`).
4. Derive particle creation, the Unruh effect, Hawking radiation, and Bekenstein-Hawking entropy concretely via both Bogoliubov modes and Euclidean periodicity.
5. Explain algebraic QFT (observable algebras, states, GNS construction, Weyl algebras, Haag-Kastler axioms, and Reeh-Schlieder vacuum entanglement).
6. Follow the rigorous construction of QFT on a globally hyperbolic spacetime: causal propagators, wavefront sets, Radzikowski's microlocal Hadamard condition, KMS thermal states, Hadamard point-splitting for $\langle T_{\mu\nu} \rangle$, the trace anomaly, and semiclassical gravity.
7. *(Branch A)* Quantize GR perturbatively as a low-energy EFT and separate UV counterterms from model-independent long-distance quantum gravitational predictions.
8. *(Branch B)* Work with 2D CFT (radial quantization, OPEs, Virasoro algebra, central charge $c$) and see how worldsheet Weyl invariance yields $D = 26$ and Einstein's equations $R_{\mu\nu} = 0$.

### Study Habits for Variable Self-Study

- **Lead with intuition, then lock in rigor**: Read the intuition lead for each checkpoint first to build momentum; then read the rigor anchor for definitions, theorem hypotheses, and key derivations. Treat long analytic PDE existence proofs as black boxes unless curiosity pulls you in.
- **End-of-session re-entry note**: Spend the last 5 minutes of every session writing 3 lines in your notes: where you stopped, the next derivation or question to tackle, and the exact section or page to open next time.
- **Use diagnostics freely**: Parts II and III begin with diagnostic checks. If a topic comes back cleanly on scratch paper, skim it; if it feels rusty, work through it in full.
- **Single concise notebook**: Keep distilled notes in plain Markdown with `$...$` math (for example, `notes/c01.md`) alongside scratch derivations on paper or tablet.
- **Short Python labs as intuition checks**: Most checkpoints include a focused Python script (typically 20 to 40 lines using `numpy`, `scipy`, `sympy`, and `matplotlib`). Purely axiomatic or power-counting checkpoints stay pen-and-paper.

---

## Core Reference Library

Each entry is tagged `[book]` or `[open access]`. Read selectively according to the chapter citations below; no book is meant to be read cover to cover.

### Geometry and General Relativity

- **BM:** John C. Baez and Javier P. Muniain, *Gauge Fields, Knots and Gravity* (World Scientific, 1994). `[book]`
- **Lee:** John M. Lee, *Introduction to Smooth Manifolds*, 2nd edition (Springer, GTM 218, 2013). `[book]`
- **HM:** Mark J. D. Hamilton, *Mathematical Gauge Theory: With Applications to the Standard Model of Particle Physics* (Springer, Universitext, 2017). `[book]`
- **TG:** David Tong, "Lectures on General Relativity" (Cambridge Part III). `[open access]` <https://www.damtp.cam.ac.uk/user/tong/gr.html>
- **Hart:** Thomas Hartman, "Lectures on Quantum Gravity and Black Holes" (Cornell). `[open access]` <http://www.hartmanhep.net/topics2015/gravity-lectures.pdf>
- **W:** Robert M. Wald, *General Relativity* (University of Chicago Press, 1984). `[book]`

### Analysis, Mathematical QFT, RG, and Thermal QFT

- **H:** Brian C. Hall, *Quantum Theory for Mathematicians* (Springer, GTM 267, 2013). `[book]`
- **S:** Robert S. Strichartz, *A Guide to Distribution Theory and Fourier Transforms* (World Scientific, 2003). `[book]`
- **Schw:** Matthew D. Schwartz, *Quantum Field Theory and the Standard Model* (Cambridge University Press, 2014). `[book]` *(Used selectively for Ch. 7 to 8, Ch. 10, and optional QED intuition in Ch. 14 and Ch. 16; easy to borrow if you want a leaner shelf.)*
- **Du:** Anthony Duncan, *The Conceptual Framework of Quantum Field Theory* (Oxford University Press, 2012). `[book]`
- **TSFT:** David Tong, "Lectures on Statistical Field Theory" (Cambridge Part III). `[open access]` <https://www.damtp.cam.ac.uk/user/tong/sft.html>
- **LV:** Mikko Laine and Aleksi Vuorinen, "Basics of Thermal Field Theory" (2016/2022). `[open access]` <https://arxiv.org/abs/1701.01554>
- **B:** Cliff P. Burgess, "Introduction to Effective Field Theory," *Annu. Rev. Nucl. Part. Sci.* 57 (2007), 329 to 362. `[open access]` <https://arxiv.org/abs/hep-th/0701053>

### QFT on Curved Spacetime and Algebraic QFT

- **MW:** Viatcheslav Mukhanov and Sergei Winitzki, *Introduction to Quantum Effects in Gravity* (Cambridge University Press, 2007). `[book]`
- **Jac:** Ted Jacobson, "Introduction to Quantum Fields in Curved Spacetime and the Hawking Effect" (2004). `[open access]` <https://arxiv.org/abs/gr-qc/0308048>
- **FR:** Christopher J. Fewster and Kasia Rejzner, "Algebraic Quantum Field Theory: An Introduction" (2019). `[open access]` <https://arxiv.org/abs/1904.04051>
- **W94:** Robert M. Wald, *Quantum Field Theory in Curved Spacetime and Black Hole Thermodynamics* (University of Chicago Press, 1994). `[book]`
- **HW:** Stefan Hollands and Robert M. Wald, "Quantum fields in curved spacetime," *Physics Reports* 574 (2015), 1 to 35. `[open access]` <https://arxiv.org/abs/1401.2026>
- **BDH:** Christian Brouder, Nguyen Viet Dang, and Frédéric Hélein, "A smooth introduction to the wavefront set," *J. Phys. A* 47 (2014), 443001. `[open access]` <https://arxiv.org/abs/1404.1778>

### Capstone Branches (All Open Access)

- **D12:** John F. Donoghue, "The Effective Field Theory Treatment of Quantum Gravity" (2012). `[open access]` <https://arxiv.org/abs/1209.3511>
- **D22:** John F. Donoghue, "Quantum General Relativity and Effective Field Theory," in *Handbook of Quantum Gravity* (Springer, 2023). `[open access]` <https://arxiv.org/abs/2211.09902>
- **TSt:** David Tong, "Lectures on String Theory" (Cambridge Part III, 2009). `[open access]` <https://arxiv.org/abs/0908.0333>
- **Gin:** Paul Ginsparg, "Applied Conformal Field Theory" (Les Houches 1988). `[open access]` <https://arxiv.org/abs/hep-th/9108028>

---

## Self-Paced Checkpoints (`C1` to `C24`, plus `N1`)

### Part I: Geometric Foundations (`C1` to `C3`)

Build coordinate-free differential geometry by starting from Maxwell, Yang-Mills, and gravity intuition, then locking in exact manifold, form, and bundle definitions alongside a short symplectic taster.

#### C1: Smooth Manifolds, Vector Fields, Flows, and Lie Derivatives

- **Prerequisites:** None.
- **Intuition lead:** `BM` Part I, Ch. 1 to 3 (Maxwell's equations motivation, manifolds, vector fields).
- **Rigor anchor:** `Lee` Ch. 1 to 3 (smooth manifolds, smooth maps, tangent vectors), Ch. 8 and 9 (vector fields, integral curves, flows, Lie derivatives; skip heavy analytic proofs); `W` Ch. 2 (manifolds and abstract index notation) and App. C (maps of manifolds, Lie derivatives, and Killing fields); `HM` Ch. 4 (vector bundle basics).
- **Core structures and results:**
  - Smooth manifolds, atlases, smooth maps, diffeomorphisms, and submanifolds.
  - Tangent and cotangent bundles ($TM$, $T^*M$), general vector bundles, sections, tensor bundles, and Wald's abstract index notation.
  - Pushforwards, pullbacks, integral curves, flows, Lie brackets $[X, Y]$, and Lie derivatives $\mathcal{L}_X$ of tensor fields.
- **Active work:**
  - Verify that the commutator $[X, Y]$ of two derivations is a derivation, and show it equals $\mathcal{L}_X Y$.
  - Derive the transformation of a $(0, 2)$ tensor field (such as a metric) under a one-parameter family of diffeomorphisms and show that $\mathcal{L}_X g = 0$ defines a Killing vector.
  - Work 3 to 4 short inline exercises from `BM` Part I Ch. 2 to 3.
  - **Python lab:** Choose two non-commuting vector fields on $\mathbb{R}^2$ or $S^2$ (for example, generators of rotations about the $x$ and $y$ axes), integrate their flows forward and backward around a small square of side $\epsilon$, and plot the non-closure vector against $\epsilon^2 [X, Y]$.
- **Milestone checkpoint:** You can distinguish intrinsic manifold structure from coordinate choices, work comfortably in abstract index notation, and explain Lie derivatives as infinitesimal diffeomorphisms.

#### C2: Differential Forms, Stokes' Theorem, and a Symplectic Taster

- **Prerequisites:** `C1`.
- **Intuition lead:** `BM` Part I, Ch. 4 and 5 (differential forms, Hodge star, rewriting Maxwell's equations; skim Ch. 6 de Rham cohomology for flavor).
- **Rigor anchor:** `Lee` Ch. 11 (cotangent bundle), Ch. 14 (differential forms), and Ch. 15 to 16 (orientations, integration, generalized Stokes' theorem); `H` Ch. 21 (compact symplectic taster on Hamiltonian mechanics on manifolds; rigorous infinite-dimensional covariant phase space arrives in `C10` and `C18`).
- **Core structures and results:**
  - Exterior algebra, differential $k$-forms, exterior derivative $d$ ($d^2 = 0$), pullback of forms, interior product, and Cartan's magic formula $\mathcal{L}_X = d \circ \iota_X + \iota_X \circ d$.
  - Orientation, integration on manifolds, and Stokes' theorem $\int_M d\omega = \int_{\partial M} \omega$.
  - Symplectic taster: symplectic manifolds $(P, \Omega)$, canonical 2-form on $T^*Q$, Hamiltonian vector fields, Poisson brackets, and Liouville's theorem.
- **Active work:**
  - Write Maxwell's equations as $dF = 0$ and $d\star F = \star J$, check gauge invariance $A \mapsto A + d\lambda$, and deduce charge conservation from $d^2 = 0$.
  - Show that $\theta = p_i dq^i$ on $T^*Q$ is coordinate-independent, compute $\Omega = -d\theta$, derive Hamilton's equations from $\iota_{X_H}\Omega = dH$, and prove Liouville's theorem ($\mathcal{L}_{X_H}\Omega = 0$) in two lines using Cartan's magic formula.
  - **Python lab:** Evolve a small cloud of initial conditions for a nonlinear pendulum using a symplectic integrator (leapfrog / Störmer-Verlet) vs. explicit Euler, and plot phase-space area over time to visualize $\mathcal{L}_{X_H}\Omega = 0$.
- **Milestone checkpoint:** You can manipulate differential forms fluently, understand why $d$ and $\mathcal{L}_X$ need no metric, and have a clean geometric feel for symplectic phase space.

#### C3: Principal Bundles, Connections, and Gauge Geometry

- **Prerequisites:** `C1`, `C2`.
- **Intuition lead:** `BM` Part II, Ch. 1 to 3 (symmetry, bundles and connections, curvature and Yang-Mills; skip Ch. 4 and 5 on knots) and Part III, Ch. 1 to 3 (semi-Riemannian geometry, Einstein's equation, GR Lagrangians; skip Ch. 4 and 5).
- **Rigor anchor:** `HM` Ch. 1 to 2 (Lie groups/algebras as needed), Ch. 4 (principal and associated fibre bundles), and Ch. 5 (Ehresmann connections, global connection 1-form $\omega$, curvature $\Omega = d\omega + \frac{1}{2}[\omega, \omega]$, Bianchi identity).
- **Core structures and results:**
  - Lie groups, Lie algebras, adjoint action, and group actions on manifolds.
  - Principal $G$-bundles $P \to M$, frame bundles, and associated vector bundles $P \times_\rho V$.
  - Ehresmann connections (horizontal distributions), global connection 1-forms $\omega$, local gauge potentials $A$, gauge transformations, curvature 2-form, and induced covariant derivatives on associated bundles.
- **Active work:**
  - Derive the inhomogeneous gauge transformation law $A' = g^{-1} A g + g^{-1} dg$ by pulling back a global connection 1-form $\omega$ along two local sections.
  - Derive $F = dA + A \wedge A$ and verify it transforms covariantly ($F' = g^{-1} F g$) even though $A$ does not.
  - Explain how a linear connection on $TM$ is a connection on the frame bundle $GL(M)$ (setting up `C4` and spin connections in `C8`).
  - **Python lab:** Numerically parallel-transport a tangent vector around closed spherical triangles on $S^2$ (an $SO(2)$ frame bundle over $S^2$) and plot the holonomy rotation angle against enclosed solid angle ($\int F$).
- **Milestone checkpoint:** You see gauge fields and spacetime connections as the same geometric object (connections on principal bundles) and can derive gauge transformations and curvature from bundle geometry.

---

### Part II: General Relativity, Global Lorentzian Geometry, and Spinors (`C4` to `C8`)

Lead with physical intuition (`Tong GR`, `Hartman`) and anchor in mathematical GR (`Wald GR`, `Hamilton`), building every global geometric tool needed for QFTCS and including curved-space spinors so you are not restricted to scalar fields.

#### Diagnostic Check (Part II)

Try these before starting `C4`:

1. Derive the Bianchi identities from $[\nabla_a, \nabla_b]$ and deduce $\nabla^a G_{ab} = 0$.
2. Sketch the Penrose diagram of maximally extended Schwarzschild spacetime and label the horizons, singularities, and $\mathscr{I}^\pm$.
3. State the definition of a Cauchy hypersurface and give an example of a spacetime that is not globally hyperbolic.
4. Define surface gravity $\kappa$ for a Killing horizon and state the four laws of black hole mechanics.

If (1) and (2) come back smoothly, compress `C4` and `C5` to the GHY boundary term, Rindler/Euclidean periodicity, and FLRW conformal time, and focus on `C6` to `C8`.

#### C4: Lorentzian Geometry, Curvature, Einstein's Equation, and Boundary Terms

- **Prerequisites:** `C1`, `C3`.
- **Intuition lead:** `TG` Ch. 3 to 5 (curvature, Einstein's equation and variational GR, linearized gravity).
- **Rigor anchor:** `W` Ch. 3, Ch. 4, and App. E (Lagrangian formulation).
- **Core structures and results:**
  - Lorentzian metrics, Levi-Civita connection (metric-compatible, torsion-free), parallel transport, and geodesics.
  - Riemann curvature tensor, algebraic and differential Bianchi identities, Ricci tensor, scalar curvature, and geodesic deviation.
  - Einstein's equation, Hilbert stress-energy tensor $T_{\mu\nu} = -\frac{2}{\sqrt{-g}}\frac{\delta S_{\text{matter}}}{\delta g^{\mu\nu}}$, diffeomorphism invariance implying $\nabla^\mu T_{\mu\nu} = 0$, and linearized gravity.
  - Einstein-Hilbert action and the Gibbons-Hawking-York (GHY) boundary term (essential later for the Euclidean black hole action and entropy).
- **Active work:**
  - Prove existence and uniqueness of the Levi-Civita connection (Koszul formula).
  - Vary the Einstein-Hilbert action with respect to $g^{ab}$, isolate the total-derivative term $g^{ab}\delta R_{ab}$, and explain why the GHY boundary term is required for a well-posed variational principle with fixed boundary metric.
  - Derive $T_{\mu\nu}$ for a free scalar field by metric variation and derive linearized Einstein equations in harmonic (de Donder) gauge.
  - **Python lab:** Write a ~25-line `sympy` script taking a symbolic metric $g_{\mu\nu}(x)$ to compute Christoffel symbols, Riemann, Ricci, and Einstein tensors; verify hand calculations on $S^2$ and Schwarzschild.
- **Milestone checkpoint:** You can derive Einstein's equation both geometrically and variationally, explain the GHY boundary term, and linearize GR around a background.

#### C5: Key Spacetimes: Rindler, Schwarzschild, FLRW, and Qualitative Kerr

- **Prerequisites:** `C4`.
- **Intuition lead:** `TG` Ch. 6 (Schwarzschild and qualitative Kerr); `Hart` opening lectures on Rindler space, Schwarzschild, Kruskal-Szekeres, and Euclidean black holes.
- **Rigor anchor:** `W` Ch. 5 (FLRW cosmology), Ch. 6 (Schwarzschild), and Ch. 12 (qualitative Kerr horizon structure; skip heavy Boyer-Lindquist algebra).
- **Core structures and results:**
  - **Rindler space**: uniformly accelerated observers in flat spacetime, boost Killing vector, Rindler horizon, and near-horizon Schwarzschild geometry matching Rindler space.
  - **Schwarzschild**: Birkhoff's theorem, coordinate vs. curvature singularities (Kretschmann scalar), tortoise and Eddington-Finkelstein coordinates, Kruskal-Szekeres maximal extension, and the **Euclidean periodicity trick** (Wick-rotating $t \to -i\tau$ and removing the conical singularity at $r = 2GM$ to find $\beta = 8\pi GM$).
  - **FLRW**: scale factor $a(t)$ and conformal time $\eta$ ($g_{ab} = a(\eta)^2 \eta_{ab}$), preparing cosmological particle creation in `C14`.
  - **Kerr (qualitative)**: stationary vs. static, ergosphere, frame dragging, and the rotating Killing horizon generator $\xi = \partial_t + \Omega_H \partial_\phi$.
- **Active work:**
  - Construct Rindler coordinates in 1+1D Minkowski space, identify the boost Killing vector, and compute its surface gravity.
  - Construct the Kruskal-Szekeres extension of Schwarzschild, check regularity at $r = 2GM$, and derive $\beta = 8\pi GM$ by removing the Euclidean conical singularity.
  - Rewrite spatially flat FLRW in conformal time $\eta$ to verify conformal flatness.
  - **Python lab:** Plot future light cones tilting across $r = 2M$ (in $G = 1$ units) in Schwarzschild vs. Eddington-Finkelstein and Kruskal-Szekeres coordinates, and numerically integrate null and timelike geodesics (including the photon sphere at $r = 3M$ and an infalling trajectory crossing the horizon).
- **Milestone checkpoint:** You can analyze the symmetries, causal structure, and near-horizon geometry of the Rindler, Schwarzschild, and FLRW testbeds used throughout QFTCS.

#### C6: Global Causal Structure, Penrose Diagrams, and Singularity Theorems

- **Prerequisites:** `C4`, `C5`.
- **Intuition lead:** `Hart` sections on Penrose diagrams (contrasting eternal black holes vs. gravitational collapse).
- **Rigor anchor:** `W` Ch. 8 (Causal Structure), Ch. 11 (Asymptotic Flatness), App. D (Conformal Transformations), and Ch. 9 (light geometric pass on Singularities: Raychaudhuri equation, energy conditions, trapped surfaces, and Penrose's theorem; brief conceptual awareness of Einstein's equations as a constrained hyperbolic system, deferring full $3+1$ ADM formalism to Further Reading).
- **Core structures and results:**
  - Time-orientability, causal futures/pasts $I^\pm(S)$ and $J^\pm(S)$, domains of dependence $D^\pm(S)$, Cauchy hypersurfaces, and global hyperbolicity ($M \cong \mathbb{R} \times \Sigma$, statement).
  - Conformal compactification, null infinity $\mathscr{I}^\pm$, Penrose diagrams (Minkowski, de Sitter, eternal Schwarzschild, and collapsing star), and conformal rescaling of $\Box_g - \xi R$.
  - Raychaudhuri equation for null geodesic congruences, null energy condition, trapped surfaces, and the conceptual logic of Penrose's singularity theorem (why classical GR breaks down inside black holes).
- **Active work:**
  - Sketch Penrose diagrams for Minkowski, de Sitter, eternal Schwarzschild, and a black hole formed by gravitational collapse, highlighting why the collapsing-star diagram matters for Hawking radiation.
  - Give two counterexamples to global hyperbolicity (for instance, Minkowski minus a point, or Anti-de Sitter space) and explain why Cauchy evolution fails.
  - Compute how $\Box_g - \xi R$ transforms under $\tilde{g}_{ab} = \Omega^2 g_{ab}$ and find the conformal coupling $\xi = \frac{d-2}{4(d-1)}$.
  - Derive the null Raychaudhuri equation and outline Penrose's singularity theorem as a contradiction between global hyperbolicity, a trapped surface, and null geodesic completeness.
  - **Python lab:** (a) Plot a quantitative Minkowski Penrose diagram mapping constant-$t$ and constant-$r$ curves via $u_\pm = \arctan(t \pm r)$, overlaying $J^\pm(p)$ and $D(\Sigma)$. (b) Integrate $\frac{d\theta}{d\lambda} = -\frac{1}{2}\theta^2 - \sigma^2 - R_{ab}k^a k^b$ for $\theta_0 < 0$ to watch caustic blow-up in finite affine parameter.
- **Milestone checkpoint:** You can read and construct Penrose diagrams, explain why global hyperbolicity is required for QFTCS, and articulate why classical GR predicts its own breakdown at singularities.

#### C7: Classical Black Hole Mechanics

- **Prerequisites:** `C5`, `C6`.
- **Intuition lead:** `Hart` sections connecting horizon geometry, surface gravity, and thermodynamics.
- **Rigor anchor:** `W` Ch. 12 (Black Holes); `W94` Ch. 6 (Classical Black Hole Thermodynamics).
- **Core structures and results:**
  - Event horizons vs. Killing horizons, bifurcation surfaces, and surface gravity $\kappa$ defined by $\chi^a \nabla_a \chi^b = \kappa \chi^b$.
  - Zeroth law (constancy of $\kappa$), Hawking's area theorem (second law), and the first law $\delta M = \frac{\kappa}{8\pi G}\delta A + \Omega_H \delta J$.
  - Komar mass/angular momentum and the classical puzzle: black hole mechanics mirrors thermodynamics, yet classical black holes have temperature $T = 0$.
- **Active work:**
  - Compute $\kappa = 1/(4GM)$ directly for Schwarzschild using $\xi = \partial_t$ in regular coordinates, and verify it matches the Euclidean periodicity $\beta = 2\pi/\kappa$ from `C5`.
  - Verify $\delta M = \frac{\kappa}{8\pi G}\delta A$ explicitly for Schwarzschild ($A = 16\pi G^2 M^2$).
- **Milestone checkpoint:** You can derive surface gravity, state the four laws of black hole mechanics and their assumptions, and state precisely what Hawking radiation resolves.

#### C8: Tetrads, Spin Structures, and Spinors on Curved Spacetime

- **Prerequisites:** `C3`, `C4`.
- **Bundle and intuition anchor:** `HM` Ch. 6 (Spinors: Clifford algebras, $\mathrm{Spin}^+(1,3) \cong SL(2,\mathbb{C})$, tetrads, spin connections, and spin structures as principal-bundle lifts).
- **GR anchor:** `W` Ch. 13 (Spinors and curved-space Dirac equation).
- **Core structures and results:**
  - Orthonormal frames (tetrads/vielbeins $e^a_\mu$), local Lorentz group $SO^+(1,3)$, and the spin connection $\omega_\mu{}^{ab}$.
  - Double cover $\mathrm{Spin}^+(1,3) \to SO^+(1,3)$, Weyl and Dirac spinor representations.
  - Spin structures on a Lorentzian manifold (lifting the orthonormal frame bundle), the topological obstruction ($w_2(M) = 0$, statement only), and the curved-space Dirac operator.
- **Active work:**
  - Express $g_{\mu\nu} = \eta_{ab} e^a_\mu e^b_\nu$ via a tetrad and derive the zero-torsion Cartan structure equation $de^a + \omega^a{}_b \wedge e^b = 0$.
  - Write the spinor covariant derivative $\nabla_\mu \psi$ using $\omega_\mu{}^{ab}$ and verify covariance under local Lorentz transformations.
  - Explain why tensors only need $GL(4,\mathbb{R})$ frames whereas fermions require an orthonormal frame bundle and a spin structure.
  - **Python lab:** Extend `C4`'s `sympy` script to compute the spin connection 1-forms $\omega^a{}_b$ for the Schwarzschild orthonormal tetrad via Cartan's structure equation and verify $R^a{}_b = d\omega^a{}_b + \omega^a{}_c \wedge \omega^c{}_b$ reproduces your Riemann tensor.
- **Milestone checkpoint:** You can couple fermions to curved spacetime via tetrads and spin connections, freeing your QFTCS foundation from being restricted to scalar fields.

---

### Part III: Analytic Foundations and Core QFT: Scalar, Yukawa, and QED (`C9` to `C13`)

Address the parts of QFT that often feel arbitrary in first graduate courses (unbounded operators, smeared distributions, inequivalent vacua, Wilsonian RG, thermal path integrals, QED gauge fixing, and anomalies) while keeping the refresher on scalar, Yukawa, and Abelian QED interactions. Non-Abelian Yang-Mills and BRST are intentionally separated into standalone module `N1` so non-Abelian gotchas do not tangle with core QFT or block QFTCS.

#### Diagnostic Check (Part III)

Try these before starting `C9`:

1. Explain the difference between a symmetric operator and a self-adjoint operator on a Hilbert space, and why Stone's theorem requires self-adjointness.
2. Quantize a free real scalar field on Minkowski space and compute the unequal-time commutator $[\phi(x), \phi(y)]$.
3. Perform a one-loop counterterm calculation in $\phi^4$ theory and explain Wilsonian decoupling of irrelevant operators.
4. Explain why compactifying Euclidean time with period $\beta$ produces a thermal partition function, and how the Ward identity constrains QED amplitudes.

Treat anything rusty here as full-work material rather than skimming.

#### C9: Unbounded Operators, Spectral Theory, and Distributions

- **Prerequisites:** `C2`.
- **Core reading:** `H` Ch. 6 to 7 (overview of spectral theorem), Ch. 9 (unbounded self-adjoint operators), Ch. 10 (spectral theorem for unbounded operators and Stone's theorem), and Ch. 14 (Stone-von Neumann theorem); `S` Ch. 1 to 4 (test functions, tempered distributions, distributional derivatives, Fourier transforms).
- **Core structures and results:**
  - Dense domains, adjoints, symmetric vs. self-adjoint operators, deficiency indices (conceptual), and the spectral theorem.
  - Stone's theorem (unitary evolution from self-adjoint generators) and the Stone-von Neumann theorem (uniqueness of CCR representations for finitely many degrees of freedom, and why QFT breaks its hypotheses).
  - Test functions $\mathcal{D}(\mathbb{R}^n)$ and Schwartz space $\mathcal{S}(\mathbb{R}^n)$, distributions $\mathcal{D}'$ and $\mathcal{S}'$, distributional derivatives, Fourier transforms, and why multiplying two distributions at a point is undefined in general.
- **Active work:**
  - Show that $-i\frac{d}{dx}$ on $L^2([0,1])$ admits a $U(1)$ family of self-adjoint extensions $\psi(1) = e^{i\theta}\psi(0)$, whereas it has no self-adjoint extension on $L^2([0,\infty))$.
  - Compute the distributional derivatives of the Heaviside step function and $\ln|x|$, and compute the Fourier transforms of $\delta$ and $1$.
  - Explain why $\delta(x)^2$ is ill-defined (previewing UV divergences in `C11` and wavefront sets in `C19`).
  - **Python lab:** Plot a narrowing sequence of nascent delta functions alongside their broadening Fourier transforms, and compute/plot the spectrum of $-i\frac{d}{dx}$ on $[0,1]$ as a function of the self-adjoint boundary phase $\theta$.
- **Milestone checkpoint:** You can explain why operator domains and self-adjointness control quantum physics, why Stone-von Neumann fails for fields, and why quantum fields must be distributions.

#### C10: Relativistic Symmetry, Gauge Redundancy, Free Fields, and Covariant Phase Space

- **Prerequisites:** `C2`, `C9`.
- **Intuition lead ("who cares?" intro):** `Schw` Ch. 8 (why Lorentz invariance + unitarity for massless spin-1 forces gauge redundancy) and Ch. 10 (concise Lorentz spinors).
- **Rigor anchor:** `Du` Ch. 5 (Relativistic Quantum Mechanics / Wigner classification), Ch. 6 (Locality and Microcausality), and Ch. 7 (Local Covariant Fields); `W94` Ch. 2 and Ch. 3 (upgrading `C2`'s symplectic taster to covariant phase space for flat QFT).
- **Core structures and results:**
  - Poincaré group, universal cover $SL(2,\mathbb{C}) \ltimes \mathbb{R}^{1,3}$, Wigner's classification (mass and spin/helicity), and why massless spin-1 fields force gauge redundancy.
  - Free Klein-Gordon and Dirac fields as operator-valued distributions $\phi(f)$, Wightman two-point function, Pauli-Jordan commutator distribution, Feynman propagator, microcausality, and spin-statistics.
  - Wald's covariant symplectic formulation (`W94` Ch. 3): classical solution space $(\mathcal{S}, \Omega)$ plus a complex structure (inner product) building the one-particle Hilbert space $\mathcal{H}$.
- **Active work:**
  - Show why quantizing a massless spin-1 field with Lorentz invariance and positive-norm states forces gauge invariance and $k_\mu \mathcal{M}^\mu = 0$.
  - Derive the free scalar Wightman function $W(x, y)$ and verify its imaginary part gives the Pauli-Jordan commutator $\Delta(x - y)$, vanishing at spacelike separation.
  - Explain why $\phi(x)|0\rangle$ has infinite norm so $\phi$ must be smeared with test functions $f \in C_0^\infty(\mathbb{R}^{1,3})$.
  - Follow `W94` Ch. 3 to express the flat scalar field via $\Omega(\phi_1, \phi_2) = \int_\Sigma (\phi_2 \nabla_n \phi_1 - \phi_1 \nabla_n \phi_2)\, d\Sigma$ and identify exactly where Poincaré invariance enters to pick the vacuum.
  - **Python lab:** Numerically evaluate and plot the 1+1D massive free scalar Pauli-Jordan commutator $\Delta(t, x)$ and Wightman function $W(t, x)$ across $(t, x)$, visualizing the light-cone singularity, spacelike exponential decay of $W$, and exact vanishing of $\Delta$ outside the light cone.
- **Milestone checkpoint:** You can construct free scalar and Dirac fields as operator-valued distributions, explain gauge redundancy from Lorentz symmetry, and frame flat free QFT in Wald's covariant symplectic language.

#### C11: Interacting QFT ($\phi^4$ and Yukawa), Haag's Theorem, and Perturbative Renormalization

- **Prerequisites:** `C10`.
- **Intuition lead (optional):** `Schw` Ch. 7 (Feynman rules, including Yukawa interactions).
- **Core reading:** `Du` Ch. 9 (Interacting Fields), Ch. 10 (Perturbative Aspects, especially Sec. 10.5 on Haag's theorem), and Ch. 17 (Perturbatively Renormalizable Field Theories); `FR` Sec. 3 (case study: the van Hove model).
- **Core structures and results:**
  - Interaction picture, Dyson series, Wick's theorem, Feynman rules (scalar $\phi^4$ and Yukawa $g\phi\bar{\psi}\psi$, bringing fermions into interactions without gauge complications), and LSZ reduction (full refresh).
  - **The van Hove model and Haag's theorem**: why free and interacting fields live in unitarily inequivalent Hilbert-space representations in infinite volume, making the interaction picture heuristic.
  - UV divergences as ill-defined products of distributions at coincident points; regularization (cutoff and dimensional regularization), counterterms, superficial degree of divergence, and one-loop $\phi^4$ and Yukawa renormalization.
- **Active work:**
  - Work through the van Hove model (`FR` Sec. 3: free scalar coupled to a static source) and check when the shifted vacuum leaves the original Fock space.
  - Carry out the one-loop self-energy and four-point renormalization in $\phi^4$ theory, plus the Yukawa one-loop fermion/scalar self-energy structure, cleanly separating bare parameters, counterterms, and physical renormalized observables.
  - **Python lab:** Discretize the 1D van Hove model in a periodic box of length $L$ with UV cutoff $\Lambda$ and plot $|\langle 0_{\text{free}} | 0_{\text{shifted}} \rangle|^2 = \exp\left(-\frac{1}{2}\sum_k |j_k|^2/\omega_k^3\right)$ as $L \to \infty$ or $\Lambda \to \infty$, watching unitary equivalence collapse directly.
- **Milestone checkpoint:** You can execute one-loop perturbative renormalization cleanly for scalar and Yukawa theories, explain Haag's theorem via the van Hove model, and see UV divergences as distributional products.

#### C12: Path Integrals, Wilsonian RG, Thermal QFT, and Effective Field Theory

- **Prerequisites:** `C11`.
- **Intuition lead:** `TSFT` Ch. 1 (From Spins to Fields: Ising model, Landau-Ginzburg theory, path integrals as Boltzmann weights $e^{-S_E}$, analogy with QFT) and Ch. 2 (The Renormalisation Group: Wilsonian RG, scaling dimensions, fixed points, universality).
- **Thermal QFT bridge:** `LV` Ch. 1 to 2 (quantum mechanical and free scalar thermal path integrals, periodic Euclidean time $\tau \sim \tau + \beta$, KMS periodicity) and Ch. 4 (Sec. 4.1 to 4.2, fermionic antiperiodic Matsubara boundary conditions).
- **EFT rigor anchor:** `Du` Sec. 10.3 (path integrals), Ch. 16 (Scale Sensitivity and EFT), and Ch. 18 (RG); `B` (`arXiv:hep-th/0701053`, Introduction to Effective Field Theory).
- **Core structures and results:**
  - Generating functionals $Z[J]$, connected cumulant generator $W[J] = \log Z[J]$, and 1PI effective action $\Gamma[\phi]$ via Legendre transform (direct parallel to cumulants and rate functions in statistics).
  - Finite-temperature QFT as a Euclidean path integral on a thermal circle of circumference $\beta = 1/T$, giving $G(\tau + \beta) = G(\tau)$.
  - Wilsonian RG: integrating out high-momentum modes, relevant/marginal/irrelevant operators, fixed points, decoupling of heavy physics, and predictive power of non-renormalizable EFTs at $E \ll \Lambda$.
- **Active work:**
  - Derive $Z_0[J]$ for a free scalar and extract 2- and 4-point correlators by functional differentiation; verify the Legendre transform connecting $W[J]$ and $\Gamma[\phi]$.
  - Express $Z(\beta) = \textup{Tr}(e^{-\beta H})$ for a 1D harmonic oscillator as a Euclidean path integral on a circle of length $\beta$ and verify the KMS periodicity of $G(\tau)$.
  - Integrate out a heavy scalar field of mass $M$ coupled to a light field at $E \ll M$ to generate a tower of $1/M^2$-suppressed non-renormalizable operators.
  - **Python lab (pick one or both):**
    - *(Monte Carlo / Thermal QFT)* Sample the discretized Euclidean path integral of a 1D quantum oscillator (harmonic and anharmonic) on a periodic ring of length $\beta$ using Metropolis or HMC; measure $G(\tau)$ and extract the energy gap $\Delta E$.
    - *(RG flow)* Plot the 2D Wilsonian RG flow phase portrait near the $d = 4 - \epsilon$ Wilson-Fisher fixed point, highlighting relevant vs. irrelevant directions.
- **Milestone checkpoint:** You connect Euclidean path integrals to statistical mechanics and thermal KMS periodicity, and explain how Wilsonian EFT makes non-renormalizable theories predictive below their cutoff.

#### C13: Abelian Gauge Theory (QED) and Quantum Anomalies

- **Prerequisites:** `C3`, `C11`, `C12`.
- **Intuition lead (optional):** `Schw` Sec. 14.8 (Ward-Takahashi identity) and Ch. 16 (Vacuum polarization in QED).
- **Core reading:** `HM` Ch. 7 (Abelian $U(1)$ Maxwell and Dirac Lagrangians from bundle curvature); `Du` Sec. 15.1 to 15.3 (Abelian gauge theory and constrained quantization) and Sec. 15.5 (Anomalies).
- **Core structures and results:**
  - Abelian gauge fixing in linear covariant gauges (why Faddeev-Popov ghosts decouple cleanly in QED), photon propagator, and the Ward-Takahashi identity.
  - One-loop QED vacuum polarization and charge renormalization ($Z_1 = Z_2$ from gauge invariance, extending `C11` to an Abelian gauge theory without non-Abelian self-interactions).
  - Quantum anomalies: gauge anomalies (inconsistency) vs. global/chiral anomalies vs. the **conformal (Weyl) trace anomaly** $\langle T^\mu{}_\mu \rangle \neq 0$ (central to `C20`, `C23`, and `C24`).
- **Active work:**
  - Derive the coupled Maxwell-Dirac equations from the $U(1)$ bundle action (`C3`).
  - Verify why Faddeev-Popov ghosts decouple in linear gauges in QED and trace how the Ward-Takahashi identity protects photon masslessness and enforces $Z_1 = Z_2$ at one loop.
  - Contrast a fatal gauge anomaly with a physical conformal/trace anomaly.
- **Milestone checkpoint:** You can quantize and renormalize Abelian QED cleanly, explain why QED avoids non-Abelian ghost interactions, and explain what quantum anomalies are and why trace anomalies matter in curved spacetime.

---

### Standalone Module: Non-Abelian Yang-Mills and BRST (`N1`)

Decoupled from Part III and the QFTCS core (`Parts IV` to `VI`) so non-Abelian gotchas stay separate from refreshing core QFT. Take `N1` right after `C13` if you want the direct payoff from Lie groups and principal bundles (`C3`), or defer it until before the capstones (`C21` perturbative gravity and `C24` string worldsheet ghosts). For a deeper QCD detour (asymptotic freedom, confinement, and topological aspects), see `Track H` in Further Reading.

#### N1: Non-Abelian Gauge Quantization, Ghosts, and BRST Cohomology

- **Prerequisites:** `C3`, `C12`, `C13`.
- **Core reading:** `HM` Ch. 7 (Non-Abelian Yang-Mills Lagrangians from principal bundles); `Du` Sec. 15.4 (Non-Abelian gauge theory: Faddeev-Popov path integral and BRST symmetry).
- **Core structures and results:**
  - Yang-Mills action $-\frac{1}{2}\int \langle F \wedge \star F \rangle$ (with an Ad-invariant inner product on the Lie algebra, matching $-\frac{1}{4}\int F^a_{\mu\nu} F^{a\,\mu\nu}\,d\mathrm{vol}_g$) and non-Abelian self-interactions from bundle curvature (`C3`).
  - Why non-Abelian gauge fixing diverges from QED (`C13`): field-dependent Faddeev-Popov determinant, interacting ghost fields, and Slavnov-Taylor identities replacing the Abelian Ward identity.
  - Conceptual BRST symmetry ($s^2 = 0$, physical states as cohomology classes of the BRST charge $Q_B$).
  - Orientation to non-Abelian / QCD-specific subtleties deferred to `Track H`: color algebra, negative one-loop beta function (asymptotic freedom), confinement and IR issues, and the Gribov ambiguity.
- **Active work:**
  - Derive $D_\mu F^{\mu\nu} = 0$ from the non-Abelian curvature action of `C3` and identify the cubic and quartic gauge self-interactions.
  - Follow the Faddeev-Popov insertion in Yang-Mills and contrast why ghosts interact here (and later in gravity in `C21` and string worldsheets in `C24`) unlike in linear-gauge QED (`C13`).
  - Check BRST nilpotency ($s^2 = 0$) conceptually and explain what BRST cohomology isolates as physical states.
- **Milestone checkpoint:** You connect non-Abelian principal-bundle geometry (`C3`) to Faddeev-Popov ghosts and BRST cohomology, clearly separate non-Abelian gauge complications from Abelian QED, and are ready for gravitational and worldsheet gauge fixing in `C21` and `C24`.

---

### Part IV: QFT on Curved Spacetime I: Concrete Effects (`C14` to `C15`)

First half of the QFTCS spiral: pause and apply GR + QFT through concrete, hands-on calculations of particle creation, Unruh radiation, Hawking radiation, and Euclidean black hole entropy before stepping into algebraic abstractions.

#### C14: Mode Expansions, Bogoliubov Transformations, and Particle Creation

- **Prerequisites:** `C5`, `C6`, `C10`.
- **Core reading:** `MW` Ch. 3 (Driven Harmonic Oscillator) and Ch. 6 (Quantum Fields in an Expanding Universe); `Jac` introductory sections on particle production in time-dependent metrics.
- **Core structures and results:**
  - Quantizing a time-dependent oscillator and a scalar field in a spatially flat FLRW universe (`C5`) with asymptotically static past and future.
  - Positive/negative frequency mode ambiguities, Bogoliubov transformations ($\hat{b}_k = \alpha_k \hat{a}_k + \beta_k^* \hat{a}_{-k}^\dagger$), $|\alpha_k|^2 - |\beta_k|^2 = 1$, and particle creation $\langle 0_{\text{in}} | N_k^{\text{out}} | 0_{\text{in}} \rangle = |\beta_k|^2$.
- **Active work:**
  - Quantize a harmonic oscillator with smoothly varying frequency $\omega(t)$ between $\omega_{\text{in}}$ and $\omega_{\text{out}}$, derive the Bogoliubov relations, and compute $\langle 0_{\text{in}} | N_{\text{out}} | 0_{\text{in}} \rangle = |\beta|^2$.
  - Work through particle creation in a 1+1D expanding toy universe in conformal time $\eta$ and verify why a conformally coupled massless scalar experiences zero particle creation in conformally flat FLRW.
  - **Python lab:** Numerically solve the mode ODE $\ddot{\chi}_k + \omega_k(\eta)^2 \chi_k = 0$ for a smooth hyperbolic-tangent transition $\omega_k^2(\eta) = A + B\tanh(\rho\eta)$, extract $|\beta_k|^2$ from the late-time solution, and compare against the exact analytic spectrum.
- **Milestone checkpoint:** You can compute Bogoliubov coefficients by hand and numerically, and see concretely how losing global time-translation symmetry breaks the uniqueness of the vacuum.

#### C15: The Unruh Effect, Hawking Radiation, and Euclidean Black Hole Entropy

- **Prerequisites:** `C5`, `C6`, `C7`, `C12`, `C14`.
- **Core reading:** `MW` Ch. 8 (Unruh Effect) and Ch. 9 (Hawking Effect and Black Hole Thermodynamics); `Jac` (Hawking wavepacket derivation and the trans-Planckian question); `Hart` (Euclidean black holes and Gibbons-Hawking entropy).
- **Core structures and results:**
  - Unruh effect in Rindler space: Minkowski vs. Rindler vacua, Bogoliubov derivation showing the Minkowski vacuum is a thermofield double state entangled across left and right Rindler wedges, Unruh-DeWitt detector response, and cross-check via Euclidean periodicity ($T_U = a/(2\pi)$).
  - Hawking radiation from gravitational collapse: tracing outgoing wavepackets backward near the horizon, exponential redshift/peeling, thermal spectrum at $T_H = \kappa/(2\pi) = 1/(8\pi GM)$, and Jacobson's analysis of the trans-Planckian question.
  - Completing classical black hole mechanics (`C7`): Bekenstein-Hawking entropy $S_{BH} = A/(4G)$ from $dM = T_H dS$ and independently from the Euclidean saddle-point action (using the GHY boundary term from `C4`!).
- **Active work:**
  - Derive $T_U = a/(2\pi)$ two ways: via Minkowski/Rindler Bogoliubov modes (explicitly writing the thermofield double state) and via Euclidean Rindler periodicity.
  - Reproduce the key steps of Hawking's collapsing-shell derivation in 1+1D (or s-wave 3+1D) to obtain the Planckian spectrum $|\beta_\omega|^2 = (e^{2\pi\omega/\kappa} - 1)^{-1}$.
  - Derive $S_{BH} = A/(4G)$ both from the first law and from the Euclidean Schwarzschild + GHY action (`Hart`).
  - **Python lab:** Plot the Rindler wedge (constant-acceleration hyperbolas and constant Rindler-time lines inside Minkowski space), and plot exponential peeling of outgoing null rays near a Schwarzschild horizon alongside the Planckian Hawking spectrum across black hole masses.
- **Milestone checkpoint:** You have derived Unruh radiation, Hawking radiation, and black hole entropy through concrete calculations, and felt firsthand the conceptual crisis of observer-dependent particles that motivates Part V.

---

### Part V: Algebraic Quantum Field Theory (`C16` to `C17`)

Middle of the spiral: separate the algebra of local observables from the choice of state and Hilbert space. After seeing Fock space break down in both the van Hove model (`C11`) and Unruh/Hawking (`C14` to `C15`), every algebraic construction here has immediate physical motivation.

#### C16: Observable Algebras, Algebraic States, and the GNS Construction

- **Prerequisites:** `C9`, `C11`, `C15`.
- **Core reading:** `FR` Sec. 2 (Algebraic Quantum Mechanics) and Sec. 3 (van Hove revisit); `W94` Sec. 4.5 (The Algebraic Approach).
- **Core structures and results:**
  - Unital $\ast$-algebras and $C^\ast$-algebras, algebraic states (positive, normalized linear expectation functionals $\omega: \mathcal{A} \to \mathbb{C}$, analogous to probability expectation operators), pure vs. mixed states.
  - The Gelfand-Naimark-Segal (GNS) theorem: every state $\omega$ generates a Hilbert space $\mathcal{H}_\omega$, representation $\pi_\omega$, and cyclic vector $\Omega_\omega$ with $\omega(A) = \langle \Omega_\omega, \pi_\omega(A)\Omega_\omega \rangle$.
  - Unitarily inequivalent representations and Fell's theorem (physical equivalence on finitely many observables to finite accuracy).
- **Active work:**
  - Work through the proof of the GNS theorem step by step (left ideal $\mathcal{N}_\omega$, quotient pre-Hilbert space $\mathcal{A}/\mathcal{N}_\omega$, completion, uniqueness up to unitary equivalence).
  - Construct the GNS representation explicitly for a pure state and a mixed density matrix $\rho$ on $M_2(\mathbb{C})$, observing how a mixed state purifies into a vector in a doubled Hilbert space (directly echoing the Rindler thermofield double from `C15`).
  - **Python lab:** Implement the GNS construction for a $2 \times 2$ mixed density matrix $\rho$ on $M_2(\mathbb{C})$ in ~15 lines of `numpy`: build the Gram inner product $\langle A, B \rangle_\rho = \mathrm{tr}(\rho A^\dagger B)$, verify $\mathrm{tr}(\rho A) = \langle \Omega_\rho, \pi_\rho(A)\Omega_\rho \rangle$ on random observables, and inspect how the rank of $\rho$ sets the GNS dimension.
- **Milestone checkpoint:** You can prove the GNS theorem, build explicit GNS representations, and explain how separating observable algebras from states dissolves the no-preferred-vacuum crisis.

#### C17: Local Nets, Weyl Algebras, Haag-Kastler Axioms, and Reeh-Schlieder

- **Prerequisites:** `C16`.
- **Core reading:** `FR` Sec. 4 (Algebraic QFT) and Sec. 5 (The Spectrum Condition and Reeh-Schlieder Theorem).
- **Core structures and results:**
  - Nets of local algebras $\mathcal{O} \mapsto \mathcal{A}(\mathcal{O})$ and the Haag-Kastler axioms: isotony, Einstein causality, Poincaré covariance, and the time-slice axiom.
  - Algebraic free field via the Weyl / CCR algebra of bounded unitaries $W(f) = e^{i\phi(f)}$ (bypassing unbounded-operator domain issues from `C9`) and quasifree (Gaussian) states.
  - The spectrum condition and the **Reeh-Schlieder theorem**: the Minkowski vacuum $|0\rangle$ is cyclic and separating for any bounded local algebra $\mathcal{A}(\mathcal{O})$ with nonempty causal complement.
- **Active work:**
  - Verify how the Weyl relations $W(f)W(g) = e^{-\frac{i}{2}\Omega(f, g)}W(f + g)$ encode the canonical commutation relations using bounded operators.
  - Map the Haag-Kastler axioms onto flat free scalar field properties (microcausality to Einstein causality, hyperbolic evolution to the time-slice axiom).
  - State the Reeh-Schlieder theorem and explain why it implies pervasive vacuum entanglement across spacelike regions without enabling faster-than-light signaling.
- **Milestone checkpoint:** You can state the Haag-Kastler axioms, construct the algebraic Weyl/CCR algebra, and explain the physical meaning of Reeh-Schlieder vacuum entanglement.

---

### Part VI: QFT on Curved Spacetime II: Microlocal Foundations and Stress Tensor (`C18` to `C20`)

Top of the spiral: rebuild QFTCS without ever choosing a preferred vacuum, master the microlocal Hadamard condition via wavefront sets, revisit Unruh and Hawking through KMS states, and renormalize the stress-energy tensor both concretely (1+1D) and axiomatically (4D).

#### C18: Causal Propagators and Locally Covariant Algebraic Quantization

- **Prerequisites:** `C6`, `C8` (for spinors), `C10`, `C17`.
- **Core reading:** `W94` Sec. 4.1 and Sec. 4.2; `HW` (sections on global hyperbolicity, advanced/retarded Green operators, covariant phase space, and local covariance).
- **Core structures and results:**
  - Normally hyperbolic operators $P = \Box_g - m^2 - \xi R$ on globally hyperbolic spacetimes $(M, g)$ (plus how the construction extends to Dirac spinors using `C8`).
  - Global advanced and retarded Green operators $E^\pm: C_0^\infty(M) \to C^\infty(M)$ with causal support $\mathrm{supp}(E^\pm f) \subset J^\pm(\mathrm{supp}\, f)$.
  - Causal propagator $E = E^- - E^+$, covariant symplectic space $(\mathcal{S}, \Omega) \cong (C_0^\infty(M)/\ker E, E)$, and the abstract locally covariant CCR/Weyl algebra $\mathcal{A}(M, g)$.
- **Active work:**
  - Prove using Stokes' theorem that $\Omega(\phi_1, \phi_2) = \int_\Sigma (\phi_2 \nabla_n \phi_1 - \phi_1 \nabla_n \phi_2)\, d\Sigma$ is independent of the Cauchy surface $\Sigma$.
  - Verify $\Omega(Ef, Eg) = \int_M f (Eg)\, d\mathrm{vol}_g$ and show that $[\phi(f), \phi(g)] = i E(f, g)\mathbf{1}$ automatically enforces Einstein causality.
  - **Python lab:** Numerically solve $(\partial_t^2 - c(x)^2\partial_x^2 + m^2)\phi = f(t, x)$ in 1+1D via leapfrog finite differences for a compactly supported source $f(t, x)$ and plot the retarded solution $E^+ f$ to verify support strictly inside the curved causal future $J^+(\mathrm{supp}\, f)$.
- **Milestone checkpoint:** You can trace the full chain from a globally hyperbolic spacetime through causal Green operators and covariant symplectic space to the locally covariant field algebra without choosing a vacuum.

#### C19: Wavefront Sets, Hadamard States, and KMS Revisit of Unruh and Hawking

- **Prerequisites:** `C9`, `C15`, `C18`.
- **Core reading:** `BDH` (`arXiv:1404.1778`, smooth ~30-page primer on wavefront sets); `HW` (sections on Hadamard states and the microlocal spectrum condition); `W94` Sec. 4.3 to 4.5, Ch. 5 (Unruh as a KMS state), and Ch. 7 (Hawking revisited structurally).
- **Core structures and results:**
  - **Wavefront sets** $\mathrm{WF}(u) \subset T^*M \setminus \{0\}$ encoding both location and cotangent direction of distributional singularities, plus Hörmander's criterion for multiplying distributions.
  - **Hadamard states and Radzikowski's theorem**: equivalence between short-distance Hadamard behavior (matching the Minkowski vacuum UV singularity) and the microlocal spectrum condition (singularities propagate strictly along positive-frequency null geodesics).
  - **KMS characterization of thermal equilibrium** (connecting `C12`'s Euclidean periodicity to algebraic QFT and the Bisognano-Wichmann theorem): revisiting `C15`'s Unruh and Hawking effects structurally.
  - The three canonical Schwarzschild states: **Boulware**, **Unruh**, and **Hartle-Hawking**, and where each is Hadamard (past horizon, future horizon, spatial infinity).
- **Active work:**
  - Compute $\mathrm{WF}(\delta)$ and $\mathrm{WF}(\theta)$ on $\mathbb{R}$, and test Hörmander's criterion on $\theta(x)\delta(x)$ vs. distributions whose singular covector directions cannot sum to zero.
  - Compare the Boulware, Unruh, and Hartle-Hawking states on eternal vs. collapsing Schwarzschild spacetimes in terms of horizon regularity (Hadamard property) and asymptotic energy flux.
  - Explain how the algebraic KMS condition unifies Euclidean thermal periodicity (`C12`) with the Rindler/Unruh state (`C15`) without needing a global Hamiltonian trace.
  - **Python lab:** Take a 2D light-cone edge $u(t, x) = \theta(t - |x|)$, multiply by a smooth Gaussian bump $\chi$ localized at a point $p$ on the edge, take the 2D FFT, and plot $|\widehat{\chi u}(k_t, k_x)|$ on a log scale to watch slow decay concentrate strictly along the normal covector direction in $\mathrm{WF}(u)$.
- **Milestone checkpoint:** You can explain wavefront sets geometrically, state Radzikowski's microlocal Hadamard criterion, and reframe Unruh and Hawking cleanly via KMS and Hadamard states.

#### C20: Renormalized Stress-Energy Tensor, Trace Anomaly, and Semiclassical Gravity

- **Prerequisites:** `C13`, `C19`.
- **Concrete calculation lead:** `MW` Ch. 10 (Casimir effect) and Ch. 14 (2D Polyakov effective action, energy-momentum tensor, and conformal/trace anomaly).
- **4D axiomatic rigor anchor:** `W94` Sec. 4.6 (Stress-Energy Tensor) and Sec. 4.7 (Other Linear Fields, including spinors); `HW` (Wick polynomials, Hadamard point-splitting, Wald axioms, trace anomaly).
- **Core structures and results:**
  - Concrete 1+1D renormalization: Casimir energy density $\langle T_{00} \rangle = -\pi/(6L^2)$ on a circle of circumference $L$ (periodic boundary conditions, vs. $-\pi/(24L^2)$ for Dirichlet plates in `MW` Ch. 10), and the **Christensen-Fulling derivation** recovering 1+1D Hawking energy flux purely from $\nabla^\mu \langle T_{\mu\nu} \rangle = 0$ plus the 2D trace anomaly $\langle T^\mu{}_\mu \rangle = R/(24\pi)$ and future-horizon regularity.
  - **4D Hadamard point-splitting**: subtracting the state-independent local Hadamard parametrix $H(x, y)$ from $\omega_2(x, y)$ before taking $y \to x$.
  - **Wald's uniqueness axioms** and the exact finite local renormalization ambiguity (conserved curvature tensors from varying $\int (\alpha R^2 + \beta R_{\mu\nu}R^{\mu\nu})\sqrt{-g}\, d^4x$).
  - The semiclassical Einstein equation $G_{\mu\nu} = 8\pi G \langle T_{\mu\nu} \rangle$, evaporation backreaction, and why semiclassical gravity breaks down for macroscopic superpositions or Planck-scale curvature.
- **Active work:**
  - Compute the 1+1D Casimir energy density $-\pi/(6L^2)$ on a circle of circumference $L$ via point-splitting or exponential cutoff (save this exact coefficient for `C23`).
  - Work through the 1+1D Christensen-Fulling calculation deriving Hawking flux from the trace anomaly.
  - Verify why subtracting a state-independent Hadamard parametrix makes $\langle T_{\mu\nu} \rangle_{\omega_1} - \langle T_{\mu\nu} \rangle_{\omega_2}$ completely finite and unambiguous for any two Hadamard states, and note how the remaining higher-curvature ambiguities lead directly into `C21`.
  - **Python lab:** Numerically demonstrate point-splitting regularization for a 1+1D massless scalar on a circle of length $L$: subtract the infinite-line Minkowski Green's function $G_0(\epsilon)$ from the periodic sum at small separation $\epsilon$, watching the $1/\epsilon^2$ UV divergence cancel cleanly to leave $-\pi/(6L^2)$.
- **Milestone checkpoint:** You can compute a renormalized stress tensor concretely in 1+1D, state Hadamard point-splitting and Wald's uniqueness theorem in 4D, explain the trace anomaly, and diagnose where semiclassical gravity fails.

---

### Part VII (Capstone Branch A): Effective Field Theory of Quantum Gravity (`C21` to `C22`)

Quantize the spacetime metric itself perturbatively at low energies, uniting GR (`C4`), Wilsonian EFT (`C12`), non-Abelian gauge fixing (`N1`), and the higher-curvature counterterms of `C20`. Independent of Part VIII.

#### C21: Perturbative Gravity, Gravitons, and Non-Renormalizability

- **Prerequisites:** `C4`, `C12`, `N1`, `C20`.
- **Core reading:** `D12` (introductory and quantization sections); `D22` (gravitational EFT and power counting).
- **Core structures and results:**
  - Expanding $g_{\mu\nu} = \bar{g}_{\mu\nu} + \kappa h_{\mu\nu}$ ($\kappa^2 = 32\pi G$), diffeomorphism invariance as a gauge symmetry, harmonic/background-field gauge fixing, and gravitational Faddeev-Popov ghosts.
  - Spin-2 graviton propagator and infinite tower of derivative self-interactions.
  - Dimensional power counting: why $\kappa \sim M_{\mathrm{Pl}}^{-1}$ forces new higher-curvature counterterms ($R^2$, $R_{\mu\nu}R^{\mu\nu}$, $R^3$, ...) at each loop order (Goroff-Sagnotti at two loops in pure gravity).
  - Derivative expansion of the gravitational effective action $S_{\mathrm{eff}} = \int d^4x\sqrt{-g}\left[-\Lambda + \frac{2}{\kappa^2}R + c_1 R^2 + c_2 R_{\mu\nu}R^{\mu\nu} + \dots\right]$.
- **Active work:**
  - Perform the dimensional power-counting argument for an $L$-loop graviton diagram showing each loop adds two derivatives to the required counterterm.
  - Derive the de Donder gauge-fixed quadratic action for $h_{\mu\nu}$ around flat space and read off the graviton propagator tensor structure.
  - Connect the $c_1 R^2 + c_2 R_{\mu\nu}R^{\mu\nu}$ couplings directly to the renormalization ambiguities of $\langle T_{\mu\nu} \rangle$ in `C20`.
- **Milestone checkpoint:** You can expand GR perturbatively as a spin-2 gauge theory, prove its perturbative non-renormalizability by power counting, and organize the gravitational effective action by energy scale.

#### C22: Low-Energy Quantum Gravitational Predictions and Limits of EFT

- **Prerequisites:** `C21`.
- **Core reading:** `D12` (gravitational scattering and quantum potential); `D22` (low-energy predictions and UV completion outlook).
- **Core structures and results:**
  - Separation of scales in gravitational loops: UV-divergent **local** terms (polynomials in $q^2$, absorbed into unknown $c_i$ coefficients) vs. UV-finite **non-analytic** long-distance terms ($\sqrt{-q^2}$ and $\ln(-q^2)$ from massless graviton propagation).
  - Model-independent leading quantum correction to Newton's potential: $V(r) = -\frac{G m_1 m_2}{r}\left(1 + 3\frac{G(m_1 + m_2)}{r c^2} + \frac{41}{10\pi}\frac{G\hbar}{r^2 c^3}\right)$ (understanding the structural origin of each term, not memorizing prefactors).
  - Exact boundary between semiclassical gravity (`C20`), perturbative EFT (`C21` to `C22`), and UV-complete quantum gravity ($E \sim M_{\mathrm{Pl}}$, black hole interiors, information paradox).
- **Active work:**
  - Compute the 3D Fourier transforms of $1/\mathbf{q}^2$, $1/|\mathbf{q}|$, and $\ln(\mathbf{q}^2/\mu^2)$ to verify they give $1/r$ (Newtonian), $1/r^2$ (classical post-Newtonian), and $1/r^3$ (quantum $\hbar G/r^3$) terms, whereas polynomials in $\mathbf{q}^2$ give only contact delta-function terms.
  - Explain why any UV completion (string theory, holography, or another approach) must reproduce the exact same long-distance $\ln(-q^2)$ quantum correction at $E \ll M_{\mathrm{Pl}}$.
  - **Python lab:** Numerically compute the 3D radial Fourier transform (via discrete sine transform) of a UV-regulated analytic term $e^{-q^2/\Lambda^2}$ vs. the non-analytic loop term $e^{-q^2/\Lambda^2}\ln(q^2/\mu^2)$, plotting on a log-log scale how analytic terms decay rapidly near $r \sim \Lambda^{-1}$ while $\ln(q^2)$ produces a cutoff-independent $1/r^3$ tail.
- **Milestone checkpoint:** You can separate UV-sensitive counterterms from model-independent long-distance quantum gravity predictions and state precisely where EFT stops and UV quantum gravity begins.

---

### Part VIII (Capstone Branch B): 2D Conformal Field Theory and the String Bridge (`C23` to `C24`)

Unify statistical criticality (`C12`), Faddeev-Popov ghosts (`N1`), and the 2D trace anomaly and Casimir energy (`C20`) through 2D CFT, then see Einstein's vacuum equations emerge from 2D quantum field theory on a string worldsheet. Independent of Part VII.

#### C23: 2D Conformal Field Theory (Radial Quantization, OPEs, Virasoro, Central Charge)

- **Prerequisites:** `C12`, `C20`.
- **Core reading:** `TSt` Ch. 4 (Introducing Conformal Field Theory); `Gin` Sec. 1 to 4 (selected, for correlation functions, Virasoro representations, and the critical 2D Ising model).
- **Core structures and results:**
  - Conformal group in $d > 2$ (finite-dimensional) vs. $d = 2$ (infinite-dimensional holomorphic maps).
  - Radial quantization (cylinder $\leftrightarrow$ complex plane via $z = e^{2\pi w/L}$), state-operator correspondence, Operator Product Expansions (OPEs), and primary operators.
  - Holomorphic stress tensor $T(z)$, the **Virasoro algebra**, and the **central charge $c$** unifying three quantities: the $c/2$ term in the $T(z)T(w)$ OPE, the curved-space trace anomaly $\langle T^\mu{}_\mu \rangle = \frac{c}{24\pi} R$ from `C20`, and the cylinder Casimir energy $-\frac{\pi c}{6L}$.
  - Concrete examples: free massless boson ($c = 1$) and free fermion / critical 2D Ising model ($c = 1/2$).
- **Active work:**
  - Use global conformal symmetry $SL(2,\mathbb{C})$ to fix the functional form of 2-point and 3-point correlation functions of primary operators.
  - For the 2D free boson, compute $\langle X(z) X(w) \rangle$, apply Wick's theorem to derive the $T(z)T(w)$ OPE, and read off $c = 1$.
  - Transform $T(z)$ from the complex plane to the cylinder using the Schwarzian derivative $T_{\text{cyl}}(w) = \left(\frac{dz}{dw}\right)^2 T(z) + \frac{c}{12}\{z, w\}$, and recover the exact Casimir energy $E_0 = -\frac{\pi c}{6L}$ from `C20`.
  - **Python lab:** Simulate the 2D Ising model at criticality ($T_c = 2/\ln(1 + \sqrt{2})$) using the Wolff cluster Monte Carlo algorithm in Python/NumPy; measure $\langle \sigma(0)\sigma(r) \rangle \sim r^{-2\Delta_\sigma}$ on a log-log plot and check against the $c = 1/2$ Ising CFT prediction $\Delta_\sigma = 1/8$.
- **Milestone checkpoint:** You understand radial quantization, OPEs, and the Virasoro algebra, and see the central charge $c$ as the exact bridge connecting 2D curved-space anomalies, Casimir energy, and statistical criticality.

#### C24: Worldsheet String Theory Bridge (Ghosts, $D = 26$, and Emergent Einstein Equations)

- **Prerequisites:** `C4`, `N1`, `C23`.
- **Core reading:** `TSt` Ch. 1 (Polyakov action), Ch. 5 (selected: Faddeev-Popov ghosts and Weyl anomaly cancellation), and Ch. 7 (selected: low-energy effective action and worldsheet beta functions).
- **Core structures and results:**
  - A relativistic string as a 2D QFT (CFT) living on a curved 2D worldsheet, coupled to 2D gravity via the Polyakov action.
  - Gauge-fixing worldsheet diffeomorphisms and Weyl symmetry with `bc` Faddeev-Popov ghosts ($c_{\text{ghosts}} = -26$), showing why canceling the total Weyl anomaly ($c_{\text{matter}} + c_{\text{ghosts}} = 0$) fixes the critical dimension $D = 26$ for the bosonic string.
  - Target-space gravity from 2D RG: viewing a string moving in a curved target-space metric $G_{\mu\nu}(X)$ as a 2D nonlinear sigma model, where demanding quantum Weyl invariance ($\beta_{\mu\nu}^G = 0$) at one loop forces the target-space metric to satisfy **Einstein's vacuum equations $R_{\mu\nu} = 0$**.
- **Active work:**
  - Trace how the Polyakov action has both 2D diffeomorphism and Weyl invariance, and check the central-charge counting $D - 26 = 0$.
  - Follow `TSt` Ch. 7's one-loop background-field argument showing how $\beta_{\mu\nu}^G = \alpha' R_{\mu\nu} + \dots = 0$ yields Einstein's equations from 2D QFT.
- **Milestone checkpoint:** You see concretely why 2D CFT is the engine of perturbative string theory and how classical gravitational dynamics emerge as a quantum consistency condition (vanishing beta function) of a 2D field theory.

---

## Optional Capstone Synthesis

After finishing Part VI, Part VII, or Part VIII, pick one synthesis project and write a self-contained 8 to 12 page mathematical-physics exposition (definitions, theorem hypotheses, derivations, physical interpretation, and limitations):

1. **Free quantum field on curved spacetime**: Trace the complete chain from a globally hyperbolic spacetime $(M, g)$ through causal propagators, covariant symplectic phase space, Weyl/CCR algebra, GNS representations, and Radzikowski's Hadamard condition.
2. **Unruh effect, Hawking radiation, and black hole thermodynamics**: Unify Killing horizons and surface gravity (`C7`), concrete Bogoliubov/Euclidean derivations (`C15`), and KMS/Hadamard structure across Boulware, Unruh, and Hartle-Hawking states (`C19`).
3. **Stress-energy renormalization and the trace anomaly**: Connect 1+1D Casimir and Christensen-Fulling calculations to 4D Hadamard point-splitting, Wald's uniqueness theorem, and higher-curvature ambiguities (`C20`).
4. **Gravity as a quantum effective field theory**: Present graviton gauge fixing, power counting, higher-curvature counterterms, and the local vs. non-analytic separation yielding the quantum correction to Newton's potential (`C21` to `C22`).
5. **From 2D trace anomalies to emergent gravity**: Follow the central charge $c$ from curved-space renormalization (`C20`) through 2D CFT (`C23`) to worldsheet anomaly cancellation and $\beta_{\mu\nu}^G = 0 \implies R_{\mu\nu} = 0$ (`C24`).

---

## Appendix: Staged Further Reading

Explore these tangents whenever curiosity pulls you there; each track lists the core checkpoints that unlock it.

### Track A: Quantum Information, Entanglement, and the Black Hole Information Paradox

- **Unlocked after:** `C15`, `C17`, `C19` (especially rewarding with a statistics and KL-divergence background).
- **References:**
  - Edward Witten, "A Mini-Introduction to Information Theory" (2018). `[open access]` <https://arxiv.org/abs/1805.11965>
  - Edward Witten, "Notes on Some Entanglement Properties of Quantum Field Theory" (2018). `[open access]` <https://arxiv.org/abs/1803.04993> (links relative entropy / KL divergence to the Bekenstein bound, modular Hamiltonians, and Type III von Neumann algebras).
  - Daniel Harlow, "Jerusalem Lectures on Black Holes and Quantum Information," *Rev. Mod. Phys.* 88 (2016), 015002. `[open access]` <https://arxiv.org/abs/1409.1231>
  - Ahmed Almheiri, Thomas Hartman, Juan Maldacena, Edgar Shaghoulian, and Amirhossein Tajdini, "The Entropy of Hawking Radiation," *Rev. Mod. Phys.* 93 (2021), 035002. `[open access]` <https://arxiv.org/abs/2006.06872> (Page curve, quantum extremal surfaces, replica wormholes).

### Track B: Holography (AdS/CFT)

- **Unlocked after:** `C6`, `C15`, and `C23`.
- **References:**
  - Jared Kaplan, "Lectures on AdS/CFT from the Bottom Up" (Johns Hopkins). `[open access]` <https://people.stat.ucla.edu/ywu/AdSCFT.pdf> ([archived JHU original](https://web.archive.org/web/20230812173943/https://sites.krieger.jhu.edu/jared-kaplan/files/2016/05/AdSCFTCourseNotesCurrentPublic.pdf))
  - João Penedones, "TASI Lectures on AdS/CFT" (2016). `[open access]` <https://arxiv.org/abs/1608.04948>

### Track C: Deeper CFT and Full String Theory

- **Unlocked after:** `C23` and `C24`.
- **References:**
  - `TSt` (full Ch. 1 to 8: spectrum, D-branes, T-duality).
  - David Simmons-Duffin, "TASI Lectures on the Conformal Bootstrap" (2016). `[open access]` <https://arxiv.org/abs/1602.07982> (modern $d \ge 3$ CFT).
  - Philippe Di Francesco, Pierre Mathieu, and David Sénéchal, *Conformal Field Theory* (Springer, 1997). `[book]` (encyclopedic reference for minimal models, modular invariance, WZW models).
  - Joseph Polchinski, *String Theory*, Vols. 1 and 2 (Cambridge University Press, 1998). `[book]`

### Track D: Cosmological QFT and Inflation

- **Unlocked after:** `C14` and `C15` (strong overlap with Gaussian random fields and statistics).
- **References:**
  - `MW` Ch. 7 (Quantum Fields in the de Sitter Universe, Bunch-Davies vacuum, primordial fluctuations).
  - Daniel Baumann, *Cosmology* (Cambridge University Press, 2022). `[book]`

### Track E: Perturbative Algebraic QFT (pAQFT) and the BV Formalism

- **Unlocked after:** `N1`, `C18`, `C19`, `C20`, and `C21`.
- **References:**
  - `HW` (`arXiv:1401.2026`), interacting QFTCS sections (Epstein-Glaser causal perturbation theory and local OPEs).
  - Kasia Rejzner, *Perturbative Algebraic Quantum Field Theory: An Introduction for Mathematicians* (Springer, 2016). `[book]`
  - Christian Gérard, *Microlocal Analysis of Quantum Fields on Curved Spacetimes* (EMS, 2019). `[open access preprint]` <https://arxiv.org/abs/1901.10175>

### Track F: Deeper Pure Mathematics and Black Hole Mechanics

- **Unlocked after:** Any matching core checkpoint (`C1` to `C20`).
- **References:**
  - Shorter rigorous manifold alternative to Lee: Loring W. Tu, *An Introduction to Manifolds*, 2nd edition (Springer, 2011). `[book]`
  - Topology, characteristic classes, and index theorems: Mikio Nakahara, *Geometry, Topology and Physics*, 2nd edition (CRC Press, 2003). `[book]`
  - Advanced black hole mechanics, null hypersurfaces, and Hamiltonian GR: Eric Poisson, *A Relativist's Toolkit* (Cambridge University Press, 2004). `[book]`
  - Hyperbolic PDE existence proofs and Hadamard parametrix: Christian Bär, Nicolas Ginoux, and Frank Pfäffle, *Wave Equations on Lorentzian Manifolds and Quantization* (EMS, 2007). `[open access]` <https://arxiv.org/abs/0806.1036>
  - Exhaustive Lorentzian geometry: Barrett O'Neill, *Semi-Riemannian Geometry with Applications to Relativity* (Academic Press, 1983). `[book]`
  - Mathematician's survey of QFT: Gerald B. Folland, *Quantum Field Theory: A Tourist Guide for Mathematicians* (AMS, 2008). `[book]`
  - Symplectic geometry: Ana Cannas da Silva, *Lectures on Symplectic Geometry* (Springer, LNM 1764, 2001). `[book]`
  - Operator algebras and advanced AQFT: Rudolf Haag, *Local Quantum Physics*, 2nd edition (Springer, 1996). `[book]`
  - Heat-kernel / Schwinger-DeWitt effective action in curved space: Leonard Parker and David Toms, *Quantum Field Theory in Curved Spacetime* (Cambridge University Press, 2009). `[book]`

### Track G: Canonical / Nonperturbative Quantum Gravity and Full ADM

- **Unlocked after:** `C3`, `C6`, and `C8`.
- **References:**
  - `W` Ch. 10 (Initial Value Formulation) and App. E (Hamiltonian / $3+1$ ADM formulation).
  - `BM` Part III, Ch. 4 and 5 (ADM formalism and Ashtekar variables).
  - Carlo Rovelli, *Quantum Gravity* (Cambridge University Press, 2004). `[book]`

### Track H: Non-Abelian Gauge Dynamics and QCD

- **Unlocked after:** `N1` (good detour if you want to explore Lie-group gauge dynamics beyond what gravity requires).
- **References:**
  - David Tong, "Lectures on Gauge Theory" (Cambridge Part III). `[open access]` <https://www.damtp.cam.ac.uk/user/tong/gaugetheory.html> (Yang-Mills dynamics, Wilson loops, asymptotic freedom, confinement, monopoles, instantons, and anomalies).
  - `Schw` Ch. 25 and Ch. 26 (Yang-Mills theory, quantum Yang-Mills, and the one-loop asymptotic freedom calculation).

### Classics Intentionally Left Off the Core List

- **Peskin & Schroeder (*An Introduction to QFT*)**: A standard reference, but its treatment of gauge redundancy, Wilsonian EFT, and mathematical foundations reflects an older pedagogical style; `Schwartz` + `Duncan` + `Tong SFT` are clearer for this syllabus's goals.
- **Misner, Thorne, & Wheeler (*Gravitation*)**: An encyclopedic classic, but too expansive for a focused self-study spine; `Tong GR` + `Hartman` + `Wald GR` give both physical intuition and full geometric rigor.
- **Birrell & Davies (*Quantum Fields in Curved Space*)**: The foundational classic of the field, but mode-heavy and written before the algebraic/microlocal synthesis became standard; `Mukhanov & Winitzki` + `Jacobson` + `Wald 94` + `Hollands & Wald` are more direct.
- **Di Francesco, Mathieu, & Sénéchal ("The Yellow Book")** and **Polchinski (*String Theory*)**: Major references kept in Track C, but too large for a core intuition-first spine.
