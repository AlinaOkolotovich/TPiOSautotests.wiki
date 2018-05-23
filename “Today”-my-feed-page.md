# 2. “Today” my feed page:
“Today” feed page consists of 2 sections:
“Work” section
“Events” section

## 2.1 “Work” section.
* Work items, assigned to current user are listed here 
  * in initial, 
  * in progress states,  
  * items, assigned to current user and moved to final state during the day. 
* Assigned work items that have been moved to final states in the past are **not listed** here.
* All work items are grouped by states.
* State names are taken from the workflow settings of the corresponding  process (Settings -> Processes -> Workflows). So if a user is assigned to several projects that follow different processes, the state names should be merged.
* Merging states rules (logic is the same as for state columns placement on the board on web ): 
  *  First go all initial states (with isInitial: true param)
  * If some initial states have the same names, they are merged into 1 section under 1 section header (state name, for ex. “Open”)
  * Then goes all other states according to their numericPriority param.
  * If states from different process or entity types have the same name, they are merged together. The state with the smallest numericPriority “wins”. That means all the work items are placed in the place where section name has the smallest numericPriority number.
  * Last go all final states (with isFinal: true param)
  * If state name is isInitial for some process/ entity type and isFinal for another, isInitial “wins”.
* All the sections (states) are collapsed by default, only state/s, where user role is marked as responsible is expanded. (To check responsible roles per states for each entity type: Settings -> Processes -> Workflows -> <put process name here> -> <put entity type name here> -> gear button for each state name -> “Responsible role” drop-down).
* Expand/collapse state is saved from previous session for user.
* All responsible states have “unchecked checkbox” icon on the left.
* All states before responsible state have  “arrow down” icon on the left.
* All done (states after responsible) state have “checked checkbox” icon on the left.
* If the work item assigned to user does not have responsible role, that is equivalent to current user role
  * “arrow down” icon is shown for isInitial state.
  * “unchecked checkbox” icon should be shown {TBD} for all the states.
  * “checked checkbox” icon for isFinal state.

