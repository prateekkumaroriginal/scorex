# Choices

Resolved product and scoring decisions for the cricket scoring app. This file records behavioral choices; domain vocabulary belongs in `CONTEXT.md`.

## Product Scope

- The app is match-first: the primary workflow is creating, scoring, and reviewing individual cricket matches.
- Previous match data is preserved. A completed match remains available as a durable record.
- Users only see matches they are involved with.
- Involvement comes from an explicit match role, selection as a User Player in the Playing Side, or being added as a Spectator.
- The match list shows matches where the User is a Participant.
- The match list can be grouped or filtered by draft, live, and completed.
- Match list entries show match date, Match Team names, status, score when live or completed, and the User's role or access reason.
- Push and email notifications are out of scope for v1.
- V1 does not notify Users about Scorer assignment, Spectator invite, match start, or match completion.
- Persistent clubs, organizations, and reusable team profiles are out of scope for v1.
- Team colors, logos, photos, and persistent team branding are out of scope for v1.

## Roles And Identity

- V1 roles are Player, Organizer, and Scorer.
- The Organizer creates the match and manages setup, including players.
- The Organizer remains the match creator and cannot be changed in v1.
- A match has exactly one Organizer.
- The Scorer records deliveries.
- Assigning a User as Scorer makes that User a Participant in the match.
- The Scorer must be a User.
- The Scorer role is assigned to a User account, not to a Player entry.
- A Guest Player cannot be assigned as Scorer.
- The Organizer is assigned as the Scorer by default.
- The Organizer and Scorer may be the same user.
- A match has one Scorer.
- Only the Scorer records deliveries.
- The Organizer can assign or change the Scorer inside the match.
- A Player can be a User Player or a Guest Player.
- The Organizer can add Users directly as User Players during match setup.
- The Organizer can add people without accounts as Guest Players during match setup.
- Player count is not fixed; teams do not have to contain exactly eleven players.
- A Player can appear on only one Playing Side in a match.
- Duplicate Player entries within a match are not allowed.
- Guest Player names must be unique across the match.
- Player display names must be unique across the match.
- User Players can view matches where they are in the Playing Side.
- User Players keep read-only access to the completed scorecard after the match is completed.
- Guest Players do not have login access through Player identity.
- Spectators can view matches without playing, organizing, or scoring.
- Spectators get access only through Organizer-controlled invite.
- Spectator invites target User accounts.
- V1 does not support anonymous Spectators.
- Spectators can be added only after a match is live.
- Draft matches cannot have Spectators.
- Invited Spectators can continue viewing the completed scorecard after the match is completed.
- New Spectators cannot be invited after a match is completed.
- V1 does not support public match search or public match following.
- Spectators have read-only access to live match view and scorecard.
- Spectators can see live score, overs, wickets, current batters, current bowler, recent Deliveries, and scorecard.
- Spectators cannot access edit controls, setup screens, or invite management.
- User Players can view match setup details, live match, and scorecard.
- User Players cannot edit match setup or scoring unless they are also Organizer or Scorer.
- User Players use the User account image as their player image.
- Guest Players use a default player image.
- V1 does not support custom Player photos or avatars.
- Reusing the same Guest Player name in another match does not make it the same Player.
- V1 does not support linking Players to Users.
- V1 does not support Users claiming Player identities.
- V1 does not support player profiles across matches.

## Match Format

- V1 supports limited-overs cricket only.
- Each Match Team has one innings.
- Overs are configurable per match.
- Overs per innings must be a positive whole number from 1 through 50.
- In draft, the Organizer can change overs per innings.
- Once a match is live, overs per innings are locked.
- Match date is required.
- Match date defaults to the user's current local date when the match is created.
- Venue is out of scope for v1.
- Test, first-class, and multi-innings-per-team formats are out of scope for v1.

## Match Statistics

- V1 Match Statistics include team totals, batting scorecard, bowling figures, fall of wickets, and extras summary.
- A live scorecard is shown during a live match using current Deliveries.
- Match Statistics are the finalized version after the match is completed.
- Partnerships are out of scope for v1.
- Fielding statistics are out of scope for v1.

## Match Lifecycle

- V1 match states are draft, live, and completed.
- A normal match moves from draft to live to completed.
- The Organizer can delete a draft match.
- Live and completed matches cannot be deleted in v1.
- A live match can be reset to draft only before the first Delivery is recorded.
- Resetting a live match to draft clears toss, opening batters, and opening bowler, but keeps Match Teams and Playing Sides.
- After the first Delivery is recorded, a match cannot be reset to draft in v1.
- Completed matches are read-only in v1.
- Completed match Deliveries cannot be edited.
- V1 match results are win by runs, win by wickets, or tie.
- A tie is final in v1.
- V1 does not support super overs, bowl-outs, boundary count, manual winner override, or points table effects.
- If the second batting Match Team passes the first innings total, it wins by wickets.
- Wickets remaining equals the number of Players available to bat at the start of the second innings minus wickets lost in that innings.
- Retired out counts as a wicket lost when calculating wickets remaining.
- If the second batting Match Team does not pass the first innings total and its innings ends, the first batting Match Team wins by runs.
- Runs margin equals the first innings total minus the second innings total.

