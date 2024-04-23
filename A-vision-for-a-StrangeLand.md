## State of Union

StrangeLand is a simulator that supports the study of interactions between multiple participants and simulated entities. Initial studies, published in 2022, showed its capabilities as a multi-participant driving simulator, probing cultural differences and negotiation behaviors in traffic scenarios. This early work was done with **Prof. Avi Parush** (Technion) and **Prof. Wendy Ju** (Cornell Tech) [IEEE Submission](https://ieeexplore.ieee.org/document/9720119).

As the project developed, it became an open-source research platform. Since the summer of 2023, external collaborators have actively engaged with and extended the simulator's capabilities. In its current state (April 2024), the project has collaborators at many locations.

* **Georgia Tech** Prof. Bruce Walker, and various BSc. Students.
* **NYU** Prof. Linda NG Boyle and Grace Douglas.
* **Technische Hochschuhle Ingolstadt (THI)** Prof. Andreas Riener, and Chantall Himmels.
* **Carnigie Melon Univeristy** Prof. Nikolas Martelaro, Howie, and Huy Queyen Ngo.

Further, international collaborators are planning to deploy existing studies:

* **City University of Hong Kong** Prof. Ray LC and Lydia Yanheng Li.
* **Technion** Prof. Avi Parush

With the adoption of StrangeLand as a research platform, technical preparations must be made to grow the ecosystem. This document discusses how the current deployments can be combined with the infrastructural changes.

## Tracks of development

As it stands, the development of the StrangeLand platform is organized into three parallel tracks:

1. **Studies**: The main focus here is to use the current code base to deploy studies quickly. Specifically, these are the Pedestrian and Driver-AV studies at **Cornell Tech**. The Multi-Pedestrian study at **NYU** & **THI**, and the AV-Handover study at **CMU**.

2. ** Technical contributions **: Feature additions to StrangeLand are made in projects at ** Georgia Tech **. These enhancements include, among others, flying cars, NPC pedestrians, and the integration of [Swan](http://sonify.psych.gatech.edu/research/swan/index.html) and Audio Navigation Systems.

3. **Core System**: This track is dedicated to infrastructural improvements and comprehensive documentation to support new developers and guarantee long-term stability. Key milestones for this track are migrating to modular packages, defining interfaces, and providing documentation and examples.

### Need for action

While the first studies in collaborating labs are underway, StrangeLand must be prepared for sustainable future contributions. This means that onboarding new developers needs to become more accessible, and contributions to the ecosystem have a clear path to be integrated.

The migration needs:

* Modulize the codebase so that further development can happen in parallel. This means separating the core system from feature-specific addons(modules).
* Extending the existing interface standards for future modules.
* A core system that does not depend on proprietary elements to ease adoption.
* Documentation and examples replicating the current systems' capability using the modularized approach.


### Action points
Since the Georgia Tech projects from Spring 2024 have finished, there is an opportunity to modify the infrastructure and modularize the codebase before new collaborators join the project. 

The steps for this transition are as follows:
* Define the *core functionallity* and its *interfaces* (architecture). *(WorkGroup)*
* Define how to handle *Propriatary Components*.
* Based on the architecture, create a core repository and a few first basic add-ons (modules).
* Create an example that shows the usage of those repositories.

With these changes, the StrangeLand ecosystem will be ready for new modules to be added and existing features to be ported to new modules.

**This critical migration of the code base would take two full-time Unity developers three months. One of them needs to have experience designing modular systems.**

Here is a **Sketch** on how the migration could take place. 
```mermaid
gantt
dateFormat YYYY-MM-DD
title StrangeLand Development Activities
tickInterval 12week
axisFormat %Y-%m

section Studies
Pedestrian Studies                   :done, a1, 2024-02-15, 2024-04-30
Driver-AV                            :active, a2, after a1, 2024-07-31
CHI Deadline                         :milestone,2024-08-30, 2w
NYU Pedestrians                      :active, 2024-03-12, 2024-08-30
CMU AV                               :active, 2024-04-01, 2024-08-30


section Additions
Georgia Spring 2024                  :g1,2024-01-15, 2024-05-01  
    Flying cars                      :done, 2024-01-20, 2024-04-30 
    NPC integration                  :done, 2024-01-20, 2024-04-30 
    Sound simulation                 :done, 2024-01-20, 2024-04-30  

section Core
Definitions (WorkGroup)              :crit, c1, 2024-06-01 ,1w
Propritary content                   :crit, c2, after c1 , 2w 
Core-repository                      :crit, c3, after c1 , 1M
Basic addons                         :crit, c4, after c3 , 6w
Basic example                        :crit, c5, after c1 , 3M
Testing                              : c6, after c4 , 2M
Advanced addons                      : c7, after c4 , 2M
Documentation                        : c7, after c1 , 4M
```


For technical details: [Technical Improvments](./Technical-Improvments.md)