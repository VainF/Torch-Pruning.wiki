## FAQ

**Q: Fails to load the pruned model.**   
**A:** When using TP, your model's architecture will be altered, rendering the original structure defined in your .py file incompatible. Consequently, it becomes necessary to store the entire model object using ``torch.save(model, PATH)`` rather than solely utilizing ``torch.save(model.state_dict(), PATH)``. This modification ensures that the model can be successfully reloaded through ``model = torch.load(PATH)``.

**Q: Error raised by ``optimizer.step`` after pruning.**  
**A:** After pruning, it's necessary to establish a fresh optimizer. This is because the parameters within the pruned model have been substituted with new ones. Failing to create a new optimizer can lead to an erroneous binding to the outdated parameters prior to pruning. Additionally, take note that TP cannot prune the momentum values defined within optimizers.

