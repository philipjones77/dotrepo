# Numerical and geometry notation

The [References notation registry](notation_objects.md) governs shared symbols.
These notes record numerical and geometric extensions and connect existing API
spellings to the mathematics.

## Enclosures and arithmetic

| Symbol | Meaning | API or source spelling |
| --- | --- | --- |
| $[m\pm r]=[m-r,m+r]$, $r\geq0$ | Real midpoint–radius enclosure with midpoint $m$ and radius $r$ | arbPlusJAX ball modes paper |
| $[\ell_{\mathrm{box}},u_{\mathrm{box}}]$ | Lower and upper bounds of a real interval | `lower`, `upper` where an API exposes endpoints |
| $B_{\Re}+\mathrm{i}B_{\Im}$ | Rectangular complex enclosure with separate real and imaginary intervals | Complex box in the arbPlusJAX arithmetic model |
| $\operatorname{fl}(x)$ | Floating-point rounding in the stated arithmetic precision | `\fl` in the ball modes paper |

Name the rounding model, precision, and containment guarantee when
interpreting an error bound. In an enclosure discussion,
$m$ and $r$ are local to the midpoint and radius; the registry meanings for a
field mean and radial separation still apply to those field objects.

The arbPlusJAX modes retain their API spellings `point`, `basic`, `adaptive`,
`rigorous`, and `auto`. Identify the error bound or containment guarantee that
applies to the selected mode. Qualify interval endpoints with `box` when the
same discussion also uses domain points $u$.

See `arbPlusJAX/papers/ball_arithmetic_modes/main.tex` and
`arbPlusJAX/docs/theory/ball_arithmetic_and_modes.md`.

## Mellin–Barnes integrals and spectral kernels

| Symbol | Meaning | API or source spelling |
| --- | --- | --- |
| $z=(z_1,\ldots,z_N)$ | Complex contour integration variable on $\Gamma_{\mathrm{MB}}$ | `s` or a vector of contour samples |
| $z_{\mathrm{arg}}=(z_{\mathrm{arg},1},\ldots,z_{\mathrm{arg},N})$ | Fixed argument vector of the Mellin–Barnes or Fox–H function | `z_vec` |
| $c=(c_1,\ldots,c_N)$ | Real contour anchor for a vertical contour $z_j=c_j+\mathrm{i}t_j$ | `c` also gives the real base point for a deformed contour |
| $\Gamma(a_k+\boldsymbol b_k\mathbin{\cdot}z)^{q_k}$ | One affine Gamma factor with offset, coefficient row, and exponent, including I-function powers | `AffineTerm(shift, coeffs, power)` stores the offset, coefficients, and exponent. `coeffs` has one component per contour variable. |
| $(a_i,A_i)$, $(b_j,B_j)$ | Fox–H parameter pairs in the declared Gamma blocks, with the placement set by the Fox–H indices | `aA_s`, `bB_s` |
| $t_{\max}$, $n_{\mathrm{step}}$ | Truncation bound on the contour parameter and number of contour samples | `t_max`, `n_steps`. An odd count permits a symmetric grid with a midpoint. |
| $\eta_{\mathrm{win}}$ | Strength of the optional quadrature damping window | `eta` with a `window` such as `gaussian` |
| $\zeta_{\mathcal M_k}=\lVert\xi_{\mathcal M_k}\rVert$ | Radial frequency for Euclidean block $\mathcal M_k$ | `rho`, `rho1`, `rho2` |
| Intrinsic block dimension and variance | See registry §§1.4 and 4.4 | `d`, `d1`, `d2` in one- or two-input Euclidean spectra and `sigma2` for variance |
| $\epsilon_1,\epsilon_2,\epsilon_{12}$ | Two channel weights and a coupled-channel weight in the composite Stein–SSMM spectrum | `eps_s1`, `eps_s2`, `eps_s1s2` |
| $\theta_{\mathrm{ang}}$, $\mu_{\mathrm{ang}}=\cos\theta_{\mathrm{ang}}$ | Spherical angular separation in radians and its cosine | `theta`, `mu` in spherical routines |
| $S_\ell$ | Legendre-series spectral coefficients in spherical kernels | `S_l` |

