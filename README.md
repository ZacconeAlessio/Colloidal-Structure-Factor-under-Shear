# Colloidal structure factors under shear

These eight Python notebooks by **[Simone Riva](https://github.com/SimoneRiva)** calculate the static structure factor of dilute colloidal suspensions under simple shear. They use adaptive quadrature to evaluate the solution of the two-body Smoluchowski equation for repulsive Yukawa interactions and hard spheres.

The distinction between angular sectors matters. At low Péclet number, the leading distortions in the extensional and compressing sectors are linear in Pe and have opposite signs. They cancel in the full angular average, leaving a quadratic dependence on Pe.

## First calculation

From the repository root, run the following in a Python 3 virtual environment.

```sh
python -m pip install -r requirements.txt
python -m jupyterlab
```

Open [Yukawa_general.ipynb](Yukawa/Yukawa_general.ipynb) and select **Restart Kernel and Run All Cells**. Compare the equilibrium structure factor with the extensional, compressing and angularly averaged results. To change the system, edit the cell below **Adaptive quadrature integration** and rerun from the start. The defaults are `Pe = 0.05`, `Gamma = 92.48844141` (coupling), `k_d = 4` (screening) and `phi = 0.04` (volume fraction).

**Péclet number convention.** The calculations use particle diameter as the length unit. Divide the input Pe by four to compare with the radius-based Pe in Eq. (2) of the paper. For example, the input array `[0.01, 0.05, 0.1, 0.2]` corresponds to `[0.0025, 0.0125, 0.025, 0.05]` in Table I. Some plots already apply the conversion. Check the plotting cell before rescaling.

## Guide to the calculations

Figure numbers identify related results in the paper. Individual notebooks can include additional plots and settings.

| Notebook | Calculation | Related figures |
| --- | --- | --- |
| [Yukawa varying Pe](Yukawa/Yukawa_varying_Pe.ipynb) | Compare sector and full averages and rescale the distortions | 4–7 |
| [Yukawa peak](Yukawa/Yukawa_peak.ipynb) | Track the height and position of the first peak | 8–11 |
| [Yukawa varying volume fraction](Yukawa/Yukawa_varying_phi.ipynb) | Compare three equilibrium structure factors | 12 |
| [Hard spheres varying Pe](Hard_sphere/HS_varying_Pe.ipynb) | Calculate the shear distortion at zero coupling | 13 |
| [Hard spheres peak](Hard_sphere/HS_peak.ipynb) | Track the first peak at zero coupling | 14–16 |
| [Yukawa at higher Pe](Yukawa/Yukawa_varying_Pe_high.ipynb) | Explore a higher range of shear rates | Additional analysis |
| [Yukawa varying potential](Yukawa/Yukawa_varying_potential.ipynb) | Change screening at fixed surface potential | Additional analysis |

Preserve the number of entries in each input array when changing parameters. In the hard-sphere limit, setting `Gamma = 0` can trigger a NumPy warning when the integrand evaluates the logarithm of zero inside an exponential. The corresponding exponential vanishes. The same warning can occur in Yukawa calculations when the potential becomes small enough for subtraction to round to zero.

See also [Simone Riva’s original notes](Simone_Riva_notes.txt).

## Citation

If you use these calculations, please cite Simone Riva, Luca Banetta and Alessio Zaccone, “Solution to the two-body Smoluchowski equation with shear flow for charge-stabilized colloids at low to moderate Péclet numbers,” *Physical Review E* **105**, 054606 (2022). [DOI 10.1103/PhysRevE.105.054606](https://doi.org/10.1103/PhysRevE.105.054606).
