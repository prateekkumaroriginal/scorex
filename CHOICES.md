# Choices

Resolved product and scoring decisions for the cricket scoring app. This file records behavioral choices; domain vocabulary belongs in `CONTEXT.md`.

## Product Scope

- The app is match-first: the primary workflow is creating, scoring, and reviewing individual cricket matches.
- Previous match data is preserved. A completed match remains available as a durable record.
- Users only see matches they are involved with.
- Involvement comes from an explicit match role, selection in the Playing Side, or being added as a Spectator.
- Persistent clubs, organizations, and reusable team profiles are out of scope for v1.

## Roles And Identity

- V1 roles are Player, Organizer, and Scorer.
- The Organizer creates the match and manages setup, including players.
- The Scorer records deliveries.
- The Organizer is assigned as the Scorer by default.
- The Organizer and Scorer may be the same user.
- A match has one Scorer.
- Only the Scorer records deliveries.
- The Organizer can assign or change the Scorer inside the match.
- Players can exist without User accounts.
- A Player may later be linked to a User account.
- Player count is not fixed; teams do not have to contain exactly eleven players.
- Unlinked Players do not have login access and cannot view matches until linked to a User account.
- Spectators can view matches without playing, organizing, or scoring.
- Spectators get access only through Organizer-controlled invite or link.
- V1 does not support public match search or public match following.
- Spectators have read-only access to live match view and scorecard.
- Spectators can see live score, overs, wickets, current batters, current bowler, recent Deliveries, and scorecard.
- Spectators cannot access edit controls, setup screens, invite management, or player linking controls.
- Linked Players can view the same live match and scorecard information as Spectators for matches where they are in the Playing Side.
- Linked Players can view their own player stats/profile across matches they are involved with.
- Linked Players cannot edit match scoring or setup unless they are also Organizer or Scorer.
- Organizer-created Players start unlinked unless assigned to an existing User.
- Only the Organizer can link a Player to a User inside a match.
- Users cannot claim Players themselves.
- Unlinked Players are match-local.
- Reusing the same unlinked player name in another match does not make it the same Player.
- Linked Player identity is what creates continuity across matches.

## Match Format

- V1 supports limited-overs cricket only.
- Each Match Team has one innings.
- Overs are configurable per match.
- Test, first-class, and multi-innings-per-team formats are out of scope for v1.

## Match Lifecycle

- V1 match states are draft, scheduled, live, completed, and abandoned.
- A normal match moves from draft to scheduled to live to completed.
- A match can move directly from draft to live when setup is complete and play starts immediately.
- Abandoned is a terminal state for a match that ends without normal completion.

## Live Match Requirements

- A match can go live only after setup is complete.
- Setup requires two Match Teams.
- Setup requires overs per innings.
- Setup requires at least one Player in each Playing Side.
- Setup requires an Organizer; the Organizer is assigned as the default Scorer.
- Setup requires toss winner and batting-first team.
- Setup requires two opening batters for the batting team.
- Setup requires one opening bowler for the bowling team.

## Live Match Editing

- After a match is live, the Organizer can edit Scorer, player names, and add missing Players.
- After a match is live, the Scorer can update live scoring selections such as current batter, bowler, and next batter.
- After the first Delivery, overs, teams, toss winner, and batting-first team cannot change unless the match is reset to draft.

## Scoring

- Delivery is the atomic scoring record.
- Match totals, scorecards, and Match Statistics are derived from Deliveries.
- Match Statistics are calculated after the match is completed.
- The Scorer can edit Deliveries only until the current Over finishes.
- An Over finishes after six legal Deliveries unless the innings or match ends earlier.
- Wides and No-balls do not count as legal Deliveries.
- Strike rotation is automatic, with scorer override when the correct striker is ambiguous.
- V1 requires internet during scoring.
- V1 does not support full offline scoring.
- The app should tolerate brief reconnects, but not queue complete offline scoring sessions.

## Extras

- V1 supports only Wides and No-balls as Extras.
- Wide scoring supports `1 + additional wide runs`.
- No-ball scoring supports `1 + batter runs`.
- Byes, leg byes, and penalty runs are out of scope for v1 delivery scoring.

## Wickets

- V1 supports Bowled, Caught, Run out, Stumped, Hit wicket, and Retired out.
- LBW is out of scope for v1.
- V1 allows these wicket plus extra combinations:
  - Wide + Stumped
  - Wide + Run out
  - No-ball + Run out
