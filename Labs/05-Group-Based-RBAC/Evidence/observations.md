# AZ_LAB_005 - Evidence notes

Selected fields transcribed from the original portal views or terminal output. Labels and spacing have been normalized. Source A and Source B represent different external addresses where applicable.

```text
Resource group    rg-cloud-soc-lab
Administrator     Owner                          Subscription (Inherited)
SG-Soc-Analysts   Reader                         This resource
SG-Cloud-Engineers Virtual Machine Contributor    This resource

Aman     Microsoft.Compute/virtualMachines/restart/action       denied
Aman     Microsoft.Compute/virtualMachines/deallocate/action    denied
Rahul    Deallocate Virtual Machine                            succeeded
VM       Stopped (deallocated)
Rahul    SSH security rule detail panel                        401
```

The [event table](../Logs/observed-events.csv) preserves the displayed time basis where known. Rows without precise times do not establish event order. Checksums cover the packaged files only.
