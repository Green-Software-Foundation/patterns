---
version: 1.0
submitted_by: dubrie, greenhsu123
published_date: 2022-11-10
category: Operations
description: Compute and storage capacity provisioned well above what a workload actually uses wastes energy and embodied carbon. Rightsizing matches allocated capacity to measured utilization, by resizing VMs, choosing better-fitting pre-configured instance types, or consolidating underused storage.
tags: 
 - compute
 - storage
 - monitoring
 - size:small
 - persona:infrastructure-engineer
 - persona:devops-engineer
 - persona:data-engineer
 - persona:solution-architect
personas: Infrastructure Engineer, DevOps Engineer, Data Engineer, Solution Architect
---

# Rightsize compute and storage to match utilization

## Description

Capacity is routinely provisioned for a worst case that rarely happens. A VM or server running at low utilization still draws a large share of its peak power, so energy use is not proportional to the work done. Two lightly loaded servers consume more energy than one running at a higher utilization, and each additional server carries its own embodied carbon. The same is true of storage: two storage volumes or units that are each mostly empty use more hardware, and more energy to keep spinning, than one that is well filled. The unused capacity on an underutilized machine or storage unit could be used for other work instead of provisioning more hardware.

Oversizing is usually a default rather than a decision: capacity is chosen at launch, never revisited, and carried forward as workloads change.

## Solution

Measure actual utilization over a period long enough to include normal peaks (CPU, memory, network and disk for compute; used versus allocated capacity for storage), then match allocated capacity to what the workload needs. Three techniques achieve this:

- **Resize the VM.** Change the resources allocated to an existing VM to fit its measured demand, for example removing memory the workload never touches, or adding a vCPU where it is consistently saturated.
- **Select a better-fitting pre-configured instance type.** Where resources are only available in fixed sizes, move the workload to the instance type (SKU) whose CPU and memory most closely match the measured requirement, rather than the nearest size up.
- **Consolidate and resize storage.** Shrink oversized volumes to the capacity actually used, and move data off underused storage units onto fewer, better-filled ones so that the emptied units can be released.

Repeat the review on a regular cadence and after significant changes in workload, as a one-off exercise decays as demand shifts. Where load is spiky, combine rightsizing with scaling that adds and removes capacity with demand, so that the baseline is sized for typical load rather than peak.

## SCI Impact

`SCI = (E * I) + M per R`
[Software Carbon Intensity Spec](https://grnsft.org/sci)

- `E`: Decreases. Rightsizing raises the utilization of the remaining capacity, and the more a server or storage unit is utilized, the more efficiently it turns energy into useful work. Removing idle resources also removes their baseline power draw.
- `M`: Decreases. Fewer or smaller servers and storage volumes are needed to run the same workload, so less embodied carbon is attributed to it. The effect is largest in shared infrastructure where freed capacity avoids new hardware purchases.

## Cost Impact

- **Compute and storage costs decrease.** Smaller or better-matched instances and volumes are billed at a lower rate. Savings scale with how far the current allocation exceeds measured demand.
- **Committed-spend discounts may limit savings.** Reserved instances or savings plans tied to a specific instance family or size, and reserved storage capacity, can offset or delay savings until the commitment is renewed or exchanged.
- **Migration adds one-off cost.** Moving data between storage units consumes engineering time and may incur data transfer or early-deletion charges.
- **Monitoring and review effort adds a small cost.** Collecting utilization data and running regular reviews takes engineering time, though most cloud providers offer rightsizing recommendations at no additional charge.
- **Under-sizing can increase cost.** Degraded performance, full volumes or incidents caused by too little headroom can cost more than the capacity saved.

## Assumptions

- Utilization metrics are available for the workload's compute and storage and cover at least one full business cycle, including known peaks.
- The workload's resource needs are stable enough that a sized allocation remains valid between reviews, or scaling is in place to absorb variation.
- Compute can be resized, or the workload migrated to a different instance type, without breaching availability requirements.
- Storage volumes can be shrunk, or data moved between them, without breaching durability, performance or retention requirements.
- Any burst of peak load can be absorbed by scaling out, or by headroom that is deliberately kept and documented.

## Considerations

- **Peaks versus averages.** Sizing to average utilization removes the margin needed for bursts. If the workload has occasional peaks and no scaling architecture, retain explicit headroom or add scaling rather than sizing tightly.
- **Resizing can cause disruption.** Some platforms need a restart to change VM size, and many cannot shrink a storage volume in place. Schedule changes in maintenance windows and test on non-production first.
- **Storage growth is hard to reverse.** Data rarely shrinks on its own, so leave room for growth and avoid sizing storage to current use alone. Moving data risks loss or corruption, so verify backups first.
- **Fixed instance shapes limit fit.** Pre-configured types may not match the ratio of CPU to memory you need, so the closest SKU may still leave one resource underused. Compare several families before choosing.
- **Memory and I/O are easy to miss.** CPU alone is a poor guide; sizing on CPU can under-provision memory-bound or I/O-bound workloads, and consolidating storage can concentrate I/O load on fewer units.
- **Not every workload is a candidate.** Latency-critical or licence-bound workloads may have sizing constraints that outweigh the benefit.

## References

- [Hardware Efficiency Principle](https://learn.greensoftware.foundation/practitioner/hardware-efficiency)
- [Energy Efficiency Principle](https://learn.greensoftware.foundation/practitioner/energy-efficiency)
- Related patterns: [Match CPU capacity to average and peak utilization](/operations/capacity-management/match-cpu-capacity-to-average-and-peak-utilization), [Scale infrastructure with user load](/operations/capacity-management/scale-infrastructure-with-user-load), [Delete or auto-expire unused storage](/operations/resource-lifecycle/delete-or-auto-expire-unused-storage)
