When starting a session of the online coalition game, there are a number of parameters that can be configured.

## **Protocol**

Which bargaining protocol is used is determined by the chosen session configuration. To use the one-step Komorita and Meek (1978) display protocol, use `Online Coalition Game One-Step Protocol`. To use the more dynamic Kahan and Helwig (1971) procedure, use `Online Coalition Game One-Step Protocol`.

## **Player resources and decision point**

Configuring `resources_player_A`, `resources_player_B`, and `resources_player_C` determines the amount of resources the different bargainers in a triad have. With `decision_point` you can set a threshold, determining which coalitions can form a coalition. 

NB: Make sure you do not set the resources and decision point in such a way that a player cannot be part of any coalition. 


## **Grand coalition**

Setting `grand_coalition` to `True` will enable the formation of a three-player coalition including all three participants. Setting it to `False` will only permit two-player coalitions.

## **Total payoff**
	
Configuring `total_payoff` will set the size of the payoffs participants bargain for. Note that you can only use integers.

## **Payoff conversion**

Configuring `payoff_conversion` sets the conversion rate from obtained payoff to bonus payment. 

## **Incentives**

When `incentives` is set to `True`, participants will receive information about the conversion rate and earned bonus. If set to `False`, this information is left out. 

NB: Make sure to set `USE_POINTS` to `False` in `settings.py` to correctly display the bonus in terms of money.

## **Base fee**

Configuring `base_fee` sets the amount of money participants receive for reaching the end of the game. Either after forming a coalition, having waited long enough at the matching page, or dropping out due to an interaction partner being kicked.

## **Select none**

When `select_none` is set to `True`, participants will have the option to choose no coalition offer at all in Phase II: Selecting offers. When it is set to `False`, this option is not available.

## **Timeout time**

Configuring `timeout_time` sets the amount of seconds participants are allowed to spend on one page between the matching and the formation of a coalition.

## **Earned**

When `earned` is set to `True`, participants will obtain their bargaining position based on their relative performance on three rounds of a real-effort slider task. Within a triad, the participant that completed most sliders obtains position A, the participant that came in second position B, and the one that came in last position C. When earned is set to False, participants will randomly obtain one of the three positions.

NB: The sliders do not work well when using Internet Explorer or Microsoft Edge. To prevent participants with these browsers from taking the study, a script has been added to the first page of the `Online_Coalition_Game_Introduction` app.

## **Slider time**

Configuring `slider_time` sets the amount of seconds participants will have to complete as many sliders in each of the three rounds.


## **Comprehension check**

When `comprehension_check` is set to `True`, participants will receive three comprehension questions concerning the setting.

## **Leave matching**

When `leave_matching` is set to `True`, participants will be forwarded from the matching page to the end of the study after the time limit set in `leave_timer`.

NB: Using this function requires a landing app in which the following code is added to the last page in `views.py` (as done in the two introduction apps of the Online Coalition Game):

```
    def before_next_page(self):
        import time
        self.participant.vars['wait_page_arrival'] = time.time()
```

## **Leave timer**

Configuring `leave_timer` sets the amount of seconds participants wait to be grouped before being forwarded to end of the study.


## **Number of rounds**

In the OCG, the number of rounds (configured with `num_rounds` in `Online_Coalition_Game\Models.py`, not via the session configuration) determines the maximum number of three-pase rounds participants have to form a coalition. When a coalition is formed, the remaining number of rounds will be skipped. When a coalition is not formed within the number of rounds set, participants will be forwarded to the end of the experiment.
