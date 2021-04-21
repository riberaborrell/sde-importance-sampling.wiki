## Module structure


## HJB-solution
compute hjb solution and save npz file
```
$ python mds/compute_nd_hjb_solution.py --n 2 --alpha-i 1 --beta 2 --h-hjb 0.005
```

load already computed hjb solution, do report and do plots
```
$ python mds/compute_nd_hjb_solution.py --n 2 --alpha-i 1 --beta 2 --h-hjb 0.005 --load --do-report --do-plots
```

arrays in the npz file
```
hjb_sol['domain_h']    # discretized domain
hjb_sol['Nx']          # tuple with the number of nodes per array
hjb_sol['Nh']          # total number of nodes
hjb_sol['Psi']         # psi at the discretized domain
hjb_sol['F']           # Free energy at the discretized domain
hjb_sol['u_opt']       # control at the discretized domain
hjb_sol['t_initial']   # initial computational time
hjb_sol['t_final']     # final computational time
```


## Metadynamics algorithm
sample metadynamics trajectories and save npz file
```
$ python mds/sample_nd_metadynamics.py --n 3 --alpha-i 1 --beta 1 --seed 1 --dt 0.001 --N 1 --sigma-i 0.5 --k 100
```

load already sampled metadynamics trajectories, do report and do plots
```
$ python mds/sample_nd_metadynamics.py --n 3 --alpha-i 1 --beta 1 --seed 1 --dt 0.001 --N 1 --sigma-i 0.5 --k 100 --load --do-report --do-plots
```

arrays in the npz file
```
bias_pot['succ']        # boolean array with flags saying if the trajectories arrived                                                      
bias_pot['ms']          # number of gaussian ansatz used for each trajectory
bias_pot['thetas']      # weights of the gaussian ansatz                                                
bias_pot['means']       # centers of the gaussian ansatz                                                  
bias_pot['cov']         # covariance matrix of all the gaussian ansatz.                                               
bias_pot['time_steps']  # number of time steps used for each trajectory                                             
bias_pot['t_initial']   # initial computational time                                          
bias_pot['t_final']     # final computational time
```

## MC Sampling
sample not controlled trajectories and save npz file
```
$ python mds/sample_nd_not_controlled.py --n 3 --alpha-i 1 --beta 4 --dt 0.01 --N 100000
```

load already sampled not controlled trajectories, do report and do plots
```
$ python mds/sample_nd_not_controlled.py --n 3 --alpha-i 1 --beta 4 --dt 0.01 --N 100000 --load --do-report
```

arrays in the npz file
```
mcs['seed']        # seed used                                                         
mcs['xzero']       # initial position of the trajectories                                            
mcs['dt']          # Euler Marujama time discretization                    
mcs['k_lim']       # limit number of time steps for the trajectories                   
mcs['N_arrived']   # boolean array with flags saying if the trajectories hit the target set  
mcs['first_fht']   # first hitting time of the first trajectory                                                   
mcs['last_fht']    # first hitting time of the last trajectory        
mcs['mean_fht']    # sample mean of the first hitting time of each trajectory         
mcs['var_fht']     # sample variance of the first hitting time of each trajectory                                                 
mcs['re_fht']      # sample relative error of the first hitting time of each trajectory                                                    
mcs['mean_I']      # sample mean of the quantity of interest I                                                    
mcs['var_I']       # sample variance of the quantity of interest I                                                        
mcs['re_I']        # sample relative error of the quantity of interest I                                               
mcs['traj']        # array with the positions of the first trajectory                                                     
mcs['t_initial']   # initial computational time                                             
mcs['t_final']     # final computational time
```


## Controlled Sampling 
### "Optimal" controlled Sampling
sample optimal controlled trajectories (control from the hjb-solution) and save npz file
```
$ python mds/sample_nd_optimal_controlled.py --n 2 --alpha-i 1 --beta 1 --dt 0.001 --N 1000
```

load already sampled optimal controlled trajectories, do report and do plots
```
$ python mds/sample_nd_optimal_controlled.py --n 2 --alpha-i 1 --beta 1 --dt 0.001 --N 1000 --load --do-report
```

### controlled Sampling with the bias potential from metadynamics with uniform distributed gaussian ansatz
sample controlled trajectories (control from the metadynamics algorithm) and save npz file
```
$ python mds/sample_nd_controlled_gaussian_ansatz.py --n 2 --alpha-i 1 --beta 1 --distributed uniform --theta meta --dt 0.001 --N 1000
```

load already controlled trajectories (control from the metadynamics algorithm), do report and do plots
```
$ python mds/sample_nd_controlled_gaussian_ansatz.py --n 2 --alpha-i 1 --beta 1 --distributed uniform --theta meta --dt 0.001 --N 1000 --load --do-report
```

### controlled Sampling with the bias potential from metadynamics
sample controlled trajectories (control from the metadynamics algorithm) and save npz file
```
$ python mds/sample_nd_controlled_gaussian_ansatz.py --n 2 --alpha-i 1 --beta 1 --distributed meta --theta meta  --dt 0.001 --N 1000
```

load already controlled trajectories, do report and do plots
```
$ python mds/sample_nd_controlled_gaussian_ansatz.py --n 2 --alpha-i 1 --beta 1 --distributed meta --theta meta --dt 0.001 --N 1000 --load --do-report
```

arrays in the npz file

## SOC Problem

