Kerim met with Vitaliy on 08/26/2024 Friday to review the updates to the CSV file used for actions scatter plot.

# Scatter Plot

See [[Month 1 June Requirements]] mock for an example of stages/phases represented in the plot.

## Overview

* We would like users to quickly identify what actions were required and carried out during a particular phase, see why an action taken is an error what actions were missed.  
* Actions will be classified as $${\color{green}correct}$$, $${\color{red}erroneous}$$, or $${\color{orange}missing}$$.  
* Missing + correct actions constitute the ideal actions for a given state/phase. If trainees were able to pass to the next stage that means required actions were completed. Required actions do not necessarily equal to `missing` + `correct actions`

## Rationale to update the scatter plot

1. ![#c5f015](https://placehold.co/15x15/c5f015/c5f015.png) `correct actions`: Required actions to move to the next phase/stage that were carried out by the trainees.
2. ![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) `erroneous actions`: Actions that were taken by trainees that can fail the stage/phase they are in. e.g.: An action can send the patient to cardiac arrest or another action can reduce the efficiency of interventions since unnecessary actions steal time from performing required actions better.
3. ![#F28C28](https://placehold.co/15x15/F28C28/F28C28.png) `missing action`: If the trainee did not act during a particular phase that was advised for better outcomes then that's a missing action. Missing actions that will be displayed on the scatter plot do not necessarily prevent the trainee from moving to another stage/phase.

## Stage/Phase Transition Identification

The data in the actions CSV file has changed to simplify the identification of
1. `Phase/Stage Transitions`: Where does a stage/phase transition starts, where it ends, what's the name/identifier.  
    1. Column A is the timestamp. Heading: Action/Vital Name
    2. Column B is the identifier/name of the stage. e.g.: `(1)V-Tach 2D(action)` (1) designates the first stage
    3. In column B the first time an entry like `(1)....(action)` designates where the first stage/phase starts
    4. In column B, after a phase has started, if the same identifier/name shows up again with columns C, D, E, F being blank that's the end of the stage/phase transition and it's also the start of the new stage/phase transition. <mark>_There should not be gap between stages/phases_</mark>  
2. _Before_ or _after_ an action row, there may be another row explaining if the action in the previous or following row is an error and the last column will display why it's an error which should be displayed on the scatter plot once hovered over that erroneous action that will show up with a color-coded visual cue (to be decided how that visual cue should be, separate image depending on what kind of action, a colored circle/square around it etc.) **Challenge:** There was an example during the meeting where the row indicating the action was an error appeared before or after and also with a timestamp not matching the action it identified. Also, there were 3 erroneous actions for which there was only one row identifying all of them as errors.
3. In the CSV, there were many warning and error action rows. Those are going to be used to find the missing actions.

Kerim mentioned during the meeting that we are going to discuss and decide how to visually highlight actions depending on they are correct, or erroneous and also how to display missing actions.
Kerim mentioned in his email on 09/04 to Viyaliy that he was considering using a popup to display warnings (missing actions) to which Vitaliy replied positive on 09/04





