## Staging

### Definition(WorkGroup)
In a work group meeting a few key infrastructure decisions need to be made:

* `JoinType` should be renamed. Something like `ParticipantEmbodinment`.
* `ClientType` should be renamed. Something like `ParticipantPaltform`.
* `Interactable_Object` I.e. `JoinType` should be unified.
* `Client_Object` and `ClientType` should be unified.
* Selecting how a Participant `should spawn` i.e. `JoinType`, should be set server side for each participant Order. 
* Consider renaming `ParticipantOrder`.
* Add Observer type to `ParticipantOrder` type.
* Add Research Console to `ParticipantOrder` type.
* Make sure Multiple Observers and researchers can join.
* Enforcing singelton Numberd Participants (A,b,c etc.) should become optional.
* Evaluation how we can integrate a `StrangeLandTransform` to unify `NetworkTransform` `ReplayTransform` and `LoggingTransform`


### Minimal Version

* be the *only* required package in any new StrangeLand simulator.
* define missing *interfaces*.
* not use *Propriatary Components*.
* have a basic examples for object additions.

More to be defined.

## Technical Improvments

 * [ ] Integration of a `StrangeLandTransform` to unify `NetworkTransform` `ReplayTransform` and `LoggingTransform`
   * [ ] Addition of Sycronized scene Objects through an `Abstract class` extending `JoinType` and `ClientType`.
   * [ ] Rename `JoinType`, `ClientType`.
   * [ ] Standardization of synchronized events. e.g. NavigationTriggers, QuestionnaireTriggers, TrafficLightTriggers, etc.
* [ ] **Documentation**: The success of StrangeLand will stay or fall with how easy it is for new users to extend the system. In particular, we need documentation on the following:
   * [ ] The system's `ActionState` and how it governs the flow of an experiment. This is important for anyone who wants to build scenarios with the system.
   * [ ] How to build different `JoinType`(embodiment) and `ClientType`(camera system e.g. headset) objects.
   * [ ] Examples of how to take a single-player object to work in `StrangeLand` & `NetCode for Gameobjects`
   * [ ] One repopsitroy for clients and server.
* [ ] **One Hub** All work regarding StrangeLand is currently stored under the CrossCulturalDriving repositories on the `Far-Lab` GitHub page. All code should be unified under this StrangeLand organization to funnel improvements and suggestions. 