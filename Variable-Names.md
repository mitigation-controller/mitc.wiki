The code exports three MATLAB variables: Config, Data, Results.

### Data structure fields
|Old variable name |New field name     |    Description   |
| :----:         | :----:     |   :---:          |
|N           |nActivities    |  Number of activities |
|J     | nMitigations     |    Number of mitigation measures |
|R    |  nRisks    |    Number of risk items|
|p_r    | riskProbability     |   Probability of risk item r  |
|K     |nPaths      |   Total number of paths  |
|R_ij     |relActivitiesMitigations     |    Relation matrix between activities and mitigation measures |
|E_ie     | relActivitiesRisks     |   Relation matrix between activities and risk items|
|R_ii     |relActivities      |   Relation matrix between activities  |
|P_ki     |nodesInPath   |   All paths of the project  |
|A       | linkedActivites |    |
|U_is     |rel_ActivitiesUncertainties     |   Relation matrix between activities and shared uncertainties  |
|d_i_total_all     | durationActivitiesTotal     | Total durations of activities   |
|d_i_noCorrelation_all     | durationActivitiesNoCorrelation     | Durations of activities excluding the correlated part |
|d_i_correlation_all     |durationActivitiesCorrelation      |   The correlated part of activities' durations  |
|d_s_all     |sharedUncertainties     |   Durations of shared uncertanties  |
|S     | nSharedUncertainties     |   Number of shared uncertaintiesitigation measures  |
|m_j_all     |mitigatedDuration      |   Mitigation capacity of mitigation measure j  |
| d_r_all    |riskEventsDuration      |   Impact of risk r on the affected activities  |
|c_j_all     |mitigationCost      |    The cost of mitigation measure j |
|T_orig     |T_orig      |   The original duration of the project considering the Most-Likely durations of activities  |
|P_cr_0     | initialCriticalPath      |   The original critical path considering  the Most-Likely durations of activities |




### Config structure fields
|Old variable name       |New field name     |    Description   |
| :----:                  |  :---:   |   :---:      |
|     |nSimulations    |   Number of Monte Carlo runs |
| -    |penalty      |  The daily penalty in case of project delay   |
|  -   |incentive      |   The daily reward in case of early completion of the project  |
|T_pl    |T_tar     |   The target duration of the project|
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
1. Finish early


