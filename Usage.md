## Module structure

## Monte Carlo Sampling
sample not controlled trajectories
```
python src/sde_importance_sampling/sample_not_controlled.py \
  --n 3 \
  --alpha-i 1. \
  --beta 1. \
  --dt 0.01 \
  --N 1000 
```

## HJB-solution
compute hjb solution
```
python src/sde_importance_sampling/compute_hjb_solution.py \
  --n 2 \
  --alpha-i 5. \
  --beta 1. \
  --h-hjb 0.005
```

## Metadynamics algorithm
sample metadynamics trajectories
```
python src/sde_importance_sampling/sample_metadynamics.py \
  --n 4 \
  --alpha-i 5. \
  --beta 1. \
  --meta-type cum \
  --weights-type const \
  --omega-0 1. \
  --dt-meta 0.01 \
  --N-meta 1 \
  --sigma-i-meta 0.5 \
  --k-meta 100 \
  --seed 1
```



## Importance Sampling 
### "Optimal" controlled Sampling
sample optimal controlled trajectories (control from the hjb-solution)
```
python src/sde_importance_sampling/sample_optimal_controlled.py \
  --n 2 \
  --alpha-i 5. \
  --beta 1. \
  --h-hjb 0.005 \
  --dt 0.01 \
  --N 1000
```

### controlled Sampling with the bias potential from metadynamics with uniform distributed gaussian ansatz
sample controlled trajectories (control from the metadynamics algorithm)
```
python src/sde_importance_sampling/sample_meta_controlled.py \
  --n 2 \
  --alpha-i 5. \
  --beta 1. \
  --meta-type cum \
  --weights-type const \
  --omega-0 1. \
  --dt-meta 0.01 \
  --N-meta 1 \
  --sigma-i-meta 0.5 \
  --k-meta 100 \
  --seed 1 \
  --distributed uniform \
  --theta meta \
  --dt 0.01 \
  --N 1000
```

### controlled Sampling with the bias potential from metadynamics
sample controlled trajectories (control from the metadynamics algorithm)
```
# sample and save npz file
python src/sde_importance_sampling/sample_meta_controlled.py \
  --n 2 \
  --distributed meta \
  --theta meta \
  --dt 0.01 \
  --N 1000
```

## Reduced SOC Problem
### SGD with constant learning rate, ipa gradient estimator and control represented by Gaussian gradients
- gaussian ansatz unifromly distributed along the domain
```
# with null initial bias potential
python src/sde_importance_sampling/sample_sgd_ipa_gaussian_ansatz.py --n 1 --sigma-i 0.5 --m-i 30 --distributed uniform --theta-init null --N-gd 1000 --lr 0.1 --iterations-lim 50

# with initial bias potential fitted from the metadynamics algorithm
python src/sde_importance_sampling/sample_sgd_ipa_gaussian_ansatz.py --n 1 --sigma-i 0.5 --m-i 30 --distributed uniform --theta-init meta --N-gd 1000 --lr 0.1 --iterations-lim 50
```

- gaussian ansatz distributed along a metadynamics trajectory
```
# with null initial bias potential
python src/sde_importance_sampling/sample_sgd_ipa_gaussian_ansatz.py --n 1 --distributed meta --theta-init null --N-gd 1000 --lr 0.1 --iterations-lim 50

# with initial bias potential fitted from the metadynamics algorithm
python src/sde_importance_sampling/sample_sgd_ipa_gaussian_ansatz.py --n 1 --distributed meta --theta-init meta --N-gd 1000 --lr 0.1 --iterations-lim 50
```

### Adam, ipa loss and control parametrized by a feed-forward NN
feed-forward nn initialized with random coefficients
```
python src/sde_importance_sampling/sample_sgd_feed_forward_nn.py --n 2 --hidden-layer-dim 50 --theta random --dt 0.01 --N 1000 --lr 0.01 --iterations-lim 500 
```

```
two layer nn initialized with coefficients fitted from the metadynamics bias potential
python src/sde_importance_sampling/sample_sgd_feed_forward_nn.py --n 2 --hidden-layer-dim 50 --theta random --dt 0.01 --N-gd 1000 --lr 0.01 --iterations-lim 500 
```
