# Changelog

## 1.24.1

- Since the game's update of 20 November it can leave out your realm's name. The place of the buff icons kept in an Edit Mode layout of one character no longer goes back to its default when that changes.

## 1.24.0

- Your action buttons glow while they would give you a missing tracked buff (Blizzard's bars, Bartender4, Dominos). On by default.
- Return the favour (off by default): when someone buffs you (a group member, or someone you can see as your target, mouseover or nameplate), the next-buff key gives one of your buffs back to them, and chat tells you once.

## 1.23.1

- Marked as up to date for retail 12.1.7 and Titan Classic 3.80.2.

## 1.23.0

- World buffs: **Add world buffs** (or `/btrack world`) tracks your faction's Rend buff (Warchief's Blessing or Might of Stormwind) and Rallying Cry of the Dragonslayer, shown with the time left while you have them.
- **World buff alerts** (on by default): a raid warning when a herald announces a world buff ("Warchief's Blessing in about 6 seconds"), also when a guild member with Buff Tracker or Codex hears it in another city (since the 2026-12-09 hotfix the buffs reach every capital), and a chat line when one has 5 minutes left.

## 1.22.0

- Raid buffs: **Add raid buffs** on the options page (or `/btrack raid`) tracks a flask or elixir and a food buff that show only inside Onyxia's Lair, Hyjal Summit and the Barrow Deeps, plus Fire Protection (either potion) for Onyxia's Lair. Paladins who know Fire Resistance Aura get it for Onyxia's Lair too.
- The Flasks of Natural Accuracy, Aggression, Precision and Swiftness now also show in Hyjal Summit and the Barrow Deeps, where their extra bonus works.
- Zone rules show raid and dungeon names in your client's language.
- The Tylesser settings window lists the addons in one column, each with its icon and name.
- A tracked buff counts as on while you have its Greater or group version (Greater Blessing of Kings for Blessing of Kings, Arcane Brilliance for Arcane Intellect, Prayer of Fortitude, Gift of the Wild and the others), so the row and ready checks no longer call it missing.

## 1.21.0

- Themes: pick one of eight looks (Runestone, Hearthwood, Classic, Slate, Dusk, Obsidian, Onyx, Bronze) with **Theme** at the top of the Tylesser settings window. One theme for every Tylesser addon, the same as Codex's when Codex is installed; it shows after a reload.

## 1.20.0

- Each Edit Mode layout keeps its own place for the buff row: switch layouts and the row goes where you put it in that layout. A layout you haven't arranged yet uses the place you had before.

## 1.19.0

- Buff Tracker's windows (group consumables, restock, list sharing, conditions) and the Tylesser settings window work with a controller in gamepad mode: the cursor moves into a window when it opens and B closes it. The restock panel beside the vendor joins without taking the controller from the game.

## 1.18.1

