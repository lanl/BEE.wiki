### [Wednesday, April 8, 2020](#20200408)
**Attendees** - 

**Agenda**
  1. discuss CWL and container support
  1. TaskManager design for modular support of container runtimes and resource managers
  1. discuss proposed FY21 ECP P6 Activites
      * BEE- FY21 P6-1 Develop the ability to archive, clone, and re-run workflows (start 10/01/20, due 3/31/21)
      * BEE- FY21 P6-2 Run BEE jobs on private cloud infrastructure (due 9/31/21)

***

### [Monday, April 6, 2020](#20200406)
**Attendees** - Rusty Davis (rstyd), Pat Grubel (pagrubel), Qiang Guan (guanxyz), Tim Randles (trandles-lanl), Jake Tronge (jtronge)

**PR Review**
  1. [#138](https://github.com/lanl/BEE_Private/pull/138) **APPROVED** (trandles-lanl) - Use bee.conf to configure listen ports for BEEWorkflowManager and BEETaskManager
      * Pat approves of merging this PR, but into ```master``` instead of ```develop```. The rationale is the functionality is simple and enables everyone to do development work at the same time on the same system.

**Issue Review**
  1. [#137](https://github.com/lanl/BEE_Private/issues/137) (pagrubel) - Slurm worker to properly check DockerRequirment
      * [slurm_worker.py](https://github.com/lanl/BEE_Private/blob/master/beeflow/common/worker/slurm_worker.py) should use the [```DockerRequirement: dockerImageId```](https://www.commonwl.org/v1.1/CommandLineTool.html#DockerRequirement) specified in the CWL file

**Discussion**
  1. extending CWL for other container runtimes (rstyd)
      * discuss on Wednesday
      * guanxyz had some ideas
  1. next [[ECP milestones|FY20-ECP-Milestones]] up on wiki 

**Around the room**
  * Jake
      * got a test environment set up at KSU
      * initial problems with PySlurm due to having a too-new Slurm installed
  * Rusty
      * working on ```unittest``` and CI tests for client/WorkflowManager
      * not a lot of time for BEE this week (very understandable, everyone prioritized BEE the past 2 week (trandles-lanl))
  * Pat
      * ```unittest``` for TaskManager
      * issue #137 above
  * Tim
      * issue [#139](https://github.com/lanl/BEE_Private/issues/139) planning to discuss on Wednesday
      * ECP milestone housekeeping