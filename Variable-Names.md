The code exports three MATLAB variables: Config, Data, Results.

### Data structure fields
|Old variable name |New field name     |    Description   |
| :----:         | :----:     |   :---:          |
|N           |nActivities    |  Number of activities |
|J     | nMitigations     |     |
|R    |  nRisks    |     |
|p_r    | riskProbability     |     |
|K     |nPaths      |     |
|R_ij     |relActivitiesMitigations     |     |
|E_ie     | relActivitiesRisks     |     |
|R_ii     |relActivities      |     |
|P_ki     |nodesInPath   |     |
|A       | linkedActivites |    |
|U_is     |rel_ActivitiesUncertainties     |     |
|d_i_total_all     | durationActivitiesTotal     |    |
|d_i_noCorrelation_all     | durationActivitiesNoCorrelation     |  |
|d_i_correlation_all     |durationActivitiesCorrelation      |     |
|d_s_all     |sharedActivityDurations      |     |
|S     | nSharedActivities     |     |
|m_j_all     |mitigatedDuration      |     |
| d_r_all    |riskEventsDuration      |     |
|c_j_all     |mitigationCost      |     |
|T_orig     |T_orig      |     |
|P_cr_0     | initialCriticalPath      |     |




### Config structure fields
|Old variable name       |New field name     |    Description   |
| :----:                  |  :---:   |   :---:      |
|     |nSimulations    |   Number of Monte Carlo runs |
| -    |penalty      |     |
|  -   |incentive      |     |
|T_pl    |T_pl      |     |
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


