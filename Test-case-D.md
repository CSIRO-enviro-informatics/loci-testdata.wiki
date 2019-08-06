# Test case D-ASGS. ASGS both 2011 and 2016

## Test case D-ASGS-1. Test Meshblocks are within broader ASGS regions
* MB <- SA1
* MB <- SA2
* MB <- SA3
* MB <- SA4
* MB <- STE

### Test D-ASGS-1-ACT-1. MB ← SA1

See https://github.com/CSIRO-enviro-informatics/loci-testdata/blob/master/test-case-d/Test-D-ASGS-1-ACT-1.csv

SA1 =  80105105310 (Civic)	
MB = 80056491200, 80056487700	

![](https://github.com/CSIRO-enviro-informatics/loci-testdata/blob/master/img/test-case-D-ASGS-1-ACT-1.png)

### Test D-ASGS-1-ACT-2. MB ← SA2

See https://github.com/CSIRO-enviro-informatics/loci-testdata/blob/master/test-case-d/Test-D-ASGS-1-ACT-2.csv

SA2 = 801051053 (Civic)	

![](https://github.com/CSIRO-enviro-informatics/loci-testdata/blob/master/img/test-case-D-ASGS-1-ACT-2.png)

### Test D-ASGS-1-ACT-3. MB ← SA3

See https://github.com/CSIRO-enviro-informatics/loci-testdata/blob/master/test-case-d/Test-D-ASGS-1-ACT-3.csv

SA3 =  80105 (North Canberra)	

![](https://github.com/CSIRO-enviro-informatics/loci-testdata/blob/master/img/test-case-D-ASGS-1-ACT-3.png)


### Test D-ASGS-1-ACT-4. MB ← SA4

See https://github.com/CSIRO-enviro-informatics/loci-testdata/blob/master/test-case-d/Test-D-ASGS-1-ACT-4.csv

SA4 = 801 (Australian Capital Territory)	

![](https://github.com/CSIRO-enviro-informatics/loci-testdata/blob/master/img/test-case-D-ASGS-1-ACT-4.png)


### Test D-ASGS-1-ACT-5. MB ← STATE

See https://github.com/CSIRO-enviro-informatics/loci-testdata/blob/master/test-case-d/Test-D-ASGS-1-ACT-5.csv

STE = 8 (Australian Capital Territory)	

![](https://github.com/CSIRO-enviro-informatics/loci-testdata/blob/master/img/test-case-D-ASGS-1-ACT-4.png)



## Test case D-ASGS-2. Test SA1 regions are within broader ASGS regions

* SA1 <- SA2
* SA1 <- SA3
* SA1 <- SA4
* SA1 <- STATE

### Test D-ASGS-2-ACT-1. SA1 ← SA2	
SA2 = 801051053 (Civic)	
SA1 =  10102100701, 10102100702...	

![](https://github.com/CSIRO-enviro-informatics/loci-testdata/blob/master/img/test-case-D-ASGS-2-ACT-1.png)


### Test D-ASGS-2-ACT-2. 

SA1 ← SA3	

SA3 = 80105 (North Canberra)	

![](https://github.com/CSIRO-enviro-informatics/loci-testdata/blob/master/img/test-case-D-ASGS-2-ACT-2.png)

### Test D-ASGS-2-ACT-3. 

SA1 ← SA4	

SA4 = 801 (Australian Capital Territory)	

![](https://github.com/CSIRO-enviro-informatics/loci-testdata/blob/master/img/test-case-D-ASGS-2-ACT-3.png)

### Test D-ASGS-2-ACT-4. 

SA1 ← STE	

STE = 8 (Australian Capital Territory)	

same image as above


## Test case D-ASGS-3. Test SA2 regions are within broader ASGS regions
* SA2<- SA3
* SA2<- SA4
* SA2<- STE

### Test D-ASGS-3-ACT-1. 

SA2 ← SA3	

SA3 = 80105 (North Canberra)	

![](https://github.com/CSIRO-enviro-informatics/loci-testdata/blob/master/img/test-case-D-ASGS-3-ACT-1.png)

### Test D-ASGS-3-ACT-2. 

SA2 ← SA4	

SA4 = 801 (Australian Capital Territory)	

![](https://github.com/CSIRO-enviro-informatics/loci-testdata/blob/master/img/test-case-D-ASGS-3-ACT-2.png)

### Test D-ASGS-3-ACT-3. 

SA2 ← STE

STE = 8 (Australian Capital Territory)	

same image as above


## Test case D-ASGS-4. Test SA3 regions are within broader ASGS regions

* SA3<- SA4
* SA3<- STATE

### Test D-ASGS-4-ACT-1. 

SA3 ← SA4	

SA4 = 801 (Australian Capital Territory)	

![](https://github.com/CSIRO-enviro-informatics/loci-testdata/blob/master/img/test-case-D-ASGS-4-ACT-1.png)

### Test D-ASGS-4-ACT-2. 
* SA3 ← STE	
* STE = 8 (Australian Capital Territory)	

same as above


## Test case D-ASGS-5. Test SA3 regions are within broader ASGS regions

SA4<- STATE

![](https://github.com/CSIRO-enviro-informatics/loci-testdata/blob/master/img/test-case-D-ASGS-5-ACT-1.png)

### Test D-ASGS-5-ACT-1. 

* SA4 ← STE	
* STE = 8 (Australian Capital Territory)	

![](https://github.com/CSIRO-enviro-informatics/loci-testdata/blob/master/img/test-case-D-ASGS-5-ACT-1.png)

# Test case D-GF. Geofabric

## Test case D-GF-1. Test Contracted Catchments are within River Regions and Drainage Divisions

CC <- RR

### Test D-GF-1-1. CC <- RR

See https://github.com/CSIRO-enviro-informatics/loci-testdata/blob/master/test-case-d/Test%20D-GF-1-1.csv

RR = 9400357 (COOPER CREEK-BULLOO RIVER)	

![](https://github.com/CSIRO-enviro-informatics/loci-testdata/blob/master/img/test-case-D-GF-1-1.png)

### Test D-GF-1-2. CC <- DD

See https://github.com/CSIRO-enviro-informatics/loci-testdata/blob/master/test-case-d/Test%20D-GF-1-2.csv

DD = 9400205  (Lake Eyre Basin)	

![](https://github.com/CSIRO-enviro-informatics/loci-testdata/blob/master/img/test-case-D-GF-1-2.png)

## Test case D-GF-2. Test River Regions are within Drainage Divisions

RR <- DD

### Test D-GF-2-1. RR <- DD

See https://github.com/CSIRO-enviro-informatics/loci-testdata/blob/master/test-case-d/Test%20D-GF-2-1.csv

DD =  9400205 (Lake Eyre Basin)	

![](https://github.com/CSIRO-enviro-informatics/loci-testdata/blob/master/img/test-case-D-GF-2-1.png)