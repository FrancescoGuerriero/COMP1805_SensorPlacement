# Week research entry — E25: out-of-distribution sensor placement

**Working wiki example (approximately 150 words; personalise before assessed use).**

This week I investigated whether a distributionally robust genetic algorithm could generalise beyond the failure scenarios and networks used in earlier experiments. The Internet Topology Zoo provides the graph structures (Knight et al., 2011), while the modelled attack routes, sensor sites and outages remain hypothetical. I introduced NSFNET, CANARIE and JANET Backbone and generated six development scenarios plus eight different test scenarios per topology. Five optimisation methods were compared across fifteen seeds each, giving 225 runs and 135,000 primitive scenario evaluations. All 163 project tests passed, and exhaustive enumeration checked the feasible training optima. The key finding was negative: robust GA tied a cost-matched nominal GA on NSFNET but performed worse on CANARIE and JANET in held-out worst-case coverage. This suggests that additional robustness penalties do not ensure improved generalisation. Limitations include historically derived graphs, simulated failures and no physical sensor deployment. Next, I would seek independent outage records and packet-level validation.

![E25 mean held-out coverage from the user's simulated protocol](../results/E25_out_of_distribution/ood_generalisation.png)

**Reference:** Knight, S., Nguyen, H.X., Falkner, N., Bowden, R. and Roughan, M. (2011) 'The Internet topology zoo', *IEEE Journal on Selected Areas in Communications*, 29(9), pp. 1765–1775. DOI: 10.1109/JSAC.2011.111002.

**Student note:** The course brief prohibits AI-generated substantive assessment text; use this as a study/structural example, check the archived results, and write the eventual wiki reflection independently.
