# **Recruiting participants online**
	
## Setting up a server

To conduct an online study on oTree, you must use a web server. Possibilities are use Heroku or, as we have done, (have your IT-department) set up a dedicated server. See the oTree documentation for details.
Reaching participants. Just like with any oTree application, there are two possibilities for participants to reach the Online Coalition Game (OCG). First, oTree can interact with the API of Amazon Web Services for a smooth integration betweem Amazon Mechanical Turk (AMT) and oTree. The benefit of this method is that possible bonuses are easily paid out in the oTree environment. A second approach is to post the URL of the oTree study in a HIT you have set up yourself. The benefit of this approach is that you can use different platforms than AMT, such as Turkprime.
	
## Number of participants per batch

We recommend collecting data in batches of around 30 participants. With larger batches, we have noticed timing of matching into triads becomes more difficult. With too small batches, participant dropout might lead to too small numbers of participants to match. If you are using the second approach to reach participants stated above, make sure to open up about double the amount of slots in oTree than number of HITs on AMT. When new HITs are opened due to workers returning their HIT, you want to make sure oTree has a slot for the new participant.
	Configuring a session. When conducting an experiment, it is possible to manually set certain parameters in the oTree environment. More convenient might be to configure a session in settings.py under SESSION_CONFIGS, where you can set default values for the different parameters. See the parameters section below for a description of the different parameters of the OCG.
	
## Landing app

Due to the real-time interactive nature of the OCG, we recommend setting up a landing app before participants reach the OCG and are matched into triads. As there will be some participants that start an online study but will not finish it, it is better if they drop out before they are matched. In the session_config Online_Coalition_Game we added the instructions as a landing app. 

# **Matching participants**

## Matching page

 Once participants are forwarded to the actual OCG app, they will reach a matching page. Once three participants are on this page, they will be matched into a triad and continue. To make sure participants do not wait indefinitely, you can add a time limit to the matching page (enabled by leave_matching and set by leave_timer in the SESSION_CONFIGS, see parameters section) after which participants will go to the end of the study and receive the base fee.

## Participant idleness/dropout

To make sure participants will not get stuck due to idleness of another participant from their triad, we added timers to all pages between the matching and the formation of a coalition. The time limit can be set by adjusting the timeout_time parameter when configuring the session (see parameters below). When participants have not completed a page within the allotted time, they will be kicked from the program. Participants within the same triad of this kicked participant will be forwarded to the end of the experiment where they can obtain their base fee.

# Completion code

When participants are finished, they are forwarded to a screen displaying a randomly generated completion code, which they can enter when submitting their HIT on Amazon Mechanical Turk. This helps linking their HIT to the bonus they are entitled to receive.
