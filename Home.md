# Dart Battle
*Amazon Alexa-hosted gameplay enhancement for battles with foam-based weaponry*

* [Project Summary](#project-summary)
  * [Fantasy Fulfillment](#fantasy-fulfillment)
  * [Gameplay Clarification](#gameplay-clarification)
  * [Team Assistance](#team-assistance)
  * [Dynamic gameplay conditions](#dynamic-gameplay)
  * [Record Keeping](#record-keeping)
* [Stake Holders](#stake-holders)
* [Solution](#solution)
* [Tech Overview](#tech-overview)

# Project Summary
With three boys at home, there were plenty of foam-based battles with Nerf, Dart Zone, Air Warriors, etc. -- especially as we had to find ways for them to periodically disconnect from digital screens. Our house became the neighborhood destination for kids of all ages, and we would - at times - have a handful to a dozen or more kids running inside and out, foam darts flying all over.  Amusingly, the kids would often ask our Alexa devices to play soundtracks to movies or games while they battled, an attempt to make their gameplay more exciting.

But in a world where the structure of video games provides a protocol for play, left on their own to play with friends and family, the children were subject to several ills that plagued their gameplay experience.  They began to argue about team composition, battles being too short, too long, or disagreeing on when they started or ended a battle. They argued that rules favored one party over another, argued about starting locations being unfair, and over what music to play.  Friendly battles became more and more rare, and often battles would cease before they ever began.

...enter Dart Battle.

Dart Battle is an Amazon Alexa skill which provides a gameplay framework for foam-based weaponry.  It's not a game unto itself, it's a skill that enhances physical gameplay at home.  Dart Battle provides several enhancements:

### Fantasy Fulfillment
This core goal of the project includes:
* Battle Soundtrack & Sound Effects
* Introduction with theme, characters, and plot establishment
* Team Roles give each player a unique part to play (medic, sniper, heavy weapons expert, etc.)
* Themed mid-battle events keep gameplay unpredictable and engaging
* Military-themed, dynamic Greetings when Dart Battle is started helps reinforce the theme
* Users are rewarded ranks as they play more and more battles; these ranks change the audio files played for greetings and during battle events, increasing personalization and offering a reward incentive for playing

### Gameplay Clarification
* Battles with a set duration provide a clear beginning and ending to battles
* Battle duration is customizable
* Countdowns to the beginning and ending of a battle help players prepare and eliminate surprises
* Simple rules are provided the reinforce fairness and safety, and these can be leveraged to settle disputes objectively

### Team Assistance
* Randomized team composition eliminates argument
* Shuffling of teams is quick, easy, and provides a change in team composition
* Team Roles are assigned
* Teams are optional and individual play is supported
* Any number of teams is supported
* Names of the team members can be provided for personalization, or numbers can be used for quick team setup

### Dynamic gameplay conditions
* Mid-battle events may force people to change positions on the battlefield, restrict fire, direct fire, and otherwise change the dynamics of the battlefield, eliminating people being "dug in" to strategic positions for the entirety of the battle, and offering those who may not be as old or capable a chance to shine.
* The ability to shuffle teams keeps the skill level of each team relative to one another both objective and changing, eliminating claims of unfairness or mal-intent.
* Events can be enabled/disabled as desired
* Battle durations can be customized
* Audio directives such as "skip", "prevous", "next", "pause", "stop" can be used to shorten or lengthen battles dynamically as desired
* Greetings are randomized, keeping interaction with the skill dynamic
* "Protocols" (secret codes) unlock in-game content, extending gameplay and offering a greater variety for community participation

### Record-Keeping
* The number of battles played in a day and over the lifetime of the skill is tracked, and ranks are rewarded
* Victories for an individual or team can be tracked
* Victories can be cleared for a team or individual, or for all players
* Victories are tracked both for the day and for the lifetime of the skill

# Stake Holders
Potential stakeholders - people who may benefit from this skill - include the following:

### Young Adults
While this skill does contain in-skill purchases and therefore cannot legally be labeled as a skill for children, the reality is that the core audience for this skill is likely those within the ages of 12-20.  This age group prioritizes relationships with friends, and is capable of imaginative play. Being able to cater to their gameplay needs will ultimately manifest in a successful implementation.

Often, battles with foam-based weaponry make a special appearance at birthday parties. Finding some way of working a birthday greeting or birthday mode into the skill would be optimal. Such a mode might empower the birthday celebrant with special tasks, special powers, or allow them to be singled out to receive attention in some manner.

### Social Media Content Creators
Social Media creators -- particularly those involved in Nerf battles or stunts with foam-based weaponry, or those who specialize in the review of Amazon skills -- could leverage the skill for content on their platforms. Those who participate in live-streams of foam-based dart battles could use the skill while battling in their videos or live streams. Those with a significant influence could work with Dart Battle to customize messages, audio, or battle conditions. They could also include ads for their channel during the intro or "outtro" to battles in order to increase awareness of their platform.

### Foam-based Battle Arenas
Companies that specialize in hosting arena battles for Nerf or other foam-based weaponry could easily stand to gain from employing this skill. They could leverage the skill's rules, battle structures, music, sound effects, events, and victory records in their business, broadcasting the audio from this skill within their arena.

Partnerships might be struck to develop a customized skill mode that contains their branding, custom rules, custom events, and custom battle conditions. Battle introductions and "outtros" could include ads for their business or for business partners for additional revenue.

### Game and Film Brands
Companies that have creative IP or brands could leverage the theming of this skill to reinforce their brand or property. Imagine a Star Wars themed battle, or Overwatch, Rainbow Six, Avatar themed battle with characters from the IP, music from the film or game, and events that recall features from their properties.  An IP such as Ghostbusters could change gameplay with one team representing ghosts and having special abilities while the other team represents the Ghostbusters with a separate set of gameplay rules.  The IP could drive the greetings, ranks, and have a unique victory track from traditional battles.  Battle introductions and "outtros" could include reminders of upcoming release dates for films or games, or ads for other properties from the company. Partnering with Dart Battle could provide numerous opportunities for customization and brand reinforcement.

### Foam-based Weaponry Manufacturers
Clearly, manufacturers and resellers of foam-based weaponry stand to gain massively with the success of this skill. The more that users engage with the skill, the more motivated they would be to purchase new weapons and ammunition. Special weapon products could be integrated into the skill; the user could register with the skill the fact that they own a particular product, and specific events could be unlocked and integrated into battle, adding value to the purchase of the product, and motivating others to make additional purchases.  The skill could be integrated into product packaging, increasing both the usage of the skill and, as a result, the number of purchases.  Battle intros or "outtros" could include ads for additional products from the manufacturer, providing further exposure of their products to their target audience.

# Solution
With Amazon's Echo devices being nearly ubiquitous in the target market, that platform seemed to be the obvious choice for hosting such a skill.  In order to increase adoption potential, Google Home and Apple HomePod should ultimately receive support.  Additionally, while these devices typically live at a fixed location on a wifi network with limited range, and while audio plays typically on only one device, it seems important to eventually expand to a mobile platform. A mobile app would allow for coordinated gameplay across a wider battlefield, at locations away from a home or business such as a municipal park or private lot.  With headphones or earbuds, secret instructions could be issued to an entire team or to individuals, increasing complex gameplay objectives. Triangulation or accelerometer readings from the device could track user engagement or provide a glimpse of ally or enemy locations under certain conditions, rewards could be issued based on number of steps taken or physical feats.

Customer engagement can be stoked by providing content outside of the skill in the form of a dedicated website and social media presence.  Rewards can be issued for engaging outside of the skill use. Users can be rewarded for completing surveys, telling friends, posting on social media, and providing public reviews.

Creating content for the skill requires a significant amount of time and resources, including the hiring of voice actors. The skill must be able to generate income in order to be viable.  For this, premium content could be created, allowing users the option to expand their gameplay options with new themes, new stories and characters, and new player roles. Additionally, there is room for a brief audio advertisement as the battle loads, before the countdown to beginning the battle, or at the end of battle.  These ads could be created in partnership with sponsors that could provide Dart Battle with some revenue.

# Tech Overview
The best technical overview of the skill is provided by the [README.md](https://github.com/allenstetson/dartBattle/blob/master/README.md) in the repo. Please reference this for an up-to-date technical overview of the skill.