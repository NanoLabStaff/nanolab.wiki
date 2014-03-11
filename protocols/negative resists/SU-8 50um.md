## 50μm [[SU-8]] Process ##
by [Jonas M. Ribe](mailto:jonas.ribe@ntnu.no)

***

0. Adhesion layer (optional)

	[[SU-8 2]] process using flood exposure (no mask).

1. Spin coat [[SU-8 2100]]

		Init: 500rpm for 20s
		Final: 6000rpm for 40s
		Ramp: 250rpm/s (+24s)

2. Soft bake

		5min at 65°C
		15min at 95°C
		Cool on aluminum block

3. Exposure ([[MJB3]])

	  	~200mJ/cm² (measured using Karl Suss model 1000 intensity meter)

4. Post-exposure bake 

		5min at 65°C
		Ramp hot plate to 95°C 
		10min at 95°C
		Turn off hot-plate and leave sample until it has reached room temperature (~40min).
		(Rapid cooling should be avoided).

5. Develop

		~3min in mrDev 600 (under agitation)
		Rinse in fresh developer
		Rinse in IPA
		Dry w. N2

6. Hard bake (optional)

***

[[Discuss this protocol!|https://github.com/jribe/nanolab/issues/9]]