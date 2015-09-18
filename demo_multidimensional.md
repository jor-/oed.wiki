# Multidimensional demo

Different use cases of the `[Optimal Experimental Design
Toolbox`](matlab:doc\('optimal_experimental_design_toolbox'\)) are illustrated
here with an example with an multidimensional model parameter vector and
multidimensional measurements.

## Contents

  * Create the model and the solver object
  * Calculate optimal measurements
  * Calculate quality of measurements
  * Estimate model parameters from accomplished measurements
  * Calculate gain of additional measurements
  * Calculate optimal measurements with constraints

## Create the model and the solver object

    
    
    p = [0, 1];                                         % True parameters of the model
    p0 = p + rand(size(p)) - 0.5                        % Guessed parameter values
    
    n_x = 3;                                            % Number of different selectable measurements for the x variable
    n_y = 4;                                            % Number of different selectable measurements for the y variable
    x_var = (0:1/(n_x-1):1);                            % Selectable measurements for the x variable
    y_var = (0:1/(n_y-1):1);                            % Selectable measurements for the y variable
    [x_var_tmp, y_var_tmp] = meshgrid(x_var, y_var);    % Temporarily variables for combination of both selectable measurements
    t_var = [x_var_tmp(:) y_var_tmp(:)]                 % Selectable measurements for both variables
    n = n_x * n_y;                                      % Number of different selectable measurements for both variables
    v_var = 10^-2 * ones(length(t_var), 1)              % Variances of measurement results at these measurements
    
    model = model_explicit('a*x^2 + b*y', {'a', 'b'}, {'x', 'y'});  % Create the model object
    sol = solver(model, p0, t_var, v_var);                          % Create the solver object
    
    
    
    p0 =
    
        0.1324    0.5975
    
    
    t_var =
    
             0         0
             0    0.3333
             0    0.6667
             0    1.0000
        0.5000         0
        0.5000    0.3333
        0.5000    0.6667
        0.5000    1.0000
        1.0000         0
        1.0000    0.3333
        1.0000    0.6667
        1.0000    1.0000
    
    
    v_var =
    
        0.0100
        0.0100
        0.0100
        0.0100
        0.0100
        0.0100
        0.0100
        0.0100
        0.0100
        0.0100
        0.0100
        0.0100
    
    

## Calculate optimal measurements

    
    
    max = 3;                                    % Maximal number of measurements to choose
    t_opt = sol.get_optimal_measurements(max)   % Calculate the optimal measurements of the selectable measurements
    
    
    
    t_opt =
    
             0    1.0000
        1.0000         0
        1.0000    0.3333
    
    

## Calculate quality of measurements

The smaller the value, the better the quality.

    
    
    w_opt = sol.get_optimal_weights(max)            % Calculate the optimal weights of the selectable measurements
    quality_opt = sol.get_quality(w_opt)            % Calculate quality resulting from optimal measurements
    w_subopt = [ones(max, 1); zeros(n-max, 1)]      % Suboptimal weights
    quality_subopt = sol.get_quality(w_subopt)      % Calculate quality resulting from suboptimal measurements
    
    
    
    w_opt =
    
         0
         0
         0
         1
         0
         0
         0
         0
         1
         1
         0
         0
    
    
    quality_opt =
    
        0.1635
    
    
    w_subopt =
    
         1
         1
         1
         0
         0
         0
         0
         0
         0
         0
         0
         0
    
    
    quality_subopt =
    
       Inf
    
    

## Estimate model parameters from accomplished measurements

    
    
    m = 5;                                                                          % Number of accomplished measurements
    t_fix = t_opt;                                                                  % Accomplished measurements
    v_fix = v_var(w_opt);                                                           % Variances of measurement results at these measurements
    eta = model_util.get_fictitious_measurement_results(model, p, t_fix, v_fix);    % Measurement results of the accomplished measurements
    sol.set_accomplished_measurements(t_fix, v_fix, eta);                           % Pass accomplished measurements to the solver object
    p_lb = [-1, 0];                                                                 % Lower bounds of model parameters
    p_ub = [1, 2];                                                                  % Upper bounds of model parameters
    p_opt = sol.get_optimal_parameters(p_lb, p_ub)                                  % Optimize model parameter from accomplished measurements
    
    
    
    p_opt =
    
        0.0194
        1.0010
    
    

## Calculate gain of additional measurements

    
    
    sol.set_initial_parameter_estimation(p_opt);   % Update parameter estimation
    w_opt = sol.get_optimal_weights(max);          % Calculate the optimal weights of the selectable measurements
    quality_old = sol.get_quality(zeros(n, 1))     % Calculate quality without additional measurements
    quality_new = sol.get_quality(w_opt)           % Calculate quality resulting from optimal additional measurements
    
    
    
    quality_old =
    
        6.9695
    
    
    quality_new =
    
        3.3681
    
    

## Calculate optimal measurements with constraints

We are constraining the choice of measurements in such a way that different
measurements should have different values in the x variable.

    
    
    A_tmp = diag(ones(4, 1)) + diag(ones(3, 1), 1) + diag(ones(2, 1), 2) + diag(ones(1, 1), 3)      % Temporarily matrix for the constraints of the measurements
    A = blkdiag(A_tmp, A_tmp, A_tmp)            % Matrix for the constraints of the measurements
    b = ones(n, 1)                              % Vector for the constraints of the measurements
    t_opt = sol.get_optimal_measurements(A, b)  % Calculate the optimal measurements of the selectable measurements considering the constraints
    
    
    
    A_tmp =
    
         1     1     1     1
         0     1     1     1
         0     0     1     1
         0     0     0     1
    
    
    A =
    
         1     1     1     1     0     0     0     0     0     0     0     0
         0     1     1     1     0     0     0     0     0     0     0     0
         0     0     1     1     0     0     0     0     0     0     0     0
         0     0     0     1     0     0     0     0     0     0     0     0
         0     0     0     0     1     1     1     1     0     0     0     0
         0     0     0     0     0     1     1     1     0     0     0     0
         0     0     0     0     0     0     1     1     0     0     0     0
         0     0     0     0     0     0     0     1     0     0     0     0
         0     0     0     0     0     0     0     0     1     1     1     1
         0     0     0     0     0     0     0     0     0     1     1     1
         0     0     0     0     0     0     0     0     0     0     1     1
         0     0     0     0     0     0     0     0     0     0     0     1
    
    
    b =
    
         1
         1
         1
         1
         1
         1
         1
         1
         1
         1
         1
         1
    
    
    t_opt =
    
             0    1.0000
        0.5000         0
        1.0000         0
    
    

  
[Published with MATLAB® R2014a](http://www.mathworks.com/products/matlab/)  

