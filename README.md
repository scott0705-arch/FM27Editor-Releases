# FM27 Editor

A free in-game editor for players, staff, their contracts and loans, clubs, and your team in Football Manager 27 on PC (Xbox app version). It also adds hidden attributes to FM's own player lists and player search.

Open a player's or staff member's profile, click the quill-and-inkpot button next to FM's Search button (or press F7), pick a tab, type new values, and click Apply. Changes show in the game straight away, and are kept when you save.

**Player Stats**

- Current and Potential Ability
- all visible attributes, including goalkeeping
- hidden attributes and personality
- left and right foot
- position ratings

**Staff Stats**

- Current and Potential Ability
- coaching, mental, knowledge, and medical attributes, as numbers from 1 to 20
- personality

To edit your own manager's stats, open Staff Stats while no one's profile is open. Your own contract can't be edited.

Someone who both plays and coaches, such as a player/manager, has both stats tabs.

**Contract**

For players and staff. Rows and buttons that only make sense for a player are hidden or greyed out for staff.

- wage, loyalty bonus, and contract type
- start date, expiry date, and the date he joined
- squad number
- agreed playing time, now and in a later season
- bonuses and clauses: change, add, or remove them, including release clauses with an expiry date
- competition bonuses: change or remove them, or add one for a competition his club is in
- move him to your club or another
- commit him to your national team or another he has the nationality for, even if he already has caps
- terminate his contract, which makes him a free agent with no payoff

**Loan Options**

- loan him to your club or another, or end his loan
- wage and monthly loan fee the borrowing club pays, with separate amounts for when he doesn't play
- end date and agreed playing time
- future fee: optional, mandatory, after a number of matches, or after an achievement such as promotion
- buy-back fee
- clauses, such as whether he can be recalled, play in cup matches, or play against his own club

The moves, loans, End Loan, and Terminate Contract happen as soon as you confirm them with a second click, and the editor can't undo them.

**Quick Options**

These work on the whole team you manage, straight away:

- change everyone's morale
- register players outside the registration window, on FM's own registration screen and by its squad rules
- raise team cohesion to the maximum
- raise familiarity with every tactic you have set up
- remove all injuries (everyone is also made fully fit and match sharp)
- remove all bans
- remove all unhappiness, along with any promises you made about it
- remove a board or supporter objective

**Club**

For your club, or any other you search for:

- reputation
- training, youth, and corporate facilities, junior coaching, and youth recruitment
- average, minimum, and maximum attendance
- stadium capacity, seats, how much of it is in use, the most it can be expanded to, and pitch condition
- balance, transfer budget, and wage budget

**Hidden attributes in FM's lists and search**

These are in FM's own menus, so you don't need to open the editor window. They cover:

- Current and Potential Ability
- the hidden attributes and personality: Adaptability, Ambition, Consistency, Controversy, Dirtiness, Important Matches, Injury Proneness, Loyalty, Pressure, Professionalism, Sportsmanship, Temperament, and Versatility
- asking price, work permit points, and whether he's a newgen

To see them in a list, right-click a column header, then choose Insert Column > Hidden. That works in the squad, player search, shortlist, recruitment focus, and loans lists. You can sort by them and keep them in your custom views. The two loans tabs also get FM's column menu, which FM leaves out of them, and Suggestions gets the view drop-down too.

To search by them, go to Player Database > Edit Search > Add Condition > Hidden. They work like FM's own conditions, with Is At Least, Is At Most, Is Between, and Is Not Between (newgen is just Yes or No), and you can mix them with FM's. They're remembered when you save a filter or save the game.

Good to know:

