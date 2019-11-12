
After an experiment, you will have a large dataset with one row per participant and many variables for each round. Below, we outline the key variables necessary to understand the bargaining process and outcomes.

# Individual level variables

## Bargaining position

The variable `player.position` stores the position—A, B, or C—the participants holds.

## Proposed coalition 

The variable `player.proposed_coalition` stores the name of the coalition (e.g., AB, a coalition between bargainers A and B) proposed by the participant in Phase I: Making offers.

## Proposed allocations 

The variables `player.allocate_to_player_A`, `player.allocate_to_player_B`, and `player.allocate_to_player_C` store the proposed allocations by the participant in Phase I: Making offers.

## Selected coalition

The variable `player.selected_coalition_name` stores the name of the coalition of the selected offer in Phase II: Selecting offers.

## Selected coalition allocations 

The variables `player.selected_coalition_allocation_A`, `player.selected_coalition_allocation_B`, and `player.selected_coalition_allocation_C` store the allocations of the selected offer in Phase II: Selecting offers.

## Secured payoff 

The variable `player.money` stores the amount of money secured in the game.

## Bonus

The variable `participant.payoff` stores the bonus a participant has earned.

## Completion code 

The variable `player.completion_code` stores the completion code participants receive at the end, which helps link Amazon Mechanical Turk HITs to the amount of bonus money they have earned.

# Triad level variables

## Formed coalition 

The variable `group.formed_coalition_name` stores the name of the coalition that is formed within a triad.

## Payoff allocations

The variables `group.payoff_A`, `group.payoff_B`, and `group.payoff_C` store the final allocation of the payoffs when a coalition has been formed within a triad.

## Proposed coalitions

The variables `group.proposed_coalition_player_A`, `group.proposed_coalition_player_B`, and `group.proposed_coalition_player_C` store the name of the proposed coalitions made by each member of the triad.

## Proposed allocations 

The variables `group.allocation_A_to_A`, `group.allocation_A_to_B`, etc. store the proposed allocations to all members in a triad by all members in the triad.

## Selected coalitions 

The variables `group.selected_coalition_name_player_A`, `group.selected_coalition_name_player_B`, and `group.selected_coalition_name_player_C` store the name of the coalitions selected by each member of the triad.

## Selected allocations 

The variables `group.selected_coalition_allocation_A_player_A`, `group.selected_coalition_allocation_B_player_A`, etc. store the allocations of the selected offers for all members in a triad by all members in the triad.

# Identifying variables
	
When restructuring the data—for example from a long to wide format—some variables will help keep track of which responses belong to which participant, group, or session.	

## Participant identifier 

Participants can be identified via the variable `participant.code`.
	
## Session identifier 

The variable `session.code` identifies the session in which the response was collected. Combined with `group.id._in_subsession` this helps identify unique triads in the datset.

## Triad identifier 

The variable `group.id_in_subsession indentifies` to which triads participants belong within one session. Combined with `session.code` this helps identify unique triads in the dataset.
