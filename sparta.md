**THE SPARTA FUNCTION IS NO LONGER SUPPORTED. INSTEAD EACH ANALYSIS WITHIN SPARTA() HAS IT'S OWN FUNCTION (EG MIXEDMODEL() LISTLENGTH(), TELFER() ETC)**

The sparta function can be **used to run multiple trend analysis methods** at the same time, including mixed models (Roy *et al*., 2012), list-length (Szabo *et al*., 2010), relative change indices (including Telfer *et al*., 2002) and frescalo (Hill, 2012). 

Try the following:

    # Set your 'sinkdir', this is where output will be saved. frescalo output will be returned 
    # to your R environment
    sinkdir <- getwd()    
    # Load the data
    data(ex_dat)
    
    sparta_out <- sparta(data = ex_dat,
                        taxon_name = 'Unicorns',
                        time_periods = data.frame(start=c(1980,1990),end=c(1989,1999)),
                        sinkdir = sinkdir,
                        Run_Fres = F,
                        Run_MM = T,
                        Run_LL = T,
                        Run_Basic = T,
                        min.L = 2,
                        min.yrs = 2)
                        
    # This may take a minute or so to run

The Run... arguments are used to turn on and off the various trend analysis modules. Here I have turned off frescalo since we just ran it using the frescalo function, but I have left on all the other methods.

First the **basic methods** are done. This includes three measures: power law residual (plr), Telfer's change index and proportional difference. These methods can only compare two time periods and so if there are more than two time periods in 'time_periods' these metrics are calculated for all pairwise comparisons. 

    [1] "Starting Unicorns"
    [1] "loading raw data"
    [1] "Basic trends for tp 1 vs tp 2 done

Secondly the **mixed models and list length models** are done and progress is reported (this can be turned off by setting 'print_progress' to 'FALSE'). There are numerous options for these methods (including 'min.L' and 'min.yrs' in the example) so please see the **sparta help file** for more information (type '?sparta' into the R console). Any warnings form this analyses will be returned to the R environment.

    [1] "Recasting data for List-length and mixed models"
    [1] "Modelling Species 11 - Species 1 of 65"
    [1] "Modelling Species 34 - Species 2 of 65"
    [1] "Modelling Species 15 - Species 3 of 65"
    [1] "Modelling Species 18 - Species 4 of 65"
    ...
    ...
    ...
    [1] "Modelling Species 21 - Species 64 of 65"
    [1] "Modelling Species 32 - Species 65 of 65"
    [1] "Completed"
    There were 45 warnings (use warnings() to see them)

The function returns the results to your R environment as well as saving them to 'sinkdir'. The returned object is a list (use str(sparta_out) to see the structure in detail). sparta_out$basic_methods gives the **results of the basic methods**, where the number after the column name gives the time periods being compared (here we only have one pair to compare). 
    
    head(sparta_out$basic_methods)

         CONCEPT     plr_1_2  Telfer_1_2 prop.diff_1_2
    1  Species 1 -0.96250478 -1.08496286   -0.45500000
    2 Species 10 -0.10893608 -0.08566245   -0.26666667
    3 Species 11 -0.06959541 -0.11330482   -0.33333333
    4 Species 12          NA          NA            NA
    5 Species 13 -0.29504221 -0.24060992   -0.26530612
    6 Species 14  0.44982084  0.45860227   -0.07142857

sparta_out$model_methods provides the **results from the list length (LL) and mixed model (MM)** analyses where they have been run. 
  
    head(sparta_out$model_methods)

          CONCEPT     MM_trend   MM_zscore      MM_p MM_cvg
    35  Species 1  0.009919466  1.34653421 0.1781303      4
    5  Species 10  0.000930605  0.03340951 0.9733480      4
    1  Species 11  0.214940115  0.99264752 0.3208818      4
    17 Species 12 -0.028921909 -0.65481803 0.5125849      8
    8  Species 13  0.016841946  1.99392640 0.0461601      4
    62 Species 14  0.063173947  0.50651067 0.6124982      4
       MM_pCombosUsed MM_SiteDatecombos MM_n_Obs      LL_trend
    35     0.05518519               298       93  0.0088824390
    5      0.05518519               298       28  0.0007706428
    1      0.05518519               298        4 -0.0059095867
    17     0.05518519               298        4 -0.0179562172
    8      0.05518519               298       80  0.0156745641
    62     0.05518519               298        7 -0.0068695272
             LL_z         LL_p  MM_trend10  LL_trend10
    35  4.2051059 2.609599e-05  10.4281239   9.2888717
    5   0.2120263 8.320865e-01   0.9349486   0.7736199
    1  -0.8778448 3.800279e-01 757.9718887  -5.7383601
    17 -3.2171999 1.294484e-03 -25.1151879 -16.4364004
    8   7.3213532 2.454828e-13  18.3432913  16.9698052
    62 -1.7119060 8.691399e-02  88.0879473  -6.6388866

This example data could be interpreted in the following way: Species 10 has a slight negative trend estimated across all basic methods (plr = -0.11, Telfer = -0.09, prop.diff = -0.27) and virtually no trend from the modelling methods (List-length = 0.001, mixed-model = 0.001).

__________

### References

>Hill, M.H. (2011) Local frequency as a key to interpreting species occurrence data when recording effort is not known. Methods in Ecology & Evolution, 3 (1), 195-205.

>Roy, H.E., Adriaens, T., Isaac, N.J.B. *et al*. (2012) Invasive alien predator causes rapid declines of native European ladybirds. Diversity & Distributions, 18, 717-725. 

>Szabo, J.K., Vesk, P.A., Baxter, P.W.J., & Possingham, H.P. (2010) Regional avian species declines estimated from volunteer-collected long-term data using List Length Analysis. Ecological Applications, 20, 2157–2169. 

>Telfer, M.G., Preston, C.D., & Rothery, P. (2002) A general method for measuring relative change in range size from biological atlas data. Biological Conservation, 107, 99–109.