- Wages and fees are in pounds, whichever currency FM is set to. FM rounds the figures it shows, and the editor shows the exact ones.
- The loyalty bonus is the amount for the whole contract. FM shows what's left to pay.
- For a player on loan, the Contract tab is his contract with the club that owns him, and Loan Options is his loan.
- Staff who move club keep their job, but FM sets the wage and dates of the new contract, and it may differ from the old one.
- A club can only have one manager and one director of football, so terminate the current one's contract before you move another in.
- Chairpersons, owners, and presidents can't be moved or have their contract terminated.
- A player who moves club keeps his wage, expiry date, and clauses, and there's no fee.
- A new loan lasts until the end of the season, with no fees. The club that owns him keeps paying his wages and can recall him. You can change all of that afterwards.
- Changing a loan's fees changes the borrowing club's money too, as when FM agrees a loan. Monthly fees come out of its transfer budget. A future fee with a condition is paid from its balance up front, and paid back if the condition isn't met.
- End Loan works at any time, even outside the transfer window. Any future fee is dropped.
- On FM's own loan screen, the "when unused" figure under the wage is the monthly fee, not the wage.
- FM works out familiarity from more than training, so it may not reach 100% for every player.
- A club's attendance figures are how many fans want to come, so they can be higher than the capacity. FM still limits the crowd to the capacity.
- To make a stadium bigger straight away, change the capacity, the seats, and the capacity in use. "Can Be Expanded To" is the limit for expansions you ask the board for.
- If clubs share a stadium, a change to it counts for all of them. A B team can use its parent club's facilities and balance, so those change for the parent club too. The Club tab says when either applies.
- A change to a club's balance shows as "other" income or spending in its finances.
- FM doesn't keep full accounts for every club. Where it doesn't, the money and corporate facilities can't be edited.
- The objectives you can remove are those on FM's Actionable Objectives tabs. FM can set new ones later.
- Contracts, loans, moves, clubs, and Quick Options can't be used while FM is saving or processing days.
- Hidden conditions check every player the search covers. FM only ever lists the first 10,000 players it finds, so narrow the search if you find more than that.
- Hidden conditions always all apply, so there's no "or" for them.
- If you edit a player while a search is on screen, the results catch up the next time you search.
- FM's own filter files don't hold hidden conditions, so a filter you share with someone else won't have them.
- Hidden columns and conditions haven't been tested in national team lists, and hidden conditions haven't been tested in online games.

## Before you start

- **Back up your save.** Edits change it for good once you save the game.
- This is an unofficial fan project. It isn't made, approved, or supported by Sports Interactive or SEGA. SEGA's licence agreement restricts modifying the game, so read it and use the editor at your own risk.
- It works on the Xbox app version only, for now. It was tested on game version 0.9.2701.0.

## Install

1. Close Football Manager 27.
2. Download the zip from Releases and extract all of it to a folder.
3. Run `Install.cmd`. It finds the game, downloads [BepInEx](https://github.com/BepInEx/BepInEx) (the mod loader the editor needs) from its own site if you don't have it, and copies the editor in. Windows may warn you because the script isn't signed. You can open `install.ps1` in Notepad to see what it does.
4. Start the game from the Xbox app. Stay online for the first launch: BepInEx sets itself up, which can take several minutes.

BepInEx opens a black console window beside the game. Leave it open, because closing it closes the game.

To update, close the game and run the new version's `Install.cmd`.

### Install by hand

1. Download [BepInEx 6.0.0-be.794, Unity IL2CPP, Windows x64](https://builds.bepinex.dev/projects/bepinex_be/794/BepInEx-Unity.IL2CPP-win-x64-6.0.0-be.794%2B54792c7.zip).
2. Extract it into the game's `Content` folder, usually `C:\XboxGames\Football Manager 27\Content`, so that `winhttp.dll` sits next to `fm.exe`.
3. Put `FM27Editor.dll` in `Content\BepInEx\plugins\FM27Editor` (create the folders if they aren't there).

## If it says "Read-only"

- **Online game:** the editor shows a player's values but never changes anything in an online game.
- **Check failed:** before allowing edits, the editor compares what it reads with what the game shows for your squad, staff, and club. Player stats, staff stats, contracts, and clubs are checked separately. If they don't match, which is most likely after a game update, editing stays off until there's a new version.
- **No club:** the Club tab uses the club you manage for its check, so it's read-only if you're unemployed or only manage a national team.

If Hidden is missing from the Add Condition menu, the editor didn't recognise FM's search, which is also most likely after a game update. FM's own search still works as normal.

## Reporting a problem

Open an issue here, say what you did and what happened, and attach `Content\BepInEx\LogOutput.log`.

## Uninstall

Delete `Content\BepInEx\plugins\FM27Editor`. To turn off BepInEx as well, delete `winhttp.dll` from `Content`. Edits you've already saved stay in your save.

FM carries on without the hidden columns and conditions: your views, filters, and saves still open, with only FM's own columns and conditions in them. The hidden conditions you've saved are in `FM27Editor.filters.txt` and `FM27Editor.searches.txt` in `Content\BepInEx\config`, which you can delete too.

## Licence

Free for personal use. You can't change it or share copies, so please link to this page instead. See `LICENCE.txt`.
