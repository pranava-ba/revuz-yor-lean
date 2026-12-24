# Chapter 0 inventory (book pages 1-14)

Every numbered result of Chapter 0, in book order. "Proof in book" says whether the
authors prove it; if not, the Lean proof is original work (or a Mathlib lemma).
Status: ⬜ not started · 🟨 in progress · 🟩 proved. "Mathlib?" is a first guess to be
confirmed when the result is attempted.

| Page | Result | Topic (own words) | Proof in book | Mathlib? | Status |
|-----:|--------|-------------------|:-------------:|----------|:------:|
| 2 | (unnumbered) | Join of σ-fields equals union over countable sub-families | no | partial | ⬜ |
| 3 | (2.1) | π–λ theorem | no | yes (`MeasurableSpace.induction_on_inter`) | ⬜ |
| 3 | (2.2) | Functional monotone class theorem | no | to check | ⬜ |
| 3 | (2.3) | Generated σ-field of preimages via a π-system | no | to check | ⬜ |
| 3 | (2.4) | Monotone class for functions, π-system version | no | to check | ⬜ |
| 4 | (3.1) | Characterisation of the completion σ-field w.r.t. a family of measures | exercise | no | ⬜ |
| 4 | (3.2) | Measurability transfer between completed σ-fields | yes | no | ⬜ |
| 5 | (4.2) | Finite variation = difference of two increasing functions; minimality | yes | partial | ⬜ |
| 5 | (4.3) | Right-continuous finite-variation functions ↔ Radon measures | no | partial (`StieltjesFunction`) | ⬜ |
| 6 | (4.4) | A.e. differentiability and Lebesgue decomposition of A | no | partial | ⬜ |
| 6 | (4.5) | Integration by parts for Stieltjes integrals | yes | no | ⬜ |
| 6 | (4.6) | Chain rule for C¹ functions of finite-variation paths | yes | no | ⬜ |
| 6-7 | (4.7) | Exponential equation dY = Y₋ dA: existence, uniqueness | yes | no | ⬜ |
| 7 | (4.8) | Right-continuous inverse C of an increasing function: properties | yes | no | ⬜ |
| 8 | (4.9) | Change of variables ∫f dA = ∫f(C_s)ds | yes | no | ⬜ |
| 9 | (4.10) | Substitution by a continuous non-decreasing u | yes | no | ⬜ |
| 9 | (5.1) | Portmanteau: five equivalent forms of weak convergence | no | yes (`ProbabilityMeasure`) | ⬜ |
| 10 | (5.4) | Prokhorov's criterion | no | to check (recent Mathlib) | ⬜ |
| 10 | remarks | In probability ⇒ in law; converse false; limit constant | no | partial | ⬜ |
| 11 | (5.7) | Continuous mapping with a fixed law for the second coordinate | yes | no | ⬜ |
| 11 | (5.8) | k-tuple version of (5.7) | yes | no | ⬜ |
| 12 | (6.1) | Limits in probability of Gaussians are Gaussian; L^p convergence | no | partial | ⬜ |
| 12 | (6.3) | Independence of Gaussian spaces iff orthogonal | no | partial | ⬜ |
| 12-13 | Gamma/Beta | Gamma–Beta algebra and the arcsine, Cauchy identities | no | partial | ⬜ |
| 13-14 | hyperbolic | Series for tanh, 1/sinh, 1/cosh, 1/sinh² and the related densities | no | no | ⬜ |

## Corrections found while reading

- Page 14, case (d): the printed density is negative at x = 0.9 and cannot be correct.
  The correct form is `((x/2)·cosh(x/2) − sinh(x/2)) / (2·sinh³(x/2))`, checked numerically
  against the convolution of the density in case (b) with itself.
- Page 13, case (a): the series for Φ must start at n = 1, not n = 0 (checked numerically).
- Page 4: the printed definition of the completion uses a σ-field with a γ-wide
  condition where the proof of (3.1) and (3.2) uses the single-measure one.
- Page 9: in the proof of (4.10), the measure of s ↦ A(u(s)) and the image measure ν can
  differ inside intervals where u is constant; the final formula is unaffected.
