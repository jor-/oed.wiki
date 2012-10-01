# Demos

Different use cases of the [`Optimal Experimental Design
Toolbox`](matlab:doc('optimal_experimental_design_toolbox')) are illustrated
here with an example.

## Contents

  * Create the model and the solver object
  * Calculate optimal measuring points
  * Calculate quality of measuring points
  * Estimate model parameter from accomplished measurements
  * Calculate gain of additional measurements
  * Calculate optimal measuring points with constraints

## Create the model and the solver object

    
    p = 1;                                     % Parameter of the model
    p0 = (1 + rand() * 10^-1) * p              % Guessed parameter value
    
    n = 5;                                     % Number of possible measuring points
    t_var = (1/n:1/n:1)                        % Possible measuring points
    v_var = 10^-2 * ones(1, n)                 % Variance of measuring result at these measuring points
    
    model = model_explicit('p*t', 'p', 't');   % Create the model object
    sol = solver(model, p0, t_var', v_var');   % Create the solver object
    
    
    
    p0 =
    
        1.0815
    
    
    t_var =
    
        0.2000    0.4000    0.6000    0.8000    1.0000
    
    
    v_var =
    
        0.0100    0.0100    0.0100    0.0100    0.0100
    
    

## Calculate optimal measuring points

    
    max = 3;                                     % Maximal number of measuring points to choose
    w_opt = sol.get_optimized_weightings(max)'   % Calculate the optimal weighting of the possible measuring points
    t_opt = t_var(w_opt)                         % Resulting optimal measuring points
    
    
    
    w_opt =
    
         0     0     1     1     1
    
    
    t_opt =
    
        0.6000    0.8000    1.0000
    
    

## Calculate quality of measuring points

The smaller the value, the better the quality.

    
    quality_opt = sol.get_quality(w_opt)            % Calculate quality resulting from optimal measurements
    w_subopt = [ones(1, max), zeros(1, n - max)]    % Suboptimal weighting
    quality_subopt = sol.get_quality(w_subopt)      % Calculate quality resulting from suboptimal measurements
    
    
    
    quality_opt =
    
        0.0043
    
    
    w_subopt =
    
         1     1     1     0     0
    
    
    quality_subopt =
    
        0.0153
    
    

## Estimate model parameter from accomplished measurements

    
    m = 5;                                                                         % Number of accomplished measuring points
    t_fix = ((1/m:1/m:1) + 1)';                                                    % Accomplished measuring points
    v_fix = 10^-2 * ones(n, 1);                                                    % Variance of measuring result at these measuring points
    eta = model_util.get_fictitious_measurement_results(model, p, t_fix, v_fix);   % Measuring results of the accomplished measurements
    sol.set_accomplished_measurements(t_fix, v_fix, eta);                          % Pass accomplished measurements to the solver object
    p_lw = 0;                                                                      % Lower bound of model parameter
    p_ub = 2;                                                                      % Upper bound of model parameter
    p_opt = sol.get_optimized_parameters(p_lw, p_ub)                               % Estimate model parameter from accomplished measurements
    
    
    
    p_opt =
    
        0.9877
    
    

## Calculate gain of additional measurements

    
    sol.set_initial_parameter_estimation(p_opt);   % Update parameter estimation
    w_opt = sol.get_optimized_weightings(max)';    % Calculate the optimal weighting of the possible measuring points
    quality_old = sol.get_quality(zeros(n, 1))     % Calculate quality without additional measurements
    quality_new = sol.get_quality(w_opt)           % Calculate quality resulting from optimal additional measurements
    
    
    
    quality_old =
    
       7.7656e-04
    
    
    quality_new =
    
       6.7439e-04
    
    

## Calculate optimal measuring points with constraints

We are constraining the choose of measuring points in such a way that distance
between two choosen measuring points has to be at least 0.4.

    
    A = diag(ones(m, 1)) + diag(ones(m - 1, 1), 1)   % Matrix for the constraints of the measuring points
    b = ones(1, m)                                   % Vector for the constraints of the measuring points
    w_opt = sol.get_optimized_weightings(A, b')'     % Calculate the optimal weighting of the measuring points consider the constraints
    t_opt = t_var(w_opt)                             % Resulting optimal measuring points
    
    
    
    A =
    
         1     1     0     0     0
         0     1     1     0     0
         0     0     1     1     0
         0     0     0     1     1
         0     0     0     0     1
    
    
    b =
    
         1     1     1     1     1
    
    
    w_opt =
    
         1     0     1     0     1
    
    
    t_opt =
    
        0.2000    0.6000    1.0000
    
    

  
Published with MATLAB® 7.13