## Live Match Requirements

- A match can go live only after setup is complete.
- Setup requires two Match Teams.
- Setup requires overs per innings.
- Setup requires at least two Players in each Playing Side.
- Setup requires an Organizer; the Organizer is assigned as the default Scorer.
- Setup requires toss winner and batting-first team.
- V1 records toss winner and batting-first Match Team.
- V1 does not record the toss decision separately.
- Setup requires two opening batters for the batting team.
- Setup requires one opening bowler for the bowling team.

## Live Match Editing

- After a match is live, the Organizer can edit Scorer.
- The Organizer can change the Scorer after Deliveries have been recorded.
- Changing the Scorer does not alter existing Deliveries.
- After a match is live, Players cannot be added to a Playing Side.
- After a match is live, Players cannot be removed from a Playing Side or swapped between Playing Sides.
- After a match is live, Player names cannot be changed.
- After a match is live, Match Team names cannot be changed.
- After a match is live, match date cannot be changed.
- After a match is live, the Scorer can update live scoring selections such as current batter, bowler, and next batter.
- After the first Delivery, overs, teams, toss winner, and batting-first team cannot change.

## Scoring

- Delivery is the atomic scoring record.
- A legal Delivery can record 0 through 6 batter runs.
- Match totals, scorecards, and Match Statistics are derived from Deliveries.
- Match Statistics are calculated after the match is completed.
- An innings ends when the configured overs are completed, all available batters except one are out, or the Scorer manually ends the innings early.
- The second innings ends immediately when the chasing Match Team's total becomes greater than the first innings total.
- Manual innings closure is presented as End innings.
- End innings requires Scorer confirmation.
- End innings preserves the score as-is and prevents further Deliveries in that innings.
- Ending the first innings moves the match to the second innings; ending the second innings completes the match.
- After the first innings ends, the Scorer sets up the second innings before scoring continues.
- Second innings setup requires two opening batters for the chasing Match Team and one opening bowler for the defending Match Team.
- V1 does not model a separate innings break state or break duration.
- Only Players in the batting Match Team's Playing Side are available to bat.
- An innings is all out when fewer than two available batters remain not out.
- A Player who is Retired out is unavailable to bat again in that innings.
- After a Wicket, the Scorer must choose the next batter before another Delivery can be recorded, unless the innings has ended.
- V1 does not auto-pick the next batter.
- The Scorer can edit Deliveries only until the current Over finishes.
- The Scorer can undo the most recent Delivery while the current Over is still open.
- Undo removes the Delivery and recalculates score, strike, wicket state, and Over progress from the remaining Deliveries.
- An Over finishes after six legal Deliveries unless the innings or match ends earlier.
- An Over finishes automatically after its sixth legal Delivery.
- V1 does not require an explicit End over action for a normal completed Over.
- After an Over finishes and the innings continues, the Scorer must choose the next bowler before recording the next Delivery.
- The Scorer can choose or correct the current bowler before any Delivery is recorded in an Over.
- Once an Over has at least one Delivery, the bowler for that Over is locked.
- V1 does not support changing the bowler mid-over.
- The same bowler cannot bowl consecutive Overs.
- V1 enforces the consecutive Over bowler rule when selecting the next bowler.
- V1 does not track or enforce bowler Over quotas.
- Wides and No-balls do not count as legal Deliveries.
- Strike rotation is automatic, with scorer override when the correct striker is ambiguous.
- At the end of a completed Over, strike swaps automatically.
- The Scorer can override strike before the next Delivery.
- After a Wicket, strike follows the recorded Delivery result and can be overridden by the Scorer before the next Delivery.
- The scoring input should optimize for quick entry of legal runs 0 through 6, Wide, No-ball, and Wicket.
- Wicket plus extra combinations can use a secondary flow.
- V1 requires internet during scoring.
- V1 does not support full offline scoring.
- The app should tolerate brief reconnects, but not queue complete offline scoring sessions.

## Extras

- V1 supports only Wides and No-balls as Extras.
- Wide scoring supports `1 + additional wide runs`.
- Wide additional runs can be 0 through 4.
- Wide additional runs default to 0.
- On a Wide, the automatic 1 and any additional wide runs are Extras, with no runs credited to the batter.
- No-ball scoring supports `1 + batter runs`.
- No-ball batter runs can be 0 through 6.
- No-ball batter runs default to 0.
- On a No-ball, the automatic 1 is an Extra and any batter runs are credited to the batter.
- Byes, leg byes, and penalty runs are out of scope for v1 delivery scoring.

## Wickets

- V1 supports Bowled, Caught, Run out, Stumped, Hit wicket, and Retired out.
- LBW is out of scope for v1.
- Retired hurt is out of scope for v1.
- V1 records Wicket type but does not record fielding attribution.
- Caught does not require a catcher.
- Run out does not require a fielder.
- Run out requires the Scorer to choose the dismissed batter.
- Retired out requires the Scorer to choose the dismissed batter.
- V1 allows these wicket plus extra combinations:
  - Wide + Stumped
  - Wide + Run out
  - No-ball + Run out
