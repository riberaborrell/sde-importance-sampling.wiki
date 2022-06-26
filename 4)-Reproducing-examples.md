# 1d double well


# 2d double well


# 4d double well

### mc sampling
We want to sample K=10^8 trajectories simultaneously. Due to memory issues is not possible to sample (vectorized) all trajectories at once. Hence we split the K trajectories in 1000 batches of K_batch=10^5 trajectores with different seeds. After this we run a script which computes the mc estimator with the all K trajectories.
```
$ python src/sde_importance_sampling/sample_not_controlled.py \
  --d 4 \                                                                                          
  --alpha-i 5. \                                                                           
  --beta 1. \                                                                                   
  --seed $seed \                                                                                   
  --dt 0.005 \                                                                                       
  --K 100000 \                                                                                         
  --xzero -1

$ python src/sampling/load_not_controlled_multiple-batches.py \
  --d 4 \
  --alpha-i 5. \
  --beta 1 \
  --K 100000000 \
  --K-batch 100000 \
  --dt 0.005 \
  --xzero -1 \
  --do-report                      
```


# 20d asymetric double well