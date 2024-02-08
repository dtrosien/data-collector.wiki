# Idea for scheduler

- [ ] Dependency based scheduling (DAG)
- [ ] Config receives execution plan requests; multiple plans can be requested and will be executed in parallel (this could lead to severe problems) idea: long running collector + frequent staging
- [ ] Start all option - without providing dependencies
- [ ] Start subset option - without providing dependencies
- [ ] (Optional) Start given Tasks in given Dependencies
- [ ] Propagation of Results from one task to another should be possible
- [ ] Execute given nodes with dependencies each x time (additionally?)
- [ ] Restriction: One Task can occur one time per execution plan (I guess this feature comes without effort)
- [ ] Cycle detection with error message (no cycles allowed)
