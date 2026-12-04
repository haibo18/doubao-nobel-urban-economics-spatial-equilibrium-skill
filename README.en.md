# Urban Economics and Housing Markets: Monocentric Location Model, Across-City Spatial Equilibrium and Agglomeration Economies

- Date: 2026-12-05 03:10 (Asia/Shanghai)
- Field: Economics
- Status: Open — formal statement, NOT proved

## Background

Urban economics studies where people, firms, housing and land locate in space and how their prices are formed. The classic literature follows two linked spatial-equilibrium strands: residential location within a city, and factor mobility with compensating differentials across cities (regions).

Within-city strand: William Alonso's 1964 book *Location and Land Use* proposed the bid-rent model of a monocentric city, later extended by Edwin Mills (1967) and Richard Muth (1969, book *Cities and Housing*), forming what is commonly called the Alonso–Muth–Mills (AMM) model. The model assumes employment is concentrated at the city center and commuting costs rise with distance; under equalized resident utility, housing and land prices decline with distance to the center, and land is allocated among commercial, residential and agricultural uses according to bidding ability.

Cross-city strand: Sherwin Rosen's 1979 paper *Wage-based indexes of urban quality of life* used wage differentials to infer implicit prices of urban quality of life. Jennifer Roback's 1982 paper *Wages, Rents, and the Quality of Life*, Journal of Political Economy 90(6): 1257–1278, DOI 10.1086/261120, placed both the consumer and firm sides inside one spatial equilibrium: when labor and capital are freely mobile, utility (profit) tends to equalize across locations, and wages, land rents and local amenities (climate, public services, environment) jointly compensate for productivity and quality-of-life differences; when an amenity is also productive, the sign of the wage gradient is ambiguous while the rent gradient is positive.

City systems and agglomeration strand: J. Vernon Henderson's classic 1974 model explains the number and size distribution of cities through the trade-off between agglomeration benefits and congestion costs; later work further formalizes knowledge spillovers, labor pooling and consumption diversity as agglomeration mechanisms. According to public sources, the contemporary representative scholar Edward L. Glaeser is the Fred and Eleanor Glimp Professor of Economics at Harvard University, where he has taught since 1992; he earned an A.B. from Princeton in 1988 and a Ph.D. from Chicago in 1992, and leads the NBER Urban Economics Working Group. His books include *Cities, Agglomeration, and Spatial Equilibrium* (Oxford University Press, 2008), *Triumph of the City* (Penguin Press, 2011), and *Survival of the City* (2021, with David Cutler).

Note: the Sveriges Riksbank Prize in Economic Sciences has not been awarded separately for urban economics or location theory. Paul Krugman's 2008 prize recognized international trade and new economic geography, an adjacent but distinct strand from within-city location, housing prices and cross-city spatial equilibrium covered here. This repository only surveys public literature; it does not designate any living scholar as a certain laureate.

## Proposition

The open economic problem can be stated as follows:

> Within a self-consistent spatial-equilibrium framework, can one rigorously characterize the equalization of utility (profit) across locations under free mobility of labor and firms, together with the compensating relationship among wages, housing and land rents, local amenities and productivity differences, and derive testable predictions for city size, housing prices and factor allocation under the trade-off between agglomeration benefits and congestion costs?

The Lean 4 file in this repository is only a formal placeholder (stub); it does not prove the spatial-equilibrium model above. `candidateStatement` is set to `True`, and `sorry` marks an open goal.

## Expected Contribution

- Lay out the conceptual lineage from monocentric residential location to cross-city spatial equilibrium, then to city systems and agglomeration economies, distinguishing the assumptions and scope of within-city versus across-city equilibria.
- Provide a conceptual basis for translating compensating wage differentials, rent gradients, amenity pricing and agglomeration externalities into testable spatial economic models.
- Offer traceable research leads for understanding housing supply constraints, urban growth, regional disparities and the economic valuation of public services and environmental livability.

## Limits and Risks

- Spatial-equilibrium conclusions rely on assumptions of free mobility, homogeneous preferences and land/housing supply elasticity; in practice there are mobility barriers, housing regulation, historical lock-in and immobile natural endowments, so full utility equalization is an idealized benchmark.
- The empirical association among wages, rents and amenities cannot fully rule out confounding from unobserved ability, industry structure and selection effects; causal identification depends on micro data and identification strategy.
- The monocentric AMM model is a highly simplified representation that does not directly describe polycentric, networked city forms or the era of remote work; measuring and exogenously identifying agglomeration economies remain disputed.
- This repository is a topic survey only and does not settle any urban planning, housing policy or regional development outcome.

## Honesty Boundary (read first)

- The view that a direction is a candidate for a prize is a topic judgment based on public visibility, scholarly influence and prior theoretical contribution; it does **not constitute a Nobel prediction**, nor does this repository produce an original economic theory or policy conclusion.
- This repository has no Lean toolchain or Mathlib cache installed in the cloud runtime; passing `lake build` is **not guaranteed**. `sorry` does not mean a proof is complete, and Topic.lean is only a placeholder skeleton.
- This repository does not store or write any account credentials, tokens or passwords.

## References

- Alonso, William (1964), *Location and Land Use*, Harvard University Press (one source of the AMM model; reviewed in the Glaeser lecture notes).
- Glaeser, Edward L., *The Economic Approach to Cities* (Harvard lecture notes; the Alonso–Muth–Mills model and the distance–price relationship): https://scholar.harvard.edu/sites/scholar.harvard.edu/files/glaeser/files/the_economic_approach_to_cities.pdf
- Rosen, Sherwin (1979), *Wage-based indexes of urban quality of life*, in P. Mieszkowski & M. Straszheim (eds.), *Current Issues in Urban Economics*, Johns Hopkins University Press, pp. 74–104 (citation as listed in the reference record): https://www.tandfonline.com/doi/ref/10.1080/00343404.2023.2189014
- Roback, Jennifer (1982), *Wages, Rents, and the Quality of Life*, Journal of Political Economy 90(6): 1257–1278, DOI 10.1086/261120: https://www.journals.uchicago.edu/doi/abs/10.1086/261120 ; full PDF: https://matthewturner.org/ec2410/readings/Roback_JPE_1982.pdf
- Glaeser, Edward L., Harvard homepage and CV (position, education, NBER affiliation, representative works): https://scholar.harvard.edu/glaeser/home/
- Urban Economics Association 2020 lectures, The Canonical Urban Models (AMM and Rosen–Roback two spatial equilibria): https://urbaneconomics.org/workshops/lectures2020/slides/UEA_Lectures_Glaeser.pdf

## Repository Structure

- `README.md`: Chinese summary and theoretical survey.
- `README.en.md`: English summary, aligned section by section with the Chinese version.
- `Topic.lean`: Lean 4 open-proposition placeholder (not proved, not compiled in the cloud).
- `lakefile.toml`: Lean project skeleton (default target NobelDaily).
- `lean-toolchain`: Lean toolchain version declaration.
- `.gitignore`: Ignore Lean build artifacts.
- `CHANGELOG.md`: Changelog (bilingual Chinese–English).

## License

This repository is licensed under the Apache License 2.0. The text and survey are for research reference only and do not constitute economic or investment advice.
