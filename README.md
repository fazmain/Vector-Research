## Investigating steering vector interactions
** Work In Progress **

The current notebook generates Empathy Vectors (subtracting mean activation differences) and injects the vectors during inference to steer the model.

### Current Findings
1. The model output collapses at higher steering strengths
2. Layer-wise performance differs
