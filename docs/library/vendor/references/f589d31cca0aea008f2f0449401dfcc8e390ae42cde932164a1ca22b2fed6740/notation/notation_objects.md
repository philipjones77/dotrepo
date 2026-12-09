# Notation

---
*Status*: AUTHORITATIVE
*Version*: v2.6.0
*Date*: 2026-11-27

Formatting and versioning follow `docs/standards/documentation.md` (FROZEN).

**Base Documents**

* `notation/README.md` (AUTHORITATIVE) — notation-layer scope, categories, and extension rules
* `docs/standards/glossary-and-notation.md` (WORKING) — notation authoring and usage rules
* `docs/standards/documentation.md` (FROZEN) — formatting and versioning conventions

**Depends Upon:**

* `notation/README.md`
* `docs/standards/documentation.md`

**Is Relied Upon By:**

* specs, objects, contracts, and theory documents using project-wide notation

Notes:

* This file is the concrete shared notation registry.
* Governance of the notation layer itself is defined in `notation/README.md`.

---

## 0. Preamble

### 0.0 Call Registry

This file defines notation in the following categories (each category is a “detailed object” section):

1. `CAT-DOM`: domains, aliases, points, axes, dimensions, indices
2. `CAT-GEO`: metrics, distances, lags, anisotropy, covariates
3. `CAT-SPEC`: spectral and harmonic notation (Euclidean and non-Euclidean)
4. `CAT-RFGRF`: random fields vs generalized random fields and second-order objects
5. `CAT-HSM`: five-level hierarchical-model notation
6. `CAT-KERN`: kernels, representations, parameter pools, family labels
7. `CAT-OP`: operators, SPDE symbols, precision / Markov structures
8. `CAT-SAMP`: sampling and replicates; asymptotic-design notation
9. `CAT-PROB`: probability spaces, measures, and moment operators
10. `CAT-PROBSTAT`: probability distributions and statistical operators
11. `CAT-VOC`: controlled non-mathematical labels
12. `CAT-CHAOS`: Gaussian Hilbert spaces, Wiener chaos, and Malliavin notation
13. `CAT-PART3`: multivariate, non-stationary, and Hilbert-valued field notation

### 0.1 Type of file

`details`

### 0.2 Scope and Intent

This file is the **single source of truth** for the concrete shared mathematical symbols used across the project. It defines:

* domain and geometry symbols (compatible with `domain_geometry_covariates*.md`)
* kernel and representation symbols (compatible with `CT_kernel_specs.md`, `CT_one_input_kernel_objects.md`, `CT_two_input_kernel_objects.md`, `multivariate_kernel*.md`)
* inference- and design-related symbols (compatible with `CT_asymptotic_specs.md`)

Symbols **must not** be redefined locally in other files. Other files may reference these symbols and may introduce *file-local* temporary names only if they are explicitly declared as temporary and non-authoritative under the rules in `notation/README.md` and `docs/standards/glossary-and-notation.md`.

### 0.3 How to read this file

* Each category section starts with a short description and then lists symbols using a consistent per-symbol mini-template.
* Domain aliases are **mandatory** once a concrete domain is specified (see Section 1).
* Rendered mathematics in this Markdown file uses `$...$` or `$$...$$` for its renderer.
  Literal command names and source examples belong in code spans or fenced code blocks.
  These Markdown delimiters do not prescribe `.tex` source syntax.

### 0.4 Summary of Assumptions and Preconditions

* Thesis field models use the space--time product-domain convention in Section 1.1, with component indices and covariates declared separately.
* Geometry (metrics, anisotropy, coordinate representations) is deterministic and defined outside kernels.
* Time is **not** a separate manifold type: it is a Euclidean block whose *usage label* is “time”.
* A field may be scalar-valued, vector-valued (indexed by $\mathcal{P}$), or function-valued.
In the function-valued case, field values lie in a target RKHS $\mathcal{H}(\mathcal{N})$ for some
manifold $\mathcal{N}$. This is mathematically equivalent to a scalar field on the product
$\mathcal{M}\times\mathcal{N}$, but the distinction is preserved in this project because
$\mathcal{N}$ may represent intrinsic structure of the target rather than an indexing dimension.


### 0.5 Notation

This file defines the shared project notation registry. For the five-level
hierarchical-model family, it records the convention whose source of authority
is `texfiles/main/common_main_models_chapter.tex`.

### 0.6 Template

This file uses two templates: one for categories, one for individual symbols.

#### 0.6.1 Category template

For each category section:

* `category_id`: short identifier (e.g. `CAT-DOM`)
* `category_scope`: what the category covers
* `category_notes`: project-specific conventions and collisions resolved here

#### 0.6.2 Symbol template

For each symbol entry, include items as applicable:

* `symbol`: the TeX symbol (typeset)
* `use`: non-exhaustive examples of extra usage, mainly with other notation
* `name`: formal name
* `ascii_name`: optional canonical ASCII name (especially for code)
* `meaning`: plain-language meaning
* `type_shape`: scalar / vector / matrix / set; include dimension(s) when relevant
* `range`: the range of the value of the symbol e.g. $\mathbb{R}$ or $\mathbb{N}$
* `constraints`: positivity / integrability / admissibility, if any
* `where_used`: pointers to the main specs that use it
* `notes`: collisions, reserved status, or subtleties
* `math_role`: ordinary object / operator / relation / binary operation / delimiter
* `typeface`: explicit alphabet and weight, including any profile-dependent rendering
* `latex_source`: renderer-independent mathematical source using documented commands
* `macro`: optional implementation name and owning package; not a replacement for `symbol`
* `glossary_key`: matching verified `sym:` key, when present

The rendering fields are required for new or revised reusable entries. Existing entries are not
claimed to have been fully backfilled or reconciled. Mark unresolved fields for review instead of
guessing a mathematical role or inventing a glossary link.

Legacy registry ASCII transcription (not a Python naming prescription):

* Keep the capitalization as defined in the symbol e.g. the `symbol` $d_S$ has the `ascii_name` `d_S`.
* TeX subscripts use `_` (underscore), e.g. $\xi_S$ → `xi_S`.
* TeX superscripts use `__` (double underscore), e.g. $\sigma^2$ → `sigma__2`.
* Greek letters are spelled out: $\sigma$ → `sigma`, $\tau$ → `tau`, $\xi$ → `xi`, $\kappa$ → `kappa`, $\nu$ → `nu`, $\epsilon$ → `eps`.
* Symbols are atomic (no arguments or instantiated forms). Put argument-bearing forms only in `use` (e.g., symbol $f_X$; use $f_X(x)$, $f_X(x\mid\theta)$).

These identifiers preserve existing registry mappings. New Python/JAX APIs follow the code
standards and explicitly map their snake_case names to these identifiers when they differ.

### 0.7 Validation and Authority Rules

This file is AUTHORITATIVE for the shared notation inventory. If any other project document conflicts with this notation:

* update this file first, then
* propagate updates to dependent files.

Additional validation rules:

* Section numbering MUST follow `docs/standards/documentation.md` (all content starts at `## 1 ...` after this preamble).
* Rendered TeX belongs in math delimiters; literal source belongs in code spans or fenced blocks.
* All domain objects SHOULD be typeset using $\mathcal{(\cdot)}$ unless explicitly exempted; the covariate/attribute space uses $\mathcal{X}$.
* Domain-alias rules (Section 1.2) MUST be used consistently across all specs.

### 0.8 Thesis manuscript conventions

The assembled thesis is the baseline for this registry. Use these conventions
by default in references, the thesis, RandomFields77, arbPlusJAX,
IntegralFunctionsJAX, TopoSmplJAX, and data77. Use the registry when authoring
manuscripts, mathematical specifications, and figure labels. Declare distinct
objects and source-specific reproductions in the local scope where they occur.

* Scalars are italic. Sets and spaces are calligraphic or blackboard bold as
  appropriate.
* Random variables and fields are upper-case, while their realizations are
  lower-case where both occur.
* Finite vectors and matrices are bold; fields and scalars are unbold. Covariance and precision operators are calligraphic (Section 4.2). This does not
  override an individual entry's registered glyph (for example the differential operators in
  Section 6.2). Record weight and alphabet per object/profile before changing them. Under
  unicode-math, choose explicit upright-bold or italic-bold commands where that distinction
  matters; do not assume a global bold default resolves every symbol's typeface.
* Use declared expectation, variance, covariance, trace, and optimization
  operators rather than letter-shaped substitutes. Keep the differential
  $\mathrm{d}$ upright in integrals.
* The sphere glyph is $\mathbb{S}$. A legacy thesis implementation redefines `\S` to obtain
  it; that shortcut is not the shared standard. New code must preserve the built-in section
  sign and use explicit math source or a documented semantic sphere macro.
* A local notation exception must be declared at first use and must not
  redefine a shared symbol. Semantic stage labels and typed cross-references
  are preferred to relative references such as "above" or "below".

### 0.9 Thesis source aliases

The following are thesis-source commands for objects defined in the registry;
they are source aliases, not additional semantic definitions.

| Object family | Thesis source commands |
|---|---|
| Probability space and moments | $\OP$, $\FF$, $\PP$, $\E$, $\Var$, $\Cov$ |
| Domains and meshes | $\Ddom$, $\M$, $\Sdom$, $\Tdom$, $\Vdom$, $\Pdom$, $\SP$, $\Kh$, $\Sone$, $\Stwo$ |
| Intrinsic metrics | $\rhoM$, $\rhoS$, $\rhoT$, $\rhoSP$ |
| Scalar and helper spaces | $\R$, $\C$, $\N$, $\K$, $\cH$, $\cV$, $\cB$ |
| Basic algebra | $\norm{\cdot}$, $\abs{\cdot}$, $\ip{\cdot}{\cdot}$ |
| Graph objects | $\Graph$, $\Vertices$, $\Edges$, $\Nbhd$, $\cob$, $\InvProp$, $\Prop$ |
| Named operators and distributions | $\Lap$, $\tr$, $\argmax$, $\argmin$, $\Gau$ |
| Collision-safe shared objects | $\Wnoise$, $\LOU$, $\lambdaReg$, $\rhoADMM$ |

This is an inventory of existing thesis aliases, not an approved shared macro API. Use the
registered mathematical symbol in new source, or a tested semantic macro that renders that exact
symbol with the correct math role and typeface. The alias must not decide the mathematical
meaning. Do not assume these commands exist in Markdown, MathJax, or another document.

### 0.10 Current thesis source boundary and reconciliation decisions

The inventory was reconciled on 2026-08-22 against the 35 entries selected by
the canonical assembled-chapter list in `thesis.tex`, including selected main
chapters, appendices, and supplementals. Files under `archive/` and catalog
entries not selected by that list do not establish shared notation. In
particular, the unassembled SMPL main and appendix entries are outside this
registry audit.

The 2026-11-18 reconciliation compared the active thesis global and local libraries with this
registry. The existing global registry and 38 printable symbols matched; the new scoped surface,
finite-element, and physical-channel entries in Sections 1.5 and 6.7–6.8 extend that baseline from
the current coupled skin--gear chapter. This bounded extension does not repeat the historical
assembled-source audit or certify all local proof variables and macro renderings. The dated
reconciliation report records provenance, linked glossary additions, and remaining review scope.

The registry includes a symbol when it is reused across assembled sources,
belongs to a stable thesis-wide family, or needs an explicit collision rule.
Application variables and one-off proof variables remain local when they
are introduced at first use and do not collide with a reserved symbol.

The audit identified the following source migrations, which were applied to
the assembled TeX sources in the 2026-08-22 propagation pass. The symbols on
the right are authoritative here.

| Former collision in assembled source | Authoritative distinction |
|---|---|
| $\varpi$ for both the Mellin--Barnes conic invariant and a regularization weight | retain $\varpi$ for the conic invariant; use $\lambda_{\mathrm{reg}}$ for the regularization weight |
| $\varrho(A)$ for the Schatten ratio and $\varrho$ for an ADMM penalty | retain $\varrho(A)$ for the Schatten ratio; use $\rho_{\mathrm{ADMM}}$ for the ADMM penalty |
| $\mathcal{W}$ and $W$ used interchangeably for white noise | use $\mathcal{W}$ for the white-noise GRF in SPDEs and $W(h)$ for the associated isonormal process |
| $L$ for a generic/SPDE operator and the Ornstein--Uhlenbeck generator | retain $L$ for the generic operator; use $L_{\mathrm{OU}}=-\delta D$ outside a locally declared Malliavin-only scope |

---

### 0.11 Meaning Before Source Shortcuts

Resolve the mathematical object and scope first, then its registered glyph, typeface, and math
role, and only then its implementation. A symbol with the right outline but the wrong meaning or
spacing class is not an acceptable substitute. The following examples use existing entries:

| Object | Explicit math source | Important distinction |
|---|---|---|
| Probability measure | `\mathbb{P}` | Not plain italic `P` or the paragraph-sign command `\P` |
| White-noise generalized field | `\mathcal{W}` | Not the distinct isonormal process `W(h)` |
| Sphere | `\mathbb{S}` | Not the section-sign command `\S` |
| Divergence on a manifold block | `\operatorname{div}_{\mathcal{M}_k}` | Named operator spacing, not italic letters `div` |
| Regularization weight | `\lambda_{\mathrm{reg}}` | Upright descriptive subscript; not reserved `\varpi` |
| ADMM penalty | `\rho_{\mathrm{ADMM}}` | Not the distinct operator functional `\varrho(A)` |

Use these inside math mode in `.tex`, normally `\(...\)` inline and explicit equation/align
environments for displays. Literal source in this table is intentional: it remains readable
without loading thesis macros. Use the shared LaTeX macro standard for implementation and spacing.
This clarification changes implementation guidance, not the mathematical definitions below.
The full inventory still needs a per-entry typeface/math-role/glossary audit; in particular, the
generic bold wording, existing vector glyphs, upright-differential examples, and the reused ASCII
name `eps` must be reconciled explicitly rather than normalized blindly.

### 0.12 Thesis reconciliation adopted on 2026-11-27

The 2026-11-26 assembled-thesis audit resolves the following roles. Use the
linked printable symbol keys where a document lists notation. Symbols for
application-specific designs retain their stated scope.

| Family | Default or scoped notation | Printable keys |
|---|---|---|
| Contours and operators | $\Gamma_{\mathrm{Br}}$ is a Bromwich contour and $\Gamma_{\mathrm{MB}}$ a Mellin–Barnes contour. $\mathcal C_Y$ denotes latent covariance, $\mathcal L_{\mathrm{SPDE}}$ the SPDE operator, and $\mathcal L=-\ell$ negative log likelihood. | `sym:bromwich_contour`, `sym:mellin_contour`, `sym:negative_loglik` |
| Factor geometry | $L_S,L_T$ are the factor Laplacians, $a_S,a_T$ are interval lengths, and $P_S,P_T$ are torus periods. | `sym:factor_laplacians`, `sym:interval_lengths`, `sym:torus_periods` |
| Spectral basis | Smooth compact eigenpairs use $(\mu_j,\varphi_j)$, product modes $(\Lambda_{jk},\Phi_{jk})$, and spherical modes $(\mu_\ell,Y_{\ell,m})$. Mesh eigenpairs use $(\lambda_{h,j},\symbf\phi_{h,j})$ in finite coordinates. Resolvents use $r_j,r_{h,j}$. | `sym:product_eigenpair`, `sym:sphere_spectrum`, `sym:mesh_eigenpair`, `sym:resolvent_eigenvalues` |
| Likelihood and computation | $\symbf\vartheta_{\mathrm{cov}}=(\symbf\theta_y,\symbf\theta_z)$ groups covariance and noise parameters. $\symbf\zeta$ is the unconstrained fit coordinate, $\symbf\eta=H_nY$ the linear predictor, and $\psi$ the hyperparameter layer. | `sym:covariance_parameters`, `sym:computational_coordinates` |
| Observed and latent precision | $\symbf Q_{Z,n}=\symbf\Sigma_n^{-1}$ is finite observation precision. Use $\symbf P_{\mathrm{ec},n}$ for error-contrast precision and $\symbf Q_{\mathrm{post}}$ for conditional latent precision. Use the suffix $o$ for observed cells in grid models. | `sym:observation_precision`, `sym:error_contrast_precision`, `sym:latent_posterior_precision` |
| Graph scope | Use $\mathsf d$ for the oriented coboundary, $\symbf D_w$ for diagonal edge weights, and $\mathcal A_w$ for the stacked energy map. Distinguish the constrained $\symbf Q_{\mathrm{int}}$ from the proper $\symbf Q_{\mathrm{prop}}$, which has $\kappa>0$. Distinguish candidate $M^\parallel,M^\times$ from fitted active counts $s^\parallel,s^\times$. | `sym:edge_weights_diagonal`, `sym:graph_energy_map`, `sym:intrinsic_precision`, `sym:proper_ridge_precision`, `sym:candidate_edge_counts`, `sym:active_edge_counts` |
| Field restrictions and Hilbert views | Use $Y_x,Y_t$ for pointwise restrictions. Use $X(x)=[Y_x]_{H_T}$ and $X_T(t)=[Y_t]_{H_S}$ for section equivalence classes. State the almost-everywhere qualification and any fixed-site version. | `sym:field_restrictions`, `sym:hilbert_field_views`, `sym:hilbert_section_spaces` |
| Continuous and sampled spectra | Write $X_{T,\Delta}[i]=X_T(i\Delta)$, $k_\Delta=i-i'$, and $\omega_\Delta\in[-\pi,\pi]$ in radians per sample. Use $f_j^{\mathrm{cont}}(\xi_T)$ at physical angular frequency and $f_{X_{T,\Delta}}^{\mathrm{spec}}(\omega_\Delta)$ for the sampled Fourier series spectrum. Use the qualifiers in $f_X^{\mathrm{spec}}(\xi_S)$ and $F_X^{\mathrm{spec}}(\mathrm d\xi_S)$ for operator-valued spectra. | `sym:sampled_map_field`, `sym:sampled_lag`, `sym:sampled_frequency`, `sym:continuous_mode_spectrum`, `sym:sampled_map_spectrum`, `sym:function_valued_spectrum`, `sym:function_valued_spectral_measure` |
| Forcing and noise | Use $\mathcal W$ for the generalised field, $W(h)$ for its isonormal action, and $\mathcal W_s,\mathcal W_g$ for channel fields. Use $W_{\mathrm{spec}}(\mathrm d\xi)$ and $W_{\mathrm{phys}}(\mathrm dv)$ for random measures and state the control measures. Use $\varepsilon$ for measurement error and $\epsilon_S,\epsilon_T,\epsilon_{12}$ for Stein weights. | `sym:spectral_noise_measure`, `sym:physical_noise_measure`, `sym:channel_white_noise`, `sym:stein_mixture_weights` |
| SMPL | Use $\symbf\beta_{\mathrm{shape}}$ and $\symbf\theta_{\mathrm{pose}}$ for the finite shape and pose vectors. | `sym:smpl_shape`, `sym:smpl_pose` |