See registry §§3.4–3.5 for active spectral directions, contour notation, and
poles, §4.4 for variance, and §§5.5–5.6 for kernel parameters. In the spectral
APIs, `kappa` and `ell` denote inverse range and range in the kernels that
define them, and `gamma` denotes the declared spectral scale. Identify the
role of `nu`, `alpha`, `tau`, `H`, and `beta` in each model that uses them.

### IntegralFunctionsJAX contour and quadrature controls

| API | Role |
| --- | --- |
| `method` | Contour family, such as `vertical`, `deformed`, `parabolic`, or `talbot` |
| `a` | Contour deformation strength or drift parameter in the chosen family |
| `coupling_matrix` | Maps contour variables to the effective exponents of the fixed argument vector `z_vec` |
| `quad` | Quadrature entry point for finite and infinite domains, tensor products, sparse grids, cubature, and Monte Carlo integration |
| `adaptive` | Refines the truncation bound `t_max` and resolution `n_steps` using the specified error tolerances |
| `tail_ratio` | Ratio of estimated tail mass to total mass used as a convergence signal |
| `abs_err`, `rel_err` | Inter-grid absolute and relative error estimates for refinement |
| `fast_series`, `fast_series_mode`, `fast_series_terms` | Enables the known Fox–H shortcuts, selects `closed_form` or `taylor`, and sets the Taylor truncation order |

The continuation implementation lives under `integralfunctionsjax.mbconichulls`.
`integralfunctionsjax.jax_mb` remains a compatibility import.
See the `IntegralFunctionsJAX` papers `papers/comp_ssmm_foxh/comp_ssmm_foxh.tex`
and `papers/fox_h_theory/stein_ssmm_foxh_diagnostics.tex` for model examples.
The project's consolidated references and software citations are indexed in
`docs/library/local/references.md` and `docs/reference/software_references.md`.
Its shared bibliography and glossary come from the pinned References release.

## Meshes and the SMPL family

| Symbol | Meaning | API or source spelling |
| --- | --- | --- |
| $n_{\mathrm v}$, $n_{\mathrm f}$, $n_{\mathrm e}$, $n_{\mathrm{cell}}$ | Vertex, face, edge, and element counts | Rows of `points`, faces, edges, and `elements` respectively |
| $\boldsymbol P\in\mathbb R^{n_{\mathrm v}\times d_{\mathrm{emb}}}$ | Vertex-coordinate array with embedding dimension $d_{\mathrm{emb}}\in\{1,2,3\}$ | `points`, the first return of the RF77-facing `topojax._mesh_coerce.coerce_mesh` |
| $\boldsymbol C\in\mathbb Z^{n_{\mathrm{cell}}\times k}$ | Cell connectivity with $k$ vertices per element | `elements`, the second return of `coerce_mesh` |
| Element kind | Line, triangle, quadrilateral, or tetrahedron with $k=2,3,4,4$, respectively | `element_kind`, the third return of `coerce_mesh`, is `line`, `triangle`, `quad`, or `tetra` |
| Geometric manifold and geodesic distance | See registry §§1–2 for manifolds and their metrics | `toposmpljax.domains.ManifoldDomain` (called `common.domains.ManifoldDomain` in older notes) and the heat-method `mesh_geodesic` |
| Frame metadata | Units, up-axis, and coordinate frame | `MeshStateSnapshot.units`, `up_axis`, `coordinate_frame` |
| $\boldsymbol S_h$, $\boldsymbol M_h$ | Cotangent or P1 stiffness and diagonal lumped mass on $\mathcal K_h$ | `MeshOperator.stiffness` (arbPlusJAX `SparseBCOO`) and `MeshOperator.mass_diag` |
| $(\lambda_{h,j},\boldsymbol\phi_{h,j})$ | Mesh eigenpair for $-\Delta_{\mathcal M}$. The nodal vectors solve $\boldsymbol S_h\boldsymbol\phi_{h,j}=\lambda_{h,j}\boldsymbol M_h\boldsymbol\phi_{h,j}$ and are mass-orthonormal. | `build_eigen_basis` returns `eigvals`, `eigvecs`, `mass`. `matvec_S`, `matvec_M`, and `matvec_M_inv` apply the stiffness, mass, and inverse mass. |
| $(\mu_j,\varphi_j)$ | Smooth compact Laplacian eigenpair | Closed-form domain spectra |
| $\boldsymbol A_{\mathrm{diff}}$, $c_{\mathrm{react}}=\kappa^2$ | SPD diffusion tensor and reaction coefficient for anisotropic stiffness and screened-Poisson or Whittle–Matérn operators | `diffusion` and `reaction` in `build_mesh_operator` |
| $\Upsilon$ | Density weighting the mass measure. For a lumped mass, $M_{\Upsilon,ii}=\Upsilon(u_i)M_{h,ii}$. | `density` in `build_mesh_operator` |
| `nnz` | Stored sparse entries after coalescing, about $7n_{\mathrm v}$ including the diagonal for triangle meshes averaging six neighbours per vertex | `toposmpljax.core.sparse_coalesce.coalesce_triplets` |

