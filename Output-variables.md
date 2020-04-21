
After an experiment, you will have a large dataset with one row per participant and many variables for each round. Below, we outline the key variables necessary to understand the bargaining process and outcomes.

| Level       | Variable name                                       | Stores                                                                                             |
|-------------|-----------------------------------------------------|----------------------------------------------------------------------------------------------------|
| Player      | player.position                                     | Player position (A, B, or C)                                                                       |
|             | proposed_coalition                                  | Name of the coalition proposed in Phase I                                                          |
|             | allocate_to_player_A/B/C                            | Proposed allocation to players A, B and C                                                          |
|             | selected_coalition_name                             | Name of the selected coalition in Phase II                                                         |
|             | tentative_selected_coaltion_name.                   | Name of the selected coalition in Phase II (dynamic protocol)                                      |
|             | selected_coalition_allocation_A/B/C                 | Allocations of the selected offer                                                                  |
|             | tentative_selected_coalition_allocation_A/B/C       | Allocations of the selected offer (dynamic protocol)                                               |
|             | counter_proposed_allocation                         | Alternative offer (dynamic protocol)                                                               |
|             | counter_allocate_to_player_A/B/C                    | Allocations of the alternative offer                                                               |
|             | ratify_coalition                                    | Participants’ choice to ratify the tentative coalition or select the alternative offer             |
|             | money                                               | Obtained share of the budget                                                                       |
|             | completion_code                                     | Participant’s completion code                                                                      |
| Group       | formed_coalition_name                               | Name of the formed final coalition                                                                 |
|             | payoff_A/B/C                                        | Final payoffs of participants                                                                      |
|             | proposed_coalition_player_A/B/C                     | Proposed coalitions of players                                                                     |
|             | allocation_A_to_B                                   | Proposed allocation of player A to player B                                                        |
|             | selected_coalition_name_player_A/B/C                | Name of the selected coalition in Phase II                                                         |
|             | tentative_selected_coalition_name_player_A          | Name of the selected tentative coalition in Phase II (dynamic protocol)                            |
|             | selected_coalition_allocation_A_player_B            | Allocation to player A in the coalition selected by player B                                       |
|             | tentative_selected coalition_allocation_ A_player_B | Allocation to player A in the coalition selected by player B (dynamic protocol)                    |
|             | tentative¬_formed_coalition_name                    | Name of formed tentative coalition (dyamic protocol)                                               |
|             | counter_proposed_coalition_name                     | Name of the proposed alternative coalition (dynamic protocol)                                      |
|             | counter_proposed_allocation_to_player_A/B/C         | Proposed allocation in the alternative offer (dynamic protocol)                                    |
|             | ratify_coalition_A/B/C                              | Choice of players to ratify tentative coalition or choose the alternative offer (dynamic protocol) |
|             | new_tentative_formed_coalition_name                 | Name of the new tentative formed coalition (dynamic protocol)                                      |
|             | new_tentative_payoff_A/B/C                          | Allocations in the new tentative payoff (dynamic protocol)                                         |
|             | round_begin                                         | Phase at which the round begins (dynamic protocol)                                                 |
|             | round_end                                           | Phase at which the round ends (dynamic protocol)                                                   |
| Identifiers | participant.code                                    | Unique participant ID in a session                                                                 |
|             | group.code                                          | Unique group ID in a session                                                                       |
|             | session.code                                        | Unique session ID                                                                                  |