A label borrowed from a source or an implementation can be retained when its scope
is stated and its mapping to the corresponding mathematical object is explicit.

---

## 1. Domains, aliases, points, axes, dimensions, indices

*category_id*: `CAT-DOM`  
*category_scope*: deterministic domains, manifold blocks, points, axes, dimension and index conventions

### 1.1 Domains and product structure

The common domain of every thesis field model is
$\mathcal{D}=\mathcal{S}\times\mathcal{T}$, with $u=(x,t)$.
The spatial and temporal factors may be continuous, finite, or countable,
and may have boundaries or endpoints. Purely spatial or temporal models use
a singleton for the other factor. Component indices and covariates are
declared separately from this space--time domain.
For evolving geometry, distinguish the reference product from its
time-dependent physical image or admissible support. The latter is described
by a geometry map or restriction; it need not itself be a Cartesian product.
Product indexing implies neither covariance separability nor complete-grid
observations. This is the author-confirmed convention of 2026-11-14.

* `symbol`: $\mathcal{D}$
  * `glossary_key`: `sym:domain`
  * `name`: `Domain` 
  * `ascii_name`: `D`
  * `meaning`: space--time indexing or reference product domain for a field
  * `type_shape`: set
  * `notes`: $\mathcal{D}=\mathcal{S}\times\mathcal{T}$; component or covariate extensions are declared explicitly without redefining $\mathcal{D}$

* `symbol`: $\mathcal{M}$
  * `glossary_key`: `sym:geometric_domain`
  * `ascii_name`: `M`
  * `meaning`: geometric domain (product of manifold blocks only, no covariates)
  * `type_shape`: set
  * `notes`: $\mathcal{M}$ is a product of named manifold blocks, e.g. $\mathcal{S}\times\mathcal{T}$

* `symbol`: $\tilde{\mathcal{M}}$
  * `glossary_key`: `sym:restricted_domain`
  * `ascii_name`: `M_tilde`
  * `meaning`: restricted manifold (subset of a manifold block with inherited metric)
  * `type_shape`: set
  * `notes`: use the tilde only when the restriction must be explicit; otherwise $\mathcal{M}$ may be understood as already restricted by context

* `symbol`: $\mathcal{M}_k$
  * `glossary_key`: `sym:manifold_block`
  * `ascii_name`: `M_k`
  * `meaning`: generic manifold block in the product decomposition of $\mathcal{M}$
  * `type_shape`: set (manifold), index $k\in\{1,\dots,K\}$
  * `use`: instantiate as $\mathcal{M}_1$, $\mathcal{M}_2$, ... for concrete blocks; bind each to a domain alias (e.g. $\mathcal{S}$, $\mathcal{T}$) once the block type is chosen
  * `notes`: one entry covers all block indices; add aliases in `domain_geometry_covariates*.md`

* `symbol`: $\mathcal{P}$
  * `glossary_key`: `sym:component_domain`
  * `ascii_name`: `P_component_domain`
  * `meaning`: multivariate component domain (index set for vector-valued fields)
  * `type_shape`: set, typically a finite set $\{1,\dots,p\}$
  * `notes`: use together with the dimension symbol $p$ when a field has multiple components

* `symbol`: $u,v$
  * `ascii_name`: `u`, `v`
  * `use`: $u\in\mathcal{D}$, $v\in\mathcal{D}$, $u'$
  * `meaning`: generic points in the full domain; when two points are compared, the second is denoted with a prime $u'$ (ASCII: `u__prime`)
  * `type_shape`: elements of $\mathcal{D}$
  * `where_used`: `CT_kernel_specs.md`, `CT_model_structure_specs.md`

* `symbol`: $(x,t)$
  * `ascii_name`: `(x,t)`
  * `meaning`: shorthand for a point $u \in \mathcal{S}\times\mathcal{T}$
  * `type_shape`: ordered pair
  * `notes`: convenience alias only; mathematically equivalent to $u$; $x$ is reserved for the spatial point and $t$ for the temporal point

* `symbol`: $\mathcal{X}$
  * `glossary_key`: `sym:covariate_space`
  * `ascii_name`: `X`
  * `meaning`: covariate / attribute space attached to points (non-geometric by default)
  * `type_shape`: set, typically $\mathcal{X}\subseteq \mathbb{R}^q$ (mixed discrete/continuous allowed)
  * `notes`: $\mathcal{X}$ is not a manifold block unless explicitly promoted to geometry in `domain_geometry_covariates*.md`

* `symbol`: $K$
  * `glossary_key`: `sym:block_count`
  * `ascii_name`: `K`
  * `meaning`: number of manifold blocks in $\mathcal{M}$
  * `type_shape`: integer

* `symbol`: $\overline{\mathcal{D}}$
  * `ascii_name`: `D_closure`
  * `meaning`: closure of the domain $\mathcal{D}$ (includes boundary)
  * `type_shape`: set

* `symbol`: $\partial\mathcal{D}$
  * `glossary_key`: `sym:boundary`
  * `ascii_name`: `partial_D`
  * `meaning`: boundary of the domain, $\partial\mathcal{D} = \overline{\mathcal{D}} \setminus \mathcal{D}^\circ$
  * `type_shape`: set

* `symbol`: $\mathcal{N}$
  * `glossary_key`: `sym:target_manifold`
  * `ascii_name`: `N`
  * `name`: Target manifold
  * `meaning`: manifold underlying the target-space RKHS; values of a field may be functions on $\mathcal{N}$
  * `type_shape`: set (manifold)
  * `notes`: 
      * $\mathcal{N}$ is **not** part of the indexing domain $\mathcal{M}$ unless explicitly promoted.
      * Any existing manifold block type used in $\mathcal{M}$ may also be used as $\mathcal{N}$.
      * Scalar targets correspond to the degenerate case $\mathcal{N}=\{\ast\}$.

* `symbol`: $\mathcal{K}_h$
  * `glossary_key`: `sym:kh`
  * `ascii_name`: `K_h`
  * `name`: Mesh / triangulation
  * `use`: $\mathcal{K}_h$, $\mathcal{K}_{i,h}$
  * `meaning`: mesh or triangulation used as a discrete geometric domain or as an approximation to a smooth manifold block
  * `type_shape`: finite simplicial complex or discrete cell complex, indexed by resolution parameter $h$
  * `notes`:
      * use $\mathcal{K}_h$ for the mesh itself
      * use $\mathcal{K}_{i,h}$ when a block-indexed family of meshes is needed
      * do not use $M_h$ for the mesh when $M_h$ is reserved locally for a mass matrix or for an embedded polyhedral surface


### 1.2 Domain aliases (replace generic block indexing)

Project rule: **domain aliases replace generic block notation** once a concrete domain is specified.

* A *domain alias* is a short name for a manifold block used consistently across theory, specs, and code.
* Domain aliases are **not written as subscripts**. Use numeric suffixes instead.

Canonical alias forms (defaults; user may override):

* Euclidean “space” block: $\mathcal{S}$, $\mathcal{S}1$, $\mathcal{S}2$, ...
* Euclidean “time” block: $\mathcal{T}$, $\mathcal{T}1$, $\mathcal{T}2$, ...
* Sphere block: $\mathcal{S}\mathcal{P}$, $\mathcal{S}\mathcal{P}1$, ...
* Torus block: $\mathcal{T}\mathcal{R}$, $\mathcal{T}\mathcal{R}1$, ...
* Discrete block: $\mathcal{D}\mathcal{C}$, $\mathcal{D}\mathcal{C}1$, ...

Notes:

* The *manifold type* is declared in `domain_geometry_covariates*.md`; the alias is a naming convention.
* If two Euclidean blocks are both “space-like”, use $\mathcal{S}1$ and $\mathcal{S}2$ (not $\mathcal{S}_1$, $\mathcal{S}_2$).

### 1.3 Point aliases

Project rule: the spatial point is $x$ and the temporal point is $t$. Numeric
suffixes distinguish multiple blocks of the same type. The former spatial-point
alias $s$ is retired; $s$ remains available for Sobolev orders, Mellin
variables, sparsity indices, and other explicitly declared non-spatial uses.

Examples:

* point in $\mathcal{S}$: $x\in\mathcal{S}$
* point in $\mathcal{S}2$: $x2\in\mathcal{S}2$
* point in $\mathcal{T}$: $t\in\mathcal{T}$
* point on a sphere block: $x\in\mathcal{S}\mathcal{P}$ when the block is unambiguous

### 1.4 Axes, dimensions, and indices

* `symbol`: $d_{\mathcal{M}_k}$
  * `glossary_key`: `sym:block_dimension`
  * `ascii_name`: `d_Mk`
  * `meaning`: intrinsic dimension of a manifold block $\mathcal{M}_k$ (or its alias)
  * `type_shape`: integer
  * `notes`: examples include $d_{\mathcal{S}}$, $d_{\mathcal{T}}$

* `symbol`: $d$
  * `ascii_name`: `d`
  * `meaning`: total geometric dimension of $\mathcal{M}$, or of the active geometric domain when the context has been restricted
  * `type_shape`: integer
  * `notes`: for $\mathcal{S}\times\mathcal{T}$, $d=d_{\mathcal{S}}+d_{\mathcal{T}}$

* `symbol`: $q$
  * `glossary_key`: `sym:covariate_dimension`
  * `ascii_name`: `q`
  * `meaning`: covariate/attribute dimension for $\mathcal{X}$
  * `type_shape`: integer

* `symbol`: $p$
  * `glossary_key`: `sym:component_count`
  * `ascii_name`: `p`
  * `meaning`: multivariate dimension (number of components in $\mathcal{P}$)
  * `type_shape`: integer, typically $p\ge 1$
  * `notes`: $\mathcal{P}$ is often realized as the index set $\{1,\dots,p\}$.
    Author decision, 2026-11-13: $p$ is reserved for this dimension. It does not
    count mean coefficients or parameters; use $n_{\symbf\beta}$ and
    $n_{\symbf\vartheta}$. Standard local roles remain: a density $p(\cdot)$
    written with its arguments, an $L^p$ or $\mathbb D^{k,p}$ exponent, the order
    of a Fox--H or Wright function, and a reported $p$-value.

* `symbol`: $n_Y$
  * `glossary_key`: `sym:n_latent`
  * `ascii_name`: `n_Y`
  * `meaning`: number of latent values retained in a finite calculation
  * `type_shape`: integer
  * `use`: $\symbf Y\in\mathbb R^{n_Y}$, $\symbf H\in\mathbb R^{n\times n_Y}$
  * `notes`: replaces $m$, which is reserved for the mean function.

* `symbol`: $n_{\symbf\beta}$
  * `glossary_key`: `sym:n_beta`
  * `ascii_name`: `n_beta`
  * `meaning`: number of mean coefficients (columns of the design matrix $\symbf X$)
  * `type_shape`: integer
  * `use`: $\symbf\beta\in\mathbb R^{n_{\symbf\beta}}$, $\operatorname{rank}\symbf X=n_{\symbf\beta}<n$
  * `notes`: replaces the former $p$ (manifolds, Arizona monsoon) and $q$
    (common models) for this count. $q$ keeps its covariate-dimension meaning.

* `symbol`: $n_{\symbf\vartheta}$
  * `glossary_key`: `sym:n_vartheta`
  * `ascii_name`: `n_vartheta`
  * `meaning`: number of likelihood parameters (length of $\symbf\vartheta$)
  * `type_shape`: integer
  * `use`: $\symbf\vartheta\in\mathbb R^{n_{\symbf\vartheta}}$, $\mathcal N_{n_{\symbf\vartheta}}(0,I_{n_{\symbf\vartheta}})$

* `symbol`: $i,j$
  * `ascii_name`: `i`, `j`
  * `meaning`: generic point/sample indices
  * `type_shape`: integers

* `symbol`: $\ell$
  * `glossary_key`: `sym:harmonic_degree`
  * `ascii_name`: `ell`
  * `meaning`: harmonic degree (spherical blocks)
  * `type_shape`: integer, $\ell\in\{0,1,2,\dots\}$

---

### 1.5 Evolving spatial surfaces and their scoped geometry

These entries extend the geometry vocabulary for the thesis's moving-body model. They do not
replace the fixed reference product domain $\mathcal D=\mathcal S\times\mathcal T$.
Declare the correspondence between a reference surface and the current physical surface before
moving fields or operators between them. A physical surface depending on time is not, by notation
alone, a declaration of a new independent product factor. Definitions and scope are recorded in
[evolving-surface-discretisation.md](../../definitions/library/evolving-surface-discretisation.md).

* `symbol`: $\mathcal{M}(t)$
  * `name`: moving spatial surface
  * `ascii_name`: `moving_surface`
  * `meaning`: a time-indexed spatial surface in the coupled skin--gear model
  * `type_shape`: a two-dimensional manifold embedded in three-dimensional Euclidean space
  * `math_role`: ordinary mathematical object
  * `typeface`: calligraphic manifold symbol with italic time argument
  * `latex_source`: `\mathcal{M}(t)`
  * `glossary_key`: `sym:moving-surface`
  * `definition`: `evolving-surface-discretisation.md`
  * `where_used`: thesis `CT_main_FirefighterSkinGearUseCase_chapter.tex` and its declared coupled-model scope

* `symbol`: $\symbf n$
  * `name`: surface unit normal
  * `ascii_name`: `surface_normal`
  * `meaning`: the declared oriented unit normal to the current surface
  * `type_shape`: a unit vector in three-dimensional ambient space
  * `math_role`: ordinary mathematical object
  * `typeface`: bold vector alphabet in the thesis profile
  * `latex_source`: `\symbf n`
  * `glossary_key`: `sym:surface-normal`
  * `definition`: `evolving-surface-discretisation.md`
  * `where_used`: thesis `CT_main_FirefighterSkinGearUseCase_chapter.tex` and its declared coupled-model scope

## 2. Metrics, distances, lags, anisotropy, covariates

*category_id*: `CAT-GEO`  
*category_scope*: deterministic geometry objects produced by `domain_geometry_covariates*.md` and consumed by kernels

### 2.1 Metrics and distances

* `symbol`: $\rho_{\mathcal{M}_k}$
  * `glossary_key`: `sym:metric`
  * `ascii_name`: `rho_Mk`
  * `use`: $\rho_{\mathcal{M}_k}(\cdot,\cdot)$, $\rho_k$, $\rho_{\mathcal{S}}$, $\rho_{\mathcal{T}}$
  * `meaning`: metric (or pseudometric) on manifold block $\mathcal{M}_k$ (or its alias)
  * `type_shape`: function $\mathcal{M}_k\times\mathcal{M}_k\to \mathbb{R}_{\ge 0}$
  * `where_used`: `domain_geometry_covariates*.md`, `CT_kernel_specs.md`
  * `notes`: For a generic block use $\rho_{\mathcal{M}_k}$ or $\rho_k$; once an alias is fixed (e.g., $\mathcal{S}$), use the alias (e.g., $\rho_{\mathcal{S}}$).

