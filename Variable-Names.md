The code exports three MATLAB variables: Config, Data, Results.

### Data structure fields
|Old variable name |New field name     |    Description   |
| :----:         | :----:     |   :---:          |
|d_i_total_all     | durationActivitiesTotal     | Total durations of activities   |
|N           |nActivities    |  Number of activities |
|d_s_all     |sharedUncertainties     |   Durations of shared uncertanties  |
|S     | nSharedUncertainties     |   Number of shared uncertainties  |
|U_is     |relActivitiesUncertainties     |   Relation matrix between activities and shared uncertainties  |
|d_i_correlation_all     |durationActivitiesCorrelation      |   The correlated part of activities' durations  |
|d_i_noCorrelation_all     | durationActivitiesNoCorrelation     | Durations of activities excluding the correlated part |
|d_r_all    |riskEventsDuration      |   Duration impact of risk r|
|p_r    | riskProbability     |   Probability of risk item r  |
|R    |  nRisks    |    Number of risk items|
|m_j_all     |mitigatedDuration      |   Mitigation capacity of mitigation measure j  |
|J     | nMitigations     |    Number of mitigation measures |
|c_j_all     |mitigationCost      |    The cost of mitigation measure j |
|R_ij     |relActivitiesMitigations     |    Relation matrix between activities and mitigation measures |
|E_ie     | relActivitiesRisks     |   Relation matrix between activities and risk items|
|R_ii     |relActivities      |   Relation matrix between activities  |
|K     |nPaths      |   Total number of paths  |
|P_ki     |nodesInPath   |   All paths of the project  |
|A       | linkedActivities |    |
|T_orig     |T_orig      |   The original duration of the project considering the Most-Likely durations of activities  |
|P_cr_0     | initialCriticalPath      |   The original critical path considering  the Most-Likely durations of activities |




### Config structure fields
|Old variable name       |New field name     |    Description   |
| :----:                  |  :---:   |   :---:      |
|     |nSimulations    |   Number of Monte Carlo runs |
| -    |penalty      |  The daily penalty in case of project delay   |
|  -   |incentive      |   The daily reward in case of early completion of the project  |
|T_pl    |T_target     |   The target duration of the project|
|   |filename     |     |
|    |savefolder    |     |



### Results matrix
Each row contains the data for a single Monte Carlo run

Columns:
1. Variable number of columns showing whether mitigation measure is used. The number of columns is equal to the number of mitigation measures.
1. Project completion time for optimal mitigation strategy
1. Cost associated for optimal mitigation strategy
1. Project completion time for all-measure mitigation strategy
1. Cost associated for all-measure mitigation strategy
1. Project completion time for no-measure mitigation strategy
1. Cost associated for no-measure mitigation strategy
1. Delay
1. Early completion


