
## State of StrangeLand
StrangeLand started out as a multiplatform simulator in 2018/2019. Initial work and studies published in 2021/2022 showed its feasibility in probing cultural differences in interaction and negotiation of traffic scenarios. This early work was done with **Prof. Avi Parush**(technion) and **Prof. Wendy Ju**(Cornell Tech).

As the project was developed, it kept on moving towards sharing the simulator as an open research platform. Since the summer of 2023, we have actively engaged in getting external collaborators to use the code and build versions. In its current state (April 2024), the project has collaborators at many different locations.
* **Georgia Tech** Prof. Bruce Walker and various BSc. Students.
* **NYU** Prof. Linda NG Boyle and Grace Douglas.
* **Technische Hochschuhle Ingolstadt** Prof. Andreas Riener and Chantall Himmels.
* **Carnigie Melon Univeristy** Prof. Nikolas Martelaro and Howie and Huy Queyen Ngo 
Further, we have international collaborators planning to deploy existing studies:
* **City University of Hong Kong** Prof. Ray LC with Lydia Yanheng Li
* **Technion** Prof. Avi Parush

### Key features of StrangeLand:
StrangeLand has been developed and tested, and studies have already been published.
- [x] Easy Designing and Managing of study conditions, with many features to control the study flow for the experimenter. 
  - [x] Including in-experiment Questionnaires 
- [x] Multi-participant testing - no single bottleneck limits the addition of more users, virtual robots, or observers.
- [x] Simple software standards enable flexibility in the hardware requirements, making redeployment easy.
- [x] Qualitative research approach with the inclusion of ReRun

### Points for improvement:
- [ ] *Monolithic repository* For StrangeLand to grow, development needs to happen in parallel on lab-specific projects. Hence, Additions should live in separate repositories that can be linked to a StrangeLand study. To Support hardware agnosticism and the lab-dependent integration of proprietary code.
- [ ] *Proprietary packages* Proprietary packages should be made optional so that getting started is easier and additions are only necessary and possible at a later stage.
- [ ] *Interface standardization* StrangeLands' flexibility comes from defining the abstract interaction between objects in a scene. This concept should be extended to facilitate the integration of additional elements. 
   - [ ] Integration of a `StrangeLandTransform` to unify `NetworkTransform` `ReplayTransform` and `LoggingTransform`
   - [ ] Addition of Sycronized scene Objects through an `Abstract class`.
   - [ ] Standardization of synchronized events. e.g. NavigationTriggers, QuestionnaireTriggers, TrafficLightTriggers, etc.
- [ ] *Documentation*: The success of StrangeLand will stay or fall with how easy it is for new users to extend the system. In particular, we need documentation on the following:
   - [ ] The system's `ActionState` and how it governs the flow of an experiment. This is important for anyone who wants to build scenarios with the system.
   - [ ] How to build different `JoinType`(embodiment) and `ClientType`(camera system e.g. headset) objects.
   - [ ] Examples of how to take a single-player object to work in `StrangeLand` & `NetCode for Gameobjects`
   - [ ] 
- [ ] *One Hub* Currently, all work regarding StrangeLand is stored under the CrossCulturalDriving repositories on the `Far-Lab` GitHub page. All code should be unified under this StrangeLand organization to funnel improvements and suggestions. 


## Moving Forward
### Strains of development



## What are different strains of development
