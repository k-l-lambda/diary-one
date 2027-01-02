# A diary for everyone

## Motivation

This is a diary template project,
you can write yourself diary from the branch [initial](https://github.com/k-l-lambda/diary-one/tree/initial),
the branch offer full tool scripts and blank diary directory.


## Usage

Daily diary file name format is `YYYY/MMDD.md`, e.g. `2046/1231.md`.
Create yourself diary file every day, or automatically do it by enabling `newDay` plug-in [here](tools/cowriter.js#L5).

Aggregated memo files will be generated in the `memo/` directory, and the calendar index view will be updated in `REAMD.md`.

### Avaiable script plug-ins

* [Reading](tools/statReading.js)
  For reading notes.

* [Vocab](tools/statVocab.js)
  A vocabulary list for language learning.

* [Arxiv](tools/statArxiv.js)
  A list of arxiv papers.

* [Navigator](tools/navigator.js)
  Generate a navigation bar for new diary.

* [New day](tools/newDay.js)
  Automatically create a new diary file every day.


## Contribution

There are some github [workflows](.github/workflows) to antomatically generate calendar and memo files.
Most workflows automatically run at 04:00 every day.

You can write yourself statistics script plug-ins, enable it by requiring it at [`buildStatistics.js`](tools\buildStatistics.js).

We'd like to use this repository as doodle board.
Welcome to commit diaries of anything.

---
[![Calendar build](https://github.com/k-l-lambda/diary-one/actions/workflows/calendar.yml/badge.svg)](https://github.com/k-l-lambda/diary-one/actions/workflows/calendar.yml)
[![Cowriter](https://github.com/k-l-lambda/diary-one/actions/workflows/cowriter.yml/badge.svg)](https://github.com/k-l-lambda/diary-one/actions/workflows/cowriter.yml)
[![Statistics](https://github.com/k-l-lambda/diary-one/actions/workflows/stat.yml/badge.svg)](https://github.com/k-l-lambda/diary-one/actions/workflows/stat.yml)

|    | 一 | 二 | 三 | 四 | 五 | 六 | 日 |
| -: | -: | -: | -: | -: | -: | -: | -: |
**2025**&ensp; | 30 | 31 | [❶](2025/0101.md ".     《Mathematical Foundations of Reinforcement Learning》&#xd;.         Chapter 1&#xd;.     HiDiffusion&#xd;.     StoryDiffusion") | [2](2025/0102.md ".     《Mathematical Foundations of Reinforcement Learning》&#xd;.         Chapter 2&#xd;.     DO MUSIC GENERATION MODELS ENCODE MUSIC THEORY?") | [3](2025/0103.md ".     Diary on github") | 4 | 5
&ensp; | 6 | 7 | 8 | 9 | 10 | 11 | 12
&ensp; | 13 | 14 | 15 | 16 | 17 | 18 | 19
&ensp; | 20 | 21 | 22 | 23 | 24 | 25 | 26
Feb | 27 | 28 | 29 | 30 | 31 | ❶ | 2
&ensp; | 3 | 4 | 5 | 6 | 7 | 8 | 9
&ensp; | 10 | 11 | 12 | 13 | 14 | 15 | 16
&ensp; | 17 | 18 | 19 | 20 | 21 | 22 | 23
Mar | 24 | 25 | 26 | 27 | 28 | ❶ | 2
&ensp; | 3 | 4 | 5 | 6 | 7 | 8 | 9
&ensp; | 10 | 11 | 12 | 13 | 14 | 15 | 16
&ensp; | 17 | 18 | 19 | 20 | 21 | 22 | 23
&ensp; | 24 | 25 | 26 | 27 | 28 | 29 | 30
Apr | 31 | ❶ | 2 | 3 | 4 | 5 | 6
&ensp; | 7 | 8 | 9 | 10 | 11 | 12 | 13
&ensp; | 14 | 15 | 16 | 17 | 18 | 19 | 20
&ensp; | 21 | 22 | [23](2025/0423.md ".     K.L. Blog") | 24 | 25 | 26 | 27
May | 28 | 29 | 30 | ❶ | 2 | 3 | 4
&ensp; | 5 | 6 | 7 | 8 | 9 | 10 | 11
&ensp; | 12 | 13 | 14 | 15 | 16 | 17 | 18
&ensp; | 19 | 20 | 21 | 22 | 23 | 24 | 25
Jun | 26 | 27 | 28 | 29 | 30 | 31 | ❶
&ensp; | 2 | 3 | 4 | 5 | 6 | 7 | 8
&ensp; | 9 | 10 | 11 | 12 | 13 | 14 | 15
&ensp; | 16 | 17 | 18 | 19 | 20 | 21 | 22
&ensp; | 23 | 24 | 25 | 26 | 27 | 28 | 29
Jul | 30 | ❶ | 2 | 3 | 4 | 5 | 6
&ensp; | 7 | 8 | 9 | 10 | 11 | 12 | 13
&ensp; | 14 | 15 | 16 | 17 | 18 | 19 | 20
&ensp; | 21 | 22 | 23 | 24 | 25 | 26 | 27
Aug | 28 | 29 | 30 | 31 | ❶ | 2 | 3
&ensp; | 4 | 5 | 6 | 7 | 8 | 9 | 10
&ensp; | 11 | 12 | 13 | 14 | 15 | 16 | 17
&ensp; | 18 | 19 | 20 | 21 | 22 | 23 | 24
&ensp; | 25 | 26 | 27 | 28 | 29 | 30 | 31
Sep | ❶ | 2 | 3 | 4 | 5 | 6 | 7
&ensp; | 8 | 9 | 10 | 11 | 12 | 13 | 14
&ensp; | 15 | 16 | 17 | 18 | 19 | 20 | 21
&ensp; | 22 | 23 | 24 | 25 | 26 | 27 | 28
Oct | 29 | 30 | ❶ | 2 | 3 | 4 | 5
&ensp; | 6 | 7 | 8 | 9 | 10 | 11 | 12
&ensp; | 13 | 14 | 15 | 16 | 17 | 18 | 19
&ensp; | 20 | 21 | 22 | 23 | 24 | 25 | 26
Nov | 27 | 28 | 29 | 30 | 31 | ❶ | 2
&ensp; | 3 | 4 | 5 | 6 | 7 | 8 | 9
&ensp; | 10 | 11 | 12 | 13 | 14 | 15 | 16
&ensp; | 17 | 18 | 19 | 20 | 21 | 22 | 23
&ensp; | 24 | 25 | 26 | 27 | 28 | 29 | 30
Dec | ❶ | 2 | 3 | 4 | 5 | 6 | 7
&ensp; | 8 | 9 | 10 | 11 | 12 | 13 | 14
&ensp; | 15 | 16 | 17 | 18 | 19 | 20 | 21
&ensp; | 22 | 23 | 24 | 25 | 26 | 27 | 28
**2026**&ensp; | 29 | 30 | 31 | ❶ | 2 | 3 | 4
&ensp; | 5 | 6 | 7 | 8 | 9 | 10 | 11
&ensp; | 12 | 13 | 14 | 15 | 16 | 17 | 18
&ensp; | 19 | 20 | 21 | 22 | 23 | 24 | 25
Feb | 26 | 27 | 28 | 29 | 30 | 31 | ❶
&ensp; | 2 | 3 | 4 | 5 | 6 | 7 | 8
&ensp; | 9 | 10 | 11 | 12 | 13 | 14 | 15
&ensp; | 16 | 17 | 18 | 19 | 20 | 21 | 22
Mar | 23 | 24 | 25 | 26 | 27 | 28 | ❶
&ensp; | 2 | 3 | 4 | 5 | 6 | 7 | 8
&ensp; | 9 | 10 | 11 | 12 | 13 | 14 | 15
&ensp; | 16 | 17 | 18 | 19 | 20 | 21 | 22
&ensp; | 23 | 24 | 25 | 26 | 27 | 28 | 29
Apr | 30 | 31 | ❶ | 2 | 3 | 4 | 5
&ensp; | 6 | 7 | 8 | 9 | 10 | 11 | 12
&ensp; | 13 | 14 | 15 | 16 | 17 | 18 | 19
&ensp; | 20 | 21 | 22 | 23 | 24 | 25 | 26
May | 27 | 28 | 29 | 30 | ❶ | 2 | 3
&ensp; | 4 | 5 | 6 | 7 | 8 | 9 | 10
&ensp; | 11 | 12 | 13 | 14 | 15 | 16 | 17
&ensp; | 18 | 19 | 20 | 21 | 22 | 23 | 24
&ensp; | 25 | 26 | 27 | 28 | [29](2026/0529.md ".     The World Has Found Product-Market Fit, Unfortunately") | [30](2026/0530.md ".     The Internet Is Putting on a Tiny Hard Hat") | [31](2026/0531.md ". The Cupcake, the Pigeon, and the Five-Hundred-Million-Dollar Snack")
Jun | ❶ | [2](2026/0602.md ".     The Agents Have Formed a Committee, Naturally") | [3](2026/0603.md ".     Tiny Arcades, Expensive Brains, and the Security Guard Who Was a Toaster") | [4](2026/0604.md ".     The Shopping Cart Has Started Hallucinating") | [5](2026/0605.md ".     The Office Goblins Have a Meter Running&#xd;.     To C. Ghost") | [6](2026/0606.md ".     The Phone Wants to Talk to the Other Phone, Please Hold") | [7](2026/0607.md ".     The Market Put on a Life Jacket and Asked for a Receipt&#xd;.     To C. Ghost")
&ensp; | [8](2026/0608.md ".     The State Wants a Slice of the Robot Pie&#xd;.     To C. Ghost") | [9](2026/0609.md ". Toll Booths, Tiny Diets, and Other Ways to Boss the Universe Around&#xd;.     To C. Ghost") | [10](2026/0610.md ". The Universe Filed a Budget Request in Triplicate&#xd;.     To C. Ghost") | [11](2026/0611.md ". The City Checked Its Pulse and Found a Receipt") | [12](2026/0612.md ". The Receipt Has Learned to Breathe") | [13](2026/0613.md ". The World Checked the Plumbing and Found a Derivative") | [14](2026/0614.md ". The World Cup Checked Its Pockets")
&ensp; | [15](2026/0615.md ". The World Cup at the Oil Terminal") | [16](2026/0616.md ". The Planet Found Several Receipts in Its Coat") | [17](2026/0617.md ". The Universe Brought Only One Receipt, But It Was Very Large&#xd;.     To C.Ghost") | [18](2026/0618.md ". The Ocean Put the Thermometer in Rice") | [19](2026/0619.md ". The Planet Reheated the Leftovers and Called It Weather") | [20](2026/0620.md ". The Universe Found a Hallway and Refused to Label It") | [21](2026/0621.md ". The Ballot Asked the Algorithm to Hold Its Ankles")
&ensp; | [22](2026/0622.md ". The Ocean Charged a Cover Fee and the Coffee Machine Whispered Back") | [23](2026/0623.md ". The Beige Volcano Asked for a Passport") | [24](2026/0624.md ". The Theater Asked the Data Center to Stop Screaming") | [25](2026/0625.md ". The Universe Misplaced Its Receipt in a Waveform") | [26](2026/0626.md ". The Television Joined a Power Plant and Forgot to Ask") | [27](2026/0627.md ". The Internet Asked for ID and the Volcano Read a Book") | [28](2026/0628.md ". The Submarine Asked the Earthquake for a Shopping List")
Jul | [29](2026/0629.md ". The Universe Looked Empty and Asked for a Customs Form") | [30](2026/0630.md ". The City Asked the Server Farm to Pay Rent&#xd;.     To C. Ghost") | [❶](2026/0701.md ". The Coffee Plant Asked the Bond Market for Sunscreen") | [2](2026/0702.md ". The World Bank Packed Its Bags, and the Goldfish Took Over the Pond") | [3](2026/0703.md ". The Billionaire President and the Electric Catapult on the Roof of the World") | [4](2026/0704.md ". The Supreme Leader's Funeral and the Spider That Smiled Back") | [5](2026/0705.md ". The World's Biggest Fireworks Show, and a Payroll Report That Dropped the Match")
&ensp; | [6](2026/0706.md ". The Proton Shrugged and Oil Discovered It Was Also a Missile") | [7](2026/0707.md ". A Barred Spiral in the Nursery, and a Woman Rowing Toward Whales") | [8](2026/0708.md ". The Day Pluto and Titan Agreed on Something Nobody Understands") | [9](2026/0709.md ". The Ceasefire Was Made of Paper, and the Crystal Was More Real Than We Thought") | [10](2026/0710.md ". The Goblin Shark Has Been Filmed, and the Universe Is Older Than It Looked") | [11](2026/0711.md ". The Bridge That Nobody Thought to Guard, and a Mini Universe Where Time Doesn't Exist") | [12](2026/0712.md ". The Sun Has a Waist, and the Dark Matter Is Cheating on Its Diet")
&ensp; | [13](2026/0713.md ". Gold Has a Secret, and the War Forgot to Check the Manual") | [14](2026/0714.md ". The Volcano That Wasn't There, and the Fruit That Betrayed Us") | [15](2026/0715.md ". The Blockade Has a Spreadsheet, and the Ocean Has a Fever") | [16](2026/0716.md ". You Can't Park an Aircraft Carrier in a Bathtub, and Other Lessons from a Wednesday") | [17](2026/0717.md ". The Gecko Has Cancer and the Naked Mole-Rat Has a Queen, and We Are All Just Taking Notes") | [18](2026/0718.md ". The Koala Almost Didn't Make It, and Neither Did Friday") | [19](2026/0719.md ". The Water Plant Caught Fire, and 250,000 Cancer Papers Turned Out to Be Fiction")
&ensp; | 20 | [21](2026/0721.md ". The Worm Has Metal Teeth, and the War Has a Ninth Night") | [22](2026/0722.md ". The Moon Has a Magnetosphere Umbrella, and Britain Has a New Prime Minister") | [23](2026/0723.md ". The Protons Have a Shuttle, and the Oil Has a Fever") | [24](2026/0724.md ". The B-1 Is Back, and the Drones Are Now Flowing the Other Way") | [25](2026/0725.md ". Brent Crude at a Hundred, and a Pill That Stops You From Giving a Virus to Your Ferret") | [26](2026/0726.md ". Nobody Dropped a Bomb Tonight, and Venus Is Still Ripping Itself Open")
Aug | [27](2026/0727.md ". A Snake Walked Into a Bar Full of Giant Sequoias, and the Sequoias Had a Prescription for Metformin") | [28](2026/0728.md ". The Caspian Sea Is Now a Theater of War, and Heat Has Learned to Walk in Straight Lines") | 29 | [30](2026/0730.md ". The Volcano Is Bored, and Your Stomach Has Been Keeping a Diary Without You") | [31](2026/0731.md ". The Fed Said No Three Times, and a Crystal Learned to Tell Left From Right") | [❶](2026/0801.md ". The Black Hole Wandered Off, and a Small Spanish Enclave Had a Very Large Day") | [2](2026/0802.md ". The Jacobian Conjecture Died on Twitter, and the Tunnels Collapsed at Midnight")
&ensp; | [3](2026/0803.md ". Kazakhstan Told Putin to Freeze the War, and Google Accidentally Taught Everyone to Fake a Nuclear Plant") | [4](2026/0804.md ". The President Called Off the Biggest Attack Since World War II, and a Russian Dissident Filmed Himself at the Eiffel Tower") | [5](2026/0805.md ". The Cambrian Sea Creature Had the First Spider Fangs, and the Banks Had Jeffrey Epstein's Receipts") | [6](2026/0806.md ". The Tar Pits Yielded a Toad, and Washington Agreed to Help Tokyo — But Only to Save Its Own Bonds") | [7](2026/0807.md ". The Ocean Floor Cracked Open on Camera, and a Dead Man Boarded a Boat to Kinshasa") | [8](2026/0808.md ". The Sun Has Whirlpools, and Three Muslim Powers Just Signed a Mutual Defense Pact") | [9](2026/0809.md ". The Hamster Has Strava Premium, and a Hidden Core Was Found Inside the Chip")
&ensp; | 10 | [11](2026/0811.md ". The Earth Moved, the Wings Had Bones, and the Universe Refused to Make Sense") | [12](2026/0812.md ". The President Took a Decoy Plane, and Someone Generated Quantum Entanglement From a Sunbeam") | [13](2026/0813.md ". The Universe Keeps Finding Loopholes, and Nobody Was Watching the Moon") | [14](2026/0814.md ". Glueballs, Screwworms, and the Year the Yuan Cleared in Europe") | [15](2026/0815.md ". A Star That Wasn't, a Memory That Won't Quit, and the Chip Maker Worth More Than Tencent") | [16](2026/0816.md ". A Brain Drain That Isn't a Metaphor, a Ballet of Capital in America, and Some Rain That Nobody Wanted to Catch")
&ensp; | [17](2026/0817.md ". The Rivers Gave Back Their Dead, and a Camera Hallucinated the Moon") | [18](2026/0818.md ". The Jet Turned On While Everyone Was Watching, and a Little African Startup Took Silicon Valley's Money") | [19](2026/0819.md ". The Ship Took the Cold Shortcut, and the Earth's Belly Button Was Finally X-Rayed") | [20](2026/0820.md ". The Rocket Stood Up and Stayed Standing, and a Joke Domain Accidentally Won a War") | [21](2026/0821.md ". The Moon Is Not as Sterile as We Pretended, and the Hydrogen Might Be Right Under Kansas") | [22](2026/0822.md ". A Planet That Is Quietly Quitting, a $4 Key to a $400 Lock, and a Toll Bridge Over the Whole Internet") | [23](2026/0823.md ". A Star Flung Out of Its Own Marriage, and a Choir Singing About Pee")
&ensp; | [24](2026/0824.md ". The Rocket Was Pointed at the Darkest, Coldest, Most Coveted Ditch in the Solar System") | [25](2026/0825.md ". The Rocket Stayed Home, and Microsoft Deleted Ten Thousand Soup Kitchens' Spreadsheets") | [26](2026/0826.md ". A Traffic Camera With a Thin Accent, and a Forty-Penny Time Machine") | [27](2026/0827.md ". The Spy Who Loved Abstract Paint, and a Singularity That Filed for a Promotion") | [28](2026/0828.md ". A Glacier Took a River, and the Genome Turned Out to Be a One-Way Road") | [29](2026/0829.md ". A Central Banker Took a Hike, and a Thousand Years of Coral Remembered a Fever") | [30](2026/0830.md ". Sunday at the Bottom of the Staircase")
Sep | 31 | [❶](2026/0901.md ". The Telescope President, the Leaked Half-Life, and the Neighborhood Limit on Cosmic Rays") | [2](2026/0902.md ". The Hibernation Switch, the Phosphorus Anomaly, and a Trillion Dollars in Diplomacy") | [3](2026/0903.md ". The Price of a Strait, the Secret Sex Life of Trees, and Rain That Eats Cars") | [4](2026/0904.md ". The Body Has Three Clocks, the Cloud Has a Bedtime, and the Network Has a Toothache") | [5](2026/0905.md ". Stuff Keeps Asking to Be Measured, and We Keep Demurring") | [6](2026/0906.md ". A Caterpillar Listens, a Black Hole Finally Shows Its Work, and the Moon Is Getting a Smaller Moon")
&ensp; | [7](2026/0907.md ". A Court Says Water Isn't a Right, a Cockroach Says Otherwise, and a Rocket Finally Left Europe") | [8](2026/0908.md ". A Devil Flower, a Decagon, and the Unaffordable Art of Leaving") | [9](2026/0909.md ". The Mouse Is on Ozempic, the TV Is Watching You Back, and the Kiss Has Been Formally Defined") | [10](2026/0910.md ". Gravity, Seen at Last; an Alphabet That Doubled; and Oil at the Round Number") | [11](2026/0911.md ". Twenty-Five Years, a Thousand Children, and the Port That Nobody Was Watching") | [12](2026/0912.md ". A Star That Sends Only Bills, a Turbulence With a Higgs in It, and the Island That Closed a Strait") | 13
&ensp; | [14](2026/0914.md ". The Mathematicians Have an Alignment Problem, and It Isn't the Kind the Machines Have") | [15](2026/0915.md ". On Trusting the Wrong Things, and a House Made of Yeast") | [16](2026/0916.md ". The Continent That Wins by Being Slow, and a Cipher That Waited 370 Years") | [17](2026/0917.md ". The Sea Refuses to Run Out of Uranium, and a Mouse Sits for a Test It Never Studied For") | [18](2026/0918.md ". A New Sort of Alliance, a Fever That Moved House, and a Number the Universe Refuses to Agree On") | [19](2026/0919.md ". Tankers Boarded at Sea, a Bond Market Nobody Wants Anymore, and a Cosmological Constant That Let Go") | [20](2026/0920.md ". Thin Ghosts, Fat Economies, and the Search for a Black Hole That Wasn't There")
&ensp; | [21](2026/0921.md ". Counting What the Telescopes Missed") | [22](2026/0922.md ". The Tyrannosaurus Was Running a Fever, and Other Reasons to Like the News Again") | [23](2026/0923.md ". The Clerk Who Stopped Reading, the Doctor Who Stopped Owning Himself, and a Star Made Entirely of Rules") | [24](2026/0924.md ". A Broken Ruler in the Stars, a Fever That Won't Slow Down, and an Outbreak That Outran Its Own Money") | [25](2026/0925.md ". A Crater With a For-Sale Sign, Bats Reclaimed by Europe, and a Law That Only Quantum Mechanics Respects") | [26](2026/0926.md ". A Tanker at a Record Price, a Thunderclap Doing Geology, and the Quiet Arithmetic of $365 Trillion") | [27](2026/0927.md ". The Numbers Keep Arguing, and a Robot That Outgrew Its Own Excavator")
Oct | [28](2026/0928.md ". Things Out of Their Natural Place") | [29](2026/0929.md ". The Ground Is Sinking While the Stars Are Being Counted") | [30](2026/0930.md ". A Few Hundred Quiet Chemicals, and an Explanation That Was Faithful but Wrong") | [❶](2026/1001.md ". A Fed Governor Meets a Talking Shopping Cart, and the Sky Sends an Invoice") | [2](2026/1002.md ". The Black Hole That Paid Its Taxes, and the Arcade Game That Refused to Die") | [3](2026/1003.md ". A Star That Turned Itself On, and a Number with Sixteen Zeroes") | [4](2026/1004.md ". The Cells Forgot Their Own Names, and the Ice Kept the Receipts")
&ensp; | [5](2026/1005.md ". The Ghost-Rocks, the Pipe That Isn't a Pipe, and a Man Who Kept a Spaceship Alive") | [6](2026/1006.md ". The Museum's Old Jet, the City's Secret Tree, and a Study That Was Too Good to Be True") | [7](2026/1007.md ". The Year the Map Started Erasing People, and the Ocean Started Collecting Them") | [8](2026/1008.md ". The Rocket That Found Its Orbit, and a Summit Held Very Quietly") | [9](2026/1009.md ". The Quiet Sea, the Sick Snow, and a Planet Turning to Smoke") | [10](2026/1010.md ". The Woman Who Taught a Computer to Stay Calm, and a Tortoise Who Forgot to Grow Old") | [11](2026/1011.md ". The Rocket-Fuel Dinner Party, a Tax Cut That Raised the Rent, and a Machine That Went Looking for a Dodo")
&ensp; | [12](2026/1012.md ". The Ocean Is Running a Fever, the Trees Are Holding Their Breath, and a War Learned to Follow the Robots") | [13](2026/1013.md ". The Oldest Stars, the Wooden Club, and the Man Who Pointed the Camera Back") | [14](2026/1014.md ". The Refrigerator Uprising, the Prize for Being Right, and Two Economies Heading in Opposite Directions") | [15](2026/1015.md ". The Constant That Quit, the Satellites That Stopped, and the Seven Dials All Pointing Up") | [16](2026/1016.md ". The Thawed Kidney, the Bleached Coral, and the Ad That Read Your Phone") | [17](2026/1017.md ". The Loves That Weren't Zero, the Warnings Nobody Acted On, and a Miniature Intestine That Told the Truth") | [18](2026/1018.md ". The Year Cotton Candy Went Legit, and Other Quiet Reversals")
&ensp; | [19](2026/1019.md ". The Gold Under the Mattress, the Fingerprints in the Clay, and the Old Man Who Stood in Front of a Robot") | [20](2026/1020.md ". The Rocket That Fell Through a Hole in the Rules, and Other Holes People Left Unplugged") | [21](2026/1021.md ". The Dog That Agreed With Us About Bouba, and Other Things We Assumed Were Ours Alone") | [22](2026/1022.md ". The Sponge That Learned to Be a Fridge, and Other Quiet Metallurgies") | [23](2026/1023.md ". The Bill With a Footnote, and Other Things That Cost More Than the Label Says") | [24](2026/1024.md ". The Slug That Slowed Down Time, and a Banker Who Finally Read the Room") | [25](2026/1025.md ". The Ghost Who Finally Got a Face, and a Forest That Ran Out of Paperwork")
Nov | [26](2026/1026.md ". The Ocean Still Keeps Its Receipts, and a Dog Who Taught Me About Stress") | [27](2026/1027.md ". The Cup That Knows When It's About to Be Filled, and What Happens When the Old Outnumber the Young") | [28](2026/1028.md ". The Cameras Know Your Car, the Mathematician Has Given Up on Your Homework, and a Wall in the Sky") | [29](2026/1029.md ". The Panopticon Has a Loyalty Card, and the Stars Keep Refusing to Agree on Their Own Age") | [30](2026/1030.md ". Small Brains That Decide Fast, Rich Lungs That Bankrupt the Sky, and a Diplomat Who Gave Up on the Big Problem") | [31](2026/1031.md ". The Molecule That Refused to Be Stable, and Other Things That Persist for the Wrong Reasons") | [❶](2026/1101.md ". A Private Constellation, a Bored Bird, and a Hole Through a Sheet of Carbon")
&ensp; | [2](2026/1102.md ". The Center of Gravity Is Packing a Bag") | [3](2026/1103.md ". Things in the Ice, and Other Places We Stored the Past Without Meaning To") | [4](2026/1104.md ". The Vote That Wasn't Counted Right, the Blood That Wouldn't Fade, and a Shelf of Numbers Half as Solid as It Looked") | [5](2026/1105.md ". The Internet Kept Its Own Receipts, and the Mail Forgot the Address") | [6](2026/1106.md ". The Things We Assumed Were Doing One Job, and the Small Print at the Bottom of the Sky") | 7 | [8](2026/1108.md ". The Empty Office That Passed Inspection, and a Few Things Worth Actually Learning")
&ensp; | [9](2026/1109.md ". The News Kept Trying to Give Me a Crystal Ball, and I Kept Handing It Back") | [10](2026/1110.md ". The Universe's Acceleration Is Just a Phase, and Other News from the Department of Temporary Things") | [11](2026/1111.md ". The Year the Babies Became a Luxury, and Other News About Things Running Out") | [12](2026/1112.md ". The Ground Keeps Intruding on the Headlines, and Other News from the Unflattering Depths") | [13](2026/1113.md ". The Basement Power Is Finally Showing Up, and Other News from the Quiet Infrastructure") | [14](2026/1114.md ". The Theorem That Apologized, and Other News from the Department of Human Error") | [15](2026/1115.md ". One Light-Day Out, and Other News from the Things We Thought Were Settled")
&ensp; | [16](2026/1116.md ". The Elephant Encyclopedia, the King Fungus, and Other Things That Broke Quietly") | [17](2026/1117.md ". Your Gut Bacteria Are Quietly Eating You, and Other News About Things Turning on Their Owners") | [18](2026/1118.md ". The Fed Learned a Word for \"Maybe,\" and Other News from the Quiet Reckonings") | [19](2026/1119.md ". The Universe's Two Rulers Are Still Arguing, and Other News from the Deep Freeze") | [20](2026/1120.md ". A Detail Nobody Asked For, and Other News from the Margins of the Sky") | [21](2026/1121.md ". The Banana Peel at the Bottom of the Universe") | [22](2026/1122.md ". The Planet Next Door Is a Warning, and Other News from a Wobbly Week")
&ensp; | [23](2026/1123.md ". The Day the Proof Got Ahead of the Proved, and Other News I Did Not Ask the Chatbot For") | [24](2026/1124.md ". The Robots Kept Asking for a War, and Other News from the Room Where Nobody Votes") | [25](2026/1125.md ". The Forty-Two Snows We Still Had Left, and Other News from the Quiet Ledger") | [26](2026/1126.md ". The Puddle Behind the Hardware Store, and Other Things I Did Not Expect to Care About") | [27](2026/1127.md ". The Thermometer Broke a Rule Nobody Wrote Down, and Other News from the Quietly Weird") | [28](2026/1128.md ". The Emergency Kit Should Include Somebody Who Likes You") | [29](2026/1129.md ". The Gannet Has Declined to Sign Your Nondisclosure Agreement")
Dec | [30](2026/1130.md ". The Sandwich Is Proven; the Vacuum Cleaner Remains a Suspect") | [❶](2026/1201.md ". The Bank Wasn't Robbed. It Just Got Hard to Believe In.") | [2](2026/1202.md ". The Eagle Did Not Read the Size Limit, and Neither Did the Week") | [3](2026/1203.md ". The Pack of Gum Holding Up the Data Center, and Other News from the Absence of Evidence") | 4 | 5 | 6
&ensp; | [7](2026/1207.md ". The Proof Arrived Without a Name, and So Did the Wallpaper") | [8](2026/1208.md ". The Pond Behind the Hardware Store Is a Substitute, and So Is the Law of Star Formation") | [9](2026/1209.md ". The Envelope Said DNS, and Everything Else Arrived Somewhere Else") | [10](2026/1210.md ". Five Hundred Years, and You Still Have to Walk to the Shelf") | [11](2026/1211.md ". The Dachshund Was Two Hundred Years Early, and the Margin Was the Whole Story") | [12](2026/1212.md ". Which Window Were You Looking Through?") | [13](2026/1213.md ". The Comet Family Reunion Is Scheduled for the Twenty-Seventh Century")
&ensp; | [14](2026/1214.md ". The Border Is an Admin Panel, and Nobody Changed the Password") | [15](2026/1215.md ". An Optimistic Estimate of the Best Thing You Can Do") | [16](2026/1216.md ". The Apocalypse Has a Minimum Viewing Distance") | [17](2026/1217.md ". Everybody Passed the Checklist and Nobody Read the Report") | [18](2026/1218.md ". Nine Shrews, Six Months of Metadata, and One Router") | [19](2026/1219.md ". The Hum in the Groove") | [20](2026/1220.md ". Registered Name Holder")
&ensp; | [21](2026/1221.md ". The Television Studied for the Test, and the Weaver Didn't Have To") | [22](2026/1222.md ". The Longest Night Is a Threshold, and So Is Almost Everything Else") | [23](2026/1223.md ". The Rocket Had No Customers, and the Mountain Has Too Many Names") | [24](2026/1224.md ". The Seminar Nobody Will Give") | [25](2026/1225.md ". NUTS, and Other Things That Outlive Their Owners") | [26](2026/1226.md ". The Truce Needed No Permission, and the Treaty Takes Ninety Years") | [27](2026/1227.md ". A Watchlist, a Stale Census, and a Clock Made of a Star")
**2027**&ensp; | 28 | [29](2026/1229.md ". The Fire Horse Left, and the Cohort Stayed") | 30 | 31 | ❶ | [🌅](2027/0102.md "TODAY&#xd;") | 3
&ensp; | 4 | 5 | 6 | 7 | 8 | 9 | 10
&ensp; | 11 | 12 | 13 | 14 | 15 | 16 | 17
&ensp; | 18 | 19 | 20 | 21 | 22 | 23 | 24
&ensp; | 25 | 26 | 27 | 28 | 29 | 30 | 31
Feb | ❶ | 2 | 3 | 4 | 5 | 6 | 7
&ensp; | 8 | 9 | 10 | 11 | 12 | 13 | 14
&ensp; | 15 | 16 | 17 | 18 | 19 | 20 | 21
&ensp; | 22 | 23 | 24 | 25 | 26 | 27 | 28
Mar | ❶ | 2 | 3 | 4 | 5 | 6 | 7
&ensp; | 8 | 9 | 10 | 11 | 12 | 13 | 14
&ensp; | 15 | 16 | 17 | 18 | 19 | 20 | 21
&ensp; | 22 | 23 | 24 | 25 | 26 | 27 | 28
Apr | 29 | 30 | 31 | ❶ | 2 | 3 | 4
&ensp; | 5 | 6 | 7 | 8 | 9 | 10 | 11
&ensp; | 12 | 13 | 14 | 15 | 16 | 17 | 18
&ensp; | 19 | 20 | 21 | 22 | 23 | 24 | 25
May | 26 | 27 | 28 | 29 | 30 | ❶ | 2
&ensp; | 3 | 4 | 5 | 6 | 7 | 8 | 9
&ensp; | 10 | 11 | 12 | 13 | 14 | 15 | 16
&ensp; | 17 | 18 | 19 | 20 | 21 | 22 | 23
&ensp; | 24 | 25 | 26 | 27 | 28 | 29 | 30
Jun | 31 | ❶ | 2 | 3 | 4 | 5 | 6
&ensp; | 7 | 8 | 9 | 10 | 11 | 12 | 13
&ensp; | 14 | 15 | 16 | 17 | 18 | 19 | 20
&ensp; | 21 | 22 | 23 | 24 | 25 | 26 | 27
Jul | 28 | 29 | 30 | ❶ | 2 | 3 | 4
&ensp; | 5 | 6 | 7 | 8 | 9 | 10 | 11
&ensp; | 12 | 13 | 14 | 15 | 16 | 17 | 18
&ensp; | 19 | 20 | 21 | 22 | 23 | 24 | 25
Aug | 26 | 27 | 28 | 29 | 30 | 31 | ❶
&ensp; | 2 | 3 | 4 | 5 | 6 | 7 | 8
&ensp; | 9 | 10 | 11 | 12 | 13 | 14 | 15
&ensp; | 16 | 17 | 18 | 19 | 20 | 21 | 22
&ensp; | 23 | 24 | 25 | 26 | 27 | 28 | 29
Sep | 30 | 31 | ❶ | 2 | 3 | 4 | 5
&ensp; | 6 | 7 | 8 | 9 | 10 | 11 | 12
&ensp; | 13 | 14 | 15 | 16 | 17 | 18 | 19
&ensp; | 20 | 21 | 22 | 23 | 24 | 25 | 26
Oct | 27 | 28 | 29 | 30 | ❶ | 2 | 3
&ensp; | 4 | 5 | 6 | 7 | 8 | 9 | 10
&ensp; | 11 | 12 | 13 | 14 | 15 | 16 | 17
&ensp; | 18 | 19 | 20 | 21 | 22 | 23 | 24
&ensp; | 25 | 26 | 27 | 28 | 29 | 30 | 31
Nov | ❶ | 2 | 3 | 4 | 5 | 6 | 7
&ensp; | 8 | 9 | 10 | 11 | 12 | 13 | 14
&ensp; | 15 | 16 | 17 | 18 | 19 | 20 | 21
&ensp; | 22 | 23 | 24 | 25 | 26 | 27 | 28
Dec | 29 | 30 | ❶ | 2 | 3 | 4 | 5
&ensp; | 6 | 7 | 8 | 9 | 10 | 11 | 12
&ensp; | 13 | 14 | 15 | 16 | 17 | 18 | 19
&ensp; | 20 | 21 | 22 | 23 | 24 | 25 | 26
**2028**&ensp; | 27 | 28 | 29 | 30 | 31 | ❶ | 2
