This page contains information about the structure of the code base in the mitc directory.

```bash
mitc
|   MitC.prj
|   MitC_app.mlapp
|   mit_plan_modular.m
|   run_tests.m
|    
|---bin
|       allpaths.m
|       cost_cdfdist.m
|       cost_pdfdist.m
|       draw_random_numbers.m
|       find_dependencies.m
|       fitting.m
|       randraw.m
|       rand_pert.m
|       
|---modules
|       export_results.m
|       find_worst_cases.m
|       generate_paths.m
|       import_project.m
|       mitc_simulation.m
|       opt_mit_lin.m
|       parse_data.m
|       select_critical_paths.m
|       verify_input.m
|       
|---plotting
        export_fig.m
        plot_cdf.m
        plot_cdf_cost.m
        plot_freq_activity.m
        plot_freq_mitigation.m
        plot_freq_paths.m
        plot_network.m
        plot_pdf_cost.m
```