TopoSmplJAX and SMPL outputs use metres, Y-up, and the world frame. AMASS
uses Z-up and is converted on ingest through `amass_points_to_up_axis`.
Eigensolves accept sparse or matrix-free operators through `matrix_free_eigsh`.
See `TopoSmplJAX/docs/docs_common/standards/sparse_linear_algebra_policy_standard.md`
for sparse assembly and coalescing.

See registry §1.1 for product domains, §3.3 for physical and probability
normalisation, and §6.7 for surface finite elements. When comparing mesh mass
normalisation to a probability-normalised smooth basis, record the measure
alongside spectral weights or kernel amplitudes. State whether an eigenbasis
output represents the interpolated function or its vector of nodal values.

### TopoSmplJAX manifold spectra and SMPL API

The `toposmpljax.manifolds` interfaces cover `𝕊ⁿ`, `SO(n)`, `SU(n)`, `T^n`,
`ℍⁿ`, and `SPD(n)`. Older notes use the `common.manifolds` namespace. The
addition-theorem feature maps are in `toposmpljax.spectral.spectral_domains`,
Cartesian product spectra use `ProductSpectralDomain`, and smooth spectral
heat and Matérn kernels use `toposmpljax.spectral.spectral_kernels`.
Shape-DNA is the truncated Laplace–Beltrami eigenvalue signature from
`build_eigen_basis`.

| Symbol or object | TopoSmplJAX mapping |
| --- | --- |
| $\boldsymbol\beta_{\mathrm{shape}}$, $\boldsymbol\theta_{\mathrm{pose}}$ | `betas` has `num_betas` shape coefficients. `body_pose` and `global_orient` encode rotations for the pose domain $\mathrm{SO}(3)^K$. |
| $\overline{\boldsymbol T}$, $\boldsymbol S_{\mathrm{shape}}$, $\boldsymbol P_{\mathrm{pose}}$ | `SMPLModelData.v_template` has shape $(n_{\mathrm v},3)$, `shapedirs` has shape $(n_{\mathrm v},3,\texttt{num\_betas})$, and `posedirs` holds the pose blend directions. |
| $\boldsymbol W_{\mathrm{LBS}}$, $\boldsymbol J_{\mathrm{reg}}$ | `SMPLModelData.lbs_weights` has shape $(n_{\mathrm v},K)$. `j_regressor` has shape $(K,n_{\mathrm v})$. The evaluated `joints` over a sequence have shape `(T,J,3)`. |
| Motion sequence | Per-frame geometry with shared topology uses `SMPLMeshSequence` and the `toposmpljax.core.storage` chunked store. |

`model_family` accepts `smpl`, `smplh`, and `smplx`, with versions selected by
`ModelVersion`. Modes 0–6 refer to mesh-movement and forward modes in
`smpljax.forward_smpl`. Suffixes `*_point`, `*_basic`, and `*_rigorous` follow
the [enclosure modes](#enclosures-and-arithmetic). The `to_rf77_*` names mark
adapters to RandomFields77 payloads, including the boundary schema. The
manifold-spectral pose-prior kernel is tracked as planned work in TopoSmplJAX.

See `TopoSmplJAX/papers/thesis_chapter/sections/02_theory.tex` and
`TopoSmplJAX/docs/docs_smpl/notation/`.
