# Cricket Scoring

This context describes the language for a cricket scoring and match management app. The app centers on matches that a user is involved with, not a public directory of cricket matches.

## Language

**Match**:
A durable cricket contest between two teams. A match can be draft, scheduled, live, completed, or abandoned, and remains available after scoring ends.
_Avoid_: Game, fixture when referring to the scored contest itself

**Limited-Overs Match**:
A match where each Match Team has one innings with a configured maximum number of overs.
_Avoid_: Test match, first-class match

**Innings**:
The batting turn of one Match Team within a match.
_Avoid_: Half, period

**Delivery**:
One recorded ball event in an innings, including legal and illegal balls. Deliveries are the source record for score, wickets, overs, and later statistics.
_Avoid_: Ball when referring to the full recorded event

**Extra**:
A run awarded without being counted as a batter run. The first version recognizes only Wides and No-balls as Extras.
_Avoid_: Sundry

**Wide**:
An Extra awarded for a Delivery the batter cannot reasonably reach. A Wide is not a legal Delivery.
_Avoid_: Wide ball

**No-ball**:
An Extra awarded for an illegal Delivery by the bowler. A No-ball is not a legal Delivery.
_Avoid_: Noball

**Wicket**:
An event where a batter is dismissed or removed from the innings. The first version recognizes Bowled, Caught, Run out, Stumped, Hit wicket, and Retired out.
_Avoid_: Out when referring to the recorded event

**Over**:
A sequence of legal Deliveries bowled by one bowler within an innings. Once an Over is finished, its Deliveries are no longer open for scoring edits.
_Avoid_: Set, round

**Match Statistics**:
The batting, bowling, fielding, partnership, and team summaries derived from a completed match's Deliveries.
_Avoid_: Final stats, analytics

**Participant**:
A user who is involved with a match and can see that match. Involvement comes from an explicit match role, selection in the match's Playing Side, or being added as a Spectator.
_Avoid_: Public viewer, follower

**Playing Side**:
The set of players selected to play for a team in a match. Selection in the Playing Side makes a user a Participant for that match.
_Avoid_: Playing XI, roster, squad when referring to a selected match lineup that may not contain exactly eleven players

**Match Team**:
A team as it exists inside one match, including its name and selected players for that match. Reusing the same team name in another match does not make it the same Match Team.
_Avoid_: Club, organization, permanent team

**Player**:
A cricket identity selected or available to play in a match. A Player can exist without a linked User account.
_Avoid_: Athlete, member

**User**:
A person with a login account. A User may be linked to one or more Player identities.
_Avoid_: Account when referring to the person

**Organizer**:
The Participant who creates a match and manages its setup, including player selection. An Organizer may also act as the Scorer.
_Avoid_: Admin, owner

**Scorer**:
The Participant responsible for recording match events and maintaining the score. A Scorer may be the same person as the Organizer.
_Avoid_: Scorekeeper

**Spectator**:
A Participant who can view a match without playing, organizing, or scoring it.
_Avoid_: Public viewer, anonymous viewer
