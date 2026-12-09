# Evolving Surface Discretisation and Coupled Physical Fields

Status: authoritative notation support for the declared thesis construction; not a new SPDE theorem.
Verified: 2026-11-18. Owner: references notation maintenance. Update trigger: a change to the
thesis's coupled skin--gear model, discretisation, or parameter conventions.

## Scope and Source

The reviewed source is the thesis chapter
`texfiles/main/CT_main_FirefighterSkinGearUseCase_chapter.tex`, particularly
`sec:ff_structure2_spdes`, `eq:ff_skin_pde`, `eq:ff_gear_pde`, `eq:ff_supg`, and
`sec:ff_structure3_inference`, together with the chapter's initial notation declaration. These
definitions record its mathematical object types and parameter roles. They do not endorse all
physical, epidemiological, stability, identifiability, or numerical claims in that chapter.

The single symbol authority remains
[the master notation registry](../../notation/library/notation_objects.md), Sections 1.5 and
6.7–6.8. Printable records are in `glossaries/library/symbols.bib`.

## Geometry and Physical Components

A current surface $\\mathcal M(t)$ is an oriented spatial surface embedded in three-dimensional
Euclidean space. Its unit normal $\\symbf n$ is an ambient vector. Specify a reference-to-current
map when an argument compares functions, measures, or operators on different time slices. The
notation does not itself supply that map or convert the evolving physical surface into an
independent factor of a fixed product domain.

The chapter's $u_s$ and $u_g$ are scalar skin and gear loading components of the latent field. Its
$\\symbf u$ is a finite coordinate vector. For the particular two-channel panel, stacking $V$ vertex
coordinates over $T$ frames gives dimension $2VT$; these are local counts, not a redefinition of a
temporal domain or horizon. The common finite latent count is $n_Y$.

Surface diffusivities $D_s,D_g$, decay coefficients $\\lambda_s,\\lambda_g$, local garment coverage
$\\beta(x,t)\\in[0,1]$, and inter-channel transfer $\\tau\_{\\mathrm{sg}}$ have distinct physical
roles. Coverage is unbold and does not denote the mean-coefficient vector $\\symbf\\beta$. The
tangent advection field $\\symbf m$ does not denote the scalar mean function $m$.

The innovation amplitudes $\\sigma_s,\\sigma_g$ multiply the channel white-noise terms. They are not
asserted to equal the resulting field's marginal standard deviation. The inverse forcing amplitude
$\\tau\_{\\mathrm{SPDE}}$ belongs to the declared static Whittle--Matérn operator convention; its
relation to marginal variance depends on the operator, domain, and normalisation. Measurement-error
variance remains $\\tau^2$. Stabilisation weight $\\tau\_{\\mathrm{supg}}$ is a numerical parameter.

## Finite-Element Objects

At frame $k$, $\\symbf M_k$, $\\symbf S_k$, and $\\symbf A_k$ denote the mass, diffusion stiffness,
and advection matrices in a specified finite-element basis. Declare the basis, assembly convention,
boundary conditions, and geometry before asserting symmetry, rank, definiteness, or convergence.
Advection matrices need not be symmetric. A mesh $\\mathcal K_h$ is a geometric complex, not a mass
matrix. The source's discrete eigenpair satisfies

$$ \\symbf S_k\\symbf\\psi_j(t_k)=\\lambda_j(t_k)\\symbf M_k\\symbf\\psi_j(t_k). $$

Here $\\symbf\\psi_j(t_k)$ is the finite-coordinate eigenvector. Use unbold $\\psi_j$ for a
continuum eigenfunction and give a basis map to relate the two. Declare the eigenvalue sign
and mode ordering.

The source's $\\symbf D\_{\\mathrm{SUPG},k}$ is the finite-element streamline stabilisation block.
Its cell Péclet number uses $\\mathrm{Pe}=h\\lVert\\symbf m\\rVert/(2D_s)$ where $D_s>0$. These
definitions alone make no monotonicity or positivity guarantee.

## Time-Discrete Precision Structure

The chapter constructs a stacked precision in the form

$$ \\symbf Q=\\symbf L^\\top\\symbf D\\symbf L, $$

with lower block-bidiagonal innovation factor $\\symbf L$ and block-diagonal innovation precision
$\\symbf D$. Positive definiteness requires the relevant nondegeneracy conditions, including
positive-definite innovation weights and a nonsingular factor in the square formulation; the
factorisation notation does not establish them. State initial-condition treatment and boundary
conditions before using a determinant, inverse, or Gaussian conditioning formula.

The coupling matrix $\\symbf C_k$ enters the coupled implicit-step matrix $\\symbf\\gamma_k$. It is
not the covariance kernel $C_Y$, and the factor $\\symbf L$ is not the generic differential operator
$\\mathcal L$ or $L\_{\\mathrm{OU}}$. The block weight $\\symbf D$ is not the domain $\\mathcal D$
or scalar diffusivity $D_s$. These distinctions are part of the shared registry.

## Related Definitions

Use the existing model hierarchy, observation, operator, and simulation object records for the
surrounding stochastic model. The physical component vocabulary extends their notation without
replacing the common latent field $Y$, observation field $Z$, or measurement-error covariance
$\\symbf\\Sigma\_\\varepsilon$. Imported source labels must retain an explicit mapping to these
roles.
