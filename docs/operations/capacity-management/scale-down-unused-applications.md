---
version: 1.0
submitted_by: yelghali, markus-ntt-seidl
published_date: 2023-12-14
category: Operations
description: Applications and the hardware beneath them keep drawing power when nobody is using them, for example out of office hours. Scaling idle applications down to zero on a schedule, and turning off the infrastructure they run on where possible, removes that idle energy use.
tags: 
 - cloud
 - kubernetes
 - scheduling
 - size:small
 - persona:devops-engineer
 - persona:infrastructure-engineer
personas: DevOps Engineer, Infrastructure Engineer
---

# Scale down applications when not in use

## Description

Applications consume resources even when nobody is using them. Background timers, garbage collection and health checks keep CPU busy, and the hardware underneath draws idle power whether or not any work is being done. Development, test and internal applications are the most common case, because they sit idle every night and weekend yet usually run around the clock.

Shutting down an application only saves energy at the hardware level if the capacity it was using is also released or switched off. Scaling an application to zero on shared infrastructure frees capacity but does not by itself reduce power draw.

## Solution

Identify applications that are not needed at certain times and scale them to zero for those periods, then bring them back before they are needed. Work at two levels, depending on what you control:

- **Scale down at the application level.** On shared or production platforms where the underlying machines must stay up, reduce the application's running instances (for example, container replicas or service instances) to zero outside active hours. Select applications by label, tag or annotation rather than by name, so that new workloads are included automatically.
- **Switch off infrastructure at the platform level.** Where a whole environment, such as a development or test cluster, is idle, shut down the underlying machines or nodes as well. This is what turns freed capacity into saved energy and avoided hardware.

Drive both from a schedule that matches known usage, such as business hours in the relevant time zones. Where usage is irregular, trigger scaling on demand or inactivity instead of the clock. Where an application can run on demand without keeping any instances warm, a serverless model achieves the same result without scheduling.

## SCI Impact

`SCI = (E * I) + M per R`
[Software Carbon Intensity Spec](https://grnsft.org/sci)

- `E`: Decreases. Energy consumption falls during the hours when applications are scaled down and, more so, when the hardware beneath them is switched off.
- `M`: Decreases only if the freed capacity is released, so that fewer machines are provisioned overall. Scaling applications to zero on machines that stay allocated does not reduce embodied carbon.

## Cost Impact

- **Compute costs decrease.** Instances, nodes or VMs that are off or released outside active hours are not billed. For environments used only during business hours, this removes most hours in the week.
- **Costs do not fall if capacity is still reserved.** Scaling down applications on nodes or VMs that stay allocated, or are covered by fixed commitments, saves little money.
- **Setup and maintenance effort adds cost.** Defining schedules, labelling workloads and keeping them current takes ongoing effort.
- **Start-up delays can cost productivity.** If people wait for environments to start, the lost time can outweigh the saving for small environments.

## Assumptions

- Application usage follows a predictable pattern that is known in advance, such as business hours, or an inactivity trigger is available.
- The application starts reliably from a stopped state, with state and configuration held outside the running instances.
- The team can tolerate the start-up time when an application is scaled back up.
- A current inventory of applications and owners exists, so that it is clear what can safely be scaled down.

## Considerations

- **Wrong schedules disrupt users.** Shutting down an application that is still in use, for example during a different time zone's working day, causes outages. Involve application owners and provide a simple way to override a schedule.
- **Dependencies must be handled.** Databases, queues and downstream services may need to be started or stopped in the right order.
- **Stateful applications are harder.** Applications that keep state locally may lose data or take a long time to recover when stopped. Scale these down only after confirming how they restart.
- **Savings depend on the layer.** Scaling down applications alone often leaves the machines running. Pair it with node or VM shutdown, or with scaling that removes unused machines, to realise the energy and hardware benefit.
- **Production systems need care.** For production workloads, prefer scaling to demand over fixed schedules unless usage is clearly predictable.

## References

- [Azure Well-Architected Framework Sustainability Pillar](https://learn.microsoft.com/en-us/azure/architecture/framework/sustainability/sustainability-application-design)
- Related patterns: [Scale infrastructure with user load](/operations/capacity-management/scale-infrastructure-with-user-load), [Rightsize compute and storage to match utilization](/operations/capacity-management/rightsize-compute-and-storage-to-match-utilization)
