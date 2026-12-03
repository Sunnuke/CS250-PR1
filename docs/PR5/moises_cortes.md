Moises Cortes

Risk 1: Quiz storage could store in wrong order due to randomization order current code

CTC: Our current code for our quiz game has been set to randomize the option order of the current question set, there could be a conflict
where our quiz history feature displays the questions in the wrong order then what was answered. 

Category: Technical
Probability: 0.5
Impact: 2 Critical
Cost: 4 days (estimate)
Exposure: 0.5 * 4 = 2 days

Risk 2: Answer history isn't saved or stored outside of user range of access

Since we will need to implement a storage feature for our Answer history feature on our backend systems there's always a risk it won't save or save incorrectly
when another user is completing a quiz and then access their quiz history or something they may do that's outside our tests, such as refreshing a page
starting a new quiz and trying to return back. 

Category: Technical
Probability: 0.8
Impact: 2(Critical)
Cost: 2 days (estimate)
Exposure: 1.6

RMMM: Risk 1
Owner: Moises Cortes
Response: Mitigation
Mitigation: Checks between how the review page and backend will communicate with one another, and check on how the randomization 
will be handled in relation to our answer history storage before we work on the feature.
Monitoring: Check between different browsers how the questions and answer history is aligned and check each time if its being stored
correctly.
Management: If they are wrong across primary platforms (firefox, chrome) or wrong in general check randomization logic and logic how
the history is being stored before we merge the history feature.
