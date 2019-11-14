Test Case U enumerates some test cases for the U-shaped queries we're expecting to support in Loc-I.

U-shaped queries takes an input spatial feature, e.g. ASGS 2016 SA2 feature, and an expected output spatial feature type, e.g. Geofabric v2.1.1 RiverRegion. The result of the query should be a set of relevant Geofabric v2.1.1 RiverRegion features that have been determined via this U-shaped process:
1. Match the foundational units of the input geography (e.g. ASGS 2016 Meshblocks) from the input spatial feature 
2. Crosswalk all matching foundational units of input geography  to find overlapping foundational units of the output geography (e.g. Geofabric ContractedCatchment) using an appropriate linkset (e.g. mb2gf), 
3. Iterate all matching foundational units of output geography and traverse up the topology to the relevant Geofabric v2.1.1 RiverRegion features

# U-Shaped Queries

## Test 1

Input: http://linked.data.gov.au/dataset/asgs2016/statisticalarealevel2/308041528

**Fig. 1**
![Test-1 ushape](https://github.com/CSIRO-enviro-informatics/loci-testdata/blob/master/img/u-shaped-query-1.PNG)

**Fig. 2**
![Test-1-2 ushape](https://github.com/CSIRO-enviro-informatics/loci-testdata/blob/master/img/u-shaped-query-1-2.PNG)



Should overlap with
* http://linked.data.gov.au/dataset/geofabric/drainagedivision/9400207 (shown above in fig 1)
* http://linked.data.gov.au/dataset/geofabric/riverregion/9400358 ...  9400361 ... 9400368 (shown above in fig 2)