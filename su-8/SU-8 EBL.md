## 1μm [[SU-8]] Process ##

1. Spin coat [[SU-8 2]]

		6000rpm for 30s
		Ramp: 300rpm/s (+20s)

2. Soft bake

		1min at 65°C
		2min at 95°C

3. Exposure ([[EBL]])

	  	...

4. Post-exposure Bake 

		1min at 65°C
		Ramp hot plate to 95°C 
		2min at 95°C
		Turn off hot-plate and leave sample until it has reached room temperature (~40min). (Rapid cooling should be avoided).

5. Develop

		~1 min in mrDev 600 (under agitation)
		Rinse in fresh developer
		Rinse in IPA
		Dry w. N2

## Spin Parameters ##

### My own measurements: 

- No spread cycle as spin coater does not allow for different ramp accelerations in single run
- Spin cycle: ramp to final speed using 300rpm/s acceleration

| Spin speed [rpm] | Thickness [μm] | Ramp [s] |
| :--------------: | :------------: | :------: |
|       2000       |      2.0       |     7    |
|       4000       |      1.17      |    14    |
|       6000       |      0.97      |    20    |
|       8000       |      0.88      |    27    |
|      10000       |      0.85      |    34    |

All spin speeds gave uniform results expect 2000rpm, which had a relatively large edge bead


## Exposure dose ##


[[SU-8-EBL-C.jpg]]

[[/datasheet/SU-8 2-25 datasheet.pdf|Datasheet]]
[[/msds/SU-8 MSDS.pdf|MSDS]]