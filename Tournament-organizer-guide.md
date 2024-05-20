This document details sendou.ink tournament platform features.

## Adding new tournament

If you have permissions you can create a tournament using the same form that you use to add events to the calendar. Permissions have to be given manually by Sendou currently:

![296508790-7afd9877-77b2-4fa7-abf2-a478c39044f6](https://github.com/Sendouc/sendou.ink/assets/167096908/f4694d10-861e-4111-abaa-75b6a6c22d70)

While you create a tournament you also need to select map list picking style. If you choose prepicked SZ/TC/RM/CB format then you also need to select tiebreaker maps at this stage:

![296241331-37f42b4e-53d1-4f9c-af4e-7acd749961be](https://github.com/Sendouc/sendou.ink/assets/167096908/25677a11-c93a-40af-8f2f-211e6fe5bd21)

If you select picked by TO you need to select the map pool (can also leave blank and do it later but won't be able to start brackets before it is set)

![315217263-7b03811a-218e-4677-a5d2-5f5702f83763](https://github.com/Sendouc/sendou.ink/assets/167096908/4cd8978c-8c2f-437d-b385-b72d84ad72c3)

Select settings (info text on each included but if you don't understand something ask Sendou)

![Screenshot 2024-05-20 173950](https://github.com/Sendouc/sendou.ink/assets/167096908/7ffe7d54-9574-49de-9044-96dd9c2f98e8)

You choose format. Options currently are SE, DE, RR->SE, Swiss, & Swiss->SE. You can also include an "underground bracket" (optional bracket for teams who lost in the first two rounds of DE). 

![image](https://github.com/Sendouc/sendou.ink/assets/167096908/76b5c9af-2f66-4cbe-bd53-20b4eccd655a)

There is also support for Round Robin and Swiss to lead into many brackets ("top cut", "bravo bracket" etc.)

![image](https://github.com/Sendouc/sendou.ink/assets/167096908/1c4a5795-7732-4a6d-a74b-47fe2355603e)

![image](https://github.com/Sendouc/sendou.ink/assets/167096908/cc691e07-8245-4ad3-b72f-3091001d3281)

You can use the template function to copy over all settings from previous tournaments, including staff from that tournament. Only tournament name and date/time will not be filled.

![Screenshot 2024-05-20 194211](https://github.com/Sendouc/sendou.ink/assets/167096908/8ad7f282-6862-4e96-9e68-4ff3b327918e)

Tournaments appear on calendar automatically with logo (has to be set manually by Sendou right now), team count, participant count, and ranked/unranked status:

![image](https://github.com/Sendouc/sendou.ink/assets/167096908/31607d23-7164-4b90-bc44-871651c69612)

## Team registration

![296241988-d32c66c0-14d5-4f88-bf5a-47b1d89a2201](https://github.com/Sendouc/sendou.ink/assets/167096908/b2c5f4ea-09d6-4d1d-ac63-e3a8b9fc2cb7)

Teams have to complete the steps if they want to play: team name, whether they want to host or not (system automatically takes it in account), fill roster (min 4, max 8, not configurable by TO at the moment), Splattercolour Screen preference and/or map picks if these are enabled, & check-in when it's open.

Check-in starts 1 hour before tournament starts and ends when tournament is scheduled to start. This is not configurable at the moment.

## Team page

Info about team, map pool selected & tournament results.

![296245151-a8db1147-cdc9-4024-9695-a3c70440c4bc](https://github.com/Sendouc/sendou.ink/assets/167096908/83680d2b-29dc-44df-9b21-f97e2af4d1d7)

## Subs

If people want to participate and don't have a team they can register as a sub:

![296245616-fb5f39de-6a6b-4611-8865-ad8c971a63c9](https://github.com/Sendouc/sendou.ink/assets/167096908/b6c5d1a5-d021-4a47-8284-342fdb226f00)

## Bracket

Click "Start the bracket" when check in is done and you are happy with the seeding (this option only unlocks at the set tournament start time). If you are using a map pool and not maps picked by the team, you can set map/mode for each game here. If you hover over a map/mode, games with the same combo will appear highlighted.

![image](https://github.com/Sendouc/sendou.ink/assets/167096908/176bfd22-e055-4bad-aaf7-110862f2e025)

You can also select a pick/ban option to use for selected rounds - current options are counterpick and ban 2.

![image](https://github.com/Sendouc/sendou.ink/assets/167096908/170374b6-970c-44bc-b4ef-0ae80d386e97)

## Match page

Teams on purpose only see one map at a time. The idea is to encourage the teams to report the score live so that bracket is always fully up to date and we could use this data for auto-updating results on stream for example.

TO's and staff can chat and report results here.

![296246253-575a0523-b9e6-4c73-9f6e-eeba877f3dc9](https://github.com/Sendouc/sendou.ink/assets/167096908/74e857af-91e8-43ca-a3e0-48b9409b0f49)

Can also click "Undo last score" or "Reopen match" by TO if mistakes were made.

![296246407-3c2c584c-ee85-4b41-8a5d-af44dea14f3e](https://github.com/Sendouc/sendou.ink/assets/167096908/bed9cb50-1cc8-4b68-8ff6-55f96875091c)

![296246461-008badb1-4452-4459-b761-3ac4585d39f9](https://github.com/Sendouc/sendou.ink/assets/167096908/9b467312-fc3f-4e90-8441-5b6b387b798e)

## Seeding

Tool for seeding:

![296243368-085364e8-a0af-4c56-ac76-5747712aeeac](https://github.com/Sendouc/sendou.ink/assets/167096908/88eb8f60-66b5-45a6-8190-eb6da366cd96)

Sort automatically sorts teams based on their current (or previous) season SendouQ power average. Remember to click Save seeds after modifying the order.

## Admin panel

![296243560-196db1e0-dc9a-40b6-87b5-03035a7c3bd8](https://github.com/Sendouc/sendou.ink/assets/167096908/db2bbb2d-330f-47c2-aa7e-d5d6678ba018)


### Edit event info / delete event

Delete = obvious (be careful with this). By editing event info you can change some details such as event name or description.

### Staff

Give permissions per user per tournament:

> Organizer has same permissions as you expect adding/removing staff, editing calendar event info and deleting the tournament. Streamer can only talk in chats and see room password/pool.

### Cast Twitch accounts

> Twitch account where the tournament is casted. Player streams are added automatically based on their profile data. You can also enter multiple accounts, just separate them with a comma e.g. "sendouc,leanny"

### Participant list download

Download participant list in a couple different formats. One I use a lot is one that downloads not checked in participants and pings all the people in the rosters of those teams.

## Contributing to SendouQ leaderboards/ranking

If tournament happens during the season it automatically counts for rankings (can be disabled in setings, gimmick and skill capped tournaments must always be unranked). Each set of the tournament is treated as a SendouQ match for the ranking essentially.

Teams can't drop so if they don't want to play anymore they have to take losses for the remaining matches.

## Badges

Given manually still.

## Results to user pages

Added automatically after tournament is done and locked by TO.

## Best of

Can be configured when bracket starts. Options are Bo3, Bo5, and Bo7 for elimination brackets, as well as Play All 3/5/7 for groups.
> By default:
> Groups is all Bo3.
> Winners is first two rounds of Bo3 to Bo5.
> Losers is all Bo3 except Bo5 finals.

## Team cap

No built-in mechanism for that currently. As a workaround you can check out teams after check in is over. You can export a list that has the teams in registration order.

## API

API access is available:
- User info
- Tournament info
- Tournament teams info
- Tournament match info (including full map list for the stream)