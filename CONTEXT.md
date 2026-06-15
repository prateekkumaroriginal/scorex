# Cricket Scoring

This context describes the language for a cricket scoring and match management app. The app centers on matches that a user is involved with, not a public directory of cricket matches.

## Language

**Match**:
A durable cricket contest between two teams. A match can be draft, live, or completed, and remains available after scoring ends.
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
A User who is involved with a match and can see that match. Involvement comes from an explicit match role, being selected as a User Player in the Playing Side, or being added as a Spectator.
_Avoid_: Public viewer, follower

**Playing Side**:
The set of Players selected to play for a team in a match.
_Avoid_: Playing XI, roster, squad when referring to a selected match lineup that may not contain exactly eleven players

**Match Team**:
A team as it exists inside one match, including its name and selected players for that match. Reusing the same team name in another match does not make it the same Match Team.
_Avoid_: Club, organization, permanent team

**Batting Match Team**:
The Match Team currently batting in an innings.
_Avoid_: Batting side

**Bowling Match Team**:
The Match Team currently bowling in an innings.
_Avoid_: Fielding side

**Player**:
A cricket identity selected or available to play in a match. A Player is either a User Player or a Guest Player.
_Avoid_: Athlete, member

**User Player**:
A User selected as a Player in a match's Playing Side.
_Avoid_: Linked Player

**Guest Player**:
A match-local Player with no login account.
_Avoid_: Unlinked Player

**User**:
A person with a login account.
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

## Example Dialogue

**Organizer**: I am creating a Match between Falcons and Rangers.

**Domain Expert**: Those are Match Teams, so their names and Playing Sides belong only to this Match.

**Organizer**: I will add Priya as a User Player and Aman as a Guest Player.

**Domain Expert**: Priya is a Participant because she is a User Player. Aman can appear in the scorecard as a Player, but he has no login access as a Guest Player.

**Scorer**: Falcons are the Batting Match Team for the first Innings, and Rangers are the Bowling Match Team.

**Domain Expert**: Record each Delivery. Wides and No-balls are Extras, and Wickets use the supported Wicket types.

**Spectator**: I only need to watch the live score and scorecard.

**Domain Expert**: Then you are a Spectator, which means read-only access without organizing, playing, or scoring.