- Tylesser settings window: the addon list is narrower: each addon is a small square icon tile, three to a row; an addon with sub-pages (Buff Tracker's Party buffs and Dispels, ...) has a +/- in its tile's corner that shows or hides them.

## 1.18.0

- Hold **Alt** and drag a corner of a window (Where buffs show, Group consumables, Restock, Share the tracked list) to make it bigger or smaller. Alt + right-click a corner gives it its normal size back; each window keeps its size.

## 1.17.0

- **Ready checks:** when a ready check starts, chat (and a short note under your icons) names the tracked buffs you're missing there and the ones that end within 5 minutes, or says you're all set. `/btrack ready` shows it any time. Option "Report at ready checks".
- **Your group's consumables:** `/btrack group` (or the button on the Party buffs page) lists who in your group has a flask or elixir and a food buff. Out of combat only.
- **Restock at vendors:** at a vendor that sells your reagents, the items your tracked buffs use or battleground supplies, a small panel shows how many you have and buys up to a target you set with - and +. Option "Restock panel at vendors".
- **Share your list:** "Export list" gives your tracked buffs (with their rules and zones) as a line of text; "Import list" replaces your list with one or adds what's new. Works between Buff Tracker and Codex.
- Tylesser settings window: each addon's row in the list shows only its icon (hover it for the name); sub-pages keep their names.

## 1.16.0

- **Items from your bags** in the list of buffs to add: pick an elixir, flask, scroll or other usable item and its buff is tracked with the item attached, so a click on the icon uses it. Food, bandages and weapon oils aren't offered (weapon oils have their own weapon enchant entries).
- **Items with rules of their own** (you can change them like any other rules):
  - Arcane Censer and Elemental Attractor: Magical Awareness, only in dungeons.
  - Against the Scourge (Eastern and Western Plaguelands, Stratholme, Scholomance, Naxxramas): Argent Dawn Commission and Lichbane (a click puts them on; worn anywhere else they say so, and the click puts back the trinket they replaced), Holy Mightstone, and Consecrated Sharpening Stone and Blessed Wizard Oil on your main hand (only their own enchant counts).
  - Flasks of Natural Accuracy, Aggression, Precision and Swiftness: only in Mount Hyjal, where their bonus works.
  - Westfall Stew in Westfall and Sweetpaw Jam in Mount Hyjal (their own Well Fed, not any other), and the Hoof-Shaped Foot Pedal in Desolace.
  - Seal of the Dawn: only in Naxxramas.
  - Battleground supplies (rations, bandages, draughts, battle standards): shown while you carry some, in the battleground where they work, so you remember to use them.
- **Only in these zones:** a new part of the "Where buffs show" window. **Add where I am** adds your zone (or the dungeon you're in), **Clear** removes them all. A buff with zones shows only there.

## 1.15.0

- Party buff buttons: in a party, or alone, they cast the single-target buff (Arcane Intellect, Power Word: Fortitude, Mark of the Wild...) and keep your reagents. The group spell (Arcane Brilliance, Prayer of Fortitude, Gift of the Wild...) is only used in a raid, as Greater Blessings already were.
- The X on the "Where buffs show" window closes it again.
- Where the game hides buffs (like in battlegrounds), a buff you cast there no longer stays as a "When missing" icon. While buffs are hidden, Buff Tracker can't tell whether one is missing, so it stops showing it as missing until it can read them again.

## 1.14.3

- Tylesser settings window: drag its bottom right corner to make it bigger, and each addon in its list shows its icon.

## 1.14.2

- Backspace works again in the options page's search box (it did nothing while the page was open; [#2](https://github.com/Tylesser/BuffTracker/issues/2)).

## 1.14.1

- No dispel button for **Mother's Milk**, the poison a Lower Blackrock Spire quest needs you to keep.

## 1.14.0

- **Paladins share their blessings**: paladins in your group who use Buff Tracker or Codex tell each other which blessing they give each class and member. The Party buffs page lists the other paladins' choices (the same one as yours in red), chat tells you once when two of you chose the same blessing, and with "every blessing" on a member's buttons leave out a blessing another paladin is giving them. When two of you chose the same one, the paladin whose name comes first in the alphabet keeps it. Untick **Share my blessings** to stop.
- **One key for the next missing buff**: pick a key on the options page (or put `/click BuffTrackerNextBuff` in a macro) and it casts the first missing buff of your icon row on you, or uses its item, like a click on its icon. Out of combat only.

## 1.13.0

- **Tylesser settings window**: the options now open in a window of their own with room for everything, every Tylesser addon you have listed on its left. Options > AddOns has one **Tylesser** entry that opens it.

## 1.12.0

- **In your language**: German, French, Spanish, Russian and Brazilian Portuguese game clients now show the addon in their language (other clients stay in English). Russian clients get the game's own font for headings, since the addon's fonts have no Cyrillic letters.
- **Other game languages**: party buff buttons, blessings, dispel buttons and "Add class basics" now work on German, French and other clients (they used the spells' English names, so no button showed).

## 1.11.1

- Dispels: **debuffs now show in combat too**. In a fight WoW Forever hides a debuff's name and type from addons, so no dispel button lit up and no icon appeared. Now the game is asked which debuffs you can remove: if you know one dispel, its button lights up as before (with the spell's icon) and an icon appears where no button was; if you know several, an icon with your dispel's icon shows (not clickable, since the game doesn't say which spell fits).

## 1.11.0

- New: **your group role in "Where buffs show"**. Show a tracked buff only as tank, healer or damage, or with no role set (where the game has group roles). A role change updates the row.

## 1.10.0

- New: **talents in "Where buffs show"**. Show a tracked buff only with your primary or your secondary talents (dual spec), on WoW Forever and the Classic versions. Switching talents updates the row.
- Party buttons, WoW Forever: a member with a **camp buff** (Boosted Stamina from a First Aid Kit, Boosted Intellect, Boosted Attack Power...) already has the class buff it stands in for, as the two don't stack, so no button offers that buff.

## 1.9.0

- New, optional: **warn me to remove a buff** that is on where its rules say no (tick it in the "Where buffs show" window). Its icon shows in red with "remove" under it, chat names it once, and a click on the icon removes it (out of combat). Off by default.

## 1.8.1

- Paladin blessings: the party buttons use Greater Blessings only in a raid. In a party (or alone) they cast the normal Blessing, which costs no Symbol of Kings.
- Fixed: a Lua error in a raid ("attempt to compare local 'same' (a secret boolean value)") while the party buttons read who cast a buff. When the game keeps the answer secret, the caster now counts as unknown.

## 1.8.0

- **Resurrect the dead.** When a party or raid member dies (and hasn't released), their buff buttons give way to one button with your class's resurrection spell (Resurrection, Redemption, Ancestral Spirit, Rebirth...): click it to raise them. It dims while someone else is already resurrecting them. Like every party button it appears out of combat. Untick **Resurrect the dead** on the Party buffs page to turn it off.

## 1.7.0

- **Choose where and when the row shows.** Click **Where the row shows** above the tracked list and tick the places (open world, cities and inns, dungeons, raids, battlegrounds and arenas), the group (solo, in a party, in a raid group) and the combat state (in and out of combat, only in combat, only out of combat) to show the icons in. For example: hidden in dungeons and raids, but shown in a party out in the world. A buff can have its own rules: click **Where** under it (its button turns green). While you move the row, every icon shows.

## 1.6.1

- **Blessings:** a party member with another paladin's blessing now gets your blessing button again. Before, another paladin's blessing could be taken for yours, and then no blessing button showed at all.

## 1.6.0

- **Dispel icons in combat:** the game doesn't let addons add clickable buttons during a fight, so a debuff you can remove that shows up in combat now gets a plain icon in the button's place instead, next to the party frame, in the corner of the raid frame, or under your icon row. It takes no clicks, so a click there reaches the frame under it. The empty spots that used to be made as combat started are gone. Dispel buttons now work in raids too (out of combat, like the buff buttons). New setting **Show dispel icons in combat** on the Dispels page, on by default.
- **Tracking buffs:** Find Minerals, Find Herbs and the other tracking abilities now count as active when they're on, and clicking their icon turns them on. Before, they always showed as missing and the click did nothing.

## 1.5.0

- **Dispel buttons:** when a party member has a debuff you can remove, like a poison or a curse, a button with its icon appears next to their party frame. Click it to cast your dispel on them. The same buttons for your own debuffs sit under your icon row.
- They follow the spells you know: a paladin with Purify gets Poison and Disease, and Magic too once they learn Cleanse. Works for paladins, priests, druids, shamans and mages, and from Mists of Pandaria on for every class with a dispel.
- They also work in combat: as a fight starts each member gets an empty spot for your dispels, which shows the debuff as soon as one you can remove appears.
- A new **Dispels** options page (`/btrack dispel`) turns the party and personal buttons on or off and lists your dispels.

## 1.4.0

- **Consumables:** click an icon to use an item. Items you wear, like trinkets, aren't offered, as a click would equip them. A buff you don't have the spell for, like an elixir or a scroll, uses the bag item of the same name. You can also choose the item yourself for any tracked buff on the options page (for example a food for Well Fed), or with `/btrack item <buff> = <item>`. The icon shows how many you have left.
- **Weapon enchants:** track your main-hand and off-hand weapon enchant (oils, poisons, sharpening stones), and click the icon to put your chosen item on that weapon.
- **Alert:** tick Alert under a tracked buff to hear a sound and see its icon flash when it drops during combat.
- **Raids:** the buff buttons now work for every raid member: small buttons in the top right corner of each raid frame. They hide during combat, so they never catch a click meant for healing. Turn them off with "Buttons on raid frames" on the Party buffs page.
- **Low reagent warning:** a chat message when a reagent of your group buffs (Arcane Powder, candles, Wild Berries and the like, Symbol of Kings) goes down to 5 or fewer, and the count shows in orange in the button tooltip. Set the number, or turn it off, on the Party buffs page.
- The reagents match your game version: Wild Quillvine on TBC, Wild Spineleaf and Devout Candle on Wrath, and none from Mists of Pandaria on.
- **Class basics:** a button on the options page (and `/btrack basics`) tracks the basic buffs of your class that you know, like Arcane Intellect and your best armor for mages.
- Buff Tracker is in the addon menu by the minimap, on clients that have it.

## 1.3.1

- A **More addons** button on the options page, and the feedback window points to tylesser.com for the other Tylesser addons.

## 1.3.0

- A Feedback button on the options page and a `/btrack feedback` command: they show the link to tylesser.com/feedback, where you can report a bug or suggest an idea.
- Icons can be shown as circles: the Shape button on the options page switches the icon row and the party buttons between squares and circles.
- The icon row can be moved in Edit Mode: while Edit Mode is open it shows all tracked icons and can be dragged.
- Click an icon in the row to cast that buff on yourself, for buffs you know the spell for. Works out of combat; can be turned off on the options page.
- Paladins: when a party member has no blessing, or another paladin already gave them the chosen one, a button shows for each blessing they're missing. On by default; turn it off on the Party buffs page.
- Up to 8 buttons per party member (was 4), to make room for the blessings.

## 1.2.0

- Party buff buttons hide for members farther than 60 yards. Closer members keep them, red while out of spell range. The distance can be set to 30, 40, 60, 80 or 100 yards, or turned off.
- `/btrack debug` also shows how far each member is.

## 1.1.0

- Party buff buttons now work with FlareUI, and with the party frames of most other unit frame addons.
- "Also show buffs that end within" is now on by default, and its time can be set: 10 sec, 30 sec, 1 min, 2 min or 5 min.
- `/btrack debug` shows what the party buttons see, for bug reports.

## 1.0.0

- First version.
- The Tylesser look shared by all Tylesser addons: stone and gold options pages, and icons and party buttons with gold borders (ruby when a buff is missing).
- Choose the buffs to track from the buffs on you or your spellbook, or by typing a name or spell ID.
- A row of icons at the top of the screen, which you can move, with time left and stacks. Each buff shows only when missing (the default), only when active, or always.
- The tracked list, position and icon size are saved per character.
- Party buff buttons: next to each party frame, a button for every group buff the member is missing. Click it to cast the buff on them.
- The group spell is used when you can cast it, otherwise the single-target spell (for example Arcane Brilliance without Arcane Powder becomes Arcane Intellect).
- Paladins choose a blessing per class and per party member.
- "Party buffs" options page: turn each group buff on or off, and optionally show buffs that end within a minute.
- Slash commands: `/btrack`, with `party`, `add`, `remove`, `list`, `lock`, `unlock` and `reset`.
