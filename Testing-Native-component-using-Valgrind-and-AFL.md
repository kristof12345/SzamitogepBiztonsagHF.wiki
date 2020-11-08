# Testing Native component using Valgrind and AFL
## Valgrind
We checked some basic cases with Valgrind, no memory handling problems were found.
1. Sample file 1.caff

![1.caff](https://github.com/kristof12345/SzamitogepBiztonsagHF/raw/master/docs/images/valgrind/1.caff.png)

2. Sample file 2.caff

![2.caff](https://github.com/kristof12345/SzamitogepBiztonsagHF/raw/master/docs/images/valgrind/2.caff.png)

3. Sample file 3.caff

![3.caff](https://github.com/kristof12345/SzamitogepBiztonsagHF/raw/master/docs/images/valgrind/3.caff.png)

4. Not existing caff file

![Not existing caff file](https://github.com/kristof12345/SzamitogepBiztonsagHF/raw/master/docs/images/valgrind/not_existing_caff.png)

5. Not existing folder

![Not existing folder](https://github.com/kristof12345/SzamitogepBiztonsagHF/raw/master/docs/images/valgrind/not_existing_folder.png)

## AFL
We couldn't do an inspection with 10 cycles, because the execution speed was quite low (appr. 4/sec).

The first inspection took approx. 51 minutes, and 5 unique crashes and 1 unique hang were found. We tried giving these inputs to the program using Valgrind to get more debug information. We have fixed some errors related to memory allocation and input validating.

See the commits for details:
- [Commit 1](https://github.com/kristof12345/SzamitogepBiztonsagHF/commit/bbd6fae03cf3566d193eb4593c686ca07f963098)
- [Commit 2](https://github.com/kristof12345/SzamitogepBiztonsagHF/commit/a08d3a354898dd5f192537a24671f6d42c282629)