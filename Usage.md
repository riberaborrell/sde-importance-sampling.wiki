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


## SOC Problem