* `symbol`: $r_{\mathcal{M}_k}$
  * `ascii_name`: `r_Mk`
  * `meaning`: radial distance between two points in block $\mathcal{M}_k$
  * `type_shape`: scalar, $r_{\mathcal{M}_k}=\rho_{\mathcal{M}_k}(a,a')$
  * `notes`: used when a kernel is written as a radial function

### 2.2 Complete points and signed lags

Write $u=(x,t)$ and $u'=(x',t')$ on a space--time product.
For Euclidean factors, $h_S=x-x'$ is the spatial lag and $h_T=t-t'$ the
temporal lag; $\ell=(h_S,h_T)$ is the combined lag. These geometric variables
remain unbold, including coordinates with several Euclidean components.
Radial reductions use $r_S=\|h_S\|$ and $r_T=\|h_T\|$.
On a general manifold, use two locations and the declared metric, not
subtraction. Implementation block tensors may retain explicit block labels
such as $h_{\mathcal M_j}$; manuscript space--time pairs use $(h_S,h_T)$.
The letters $h$ and $k$ alone are not lags (author decision of 2026-11-29).

### 2.3 Anisotropy maps and anisotropic distance

* `symbol`: $A_{\mathcal{M}_k}$
  * `glossary_key`: `sym:anisotropy_map`
  * `ascii_name`: `A_Mk`
  * `meaning`: deterministic anisotropy linear map for Euclidean block $\mathcal{M}_k$
  * `type_shape`: matrix in $\mathbb{R}^{d_{\mathcal{M}_k}\times d_{\mathcal{M}_k}}$
  * `constraints`: typically $A_{\mathcal{M}_k}$ is nonsingular; SPD constraints may be imposed by geometry
  * `notes`: kernels do not define anisotropy; geometry does

* `symbol`: $B_{\mathcal{M}_k}$
  * `ascii_name`: `B_Mk`
  * `meaning`: SPD anisotropy/metric matrix for Euclidean block $\mathcal{M}_k$ (Mahalanobis form)
  * `type_shape`: matrix in $\mathbb{R}^{d_{\mathcal{M}_k}\times d_{\mathcal{M}_k}}$
  * `notes`: used when anisotropy is expressed as $\|h\|_{B_{\mathcal{M}_k}}$; defined by geometry, not kernels

* `symbol`: $r_{\mathcal{M}_k,\mathrm{aniso}}$
  * `ascii_name`: `r_Mk_aniso`
  * `meaning`: anisotropic radial distance
  * `type_shape`: scalar
  * `definition`: $r_{\mathcal{M}_k,\mathrm{aniso}}=\|A_{\mathcal{M}_k}(a-a')\|_2$ (Euclidean blocks)

* `symbol`: $(r_1,r_2)$
  * `ascii_name`: `(r_1,r_2)`
  * `meaning`: joint radial distances for a two-input kernel
  * `type_shape`: element of $\mathbb{R}_{\ge 0}^2$
  * `definition`: $r_k = \rho_{\mathcal{M}_k}(a_k,a_k')$
  * `notes`: used for radial or distance-only two-input kernels

### 2.4 Geometry-to-kernel handoff objects

* `symbol`: `LagFeatures`
  * `ascii_name`: `LagFeatures`
  * `meaning`: geometry output object passed to kernels
  * `type_shape`: structured object / dict
  * `components`:
    * $r_{\mathrm{iso}}[\mathcal{M}_k]$: isotropic distance matrices per block
    * $r_{\mathrm{aniso}}[\mathcal{M}_k]$: anisotropic distance matrices per block (if present)
    * $h[\mathcal{M}_k]$: signed lag tensors per Euclidean block (if requested)
  * `notes`: exact shapes are defined in `domain_geometry_covariates*.md`

* `symbol`: `DistanceCombineSpec`
  * `ascii_name`: `DistanceCombineSpec`
  * `meaning`: deterministic specification for combining per-block distances into a joint distance object
  * `type_shape`: structured object / dict
  * `notes`: defines geometry-level combination semantics before kernel evaluation

* `symbol`: `DomainOperatorDef`
  * `ascii_name`: `DomainOperatorDef`
  * `meaning`: operator-definition object for a block/domain (operator family, parameters, boundary semantics)
  * `type_shape`: structured object / dict
  * `notes`: used when domain operators are declared as part of geometry/runtime representations

* `symbol`: `DomainOperatorStructure`
  * `ascii_name`: `DomainOperatorStructure`
  * `meaning`: resolved operator-structure object exposed by domain runtime representations
  * `type_shape`: structured object / dict
  * `notes`: may include eigenpair metadata, discretization level, and approximation markers

* `symbol`: `domain_properties`
  * `ascii_name`: `domain_properties`
  * `meaning`: deterministic runtime payload summarizing domain identity and block-level properties
  * `type_shape`: dictionary / structured object
  * `notes`: includes representation-facing flags such as geometry source, mesh policy, and operator compatibility

### 2.5 Covariates / attributes

The covariate dimension is $q$, as defined in Section 1.4. Its definition is
kept there with the other dimensions and indices.

* `symbol`: $c$
  * `glossary_key`: `sym:covariate`
  * `ascii_name`: `c`
  * `use`: $c\in \mathcal{X}$
  * `meaning`: covariate vector attached to a point
  * `type_shape`: typically $c\in \mathbb{R}^q$ (may include categorical components)
  * `notes`: $x$ is reserved for the spatial point and is not reused for a covariate vector

---

## 3. Spectral and harmonic notation

*category_id*: `CAT-SPEC`  
*category_scope*: Euclidean Fourier symbols and non-Euclidean harmonic symbols

### 3.1 Euclidean spectral variables

* `symbol`: $\xi_{\mathcal{M}_k}$
  * `ascii_name`: `xi_Mk`
  * `meaning`: Euclidean frequency vector for block $\mathcal{M}_k$
  * `type_shape`: vector in $\mathbb{R}^{d_{\mathcal{M}_k}}$
  * `notes`: when the aliases are fixed, use $\xi_S$, $\xi_{S1}$, $\xi_{S2}$,
    or $\xi_T$. A mixed sphere--time expansion may instead use $\omega$ for
    the temporal frequency.

* `symbol`: $\zeta_{\mathcal{M}_k}$
  * `ascii_name`: `zeta_Mk`
  * `meaning`: radial frequency (frequency magnitude)
  * `type_shape`: scalar, $\zeta_{\mathcal{M}_k}=\|\xi_{\mathcal{M}_k}\|$

### 3.2 Spherical harmonic variables

* `symbol`: $Y_{\ell,m}$
  * `glossary_key`: `sym:spherical_harmonic`
  * `ascii_name`: `Y_ell_m`
  * `meaning`: spherical harmonic (basis function)
  * `type_shape`: function on $\mathbb{S}^{d}$ (dimension determined by the spherical block)
  * `notes`: $\ell$ is the harmonic degree and $m$ is its multiplicity index.
    The unadorned symbol $m$ remains reserved for a mean function elsewhere in
    the registry.

* `symbol`: $\mu_{\ell}$
  * `ascii_name`: `mu_ell`
  * `meaning`: Laplace–Beltrami eigenvalue associated with degree $\ell$
  * `type_shape`: scalar
  * `definition`: $\mu_{\ell}=\ell(\ell+d-1)$ for $\mathbb{S}^{d}$

Notes:

* The symbol $\lambda$ is reserved for other uses; spherical eigenvalues use $\mu_{\ell}$.

### 3.3 Spectral conventions on compact manifolds (sphere, torus, products)

Project convention for **compact** manifold blocks (sphere, torus, etc.):

* Let $M$ be a compact Riemannian manifold block with Riemannian volume element $\mathrm{d}\mathrm{vol}$.
* Define the **normalized (probability) volume measure** $\mathrm{d}\omega = \mathrm{d}\mathrm{vol}/\mathrm{vol}(M)$ so that $\int_M \mathrm{d}\omega = 1$.
Write $\mathrm{vol}(M)$ for total Riemannian volume, $b_d=\mathrm{vol}(B_1^d)$
for unit-ball volume, and $\operatorname{area}(\mathbb S^d)$ for unit-sphere area.
If a basis $\phi_j$ is orthonormal in Riemannian volume, the basis for
probability volume is $\varphi_j=\sqrt{\mathrm{vol}(M)}\,\phi_j$. For the same
integral kernel, the spectral coefficient in the probability-normalised
expansion is the Riemannian-volume coefficient divided by $\mathrm{vol}(M)$.
Use the declared mass matrix and measure for discrete eigenvectors.

* Use an **orthonormal Laplace–Beltrami eigenbasis** $\{\varphi_j\}_{j\ge 0}$ in $L^2(M,\mathrm{d}\omega)$, i.e.
  $$
  -\Delta_M \varphi_j = \mu_j\,\varphi_j,
  \qquad
  \int_M \varphi_j(u)\,\overline{\varphi_{j'}(u)}\,\mathrm{d}\omega(u)=\delta_{jj'}.
  $$

With this convention, for any $g\in L^2(M,\mathrm{d}\omega)$:

* **forward (harmonic coefficients):**
  $$
  \widehat g_j = \int_M g(u)\,\overline{\varphi_j(u)}\,\mathrm{d}\omega(u),
  $$
* **backward (reconstruction):**
  $$
  g(u)=\sum_{j\ge 0}\widehat g_j\,\varphi_j(u),
  $$
  with convergence in $L^2(M,\mathrm{d}\omega)$.

Kernel / spectrum relation on compact blocks (RF regime):

* A (second-order) kernel admits a compact-manifold spectral representation when
  $$
  C(u,v)=\sum_{j\ge 0} a_j\,\varphi_j(u)\,\overline{\varphi_j(v)},
  \qquad a_j\ge 0,
  $$
  and the integrated marginal variance is
  $\int_M C(u,u)\,\mathrm{d}\omega(u)=\sum_{j\ge 0} a_j$ when the sum is finite.
  If the diagonal is constant, its common value equals this integral.

#### 3.3.1 Torus ($\mathbb{T}^d$) Fourier-series convention

Let $M=\mathbb{T}^d_P$ be a $d$-torus with per-axis periods $P=(P_1,\ldots,P_d)$ and coordinates $x\in\prod_{i=1}^d[0,P_i)$.

Define the integer frequency index $n\in\mathbb{Z}^d$ and the corresponding (angular) frequency vector
$$
\xi_n = 2\pi\left(\frac{n_1}{P_1},\ldots,\frac{n_d}{P_d}\right).
$$

Then the standard eigenbasis is
$$
\varphi_n(x)=e^{i\langle \xi_n, x\rangle},
\qquad n\in\mathbb{Z}^d,
$$
which is orthonormal in $L^2(\mathbb{T}^d_P,\mathrm{d}\omega)$ where $\mathrm{d}\omega=\mathrm{d}x/\prod_i P_i$.

Accordingly, for $g\in L^2(\mathbb{T}^d_P,\mathrm{d}\omega)$:

* **forward:**
  $$
  \widehat g[n] = \int_{\mathbb{T}^d_P} g(x)\,e^{-i\langle \xi_n, x\rangle}\,\mathrm{d}\omega(x),
  $$
* **backward:**
  $$
  g(x)=\sum_{n\in\mathbb{Z}^d} \widehat g[n]\,e^{i\langle \xi_n, x\rangle}.
  $$

Stationary covariance / spectrum relation on $\mathbb{T}^d_P$ (RF regime):

$$
K(h)=\sum_{n\in\mathbb{Z}^d} f[n]\,e^{i\langle \xi_n, h\rangle},
\qquad
f[n]=\int_{\mathbb{T}^d_P} C(h)\,e^{-i\langle \xi_n, h\rangle}\,\mathrm{d}\omega(h),
$$

where $h=x-y$ is the wrapped lag in $\mathbb{T}^d_P$.
For real-valued processes, the discrete spectrum satisfies $f[n]\in\mathbb{R}_{\ge 0}$ and $f[-n]=f[n]$.

#### 3.3.2 Sphere ($\mathbb{S}^d$) harmonic convention

Let $M=\mathbb{S}^d$ with uniform probability measure $\mathrm{d}\omega=\mathrm{d}\mathrm{vol}/\mathrm{vol}(\mathbb{S}^d)$.
Let $\{Y_{\ell,m}\}$ denote spherical harmonics, orthonormal in $L^2(\mathbb{S}^d,\mathrm{d}\omega)$.

For $g\in L^2(\mathbb{S}^d,\mathrm{d}\omega)$:

* **forward:**
  $$
  \widehat g_{\ell m} = \int_{\mathbb{S}^d} g(u)\,\overline{Y_{\ell,m}(u)}\,\mathrm{d}\omega(u),
  $$
* **backward:**
  $$
  g(u)=\sum_{\ell=0}^{\infty}\sum_{m=1}^{N_{d,\ell}} \widehat g_{\ell m}\,Y_{\ell,m}(u).
  $$

Stationary (isotropic) covariance / spectrum relation on $\mathbb{S}^d$ (RF regime):

$$
C(u,v)
=\sum_{\ell=0}^{\infty}\sum_{m=1}^{N_{d,\ell}} a_{\ell}\,Y_{\ell,m}(u)\,\overline{Y_{\ell,m}(v)},
\qquad a_{\ell}\ge 0.
$$

If $C$ is isotropic so that $C(u,v)=C(r)$ with $r$ the geodesic distance, then by the addition theorem:

$$
C(r)=\sum_{\ell=0}^{\infty} a_{\ell}\,N_{d,\ell}\,P_{\ell}^{(d)}(\cos r),
$$

where $N_{d,\ell}$ is the multiplicity (dimension) of the degree-$\ell$ harmonic subspace and $P_{\ell}^{(d)}$ is the appropriate Gegenbauer/Legendre-type polynomial.

#### 3.3.3 Products of compact manifolds

If $M=M_1\times M_2$ is a product of compact blocks, use tensor-product eigenfunctions
$\varphi_{j_1,j_2}(u_1,u_2)=\varphi^{(1)}_{j_1}(u_1)\,\varphi^{(2)}_{j_2}(u_2)$.
Spectral coefficients (and covariance expansions) are indexed by the corresponding multi-index.

### 3.4 Active-direction spectral notation

These symbols are used by the CT product-manifold chapter when a two-variable
spectrum is reduced to the direction that controls regularity, equivalence,
or local quadratic variation.

Let $F\in\{S,T,ST\}$ denote the active spectral direction: $S$ and $T$
denote axis directions, while $ST$ denotes the simultaneous high-frequency
product direction. In the same local statement, avoid the unadorned $F$ for a
spectral measure; use a decorated measure such as $F_Y$ instead.

* `symbol`: $D_F$
  * `ascii_name`: `D_F`
  * `meaning`: dimension of the active direction
  * `type_shape`: integer
  * `definition`: $D_S=d_S$, $D_T=d_T$, and $D_{ST}=d_S+d_T$

* `symbol`: $s_F$
  * `glossary_key`: `sym:active_order`
  * `ascii_name`: `s_F`
  * `meaning`: Korte--Stapff / CT active-direction Sobolev or RKHS order
  * `type_shape`: positive scalar
  * `constraints`: pointwise RF statements require $s_F>D_F/2$

* `symbol`: $\beta_F$
  * `ascii_name`: `beta_F`
  * `meaning`: effective facewise Sobolev order read by the likelihood on the resolved axis or balanced diagonal band
  * `type_shape`: positive scalar
  * `use`: $\beta_S=\max\{s_S,s_{ST}\}$, $\beta_T=\max\{s_T,s_{ST}\}$, and $\beta_{ST}=\max\{s_S,s_T,s_{ST}\}$ for the triple-scale product model
  * `notes`: $\beta_F$ is a likelihood-visible effective order and need not equal the named component order $s_F$.

* `symbol`: $\nu_F^{\mathrm{Loh}}$
  * `glossary_key`: `sym:local_smoothness`
  * `ascii_name`: `nu_F_Loh`
  * `meaning`: Loh/Stein local Matérn smoothness on the same active direction
  * `type_shape`: scalar
  * `definition`: $\nu_F^{\mathrm{Loh}}=s_F-D_F/2$
  * `notes`: retain the superscript whenever the global Stein--SSMM parameter
    $\nu$ is also in scope; it prevents a local-smoothness parameter from
    being mistaken for that model parameter.

* `symbol`: $\eta_F$
  * `glossary_key`: `sym:active_amplitude`
  * `ascii_name`: `eta_F`
  * `meaning`: active-direction microergodic residue / leading spectral amplitude
  * `type_shape`: positive scalar

* `symbol`: $\nu_i$, $s_i^{\mathrm{marg}}$, $c_i=\varphi_i$
  * `ascii_name`: `nu_i`, `s_i_marg`, `c_i`
  * `meaning`: Stein-family axis specialization of local smoothness, marginal Sobolev order, and microergodic residue
  * `type_shape`: positive scalars for $i\in\{S,T\}$
  * `use`: $s_i^{\mathrm{marg}}=\nu_i+d_i/2$ and $c_i=\varphi_i=\eta_i$
  * `notes`: cross-family statements use $\nu_F^{\mathrm{Loh}}$, $s_F$, and $\eta_F$; the axis notation is retained where the assembled Stein specialization uses it explicitly.

* `symbol`: $\rho_F$
  * `ascii_name`: `rho_F`
  * `meaning`: first subleading active-direction spectral gap
  * `type_shape`: positive scalar

* `symbol`: $g_{\theta,F}$
  * `ascii_name`: `g_theta_F`
  * `meaning`: active-direction spectral multiplier under parameter $\theta$
  * `type_shape`: positive function of one spectral variable
  * `use`: $$g_{\theta,F}(\lambda)=\eta_F(\theta)\lambda^{-s_F(\theta)}\{1+b_F(\theta)\lambda^{-\rho_F}+O(\lambda^{-\rho_F-\varepsilon_F})\}.$$
  * `notes`: suppress $\theta$ only when the parameter value is fixed by context.

### 3.5 Fox--H and Mellin--Barnes notation

These objects are shared by the assembled manifold and Fox--H chapters and
their appendices. They describe the analytic representation of a spectral
multiplier, not a second random field.

* `symbol`: $\mathfrak{H}_N$
  * `ascii_name`: `H_fraktur_N`
  * `use`: $\mathfrak{H}_2$ for the two-variable product-domain class
  * `meaning`: admissible $N$-variable Fox--H / Mellin--Barnes class used for spectral multipliers
  * `type_shape`: family of functions represented by $N$-fold Mellin--Barnes integrals
  * `notes`: do not confuse this analytic family with the noise Hilbert space $\mathfrak{H}$ in Section 12.

* `symbol`: $z=(z_1,\ldots,z_N)$
  * `ascii_name`: `z_MB`
  * `meaning`: Mellin--Barnes integration variable
  * `type_shape`: vector in $\mathbb{C}^N$
  * `notes`: a decorated form such as $z_{\mathrm{MB}}$ may be used when a statistical variable $z$ is also in scope.

* `symbol`: $\varpi$
  * `glossary_key`: `sym:conic_invariant`
  * `ascii_name`: `varpi_MB`
  * `meaning`: Mellin--Barnes conic-hull invariant controlling absolute convergence and admissible sectors
  * `type_shape`: real scalar
  * `use`: $\varpi(\alpha,A)=\min_{\lVert x\rVert=1}\sum_k\alpha_k\lvert x\mathbin{\cdot}A_k\rvert$
  * `notes`: $\varpi$ is reserved for this analytic invariant. A regularization weight is $\lambda_{\mathrm{reg}}$, not $\varpi$.

* `symbol`: $\varrho_j$
  * `glossary_key`: `sym:pole_location`
  * `ascii_name`: `varrho_j_pole`
  * `meaning`: crossed Mellin-pole location, appearing as a spectral decay exponent
  * `type_shape`: scalar pole coordinate indexed by $j$
  * `use`: $\lambda^{-\varrho_j}P_j(\log\lambda)$
  * `notes`: the subscript is mandatory. The operator functional $\varrho(A)$ in Section 12 is a separate, argument-bearing object, and unadorned $\varrho$ is not an ADMM penalty.

* `symbol`: $z_F^\star$
  * `ascii_name`: `z_F_star`
  * `meaning`: binding pole in active direction $F$
  * `type_shape`: pole location or pole-intersection point in Mellin space
  * `notes`: its location determines the active spectral order; the associated residue determines $\eta_F$.

* `symbol`: $\operatorname{Res}_{z=z_F^\star}$
  * `ascii_name`: `Res_z_F_star`
  * `meaning`: residue functional at the binding pole
  * `type_shape`: scalar or matrix, matching the spectral multiplier


## 4. Random fields, generalized random fields, and second-order objects

*category_id*: `CAT-RFGRF`  
*category_scope*: $Y$, $Z$, covariance/variogram objects; RF vs GRF distinctions


### 4.0 Target-space RKHS

* `symbol`: $\mathcal{H}(\mathcal{N})$
  * `glossary_key`: `sym:target_rkhs`
  * `ascii_name`: `H_N`
  * `meaning`: reproducing kernel Hilbert space of functions on the target manifold $\mathcal{N}$
  * `type_shape`: Hilbert space
  * `notes`:
      * Used when a field value is itself a function on $\mathcal{N}$.
      * Scalar-valued fields correspond to $\dim \mathcal{H}(\mathcal{N}) = 1$.




### 4.1 Latent and observed processes

* `symbol`: $Y$
  * `ascii_name`: `Y`
  * `meaning`: latent random field or generalized random field
  * `type_shape`: field on the declared domain
  * `math_role`: variable
  * `typeface`: unbold italic
  * `latex_source`: `Y`
  * `implementation_owner`: standard LaTeX and unicode-math
  * `glossary_key`: `sym:Y`
  * `use`: $Y(u),Y_j(u)$
  * `notes`: Finite coordinates use $\symbf Y$. Write $Y^\circ=Y-w$ when distinguishing a centred field; alternatively declare $Y$ centred locally.

* `symbol`: $Z$
  * `ascii_name`: `Z`
  * `meaning`: observational field linked to the latent field
  * `type_shape`: field or observation process
  * `math_role`: variable
  * `typeface`: unbold italic
  * `latex_source`: `Z`
  * `implementation_owner`: standard LaTeX and unicode-math
  * `glossary_key`: `sym:observed_process`
  * `use`: $Z(u),\symbf Z_{(n)}$
  * `notes`: $\symbf Z_{(n)}$ is a finite random vector and $\symbf z_{(n)}$ its realised value.

* `symbol`: $\varepsilon$
  * `glossary_key`: `sym:measurement_error`
  * `ascii_name`: `eps_observation`
  * `meaning`: measurement-error field or scalar error
  * `type_shape`: scalar value or field; finite coordinates use a bold vector
  * `math_role`: variable
  * `typeface`: unbold italic
  * `latex_source`: `\varepsilon`
  * `implementation_owner`: standard LaTeX and unicode-math
  * `use`: $\varepsilon_i,\symbf\varepsilon_{(n)}$
  * `notes`: Independence is an explicit model assumption.

### 4.2 Mean, covariance, correlation, and typography

Author-approved consolidation, 2026-11-13. This supersedes the correlation
meaning of $K_Y$ and the use of $R$ for measurement-error covariance.
The distinctions are mathematical roles, not global letter substitutions.

* `symbol`: $m$
  * `glossary_key`: `sym:mean_function`
  * `ascii_name`: `m`
  * `meaning`: latent mean function
  * `type_shape`: function on the domain
  * `math_role`: variable
  * `typeface`: unbold italic
  * `latex_source`: `m`
  * `implementation_owner`: standard LaTeX and unicode-math
  * `use`: $m(u)=w(u;\symbf\beta)$

* `symbol`: $C_Y$
  * `ascii_name`: `C_Y`
  * `meaning`: two-location latent covariance
  * `type_shape`: scalar function; component matrix in the multivariate case
  * `math_role`: variable
  * `typeface`: unbold italic for scalar values
  * `latex_source`: `C_Y`
  * `implementation_owner`: standard LaTeX and unicode-math
  * `glossary_key`: `sym:latent-covariance`
  * `use`: $C_Y(u,u\prime)$

* `symbol`: $K_Y$
  * `ascii_name`: `K_Y`
  * `meaning`: stationary Euclidean lag covariance
  * `type_shape`: scalar lag function; component matrix in the multivariate case
  * `math_role`: variable
  * `typeface`: unbold italic for scalar values
  * `latex_source`: `K_Y`
  * `implementation_owner`: standard LaTeX and unicode-math
  * `glossary_key`: `sym:latent-lag-covariance`
  * `use`: $K_Y(h_S,h_T)=C_Y((x,t),(x\prime,t\prime))$

* `symbol`: $R_Y$
  * `ascii_name`: `R_Y`
  * `meaning`: dimensionless latent correlation with unit diagonal
  * `type_shape`: scalar correlation function
  * `math_role`: variable
  * `typeface`: unbold italic
  * `latex_source`: `R_Y`
  * `implementation_owner`: standard LaTeX and unicode-math
  * `glossary_key`: `sym:latent-correlation`
  * `use`: $C_Y(u,u\prime)=\sigma^2R_Y(u,u\prime)$

* `symbol`: $\mathcal C_Y$
  * `ascii_name`: `calC_Y`
  * `meaning`: latent covariance operator
  * `type_shape`: operator on the declared function space
  * `math_role`: variable
  * `typeface`: calligraphic
  * `latex_source`: `\mathcal C_Y`
  * `implementation_owner`: standard LaTeX and unicode-math
  * `glossary_key`: `sym:latent-covariance-operator`

* `symbol`: $\symbf\Sigma_Y$
  * `ascii_name`: `Sigma_Y`
  * `meaning`: finite latent covariance
  * `type_shape`: symmetric positive-semidefinite matrix
  * `math_role`: variable
  * `typeface`: bold italic
  * `latex_source`: `\symbf\Sigma_Y`
  * `implementation_owner`: standard LaTeX and unicode-math
  * `glossary_key`: `sym:latent-covariance-matrix`

* `symbol`: $\symbf\Sigma_\varepsilon$
  * `ascii_name`: `Sigma_eps`
  * `meaning`: finite measurement-error covariance
  * `type_shape`: symmetric positive-semidefinite matrix
  * `math_role`: variable
  * `typeface`: bold italic
  * `latex_source`: `\symbf\Sigma_\varepsilon`
  * `implementation_owner`: standard LaTeX and unicode-math
  * `glossary_key`: `sym:observation-error-covariance`

* `symbol`: $\symbf\Sigma_Z$
  * `glossary_key`: `sym:observation_covariance`
  * `ascii_name`: `Sigma_Z`
  * `meaning`: finite observation covariance
  * `type_shape`: symmetric positive-semidefinite matrix
  * `math_role`: variable
  * `typeface`: bold italic
  * `latex_source`: `\symbf\Sigma_Z`
  * `implementation_owner`: standard LaTeX and unicode-math

* `symbol`: $\symbf R_Y$
  * `glossary_key`: `sym:latent_correlation_matrix`
  * `ascii_name`: `R_Y_matrix`
  * `meaning`: finite latent correlation
  * `type_shape`: matrix with unit diagonal
  * `math_role`: variable
  * `typeface`: bold italic
  * `latex_source`: `\symbf R_Y`
  * `implementation_owner`: standard LaTeX and unicode-math

The observation covariance is
$\symbf\Sigma_Z=\symbf H\symbf\Sigma_Y\symbf H^\top+\symbf\Sigma_\varepsilon$.
The local abbreviation $\symbf\Sigma=\symbf\Sigma_Z$ must be declared.
Parameter or family subscripts may replace the role when it is unambiguous.
Constant latent marginal variance gives $K_Y(0,0)=\sigma^2$.
For nonconstant variance, normalise by both marginal standard deviations.

Finite vectors and matrices use $\symbf{\cdot}$; scalar entries such as
$Q_{ij}$ or $[\symbf\Sigma_Y]_{ij}$ remain scalar. Matrix-valued component
covariances are bold, e.g. $\symbf K_Y(h_S,h_T)$ with scalar entries
$K_{Y,ab}(h_S,h_T)$. The underlying field remains unbold.
The precision operator is $\mathcal Q_Y$ on its stated domain; finite
precision is $\symbf Q_Y=\symbf\Sigma_Y^{-1}$ when the inverse exists.
Other operators retain their declared notation: $H_n$ acts on a field,
while $\symbf H$ is its matrix after finite discretisation.

A deterministic RKHS kernel may retain $K(u,u')$. Its definition and
arguments distinguish it from a stationary covariance. Unrelated radii,
constants, contours, and Fox--H residue matrices retain their defined roles.
Mathematical bold does not mark numerical scalar emphasis.

* `symbol`: $\gamma_V$
  * `glossary_key`: `sym:variogram`
  * `ascii_name`: `gamma_V`
  * `meaning`: variogram or generalized covariance for stationary increments
  * `type_shape`: scalar function on lags
  * `math_role`: variable
  * `typeface`: unbold italic
  * `latex_source`: `\gamma_V`
  * `implementation_owner`: standard LaTeX and unicode-math
  * `use`: $\gamma_V(h_S,h_T)$

### 4.3 Five-level hierarchical model notation

The common hierarchy has field laws $[Z\mid Y,\symbf\theta_z]$ and
$[Y\mid w(\symbf\beta),\symbf\theta_y]$. Fields remain unbold.
The likelihood parameter vector is
$\symbf\vartheta=\{\symbf\theta_z,\symbf\theta_y,\symbf\beta\}$.
The parameter and prior levels are $[\symbf\vartheta\mid\phi]$, $[\phi\mid\psi]$,
and optionally $[\psi]$; $\symbf\theta=(\symbf\vartheta,\phi,\psi)$
collects every unknown. Collections $\phi,\psi$ are bold only when
represented as finite vectors. In the displayed data-to-prior ordering,
these are the lower levels; use the named levels when direction is not
explicit (author decision, 2026-11-14).
The old data/process block names $\theta_D,\theta_P$ are superseded.
Scalar components such as $\theta_{y,j}$ remain unbold.

Finite observations use $[\symbf Z_{(n)}\mid H_nY,\symbf\theta_z]$.
The finite predictor is $\symbf\eta=H_nY$; the target is
$\symbf Y_{\mathrm{pred}}=H_{\mathrm{pred}} Y$. Targets use the upright
subscript $\mathrm{pred}$ (author decision, 2026-11-13, replacing the former
subscript star); adjoints use superscript asterisks. Prediction covariances
are $\symbf\Sigma_{Y_{\mathrm{pred}}}$, $\symbf\Sigma_{Y_{\mathrm{pred}} Z}$, and
$\symbf\Sigma_{Z Y_{\mathrm{pred}}}=\symbf\Sigma_{Y_{\mathrm{pred}} Z}^\top$.
Conditional moments are $\symbf m_{\mathrm{pred}\mid n}$ and
$\symbf V_{\mathrm{pred}\mid n}$. Coefficient covariance is $\symbf\Sigma_a$.
A prediction location is $u_{\mathrm{pred}}$. The star remains available for
other declared roles: a true parameter value $\symbf\vartheta_\star$, a
dominant pole $s_\star$, and a threshold such as $\nu^\star$.
The prediction solve is $\symbf\Sigma\symbf G=\symbf\Sigma_{Z Y_{\mathrm{pred}}}$;
$\symbf U$ is reserved locally for $\symbf\Sigma\symbf U=\symbf X$.

Mean coefficients $\symbf\beta$ are bold; scalar smoothness exponents or
scales denoted $\beta$ in a separately defined family remain unbold.
Finite Gaussian laws use $\mathcal N(\symbf m,\symbf\Sigma)$; the common
Gaussian field law uses $\mathcal G(m,C)$. The North Atlantic application
retains the author-approved scripted $\mathscr{Gau}$ label for both,
with the arguments identifying field or finite-vector roles.
Log likelihood is $\ell=-\mathcal L$, with $\mathcal L$ negative log likelihood.

The thesis Stein spectral density is $f_{\mathrm{St}}(\xi_S,\xi_T)$.
Physical fields may retain aliases such as firefighter $u_s,u_g$ or
brain-tumour $U,r,\eta$, with their latent role stated locally and finite
coefficients bold. These aliases do not alter covariance conventions.

### 4.4 Variance parameters (project convention)

* `symbol`: $\sigma^2$
  * `ascii_name`: `sigma__2`
  * `meaning`: constant Gaussian latent marginal variance when finite
  * `type_shape`: nonnegative scalar
  * `math_role`: variable
  * `typeface`: unbold italic
  * `latex_source`: `\sigma^2`
  * `implementation_owner`: standard LaTeX and unicode-math
  * `glossary_key`: `sym:latent-variance`
  * `use`: $K_Y(0,0)=\sigma^2$

* `symbol`: $\tau^2$
  * `ascii_name`: `tau__2`
  * `meaning`: common Gaussian measurement-error variance
  * `type_shape`: nonnegative scalar
  * `math_role`: variable
  * `typeface`: unbold italic
  * `latex_source`: `\tau^2`
  * `implementation_owner`: standard LaTeX and unicode-math
  * `glossary_key`: `sym:measurement-error-variance`
  * `use`: $\varepsilon_i\sim\mathcal N(0,\tau^2)$

Independent errors give $\symbf\Sigma_{\varepsilon,n}=\tau^2\symbf I_n$.
Correlated errors with common variance instead give
$\symbf\Sigma_{\varepsilon,n}=\tau^2\symbf R_{\varepsilon,n}$.
Channel-specific variances are $\tau_j^2$.
State separately whether a variance is known, estimated, or assigned a prior.
A spectral or SPDE amplitude equals marginal variance only after normalisation.
Use $\tau_{\mathrm{SPDE}}$ for an inverse SPDE forcing scale and
$\tau_{\mathrm{sg}}$ for the firefighter skin--gear transfer rate.
Neither is a measurement-error standard deviation.

### 4.5 RF vs GRF (notation-level statements)

* RF (random field):
  * pointwise variance exists (finite)
  * covariance $C_Y$ exists as a function

* GRF (generalized random field):
  * pointwise variance may not exist
  * second-order structure is encoded by generalized covariances, variograms, spectral measures, or operators

---

## 5. Kernels, representations, parameters, and family labels

*category_id*: `CAT-KERN`  
*category_scope*: kernel objects and their equivalent representations

### 5.1 Kernel as a second-order object

* `symbol`: $H$
  * `ascii_name`: `H`
  * `meaning`: generic kernel (PSD second-order object)
  * `type_shape`: function or generalized function on $\mathcal{D}\times\mathcal{D}$

### 5.2 Spectral objects

* `symbol`: $f$
  * `glossary_key`: `sym:spectral_density`
  * `ascii_name`: `f`
  * `use`: $f(\xi)$
  * `meaning`: spectral density (absolutely continuous spectrum)
  * `constraints`: $f(\xi)\ge 0$ and integrable if RF covariance exists

* `symbol`: $F$
  * `ascii_name`: `F`
  * `use`: $F(\mathrm{d}\xi)$
  * `meaning`: spectral measure (allows atoms/singular components and non-integrable behavior)
  * `constraints`: nonnegative tempered measure/distribution as required

### 5.3 Fourier conventions (Euclidean blocks)

Project convention (inverse has $(2\pi)^{-d}$):

$$
\mathcal{F}\{g\}(\xi)=\int_{\mathbb{R}^{d}} e^{-i\langle \xi,h\rangle}\, g(h)\, \mathrm{d}h,
\qquad
\mathcal{F}^{-1}\{G\}(h)=(2\pi)^{-d}\int_{\mathbb{R}^{d}} e^{i\langle \xi,h\rangle}\, G(\xi)\, \mathrm{d}\xi .
$$

Stationary Euclidean covariance / spectrum relation:

$$
K(h)=(2\pi)^{-d}\int_{\mathbb{R}^{d}} e^{i\langle \xi,h\rangle}\, f(\xi)\, \mathrm{d}\xi .
$$

### 5.4 Kernel-family labels and call notation

* Kernel families have a **call notation** string (e.g. `SM`, `SE`, `GC`, `WD`) used in specs and code.
* In math, a family label may be rendered using $\mathrm{(\cdot)}$ subscripts, e.g. $H_{\mathrm{SM}}$, $f_{\mathrm{SM}}$.

### 5.5 Common parameter pool (names and meaning)

The following parameters are used across multiple kernel families (all optional; use only when relevant):

* `symbol`: $\gamma$
  * `glossary_key`: `sym:scale`
  * `ascii_name`: `gamma`
  * `meaning`: global scale parameter for a spectral object (or other global amplitude)
  * `constraints`: typically $\gamma>0$

* `symbol`: $\epsilon$
  * `ascii_name`: `eps`
  * `meaning`: mixture/component weights (often nonnegative and normalized by convention)
  * `constraints`: family-dependent

* `symbol`: $w_q$
  * `ascii_name`: `w_q`
  * `meaning`: mixture weight indexed by component $q$
  * `type_shape`: scalar weight
  * `notes`: use alongside $\epsilon$ when a named weight vector is needed

* `symbol`: $\epsilon_{\mathcal{S}}, \epsilon_{\mathcal{T}}, \epsilon_{\mathcal{S}\mathcal{T}}$
  * `ascii_name`: `eps_S`, `eps_T`, `eps_ST`
  * `meaning`: mixture weights for two-input constructions (e.g., product–sum / sum–product patterns)
  * `type_shape`: scalars, typically nonnegative and constrained to sum appropriately

* `symbol`: $\kappa$
  * `glossary_key`: `sym:inverse_range`
  * `ascii_name`: `kappa`
  * `meaning`: inverse range / scale parameter
  * `constraints`: typically $\kappa>0$

* `symbol`: $\nu$
  * `glossary_key`: `sym:smoothness`
  * `ascii_name`: `nu`
  * `meaning`: smoothness/exponent parameter (family-dependent role)
  * `constraints`: typically $\nu>0$

* `symbol`: $\alpha$
  * `glossary_key`: `sym:spectral_exponent`
  * `ascii_name`: `alpha`
  * `meaning`: spectral/operator exponent
  * `constraints`: typically $\alpha>0$

* `symbol`: $\lambda_{\mathrm{reg}}$
  * `glossary_key`: `sym:regularisation_weight`
  * `ascii_name`: `lambda_reg`
  * `meaning`: generic regularization or penalty strength
  * `constraints`: $\lambda_{\mathrm{reg}}>0$
  * `notes`: use a method-specific subscript when several penalties are present; do not use $\varpi$, which is reserved for the Mellin--Barnes conic invariant.

### 5.6 Thesis product-domain spectral families

These are named specializations of the generic spectral objects in
Section 5.2. Directional subscripts identify the corresponding spatial,
temporal, or cross-block term; they do not create a new parameter family.

* `symbol`: $f_{\mathrm{Stein}},g_{\mathrm{Stein}}$
  * `ascii_name`: `f_Stein`, `g_Stein`
  * `meaning`: spectral density and multiplier for the additive
    Stein--SSMM product-domain family
  * `type_shape`: nonnegative spectral density and positive multiplier
  * `notes`: the usual parameter set is
    $(\gamma,\epsilon_S,\epsilon_T,\kappa_S,\kappa_T,
    \alpha_S,\alpha_T,\nu)$.

* `symbol`: $f_{\mathcal{GFS}},g_{\mathcal{GFS}},\mathcal{L}_{\mathcal{GFS}}$
  * `ascii_name`: `f_GFS`, `g_GFS`, `L_GFS`
  * `meaning`: spectral density, multiplier, and operator for the coupled
    GFS product-domain family
  * `type_shape`: nonnegative spectral density, positive multiplier, and
    linear operator
  * `notes`: the parameter set augments the two blockwise terms with the
    cross-block quantities
    $(\epsilon_{S1S2},\kappa_{S1S2},\alpha_{S1S2})$.

---

### 5.7 Thesis covariance-family names and comparison labels

Use Gneiting--Gyger, Stein, Fuentes, and LDHO in prose. The North Atlantic comparison uses
`GG`, `St`, and `Fu` as mathematical family indices; these are labels, not distinct random fields.
The glossary keys are `en:gg`, `en:stein_kernel`, `en:fuentes_kernel`, and `en:ldho`.
The Fuentes/Comp-SSMM entry denotes the thesis's particular coupled spectral extension; its
admissibility and parameterisation remain those of the active model definition. A fitted interval
must be labelled by its actual construction: confidence and credible intervals have separate
entries and must not be interchanged.

## 6. Operators, SPDE notation, precision / Markov structures

*category_id*: `CAT-OP`  
*category_scope*: operator-based kernel representations and precision-matrix notation

### 6.1 Operators and white noise

* `symbol`: $L$
  * `name`: generic linear operator
  * `ascii_name`: `L`
  * `meaning`: operator on the relevant function or distribution space
  * `type_shape`: linear map with domain and range declared locally
  * `math_role`: ordinary mathematical object
  * `typeface`: italic uppercase L
  * `latex_source`: `L`
  * `glossary_key`: `sym:L`

* `symbol`: $\mathcal L_{\mathrm{SPDE}}$
  * `glossary_key`: `sym:spde_operator`
  * `name`: SPDE operator
  * `ascii_name`: `L_SPDE`
  * `meaning`: the specified operator taking the latent field to its random forcing
  * `type_shape`: (pseudo-)differential operator on the field domain
  * `math_role`: ordinary mathematical object
  * `typeface`: calligraphic uppercase L with upright SPDE label
  * `latex_source`: `\mathcal L_{\mathrm{SPDE}}`
  * `use`: $\mathcal L_{\mathrm{SPDE}}Y=\mathcal W$

* `symbol`: $\mathcal{W}$
  * `glossary_key`: `sym:white_noise`
  * `name`: White-noise generalized random field
  * `math_role`: ordinary mathematical object
  * `typeface`: calligraphic uppercase W
  * `latex_source`: `\mathcal{W}`
  * `ascii_name`: `W_white_noise`
  * `meaning`: white noise (as a GRF) on the relevant manifold or product manifold
  * `type_shape`: generalized random field
  * `use`: $\mathcal L_{\mathrm{SPDE}}u=\mathcal W$ or $A^{s/2}Y=\mathcal W$
  * `notes`: the associated isonormal process is $W(h)$; the different glyphs distinguish the generalized random object from its Hilbert-space indexing map.

### 6.2 Differential operator notation

* `symbol`: $\nabla_{\mathcal{M}_k}$
  * `glossary_key`: `sym:gradient`
  * `ascii_name`: `nabla_Mk`
  * `meaning`: gradient operator associated with the domain metric on block $\mathcal{M}_k$
  * `type_shape`: first-order differential operator mapping scalar fields to tangent vector fields
  * `notes`: on Euclidean blocks this is the usual vector of partial derivatives; on Riemannian manifolds it is the Riemannian gradient

* `symbol`: $\operatorname{div}_{\mathcal{M}_k}$
  * `glossary_key`: `sym:divergence`
  * `name`: Manifold divergence operator
  * `math_role`: named operator with a domain subscript
  * `typeface`: upright Roman operator name; calligraphic manifold symbol; italic index
  * `latex_source`: `\operatorname{div}_{\mathcal{M}_k}`
  * `ascii_name`: `div_Mk`
  * `meaning`: divergence operator associated with the domain metric on block $\mathcal{M}_k$
  * `type_shape`: first-order differential operator mapping tangent vector fields to scalar fields
  * `notes`: on Euclidean blocks this is the usual divergence; on Riemannian manifolds it uses the metric volume form

* `symbol`: $\Delta_{\mathcal{M}_k}$
  * `glossary_key`: `sym:laplacian`
  * `ascii_name`: `Delta_Mk`
  * `meaning`: Laplacian on Euclidean block $\mathcal{M}_k$, or Laplace-Beltrami operator on a manifold block
  * `notes`: when defined, $\Delta_{\mathcal{M}_k} = \operatorname{div}_{\mathcal{M}_k}\circ\nabla_{\mathcal{M}_k}$ under the project sign convention (negative semidefinite)

### 6.3 SPDE-style Matérn operator (example notation)

$$
\left(\kappa^2 I - \Delta_{\mathcal{M}_k}\right)^{\alpha/2} Y = \mathcal{W} .
$$

### 6.4 Precision / Markov structures

* `symbol`: $\symbf Q$
  * `glossary_key`: `sym:precision_matrix`
  * `ascii_name`: `Q`
  * `typeface`: bold italic
  * `latex_source`: `\symbf Q`
  * `meaning`: finite precision matrix (inverse covariance when it exists)
  * `type_shape`: matrix; the corresponding function-space precision is $\mathcal Q$

* `symbol`: “Markov property”
  * `meaning`: local dependence structure implied by sparse $\symbf Q$ (discrete) or local operator $L$ (continuous)

Notes:

* “Kalman filter / state space” methods require additional state notation and appear in implementation/inference docs; $\symbf Q$ and $L$ are the shared kernel-level symbols.

### 6.5 FC time-varying Gaussian graphical-model notation

The FC chapter uses these objects for a sequence of Gaussian graphical models.
The assembled layered precision remains $Q$; $\Omega_t$ denotes a
within-slice precision when a time-indexed matrix representation is used.

* `symbol`: $X_t^{(i)}$
  * `ascii_name`: `X_t_i`
  * `meaning`: observation $i$ at time or slice $t$
  * `type_shape`: vector in $\mathbb{R}^p$

* `symbol`: $\Sigma_t$
  * `ascii_name`: `Sigma_t`
  * `meaning`: covariance matrix at time or slice $t$
  * `type_shape`: symmetric positive-definite $p\times p$ matrix

* `symbol`: $\Omega_t=\Sigma_t^{-1}$
  * `ascii_name`: `Omega_t`
  * `meaning`: within-slice precision matrix at time or slice $t$
  * `type_shape`: symmetric positive-definite $p\times p$ matrix
  * `notes`: off-diagonal zeros encode absent conditional-dependence edges;
    this notation is local to the time-indexed graphical-model view and does
    not replace the assembled precision $Q$.

* `symbol`: $S_t$
  * `ascii_name`: `S_t`
  * `meaning`: sample covariance matrix for the observations at time or
    slice $t$
  * `type_shape`: symmetric $p\times p$ matrix

* `symbol`: $\Omega_{V,t}$
  * `ascii_name`: `Omega_V_t`
  * `meaning`: off-diagonal portion of $\Omega_t$ used in sparsity and fused
    penalties
  * `type_shape`: symmetric $p\times p$ matrix with zero diagonal
  * `notes`: the legacy form $\Omega_{\backslash jj,t}$ denotes the same
    diagonal-removed object.

* `symbol`: $\lVert\cdot\rVert_r$
  * `ascii_name`: `norm_r`
  * `meaning`: vector or entrywise matrix $\ell_r$ norm
  * `type_shape`: nonnegative scalar

* `symbol`: $\lVert\cdot\rVert_{\max}$
  * `ascii_name`: `norm_max`
  * `meaning`: entrywise maximum norm
  * `type_shape`: nonnegative scalar

* `symbol`: $\lVert\cdot\rVert_F$
  * `ascii_name`: `norm_F`
  * `meaning`: Frobenius norm
  * `type_shape`: nonnegative scalar

* `symbol`: $\lVert\cdot\rVert_{(r,s)}$
  * `ascii_name`: `norm_r_s`
  * `meaning`: induced operator norm from $\ell_r$ to $\ell_s$
  * `type_shape`: nonnegative scalar

### 6.6 FC layered-graph and filtered-field notation

The assembled FC chapter uses the following objects to distinguish the sparse
graph generator from the generally dense covariance or propagator.

* `symbol`: $\mathsf{G}=(\mathsf{V},\mathsf{E})$
  * `glossary_key`: `sym:graph`
  * `ascii_name`: `G_V_E`
  * `meaning`: graph together with its vertex and edge sets
  * `type_shape`: finite graph
  * `notes`: thesis-source aliases are $\Graph$, $\Vertices$, and $\Edges$.

* `symbol`: $\mathsf{V}_{\mathrm{ST}}$
  * `ascii_name`: `V_ST`
  * `meaning`: vertex set of the layered space--time graph
  * `type_shape`: disjoint union of slice-specific vertex sets

* `symbol`: $\mathcal{N}(a)$
  * `glossary_key`: `sym:neighbourhood`
  * `ascii_name`: `N_a_graph`
  * `meaning`: graph neighborhood of vertex $a$
  * `type_shape`: subset of $\mathsf{V}$
  * `notes`: the thesis-source alias is $\Nbhd$; this is distinct from the target manifold $\mathcal{N}$ because it always carries a vertex argument.

* `symbol`: $\mathsf{E}_t^{\parallel}$
  * `ascii_name`: `E_t_parallel`
  * `meaning`: within-slice edge set at slice $t$
  * `type_shape`: set of unordered vertex pairs

* `symbol`: $\mathsf{E}_{tt'}^{\times}$
  * `ascii_name`: `E_tt_prime_cross`
  * `meaning`: cross-slice edge set joining slices $t$ and $t'$
  * `type_shape`: set of vertex pairs

* `symbol`: $\mathsf{d}$
  * `glossary_key`: `sym:coboundary`
  * `ascii_name`: `d_coboundary`
  * `meaning`: oriented graph coboundary or incidence operator
  * `type_shape`: linear map from vertex functions to edge functions
  * `notes`: the thesis-source alias is $\cob$; this upright graph operator is distinct from an integration differential $\mathrm{d}$.

* `symbol`: $L_{\mathrm{ST}}=\mathsf d^\top\symbf D_w\mathsf d$
  * `ascii_name`: `L_ST`
  * `meaning`: weighted layered-graph Laplacian
  * `type_shape`: symmetric positive-semidefinite matrix

* `symbol`: $Q_\theta$
  * `ascii_name`: `Q_theta`
  * `meaning`: parameterized sparse precision or graph generator
  * `type_shape`: symmetric positive-definite matrix on the proper Gaussian subspace

* `symbol`: $F_\eta$
  * `ascii_name`: `F_eta`
  * `meaning`: scalar operator form factor applied to the graph generator
  * `type_shape`: nonnegative scalar function on the spectrum of $Q_\theta$

* `symbol`: $\Gamma^{(2)}=Q_\theta F_\eta(Q_\theta)$
  * `ascii_name`: `Gamma__2`
  * `meaning`: dressed inverse propagator
  * `type_shape`: positive precision-like matrix or operator
  * `notes`: the thesis-source alias is $\InvProp$.

* `symbol`: $G^{(2)}=\{\Gamma^{(2)}\}^{-1}$
  * `ascii_name`: `G__2`
  * `meaning`: propagator or connected two-point covariance
  * `type_shape`: dense covariance matrix or operator
  * `notes`: the thesis-source alias is $\Prop$; its nonzero pattern is not the conditional-independence graph encoded by $Q_\theta$.

* `symbol`: $\rho_{\mathrm{ADMM}}$
  * `glossary_key`: `sym:admm_penalty`
  * `ascii_name`: `rho_ADMM`
  * `meaning`: augmented-Lagrangian penalty used by ADMM
  * `type_shape`: positive scalar
  * `notes`: do not use the unadorned $\varrho$ for this penalty; $\varrho(A)$ is reserved for the Schatten ratio in Section 12.

---

### 6.7 Surface finite elements and time-discrete precision factors

The thesis's coupled skin--gear chapter distinguishes the geometric mesh from its mass, stiffness,
advection, stabilisation, and coupling matrices. The meanings below are scoped to that construction;
no solver accuracy, monotonicity, covariance validity, or inferential guarantee follows from a
symbol. Bold vectors and matrices follow the thesis's unicode-math profile. Its explicit finite
eigenvector exception is recorded rather than silently renamed. The supporting definition is
[evolving-surface-discretisation.md](../../definitions/library/evolving-surface-discretisation.md).

* `symbol`: $\symbf M_k$
  * `name`: surface finite-element mass matrix
  * `ascii_name`: `surface_mass_matrix`
  * `meaning`: the mass matrix assembled on the surface at time frame k
  * `type_shape`: a square matrix indexed by the finite-element basis
  * `math_role`: ordinary mathematical object
  * `typeface`: bold matrix alphabet with an italic frame subscript
  * `latex_source`: `\symbf M_k`
  * `glossary_key`: `sym:mass-matrix`
  * `definition`: `evolving-surface-discretisation.md`
  * `where_used`: thesis `CT_main_FirefighterSkinGearUseCase_chapter.tex` and its declared coupled-model scope

* `symbol`: $\symbf S_k$
  * `name`: surface finite-element stiffness matrix
  * `ascii_name`: `surface_stiffness_matrix`
  * `meaning`: the diffusion stiffness matrix assembled at time frame k
  * `type_shape`: a square matrix indexed by the finite-element basis
  * `math_role`: ordinary mathematical object
  * `typeface`: bold matrix alphabet with an italic frame subscript
  * `latex_source`: `\symbf S_k`
  * `glossary_key`: `sym:stiffness-matrix`
  * `definition`: `evolving-surface-discretisation.md`
  * `where_used`: thesis `CT_main_FirefighterSkinGearUseCase_chapter.tex` and its declared coupled-model scope
  * `notes`: distinct from the unbold sample covariance S_t in the graphical-model view

* `symbol`: $\symbf A_k$
  * `name`: surface advection matrix
  * `ascii_name`: `surface_advection_matrix`
  * `meaning`: the discretised surface advection operator at time frame k
  * `type_shape`: a generally nonsymmetric square matrix
  * `math_role`: ordinary mathematical object
  * `typeface`: bold matrix alphabet with an italic frame subscript
  * `latex_source`: `\symbf A_k`
  * `glossary_key`: `sym:advection-matrix`
  * `definition`: `evolving-surface-discretisation.md`
  * `where_used`: thesis `CT_main_FirefighterSkinGearUseCase_chapter.tex` and its declared coupled-model scope

* `symbol`: $\symbf D_{\mathrm{SUPG},k}$
  * `name`: SUPG stabilisation matrix
  * `ascii_name`: `supg_matrix`
  * `meaning`: the streamline-direction finite-element stabilisation block
  * `type_shape`: a square matrix indexed by the finite-element basis
  * `math_role`: ordinary mathematical object
  * `typeface`: bold matrix alphabet with an upright method label and italic frame index
  * `latex_source`: `\symbf D_{\mathrm{SUPG},k}`
  * `glossary_key`: `sym:supg-matrix`
  * `definition`: `evolving-surface-discretisation.md`
  * `where_used`: thesis `CT_main_FirefighterSkinGearUseCase_chapter.tex` and its declared coupled-model scope

* `symbol`: $\tau_{\mathrm{supg}}$
  * `name`: SUPG stabilisation weight
  * `ascii_name`: `supg_weight`
  * `meaning`: the cellwise weight in the stated streamline stabilisation construction
  * `type_shape`: a scalar weight defined by the discretisation
  * `math_role`: ordinary mathematical object
  * `typeface`: italic Greek scalar with an upright method subscript
  * `latex_source`: `\tau_{\mathrm{supg}}`
  * `glossary_key`: `sym:supg-weight`
  * `definition`: `evolving-surface-discretisation.md`
  * `where_used`: thesis `CT_main_FirefighterSkinGearUseCase_chapter.tex` and its declared coupled-model scope
  * `notes`: a stabilisation parameter, not a physical transfer rate or measurement-error variance

* `symbol`: $\mathrm{Pe}$
  * `name`: cell Péclet number
  * `ascii_name`: `cell_peclet_number`
  * `meaning`: the advection-to-diffusion ratio under the declared cell-length convention
  * `type_shape`: a dimensionless non-negative scalar
  * `math_role`: ordinary mathematical object
  * `typeface`: upright two-letter identifier
  * `latex_source`: `\mathrm{Pe}`
  * `glossary_key`: `sym:peclet-number`
  * `definition`: `evolving-surface-discretisation.md`
  * `where_used`: thesis `CT_main_FirefighterSkinGearUseCase_chapter.tex` and its declared coupled-model scope
  * `notes`: the source convention is h\lVert\symbf m\rVert/(2D_s); behaviour at zero diffusivity requires its own model convention

* `symbol`: $\symbf C_k$
  * `name`: skin--gear coupling matrix
  * `ascii_name`: `skin_gear_coupling_matrix`
  * `meaning`: the matrix carrying inter-channel transfer inside the implicit time step
  * `type_shape`: a square matrix in the single-channel finite-element coordinates
  * `math_role`: ordinary mathematical object
  * `typeface`: bold matrix alphabet with an italic frame index
  * `latex_source`: `\symbf C_k`
  * `glossary_key`: `sym:coupling-matrix`
  * `definition`: `evolving-surface-discretisation.md`
  * `where_used`: thesis `CT_main_FirefighterSkinGearUseCase_chapter.tex` and its declared coupled-model scope
  * `notes`: distinct from an unbold covariance kernel C_Y; source form \operatorname{diag}(\tau_{\mathrm{sg}}\symbf\beta_k)\symbf M_k

* `symbol`: $\symbf L$
  * `name`: space--time innovation factor
  * `ascii_name`: `space_time_innovation_factor`
  * `meaning`: the lower block-bidiagonal factor in the declared time-discrete precision construction
  * `type_shape`: a square matrix over the stacked channel and frame coordinates
  * `math_role`: ordinary mathematical object
  * `typeface`: bold matrix alphabet
  * `latex_source`: `\symbf L`
  * `glossary_key`: `sym:time-factor`
  * `definition`: `evolving-surface-discretisation.md`
  * `where_used`: thesis `CT_main_FirefighterSkinGearUseCase_chapter.tex` and its declared coupled-model scope
  * `notes`: not a generic differential operator, not L_{\mathrm{OU}}, and not a guarantee that every precision uses this factorisation

* `symbol`: $\symbf D$
  * `name`: block innovation precision
  * `ascii_name`: `block_innovation_precision`
  * `meaning`: the block-diagonal weight in the declared precision factorisation
  * `type_shape`: a square block-diagonal matrix over stacked coordinates
  * `math_role`: ordinary mathematical object
  * `typeface`: bold matrix alphabet
  * `latex_source`: `\symbf D`
  * `glossary_key`: `sym:innovation-precision`
  * `definition`: `evolving-surface-discretisation.md`
  * `where_used`: thesis `CT_main_FirefighterSkinGearUseCase_chapter.tex` and its declared coupled-model scope
  * `notes`: the source writes \symbf Q=\symbf L^\top\symbf D\symbf L; this does not denote the domain \mathcal D or scalar diffusivity D_s

* `symbol`: $\symbf\gamma_k$
  * `name`: coupled implicit-step matrix
  * `ascii_name`: `coupled_implicit_step`
  * `meaning`: the diagonal time-step block containing diffusion, advection, and channel coupling
  * `type_shape`: a square matrix over both channels at one frame
  * `math_role`: ordinary mathematical object
  * `typeface`: bold Greek matrix alphabet with an italic frame index
  * `latex_source`: `\symbf\gamma_k`
  * `glossary_key`: `sym:implicit-step`
  * `definition`: `evolving-surface-discretisation.md`
  * `where_used`: thesis `CT_main_FirefighterSkinGearUseCase_chapter.tex` and its declared coupled-model scope

* `symbol`: $\symbf u$
  * `name`: finite physical-field coordinates
  * `ascii_name`: `physical_field_coordinates`
  * `meaning`: the stacked finite coordinates of the coupled physical components
  * `type_shape`: a vector of retained latent values; dimension 2VT for two channels, V vertices, and T frames in the source panel
  * `math_role`: ordinary mathematical object
  * `typeface`: bold vector alphabet
  * `latex_source`: `\symbf u`
  * `glossary_key`: `sym:physical-coordinates`
  * `definition`: `evolving-surface-discretisation.md`
  * `where_used`: thesis `CT_main_FirefighterSkinGearUseCase_chapter.tex` and its declared coupled-model scope
  * `notes`: V and T here are local vertex and frame counts; the abstract latent count remains n_Y

* `symbol`: $\lambda_j(t_k),\ \symbf\psi_j(t_k)$
  * `name`: discrete surface eigenpair
  * `ascii_name`: `surface_eigenpair`
  * `meaning`: the eigenvalue and finite-coordinate eigenvector in the declared generalised surface eigenproblem
  * `type_shape`: a scalar eigenvalue and a finite vector in a declared basis
  * `math_role`: ordinary mathematical object
  * `typeface`: italic scalar eigenvalue and bold finite eigenvector, with scalar mode and frame indices
  * `latex_source`: `\lambda_j(t_k),\ \symbf\psi_j(t_k)`
  * `glossary_key`: `sym:surface-eigenpair`
  * `definition`: `evolving-surface-discretisation.md`
  * `where_used`: thesis `CT_main_FirefighterSkinGearUseCase_chapter.tex` and its declared coupled-model scope
  * `notes`: $\symbf S_k\symbf\psi_j(t_k)=\lambda_j(t_k)\symbf M_k\symbf\psi_j(t_k)$. Use unbold $\psi_j$ for a continuum eigenfunction.

### 6.8 Physical channel fields and parameter roles

Physical component labels extend the common latent-field notation. The chapter explicitly maps
$u_s,u_g$ to components of $Y$ and maps finite physical coordinates to $\symbf u$.
These are scoped source aliases, not a general replacement of upper-case stochastic-field notation.
Channel diffusivity, decay, coupling, forcing, stabilisation, marginal variance, and measurement
error retain separate meanings even when their letters coincide in imported exhibits.

* `symbol`: $u_s$
  * `name`: skin loading component
  * `ascii_name`: `skin_loading`
  * `meaning`: the physical skin-channel component of the latent field
  * `type_shape`: a scalar field on the current surface and time interval
  * `math_role`: ordinary mathematical object
  * `typeface`: italic scalar field with a channel subscript
  * `latex_source`: `u_s`
  * `glossary_key`: `sym:skin-field`
  * `definition`: `evolving-surface-discretisation.md`
  * `where_used`: thesis `CT_main_FirefighterSkinGearUseCase_chapter.tex` and its declared coupled-model scope

* `symbol`: $u_g$
  * `name`: gear loading component
  * `ascii_name`: `gear_loading`
  * `meaning`: the physical gear-channel component of the latent field
  * `type_shape`: a scalar field on the current surface and time interval
  * `math_role`: ordinary mathematical object
  * `typeface`: italic scalar field with a channel subscript
  * `latex_source`: `u_g`
  * `glossary_key`: `sym:gear-field`
  * `definition`: `evolving-surface-discretisation.md`
  * `where_used`: thesis `CT_main_FirefighterSkinGearUseCase_chapter.tex` and its declared coupled-model scope

* `symbol`: $D_s,\ D_g$
  * `name`: surface diffusivities
  * `ascii_name`: `surface_diffusivity`
  * `meaning`: the skin and gear surface-diffusion coefficients
  * `type_shape`: scalar coefficients in the declared transport model
  * `math_role`: ordinary mathematical object
  * `typeface`: italic scalar capitals with channel subscripts
  * `latex_source`: `D_s,\ D_g`
  * `glossary_key`: `sym:surface-diffusivity`
  * `definition`: `evolving-surface-discretisation.md`
  * `where_used`: thesis `CT_main_FirefighterSkinGearUseCase_chapter.tex` and its declared coupled-model scope

* `symbol`: $\lambda_s,\ \lambda_g$
  * `name`: channel decay coefficients
  * `ascii_name`: `channel_decay`
  * `meaning`: the skin absorption and gear desorption or venting coefficients
  * `type_shape`: scalar coefficients in the declared transport model
  * `math_role`: ordinary mathematical object
  * `typeface`: italic Greek scalars with channel subscripts
  * `latex_source`: `\lambda_s,\ \lambda_g`
  * `glossary_key`: `sym:channel-decay`
  * `definition`: `evolving-surface-discretisation.md`
  * `where_used`: thesis `CT_main_FirefighterSkinGearUseCase_chapter.tex` and its declared coupled-model scope

* `symbol`: $\beta$
  * `name`: garment coverage fraction
  * `ascii_name`: `garment_coverage`
  * `meaning`: the time-dependent local coverage of the skin by gear
  * `type_shape`: a scalar function with values in the unit interval
  * `math_role`: ordinary mathematical object
  * `typeface`: unbold italic Greek scalar
  * `latex_source`: `\beta`
  * `glossary_key`: `sym:garment-coverage`
  * `definition`: `evolving-surface-discretisation.md`
  * `where_used`: thesis `CT_main_FirefighterSkinGearUseCase_chapter.tex` and its declared coupled-model scope
  * `notes`: \beta(x,t)\in[0,1]; distinct from the bold mean-coefficient vector \symbf\beta

* `symbol`: $\tau_{\mathrm{sg}}$
  * `name`: skin--gear transfer coefficient
  * `ascii_name`: `skin_gear_transfer`
  * `meaning`: the declared inter-channel transfer coefficient
  * `type_shape`: a scalar coefficient in the coupled transport equations
  * `math_role`: ordinary mathematical object
  * `typeface`: italic Greek scalar with an upright descriptive subscript
  * `latex_source`: `\tau_{\mathrm{sg}}`
  * `glossary_key`: `sym:skin-gear-transfer`
  * `definition`: `evolving-surface-discretisation.md`
  * `where_used`: thesis `CT_main_FirefighterSkinGearUseCase_chapter.tex` and its declared coupled-model scope
  * `notes`: distinct from measurement-error variance \tau^2 and inverse forcing scale \tau_{\mathrm{SPDE}}

* `symbol`: $\tau_{\mathrm{SPDE}}$
  * `name`: inverse SPDE forcing scale
  * `ascii_name`: `inverse_spde_forcing_scale`
  * `meaning`: the inverse forcing amplitude in the stated static Whittle--Matérn SPDE convention
  * `type_shape`: a positive scalar in the declared static operator model
  * `math_role`: ordinary mathematical object
  * `typeface`: italic Greek scalar with an upright descriptive subscript
  * `latex_source`: `\tau_{\mathrm{SPDE}}`
  * `glossary_key`: `sym:spde-forcing-scale`
  * `definition`: `evolving-surface-discretisation.md`
  * `where_used`: thesis `CT_main_FirefighterSkinGearUseCase_chapter.tex` and its declared coupled-model scope
  * `notes`: its relation to marginal variance depends on the operator, domain, and normalisation

* `symbol`: $\sigma_s,\ \sigma_g$
  * `name`: channel innovation amplitudes
  * `ascii_name`: `innovation_amplitude`
  * `meaning`: the amplitudes multiplying the channel white-noise innovations
  * `type_shape`: scalar coefficients of the declared innovation terms
  * `math_role`: ordinary mathematical object
  * `typeface`: unbold italic Greek scalars with channel subscripts
  * `latex_source`: `\sigma_s,\ \sigma_g`
  * `glossary_key`: `sym:innovation-amplitude`
  * `definition`: `evolving-surface-discretisation.md`
  * `where_used`: thesis `CT_main_FirefighterSkinGearUseCase_chapter.tex` and its declared coupled-model scope
  * `notes`: not the marginal standard deviation \sigma of the resulting field

* `symbol`: $\symbf m$
  * `name`: surface advection field
  * `ascii_name`: `surface_advection_field`
  * `meaning`: the tangent transport-velocity field in the physical surface model
  * `type_shape`: a tangent vector field on the current surface
  * `math_role`: ordinary mathematical object
  * `typeface`: bold vector alphabet
  * `latex_source`: `\symbf m`
  * `glossary_key`: `sym:surface-advection`
  * `definition`: `evolving-surface-discretisation.md`
  * `where_used`: thesis `CT_main_FirefighterSkinGearUseCase_chapter.tex` and its declared coupled-model scope
  * `notes`: distinct from the scalar mean function m

## 7. Sampling, replicates, and asymptotic design

*category_id*: `CAT-SAMP`  
*category_scope*: sample size and replicate notation; asymptotic regimes referenced by inference

### 7.1 Sampling counts

* `symbol`: $n$
  * `glossary_key`: `sym:n_design`
  * `ascii_name`: `n`
  * `meaning`: number of distinct design points (locations) in $\mathcal{D}$
  * `type_shape`: integer

* `symbol`: $u_i$
  * `glossary_key`: `sym:design_point`
  * `ascii_name`: `u_i`
  * `meaning`: $i$-th design point in $\mathcal{D}$
  * `type_shape`: element of $\mathcal{D}$

* `symbol`: $X_n$
  * `ascii_name`: `X_n`
  * `meaning`: set of design points at stage $n$
  * `type_shape`: finite subset of $\mathcal{D}$

### 7.2 Replicates (data level, not geometry)

* `symbol`: $R_i$
  * `glossary_key`: `sym:replicate_count`
  * `ascii_name`: `R_i`
  * `meaning`: number of replicates observed at design point $u_i$
  * `type_shape`: integer, $R_i\ge 1$

* `symbol`: $R$
  * `ascii_name`: `R`
  * `meaning`: maximum replicate count across points, $R=\max_i R_i$
  * `type_shape`: integer

Notes:

* Replicates are part of the **data layout** and may be ragged; padding to length $R$ is an implementation choice.

### 7.3 Asymptotic regimes (names only)

Asymptotic-regime names are defined formally in `CT_asymptotic_specs.md`. Notation used there:

* fixed-domain (infill): domain bounded, $n\to\infty$
* increasing-domain: domain expands with $n$
* mixed/anisotropic expansion: different blocks expand at different rates

* `symbol`: $O(\cdot)$, $o(\cdot)$, $\asymp$
  * `ascii_name`: `big_O`, `little_o`, `asymp`
  * `meaning`: standard asymptotic upper-bound, negligible-order, and
    two-sided-order relations
  * `type_shape`: relations between real sequences

* `symbol`: $L_n$
  * `glossary_key`: `sym:domain_scale`
  * `ascii_name`: `L_n`
  * `meaning`: domain scale parameter governing growth with $n$
  * `type_shape`: positive scalar sequence

* `symbol`: $h_n$
  * `glossary_key`: `sym:fill_distance`
  * `ascii_name`: `h_n`
  * `meaning`: fill distance / resolution parameter
  * `type_shape`: positive scalar sequence

* `symbol`: $\eta_n=L_n h_n$
  * `ascii_name`: `eta_n`
  * `meaning`: balance indicator combining domain growth and resolution
  * `type_shape`: positive scalar sequence

* `symbol`: `FD_INFILL`, `ED_BALANCED`, `ED_RAPID`, `ED_DENSE`
  * `ascii_name`: `FD_INFILL`, `ED_BALANCED`, `ED_RAPID`, `ED_DENSE`
  * `meaning`: case identifiers for asymptotic design regimes
  * `type_shape`: labels / enums

### 7.4 Active-direction quadratic-variation design notation

The CT product-manifold chapter uses the following notation for Loh-type
active-direction finite differences and quadratic variations.

* `symbol`: $m_{F,n}$
  * `ascii_name`: `m_F_n`
  * `meaning`: raw active-direction grid resolution at stage $n$
  * `type_shape`: positive integer sequence

* `symbol`: $\omega_{F,n}$
  * `ascii_name`: `omega_F_n`
  * `meaning`: Loh thinning / lag-separation parameter on the active direction
  * `type_shape`: positive integer sequence

* `symbol`: $h_{F,n}$
  * `ascii_name`: `h_F_n`
  * `meaning`: active-direction lag
  * `type_shape`: positive scalar sequence
  * `definition`: $h_{F,n}=\omega_{F,n}/m_{F,n}$

* `symbol`: $N_{F,n}$
  * `ascii_name`: `N_F_n`
  * `meaning`: retained active-direction quadratic-variation block count after
    thinning
  * `type_shape`: positive integer sequence
  * `definition`: $N_{F,n}\asymp(m_{F,n}/\omega_{F,n})^{D_F}$

* `symbol`: $N_{\mathrm{raw},F,n}$
  * `ascii_name`: `N_raw_F_n`
  * `meaning`: raw active-direction sample count before thinning
  * `type_shape`: positive integer sequence
  * `definition`: $N_{\mathrm{raw},F,n}\asymp m_{F,n}^{D_F}$

* `symbol`: $\ell_F$
  * `ascii_name`: `ell_F`
  * `meaning`: active-direction finite-difference order
  * `type_shape`: positive integer
  * `constraints`: $\ell_F>\nu_F^{\mathrm{Loh}}=s_F-D_F/2$

* `symbol`: $\Gamma_{F,n}$
  * `ascii_name`: `Gamma_F_n`
  * `meaning`: covariance matrix of the active-direction differenced vector
  * `type_shape`: square covariance matrix
  * `use`: $$\lambda_{\max}(\Gamma_{F,n})^2/\operatorname{tr}(\Gamma_{F,n}^2)\to0.$$
  * `notes`: this is the Bardet--Surgailis eigenvalue condition used for the thesis-level QV CLT.

---

## 8. Reserved symbols

The following symbols are reserved and should not be repurposed without updating this file:

* $\mathcal{D}$: full domain
* $\mathcal{M}$: geometry-only domain
* $\mathcal{X}$: covariate/attribute space
* $\rho_{\mathcal{M}_k}$: metric/distance on a block (use alias when fixed, e.g., $\rho_{\mathcal{S}}$)
* $r_{\mathcal{M}_k}$: radial distance
* $h_{\mathcal{M}_k}$: Euclidean signed lag
* $Y$, $Z$: latent and observed processes
* $m$: mean function
* $p$: multivariate dimension
* $n_Y$, $n_{\symbf\beta}$, $n_{\symbf\vartheta}$: counts of retained latent
  values, mean coefficients, and likelihood parameters
* $\sigma^2$, $\tau^2$: latent variance and nugget variance
* $f$, $F$: spectral density and spectral measure
* $L$, $\mathcal{W}$, $Q$: operator, white noise, precision
* $\varpi$: Mellin--Barnes conic invariant
* $\varrho(A)$: Schatten ratio of an operator $A$
* $\lambda_{\mathrm{reg}}$: generic regularization weight
* $\rho_{\mathrm{ADMM}}$: ADMM penalty

---

## 9. Probability and measure theory

*category_id*: `CAT-PROB`  
*category_scope*: probability spaces, measures, integration, expectation operators

* `symbol`: $(\Omega,\mathcal{F},\mathbb{P})$
  * `glossary_key`: `sym:probability_space`
  * `ascii_name`: `Omega_F_P`
  * `meaning`: base probability space
  * `type_shape`: triple (set, $\sigma$-algebra, measure)
  * `notes`: all random elements are defined on this space unless stated otherwise

* `symbol`: $\omega\in\Omega$
  * `name`: sample outcome
  * `ascii_name`: `omega_outcome`
  * `meaning`: sample point at which a random quantity is evaluated
  * `type_shape`: element of the underlying sample space
  * `math_role`: ordinary mathematical object
  * `typeface`: italic lowercase Greek
  * `latex_source`: `\omega\in\Omega`
  * `glossary_key`: `sym:sample_outcome`
  * `notes`: use $\mathrm{d}\mathbb{P}(\omega)$ or $\mathrm{d}\mathbb{P}_0(\omega)$, $\mathrm{d}\mathbb{P}_1(\omega)$, ... to indicate integration w.r.t. specific base probability measures

* `symbol`: $\mathrm{d}\mathbb{P}$
  * `ascii_name`: `dP`
  * `use`: $\mathrm{d}\mathbb{P}(\omega)$, $\mathrm{d}\mathbb{P}_i(\omega)$
  * `meaning`: probability-measure differential on $(\Omega,\mathcal{F},\mathbb{P})$
  * `type_shape`: measure element
  * `notes`: use separate symbols when multiple base measures are present (e.g. $\mathrm{d}\mathbb{P}_0(\omega)$, $\mathrm{d}\mathbb{P}_1(\omega)$)

* `symbol`: $\mathbb{E}$
  * `glossary_key`: `sym:expectation`
  * `ascii_name`: `E`
  * `use`: $\mathbb{E}[\cdot]$, $\mathbb{E}[\cdot\mid\cdot]$
  * `meaning`: expectation with respect to $\mathbb{P}$
  * `type_shape`: linear functional on integrable random variables
  * `notes`: conditional expectation uses $\mathbb{E}[\cdot\mid\cdot]$

* `symbol`: $\operatorname{Var}$
  * `glossary_key`: `sym:variance_operator`
  * `name`: Variance operator
  * `math_role`: named operator
  * `typeface`: upright Roman
  * `latex_source`: `\operatorname{Var}`
  * `ascii_name`: `Var`
  * `use`: $\operatorname{Var}[\cdot]$
  * `meaning`: variance under $\mathbb{P}$
  * `type_shape`: nonnegative scalar (or matrix for vector-valued arguments)
  * `notes`: covariance is written as $\operatorname{Cov}[\cdot,\cdot]$

* `symbol`: $\operatorname{Cov}$
  * `glossary_key`: `sym:covariance_operator`
  * `name`: Covariance operator
  * `math_role`: named operator
  * `typeface`: upright Roman
  * `latex_source`: `\operatorname{Cov}`
  * `ascii_name`: `Cov`
  * `use`: $\operatorname{Cov}[\cdot,\cdot]$, $\operatorname{Cov}_{\mathbb{P}_i}[\cdot,\cdot]$
  * `meaning`: covariance under $\mathbb{P}$
  * `type_shape`: scalar or matrix depending on the arguments
  * `notes`: for matrix-valued fields, interpret as block covariance; use $\operatorname{Cov}_{\mathbb{P}_i}$ to disambiguate measures

* `symbol`: $\mathbb{P}$
  * `glossary_key`: `sym:prob`
  * `ascii_name`: `P`
  * `use`: $\mathbb{P}[\cdot]$, $\mathbb{P}[\cdot\mid\cdot]$, $\mathbb{P}_i[\cdot]$
  * `meaning`: probability of an event under $\mathbb{P}$
  * `type_shape`: scalar in $[0,1]$
  * `notes`: conditional probability uses $\mathbb{P}[\cdot\mid\cdot]$; when multiple base spaces are used, decorate as $\mathbb{P}_i[\cdot]$

* `symbol`: $\mu$
  * `glossary_key`: `sym:reference_measure`
  * `ascii_name`: `mu`
  * `meaning`: reference measure on a measurable space (e.g. Lebesgue or surface measure)
  * `type_shape`: measure
  * `notes`: specify the underlying space (e.g. $\mu_{\mathcal{M}_k}$) when needed

* `symbol`: $\mathbf{1}$
  * `ascii_name`: `1_indicator`
  * `use`: $\mathbf{1}_A$, $\mathbf{1}_{\{x>0\}}$
  * `meaning`: indicator of event or set $A$
  * `type_shape`: $\{0,1\}$-valued function
  * `notes`: used inside expectations and integrals

---

## 10. Probability and statistics (distributions and operators)

*category_id*: `CAT-PROBSTAT`  
*category_scope*: probability distributions, densities, distribution functions, and related operators not covered in CAT-PROB

* `symbol`: $f_X(x),\ p(\cdot)$
  * `name`: probability density or mass function
  * `ascii_name`: `f_X`, `p_density`
  * `use`: $f_X(x)$ for an identified variable and $p(x)$ when the context supplies it
  * `meaning`: density or mass function evaluated at its argument
  * `type_shape`: nonnegative function on the support of $X$, with the reference measure declared
  * `math_role`: function evaluated at an argument
  * `typeface`: italic Roman function symbols
  * `latex_source`: `f_X(x),\ p(\cdot)`
  * `glossary_key`: `sym:p`
  * `notes`: Use the `spec` qualifier for an operator-valued spectral density.

* `symbol`: $F_X$
  * `ascii_name`: `F_X`
  * `use`: $F_X(x)$
  * `meaning`: cumulative distribution function (cdf) of random variable $X$
  * `type_shape`: nondecreasing function with limits in $[0,1]$

* `symbol`: $\operatorname{Corr}$
  * `glossary_key`: `sym:correlation_operator`
  * `ascii_name`: `Corr_U_V`
  * `use`: $\operatorname{Corr}[U,V]$
  * `meaning`: correlation between random elements $U$ and $V$
  * `type_shape`: scalar or matrix (for vector-valued arguments)

* `symbol`: $\mathcal N$
  * `glossary_key`: `sym:gaussian_law`
  * `name`: finite-dimensional Gaussian law
  * `ascii_name`: `normal_law`
  * `use`: $\mathcal N(\symbf m,\symbf\Sigma)$
  * `meaning`: Gaussian law for a scalar or finite vector
  * `type_shape`: probability distribution on $\mathbb R^p$
  * `math_role`: ordinary distribution name
  * `typeface`: calligraphic uppercase N
  * `latex_source`: `\mathcal N`
  * `notes`: Use $\mathcal G(m,C)$ for a Gaussian field law. The North Atlantic application uses $\mathop{\mathscr{Gau}}\nolimits$ for both roles and distinguishes them by their arguments. This scoped form is recorded as `sym:gaussian_label`.

* `symbol`: $\mathit{Bern}$
  * `ascii_name`: `Bern`
  * `use`: $\mathit{Bern}(p)$
  * `meaning`: Bernoulli distribution with success probability $p$
  * `type_shape`: distribution on $\{0,1\}$

* `symbol`: $\mathit{Pois}$
  * `ascii_name`: `Pois`
  * `use`: $\mathit{Pois}(\lambda)$
  * `meaning`: Poisson distribution with rate $\lambda>0$
  * `type_shape`: distribution on $\mathbb{N}$

* `symbol`: $\mathit{Dir}$
  * `ascii_name`: `Dir`
  * `use`: $\mathit{Dir}(\alpha)$
  * `meaning`: Dirichlet distribution with concentration vector $\alpha$
  * `type_shape`: distribution on the simplex (components nonnegative, sum to 1)

* `symbol`: $\mathit{Gam}$
  * `ascii_name`: `Gam`
  * `use`: $\mathit{Gam}(k,\theta)$
  * `meaning`: Gamma distribution with shape $k>0$ and scale $\theta>0$
  * `type_shape`: distribution on $\mathbb{R}_{>0}$

---

## 11. Controlled vocabulary (non-mathematical labels)

These are named concepts, not mathematical symbols. They are used across specs as controlled labels.

*category_id*: `CAT-VOC`

*category_scope*: stable prose labels and code-facing case identifiers

* `lag-based`, `radial`, `distance-only`: dependence types (kernel structural descriptors)
* `vector-spectral`, `radial-spectral`: spectral dependence types
* `RF`, `GRF`: kernel regimes (random field vs generalized random field)
* `exact_kalman`, `approximate_kalman`, `has_precision_representation`, `precision_sparse`: state-space / precision flags
* `FD_INFILL`, `ED_BALANCED`, `ED_RAPID`, `ED_DENSE`: asymptotic design case IDs (see detailed definitions in Section 7.3)

---

## 12. Gaussian Hilbert spaces, Wiener chaos, and Malliavin notation

*category_id*: `CAT-CHAOS`

*category_scope*: isonormal Gaussian processes, Wiener chaos, Malliavin operators, second-chaos operators, and normal-approximation diagnostics

### 12.1 Noise space and chaos decomposition

* `symbol`: $\mathfrak{H}$
  * `ascii_name`: `H_noise`
  * `use`: $\mathfrak{H}=L^2(\mathcal{M}_S\times\mathcal{M}_T)$ when the reference measure is understood
  * `meaning`: real separable Hilbert space indexing an isonormal Gaussian process
  * `type_shape`: Hilbert space
  * `notes`: distinct from the analytic Fox--H class $\mathfrak{H}_N$ and an RKHS $\mathcal{H}$.

* `symbol`: $W(h)$
  * `glossary_key`: `sym:isonormal_process`
  * `ascii_name`: `W_h`
  * `meaning`: isonormal Gaussian process evaluated at $h\in\mathfrak{H}$
  * `type_shape`: centered Gaussian random variable
  * `use`: $\mathbb{E}[W(h)W(g)]=\langle h,g\rangle_{\mathfrak{H}}$

* `symbol`: $I_q(f)$
  * `glossary_key`: `sym:multiple_integral`
  * `ascii_name`: `I_q_f`
  * `meaning`: multiple Wiener--Itô integral of order $q$
  * `type_shape`: random variable in the $q$th Wiener chaos
  * `constraints`: $f\in\mathfrak{H}^{\odot q}$

* `symbol`: $\mathcal{H}_q$
  * `glossary_key`: `sym:chaos_subspace`
  * `ascii_name`: `H_chaos_q`
  * `meaning`: $q$th Wiener-chaos subspace
  * `type_shape`: closed subspace of $L^2(\Omega)$

* `symbol`: $f\otimes_r g$
  * `glossary_key`: `sym:contraction`
  * `ascii_name`: `f_contract_r_g`
  * `meaning`: contraction of order $r$ between symmetric kernels $f$ and $g$
  * `type_shape`: tensor in the appropriate power of $\mathfrak{H}$

### 12.2 Malliavin operators

* `symbol`: $D$
  * `glossary_key`: `sym:malliavin_derivative`
  * `ascii_name`: `D_Malliavin`
  * `meaning`: Malliavin derivative
  * `type_shape`: closed derivative operator from random variables to $\mathfrak{H}$-valued random elements

* `symbol`: $\delta$
  * `glossary_key`: `sym:divergence_operator`
  * `ascii_name`: `delta_divergence`
  * `meaning`: divergence or Skorohod-integral operator, adjoint to $D$
  * `type_shape`: unbounded operator on random $\mathfrak{H}$-valued elements

* `symbol`: $L_{\mathrm{OU}}=-\delta D$
  * `ascii_name`: `L_OU`
  * `meaning`: Ornstein--Uhlenbeck generator
  * `type_shape`: self-adjoint operator on Gaussian $L^2$
  * `notes`: a locally declared Malliavin-only derivation may shorten this to $L$; cross-chapter text uses $L_{\mathrm{OU}}$ to avoid collision with the generic/SPDE operator $L$.

* `symbol`: $\Gamma(F,G)$
  * `glossary_key`: `sym:carre_du_champ`
  * `ascii_name`: `Gamma_F_G`
  * `meaning`: carré-du-champ bilinear form
  * `type_shape`: random scalar
  * `use`: $\Gamma(F,G)=\langle DF,DG\rangle_{\mathfrak{H}}$

* `symbol`: $\mathbb{D}^{k,p}$
  * `glossary_key`: `sym:malliavin_sobolev`
  * `ascii_name`: `D_Malliavin_k_p`
  * `meaning`: Malliavin--Sobolev space with $k$ derivatives in $L^p$
  * `type_shape`: Banach space of random variables

### 12.3 Second-chaos operators and approximation distances

* `symbol`: $A_f$
  * `ascii_name`: `A_f`
  * `meaning`: Hilbert--Schmidt operator associated with a symmetric second-chaos kernel $f$
  * `type_shape`: compact self-adjoint operator on $\mathfrak{H}$

* `symbol`: $\varrho(A)$
  * `glossary_key`: `sym:schatten_ratio`
  * `ascii_name`: `varrho_A`
  * `meaning`: Schatten ratio controlling Gaussian approximation of a second-chaos quadratic form
  * `type_shape`: nonnegative scalar
  * `use`: $$\varrho(A)=\frac{\lVert A\rVert_{S_4}^2}{\lVert A\rVert_{S_2}^2}.$$
  * `notes`: $\varrho$ is reserved for this operator diagnostic; the ADMM penalty is $\rho_{\mathrm{ADMM}}$.

* `symbol`: $d_{\mathrm{TV}}$, $d_{\mathrm{Kol}}$, $d_W$
  * `ascii_name`: `d_TV`, `d_Kol`, `d_W`
  * `meaning`: total-variation, Kolmogorov, and Wasserstein probability distances
  * `type_shape`: nonnegative metrics or probability-distance functionals
  * `notes`: state the test-function convention when constants matter.

---

## 13. Part III extensions: multivariate, non-stationary, and Hilbert-valued fields

*category_id*: `CAT-PART3`

*category_scope*: notation introduced in Chapters 11--13 (and Appendices A11--A13) for matrix Fox--H spectra, non-stationary parameter fields and transports, and Hilbert-valued fields under the space--time flip

### 13.1 Multivariate spectra, phase shifts, and vector function spaces (Chapter 11)

* `symbol`: $\symbf f(\xi_S,\xi_T),\ \symbf F(\mathrm d\xi_S,\mathrm d\xi_T)$
  * `glossary_key`: `sym:matrix_spectral_density`
  * `ascii_name`: `matrix_spectral_density`
  * `meaning`: Hermitian positive-semidefinite $p\times p$ spectral density and matrix spectral measure of a stationary $p$-channel field
  * `type_shape`: $p\times p$ Hermitian positive-semidefinite matrix function / matrix Borel measure
  * `latex_source`: `\symbf f(\xi_S,\xi_T),\ \symbf F(\mathrm d\xi_S,\mathrm d\xi_T)`
  * `notes`: satisfies $\symbf f(-\xi)=\overline{\symbf f(\xi)}$ for real fields; entry coherence is $\lvert f_{jk}\rvert/\sqrt{f_{jj}f_{kk}}$ and phase is $\arg f_{jk}$.

* `symbol`: $\mathfrak H^{\mathrm{mat}}_{2,p},\ \mathfrak H^{\mathrm{PSD},\mathrm{mat}}_{2,p}$
  * `glossary_key`: `sym:matrix_foxh_class`
  * `ascii_name`: `matrix_foxh_class`
  * `meaning`: class of $p\times p$ Hermitian spectral multipliers whose entries are finite sums of members of $\mathfrak H_2$ with a common convergence point, and its positive-semidefinite subclass
  * `type_shape`: classes of $p\times p$ matrix spectral multipliers
  * `latex_source`: `\mathfrak H^{\mathrm{mat}}_{2,p},\ \mathfrak H^{\mathrm{PSD},\mathrm{mat}}_{2,p}`

* `symbol`: $\symbf\Gamma=[\gamma_{jk}]$
  * `glossary_key`: `sym:coupling_amplitude_matrix`
  * `ascii_name`: `coupling_amplitude_matrix`
  * `meaning`: Hermitian positive-semidefinite channel coupling amplitude matrix in the matrix Stein and Mat\'ern families
  * `type_shape`: $p\times p$ Hermitian positive-semidefinite matrix
  * `latex_source`: `\symbf\Gamma=[\gamma_{jk}]`

* `symbol`: $\delta,\ \tau_j$
  * `glossary_key`: `sym:channel_delay`
  * `ascii_name`: `channel_delay`
  * `meaning`: temporal lag shift between two channels and channel-specific temporal delay in unitary phase congruences
  * `type_shape`: scalar or vector in $\mathbb R^{d_T}$
  * `latex_source`: `\delta,\ \tau_j`
  * `use`: $K_{Y,jk}(h_S,h_T)=K_{\mathrm{St},jk}(h_S,h_T-\tau_j+\tau_k)$
  * `notes`: the bivariate temperature fit uses the scalar pair shift $\delta$; the matrix spectral construction uses the channel delays $\tau_j$. The measurement-error variances $\tau_j^2$ and Malliavin divergence $\delta$ have separate roles.

* `symbol`: $\symbf A_q,\ \rho_{12,q},\ \rho_{12,\mathrm{tot}}$
  * `glossary_key`: `sym:coregionalisation_matrix`
  * `ascii_name`: `coregionalisation_matrix`
  * `meaning`: mode-$q$ coregionalisation matrix, mode-$q$ cross-channel correlation, and total zero-lag channel correlation in a linear model of coregionalisation
  * `type_shape`: $p\times p$ positive-semidefinite matrix and correlations in $[-1,1]$
  * `latex_source`: `\symbf A_q,\ \rho_{12,q},\ \rho_{12,\mathrm{tot}}`
  * `notes`: the bivariate temperature fit uses mode index $q\in\{0,1\}$. General finite sums use index $r$ and matrices $\symbf A_r$. The covariate dimension $q$ belongs to the separate setting in Section 1.4.

* `symbol`: $H_{\symbf Q}$
  * `glossary_key`: `sym:vector_sobolev_space`
  * `ascii_name`: `vector_sobolev_space`
  * `meaning`: matrix-weighted vector Sobolev or reproducing-kernel Hilbert space inside $L^2(\mathcal D;\mathbb C^p)$
  * `type_shape`: Hilbert space of $\mathbb C^p$-valued functions on $\mathcal D$
  * `latex_source`: `H_{\symbf Q}`

* `symbol`: $R_j^2(\xi)$
  * `glossary_key`: `sym:squared_multiple_coherence`
  * `ascii_name`: `squared_multiple_coherence`
  * `meaning`: squared multiple spectral coherence of channel $j$ given the remaining channels
  * `type_shape`: scalar function in $[0,1]$ on frequency space
  * `latex_source`: `R_j^2(\xi)`
  * `notes`: governs the sharp $1-R_j^2$ infill cokriging variance ratio bound.

* `symbol`: $d_2(F,G)$
  * `glossary_key`: `sym:smooth_probability_distance`
  * `ascii_name`: `smooth_probability_distance`
  * `meaning`: smooth twice-differentiable probability distance between vector or Hilbert-valued random elements
  * `type_shape`: nonnegative distance functional
  * `latex_source`: `d_2(F,G)`
  * `notes`: supremum of $\lvert\mathbb E h(F)-\mathbb E h(G)\rvert$ over $C^2$ test functions with Lipschitz and second-derivative bounds at most $1$.

* `symbol`: $\symbf I_n(\omega),\ \widetilde{\symbf f}_{\symbf\vartheta}(\omega)$
  * `glossary_key`: `sym:matrix_periodogram`
  * `ascii_name`: `matrix_periodogram`
  * `meaning`: matrix periodogram and folded lattice spectral density entering the matrix Whittle likelihood
  * `type_shape`: $p\times p$ Hermitian matrix functions on Fourier frequencies
  * `latex_source`: `\symbf I_n(\omega),\ \widetilde{\symbf f}_{\symbf\vartheta}(\omega)`

### 13.2 Non-stationary spectral amplitudes, moving poles, and transports (Chapter 12)

* `symbol`: $A(u,\xi),\ a(\xi;\symbf\theta_y(u))$
  * `glossary_key`: `sym:spectral_amplitude`
  * `ascii_name`: `spectral_amplitude`
  * `meaning`: location-dependent spectral amplitude and zero-phase parameter-field square-root density
  * `type_shape`: complex or nonnegative real function on $\mathcal D\times\mathbb R^d$ with local spectrum $f_{\mathrm{loc}}(u,\xi)=\lvert A(u,\xi)\rvert^2$
  * `latex_source`: `A(u,\xi),\ a(\xi;\symbf\theta_y(u))`

* `symbol`: $\Xi_{\symbf\theta,\symbf\theta'}(\symbf z)$
  * `glossary_key`: `sym:cross_location_signature`
  * `ascii_name`: `cross_location_signature`
  * `meaning`: Mellin-convolution Fox--$H$ signature of the zero-phase cross-location spectrum $f_{\symbf\theta,\symbf\theta'}=(f_{\symbf\theta}f_{\symbf\theta'})^{1/2}$
  * `type_shape`: function of $\symbf z\in\mathbb C^2$ on a common Mellin convergence domain
  * `latex_source`: `\Xi_{\symbf\theta,\symbf\theta'}(\symbf z)`
  * `notes`: the corresponding covariance kernel $K_{\symbf\theta,\symbf\theta'}$ follows by Fourier inversion. Its lag-domain Mellin signature uses the spectral-to-covariance transform in Chapter 4.

* `symbol`: $\delta_{\mathrm{pole}}$
  * `glossary_key`: `sym:pole_margin`
  * `ascii_name`: `pole_margin`
  * `meaning`: uniform separation distance between a fixed Mellin--Barnes contour $\Gamma_{\mathrm{MB}}$ and moving pole sets $\mathcal P_L(u),\mathcal P_R(u)$
  * `type_shape`: positive scalar margin
  * `latex_source`: `\delta_{\mathrm{pole}}`

* `symbol`: $(x_{\mathrm{shelf}},y_{\mathrm{lat}})$
  * `glossary_key`: `sym:shelf_parameter_covariates`
  * `ascii_name`: `shelf_parameter_covariates`
  * `meaning`: standardised cross-shelf distance and latitude used as covariates for parameter-field predictors in the British Isles shelf study
  * `type_shape`: ordered pair of dimensionless real covariate values
  * `math_role`: scalar covariate coordinates
  * `typeface`: unbold italic symbols with upright descriptive subscripts
  * `latex_source`: `(x_{\mathrm{shelf}},y_{\mathrm{lat}})`
  * `where_used`: thesis `ST_main_nonhomogeneous_usecase.tex` and `ST_appendix_advancedtopics_chapter.tex`
  * `notes`: these subscripted scalar coordinates are scoped to the fragmented-shelf comparison. Use Section 2.5 for the general covariate vector notation.

* `symbol`: $\rho_{\max}$
  * `glossary_key`: `sym:canonical_correlation_max`
  * `ascii_name`: `canonical_correlation_max`
  * `meaning`: maximum observed-Hessian canonical correlation between parameter-field coefficient blocks
  * `type_shape`: scalar diagnostic in $[0,1]$
  * `latex_source`: `\rho_{\max}`
  * `notes`: diagnoses fixed-domain confounding across unpenalised variance and scale fields; distinct from metrics $\rho_{\mathcal M_k}$ and AR(1) correlation $\rho$.

* `symbol`: $T,\ b_{\mathrm{tr}},\ a_q$
  * `glossary_key`: `sym:transport_map`
  * `ascii_name`: `transport_map`
  * `meaning`: marginal non-Gaussian transport map $T\in L^2(\gamma_1)$, transport amplitude scale $b_{\mathrm{tr}}$, and Hermite expansion coefficients $a_q$
  * `type_shape`: measurable function on $\mathbb R$, positive scalar, and real sequence
  * `latex_source`: `T,\ b_{\mathrm{tr}},\ a_q`

### 13.3 Hilbert-valued fields, target spectra, and posterior contraction (Chapter 13)

* `symbol`: $H,\ (e_k)$
  * `glossary_key`: `sym:hilbert_target_space`
  * `ascii_name`: `hilbert_target_space`
  * `meaning`: real separable target Hilbert space and an orthonormal target eigenbasis (specialising to the target Laplacian eigenbasis on compact $\mathcal T$)
  * `type_shape`: separable Hilbert space and orthonormal sequence
  * `latex_source`: `H,\ (e_k)`

* `symbol`: $\mathcal C_X^{\mathrm{glob}}$
  * `glossary_key`: `sym:global_operator_covariance`
  * `ascii_name`: `global_operator_covariance`
  * `meaning`: global covariance operator acting on $L^2(\mathcal S;H)$, distinct from the pointwise cross-covariance operator $\mathcal C_X(x,x')$
  * `type_shape`: positive self-adjoint operator on $L^2(\mathcal S;H)$
  * `latex_source`: `\mathcal C_X^{\mathrm{glob}}`

* `symbol`: $H^s(\mathcal S;H^r(\mathcal T))$
  * `glossary_key`: `sym:bochner_sobolev_space`
  * `ascii_name`: `bochner_sobolev_space`
  * `meaning`: Bochner--Sobolev space of index order $s$ and target Sobolev order $r$, identifying with $H_{\mathrm{prod}}^{s,r}$ under the space--time flip
  * `type_shape`: Hilbert space of $H^r(\mathcal T)$-valued functions on $\mathcal S$
  * `latex_source`: `H^s(\mathcal S;H^r(\mathcal T))`

* `symbol`: $\mathfrak H_H$
  * `glossary_key`: `sym:hilbert_foxh_class`
  * `ascii_name`: `hilbert_foxh_class`
  * `meaning`: Hilbert-target Fox--$H$ class of trace-integrable operator spectral densities diagonalised into nonnegative Fox--$H$ mode spectra
  * `type_shape`: class of operator-valued spectral densities on $\mathbb R^{d_S}$
  * `latex_source`: `\mathfrak H_H`

* `symbol`: $\zeta_T(z)$
  * `glossary_key`: `sym:target_spectral_zeta`
  * `ascii_name`: `target_spectral_zeta`
  * `meaning`: shifted target Laplacian spectral zeta function $\sum_k(\kappa_T^2+\mu_k^T)^{-z}$ governing operator spectral traces
  * `type_shape`: analytic function for $\Re z>d_T/2$, with meromorphic continuation where established for the target realisation
  * `latex_source`: `\zeta_T(z)`

* `symbol`: $\Pi_J,\ S_k(x)$
  * `glossary_key`: `sym:target_projection`
  * `ascii_name`: `target_projection`
  * `meaning`: orthogonal projection onto the first $J$ modes of a declared Hilbert-space basis and $k$th scalar target score field $S_k(x)=\langle X^\circ(x),e_k\rangle_H$
  * `type_shape`: rank-$J$ orthogonal projection and scalar random field on the index domain
  * `latex_source`: `\Pi_J,\ S_k(x)`
  * `notes`: use the target basis for field truncation and the statistic's output-space basis for finite-dimensional approximation of a Hilbert-valued statistic.

* `symbol`: $\mathcal H_i$
  * `glossary_key`: `sym:hilbert_observation_operator`
  * `ascii_name`: `hilbert_observation_operator`
  * `meaning`: bounded finite-rank linear observation operator mapping target space $H$ to $\mathbb R^{m_i}$ in functional kriging
  * `type_shape`: bounded linear operator $\mathcal H_i:H\to\mathbb R^{m_i}$
  * `latex_source`: `\mathcal H_i`

* `symbol`: $\theta_{\mathrm{src}},\ \gamma_j$
  * `glossary_key`: `sym:source_exponent`
  * `ascii_name`: `source_exponent`
  * `meaning`: truth source-condition exponent governing $L^2$ posterior contraction rates across Chapters 4, 11, 12, and 13
  * `type_shape`: positive scalar $\theta_{\mathrm{src}}$ (with channel exponents $\gamma_j$ in the multivariate case)
  * `latex_source`: `\theta_{\mathrm{src}},\ \gamma_j`
  * `notes`: $\theta_{\mathrm{src}}$ avoids collision with the scalar Stein amplitude $\gamma$ in Chapters 4, 12, and 13; Chapter 11 writes $\gamma_j$ for the channel source exponent.


