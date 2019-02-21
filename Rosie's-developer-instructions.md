
1. Fork NGEET/FATES into https://github.com/rosiealice/fates/

2. Checkout CTSM 
```
git clone -b clm5.0.000 https://github.com/ESCOMP/ctsm.git clm5.0
cd clm5.0**. 
./manage_externals/checkout_externals
```

3. Go into sandbox:  <br>
**clm clm5.0/cime/scripts**

4. Make a test case with vanilla clm5 to check sandbox<br>
**./create_newcase --case clm5_test_case --res f45_f45_mg37 --compset I2000Clm50BgcCrop --run-unsupported<br>
cd clm5_test_case<br>
./case.setup<br>
./case.build<br>
xmlchange STOP_N=10<br>
./xmlchange STOP_OPTION=nyears<br>
./xmlchange CLM_FORCE_COLDSTART=on<br>
./case.setup**

5. Make a FATES test case with to check sandbox FATES version<br>
**./create_newcase --case clm5-fates_test_case --res f45_f45_mg37 --compset I2000Clm50Fates<br>
cd clm5-fates_test_case<br>
./case.setup<br>
./case.build<br>
./xmlchange STOP_N=10<br>
./xmlchange STOP_OPTION=nyears<br>
./xmlchange CLM_FORCE_COLDSTART=on<br>
./case.submit<br>**

6. Go to FATES code:<br>
**cd ../../../src/fates/**

7. Check, with **git remote -v** that we are in the fates-release repo. <br>
_origin    https://github.com/NCAR/fates-release (fetch)_

8. Add external repos: <br>
**git remote add ngeet_repo git@github.com:NGEET/fates.git<br>
git remote add ngeet_repo git@github.com:NGEET/fates.git**

9. Add my repo<br>
**git remote add rosie_fates_repo git@github.com:rosiealice/fates.git**

#### 0-8. (optional) Staying up-to-date with NGEET/ master

Synchronize your "master" branch with the NGEET/ repository

```
> cd fates
> git remote add ngeet_repo https://github.com/NGEET/fates.git
> git remote -v
> git fetch ngeet_repo
> git checkout master
> git pull ngeet_repo master
```

_Make sure that the land-model and FATES have the same API version. In E3SM the API versions should always match.  In CTSM, we have a special branch that maintains API compatability with FATES master._

Change the branch from CTSM master, to CTSM "fates_next_api".

```
> cd ..
> git fetch origin
> git checkout -b fates_next_api origin/fates_next_api

```

10. Do instructions from [FATES development workflow page](https://github.com/NGEET/fates/wiki/FATES-Development-Workflow)<br>
```
**git checkout master<br>
git fetch origin<br>
git pull origin master<br>**
```

11. Switch to new feature branch, e.g. <br>
**git checkout -b deeproots**

12. Make another FATES test case with to double check branch FATES version<br>
**./create_newcase --case clm5-fates_test_case_2 --res f45_f45_mg37 --compset I2000Clm50Fates<br>
cd clm5-fates_test_case_2<br>
./case.setup<br>
./case.build<br>
./xmlchange STOP_N=10<br>
./xmlchange STOP_OPTION=nyears<br>
./xmlchange CLM_FORCE_COLDSTART=on<br>
./case.submit<br>**

13. Modify code...

14. Make new case to test modifications:<br>
**./create_newcase --case clm5-fates_btranmod --res f45_f45_mg37 --compset I2000Clm50Fates<br>
cd clm5-fates_btranmod
./case.setup
./case.build<br>
./xmlchange STOP_N=10<br>
./xmlchange STOP_OPTION=nyears<br>
./xmlchange CLM_FORCE_COLDSTART=on<br>
./case.submit<br>**

15. Commit modifications to branch:<br>
**git commit -m "btran modifications for deep water access"**

16. Check for new updates on NGEET/FATES <br>
**git pull ngeet_repo master**

17. Go back to feature branch<br>
**git checkout deeproots**

18. Merge changes back in from ngeet_repo <br>
**git merge master**

19. Push committed changes back onto fork <br>
**git push rosie_fates_repo deeproots**

20. Go look at https://github.com/rosiealice/fates/branches to check that all is well. 


