### [Wednesday, May 06, 2020](#20200506)
**Attendees** - Rusty Davis (rstyd), Qiang Guan (guanxyz), Al McPherson (mcpherson), Pat Grubel (pagrubel), Tim Randles (trandles-lanl), Jake Tronge (jtronge)

**PR Review**
  1. NONE

**Issue Review**
  1. [155](https://github.com/lanl/BEE_Private/issues/155)(rstyd) - Come up with an id scheme for the WFM

**Discussion (ToDo?)**

**Around the room**
  * Rusty
  * Qiang
  * Al
  * Pat
  * Jake

***

### [Monday, May 04, 2020](#20200504)
**Attendees** - Rusty Davis (rstyd), Qiang Guan (guanxyz), Al McPherson (mcpherson), Pat Grubel (pagrubel), Tim Randles (trandles-lanl), Jake Tronge (jtronge)

**PR Review**
  1. [152](https://github.com/lanl/BEE_Private/pull/152)(pagrubel) - Image extension fix 146
      * APPROVED
  1. [154](https://github.com/lanl/BEE_Private/pull/154)(pagrubel) - Parser passes all step hints to the Workflow-153.

**Issue Review**
  1. [156](https://github.com/lanl/BEE_Private/issues/156)(guanxyz) - 
Interface Design and Spec (TM to Resource Manager)
  1. [155](https://github.com/lanl/BEE_Private/issues/155)(rstyd) - Come up with an id scheme for the WFM

**Discussion (ToDo?)**

**Around the room**
  * Rusty
      * pytest
      * had trouble accessing cypher-shell in neo4j
      * doco on failure possibilies WfM-TM
      * WSGI stuff
  * Qiang
      * interface and PySlurm
  * Al
      * parsing difficulties
      * scatter/gather is going to be difficult
          * file globbing in CWL is complicated
          * can't know apriori
      * work with Steven to combine parsing and database redesign
      * maybe more complex communication between WfM/TM
  * Pat
      * looking at CWL requirements
      * abstracting out container runtimes and workload managers
  * Jake
      * added logdir logging ability to BEEStart
      * work with Rusty to talk about how logging works with WSGI