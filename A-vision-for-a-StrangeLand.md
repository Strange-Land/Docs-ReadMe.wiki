## State of Union

StrangeLand started as a multiplatform simulator in 2018/2019. Initial work and studies published in 2021/2022 showed its feasibility in probing cultural differences in interaction and negotiation of traffic scenarios. This early work was done with **Prof. Avi Parush**(Technion) and **Prof. Wendy Ju** (Cornell Tech).

As the project developed, it moved towards sharing the simulator as an open research platform. Since the summer of 2023, we have actively gotten external collaborators to use the code and build versions. In its current state (April 2024), the project has collaborators at many locations.

* **Georgia Tech** Prof. Bruce Walker and various BSc. Students.
* **NYU** Prof. Linda NG Boyle and Grace Douglas.
* **Technische Hochschuhle Ingolstadt (THI)** Prof. Andreas Riener and Chantall Himmels.
* **Carnigie Melon Univeristy** Prof. Nikolas Martelaro and Howie, and Huy Queyen Ngo.

Further, we have international collaborators planning to deploy existing studies:

* **City University of Hong Kong** Prof. Ray LC with Lydia Yanheng Li.
* **Technion** Prof. Avi Parush

### Key features of StrangeLand:
StrangeLand has been developed and tested, and studies have already been published.

* [x] Easy **design and management of study conditions**, with many features to control the study flow for the experimenter.
  * [x] In-experiment Questionnaires.
* [x] **Multi-participant** testing - no single bottleneck limits adding more users, virtual robots, or observers.
* [x] Simple software standards enable **flexibility in the hardware used**, making redeployment easy.
* [x] **Qualitative research** approach with the inclusion of ReRun.

### Points for improvement

* [ ] **Break the Monolith** For StrangeLand to grow, developmnent needs to be happen in parallel. We need to supportdevelopers to develop and integrate just small simulator components.
* [ ] **Removing Proprietary** Redistribution of StrangeLand's source code is hindered as it depends on a few proprietary packages. If we make their inclusion optional it could lower the floor of adoption.
* [ ] **Standardization** StrangeLands' flexibility comes from abstractly defining interaction between components. This concept should be extended to facilitate more interaction.
  
## Strains of development

The development of the StrangeLand platform is organized into three parallel tracks:

1. **Studies**: This track are the ongoing research projects. Specifically, the Pedestrian and upcoming Driver-AV studies at Cornell Tech. Additionally **NYU**, **THI**, and **CMU** are develop additions to enable dynamic pedestrian simulation, a AV-handover scenarios. These projects and their starting points are in a development freez.

2. **Technical contributions**: Additions to StrangeLand are made in projects at **Georgia Tech**. These enhancements features flying cars and NPC-Pedestrians and integration of Audio Navigation systems.

3. **Core Developments and Documentation**: This track is dedicated to infrastructure improvements and comprehensive documentation to facilitate developer adoption to support platform approach. Key milestones are adoption of **modular-package approach**, **defining interfaces**, and **documentation**.

### Staging the essentials
With the study starting from the development branch and the Georgia Tech projects (Spring 2024) finishing up we are now in a position to push forward, and create a new core project that should form as the new basis.
The core should:

* be the *only* required package in any new StrangeLand simulator.
* define missing *interfaces*
* not use *Propriatary Components*.
* have a basic examples for object additions.

For more details please see the [Technical Improvments](./Technical-Improvments.md) document.


```mermaid
gantt
dateFormat YYYY-MM-DD
title StrangeLand Development Activities
tickInterval 12week
axisFormat %Y-%m

section Studies
Pedestrian Studies                   :done, a1, 2024-02-15, 2024-04-30
Driver-AV                            :active, a2, after a1, 2024-07-31
NYU Pedestrians                      :active, 2024-03-12, 2024-08-30
CMU AV                               :active, 2024-04-01, 2024-08-30

section Additions
Georgia Spring 2024                  :g1,2024-01-15, 2024-05-01  
    Flying cars                      :done, 2024-01-20, 2024-04-30 
    NPC integration                  :done, 2024-01-20, 2024-04-30 
    Sound simulation                 :done, 2024-01-20, 2024-04-30 
Georgia Winter 2024                  :2024-08-05, 2024-12-15  

section Core
Definitions (WorkGroup)              :crit,c2, 2024-05-01,1w
Stageing                             :crit,c1, after g1 and c2, 2024-08-05 
Code Refactoring                     :after c1, 2M
Documentation                        :after c1, 4M
```