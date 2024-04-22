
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
- [ ] *One Hub* Currently, all work regarding StrangeLand is stored under the CrossCulturalDriving repositories on the `Far-Lab` GitHub page. All code should be unified under this StrangeLand organization to funnel improvements and suggestions. 

## Strains of development
The development of the StrangeLand platform is organized into three focused streams:

1. **Studies**: This stream manages ongoing research projects such as pedestrian studies at Cornell Tech and the upcoming Driver-AV study, despite being in a development freeze.

2. **Development Additions by Other Labs**: Collaborative enhancements are made through contributions from NYU, Technische Hochschule Ingolstadt, CMU, and Georgia Tech. These enhancements include features like dynamic pedestrian simulations and a traffic-based driving simulator, along with innovative projects from Georgia Tech students, such as flying cars and advanced NPC integrations.

3. **Core Developments and Documentation**: This stream is dedicated to infrastructure improvements and comprehensive documentation to facilitate user adoption and platform extension. Efforts include refactoring the codebase into a modular, package-managed system, standardizing interfaces, and centralizing documentation to support a wide range of research functionalities and user customizations.

These strategic streams are designed to sustain ongoing research activities, enhance feature sets through external collaborations, and ensure the platform's adaptability and ease of use for future expansions.
```mermaid
gantt
dateFormat YYYY-MM-DD
title StrangeLand Development Activities
tickInterval 12week

section Studies
Pedestrian Studies       :done, a1, 2024-02-15, 2024-04-30
Driver-AV                :active, a2, after a1, 2024-07-31

section Developments
Georgia Tech Student Projects        :2024-01-15, 2024-10-15  
    Flying cars                      :done, 2024-01-20, 2024-04-30 
    NPC integration                  :done, 2024-01-20, 2024-04-30 
    Sound simulation                 :done, 2024-01-20, 2024-04-30 
NYU Multiple and Dynamic Pedestrians :active, 2024-03-12, 2024-08-30
CMU Traffic-Based Driving Simulator  :active, 2024-04-01, 2024-08-30

section Core
Interface Standardization             :2024-06-01, 2M
Code Refactoring                      :2024-06-15, 3M
Documentation                         :2024-06-01, 4M
```