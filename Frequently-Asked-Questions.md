## FAQ

**Q1:** Error raised by ``optimizer.step`` after pruning.  
**A1:** After pruning, it's necessary to establish a fresh optimizer. This is because the parameters within the pruned model have been substituted with new ones. Failing to create a new optimizer can lead to an erroneous binding to the outdated parameters prior to pruning. Additionally, take note that TP cannot prune the momentum values defined within optimizers.

**Q2:**  
**A2:**