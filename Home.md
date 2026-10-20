# Slack GameBuddy

在 Slack 頻道裡玩桌遊，由 bot 擔任主持人。

## 遊戲

| 遊戲 | 指令 | 人數 | 說明 |
|---|---|---|---|
| 🐺 [[狼人殺]] | `/game werewolf` | 6～12 | 經典陣營推理，夜晚私訊行動、白天輪流發言投票 |
| 🕵️ [[誰是臥底]] | `/game undercover` | 4～12 | 每人拿到一個詞，輪流描述、投票找出拿到不同詞的臥底 |
| 📍 [[間諜危機]] | `/game spyfall` | 4～10 | 只有間諜不知道地點，接力提問、投票抓間諜，間諜也能猜地點翻盤 |
| 🏰 [[阿瓦隆]] | `/game avalon` | 5～10 | 好人對壞人，隊長組隊出任務，壞人暗中破壞；沒人出局，最後還有刺殺梅林 |
| 🟥 [[機密代號]] | `/game codenames` | 4～12 | 紅藍兩隊比賽，隊長用一個詞當提示，隊員翻出自己隊的字卡、避開刺客 |
| 🎲 [[吹牛骰]] | `/game liarsdice` | 2～8 | 偷偷擲骰子，輪流喊數或開，輸的人少一顆骰子，最後剩骰子的人贏 |
| 💡 [[一字千金]] | `/game justone` | 3～7 | 合作遊戲：大家各給一個提示讓一人猜詞，重複的提示會被刪掉 |
| 👑 [[政變]] | `/game coup` | 3～6 | 虛張聲勢：宣稱任何角色的能力，別人可以質疑或阻擋，最後還有影響力的人贏 |
| 🎆 [[花火]] | `/game hanabi` | 2～5 | 合作遊戲：看得到別人的牌、看不到自己的，靠提示合力打出五色煙火 |
| 📡 [[心電感應]] | `/game wavelength` | 4～12 | 兩隊對抗：出題者用一個詞讓隊友猜光譜上的位置，有空就按、不用輪流 |
| 🔐 [[截碼戰]] | `/game decrypto` | 4～12 | 兩隊對抗：用 3 個提示把密碼傳給隊友，同時攔截對方的密碼 |
| 🧠 [[心電感應 (合作)]] | `/game wavecoop` | 2～12 | 全員合作：輪流出題、大家一起猜光譜上的位置，7 題拚總分 |
| 🕴️ [[圈內人]] | `/game insider` | 4～8 | 用是非題猜出答案，再投票找出知道答案卻裝不知道的圈內人 |
| 💀 [[骷髏與玫瑰]] | `/game skull` | 3～6 | 虛張聲勢：蓋牌喊數，翻開的全是玫瑰才算成功，翻到骷髏就少一張牌 |
| 🐮 [[誰是牛頭王]] | `/game nimmt` | 2～10 | 大家同時出牌，第 6 張或比所有列都小的牌要收走整列牛頭 |
| 💌 [[情書]] | `/game loveletter` | 2～6 | 每人一張手牌，抽一張出一張，推理別人的牌、送出情書 |
| 🦎 [[變色龍]] | `/game chameleon` | 3～8 | 大家各說一個和祕密詞有關的詞，找出不知道祕密詞的變色龍 |
| 🪳 [[蟑螂撲克]] | `/game cockroach` | 2～6 | 蓋著傳一張害蟲牌說「這是蟑螂」，猜錯的人收下，同種 4 張就輸 |
| 🤐 [[禁語]] | `/game taboo` | 4～12 | 兩隊對抗：在頻道打字描述題目詞讓隊友猜，但不能說出禁語 |
| 🙅 [[不要謝謝]] | `/game nothanks` | 3～7 | 付籌碼說「不要謝謝」或收下牌，連號只算最小那張，分數最低的人贏 |
| 🍣 [[壽司派對]] | `/game sushigo` | 2～5 | 大家同時選一盤壽司、剩下的手牌傳下去，湊組合拿分 |
| 😂 [[梗圖大亂鬥]] | `/game meme` | 3～8 | 看梗圖配一句最好笑的話，出手牌或自己寫，匿名投票 |
| 🐑 [[從眾心理]] | `/game herd` | 4～12 | 猜猜多數人會怎麼答，跟大家一樣就得分；唯一的怪答案會拿到粉紅牛 |
| 💣 [[炸彈貓]] | `/game kittens` | 2～5 | 輪流出牌、抽牌，抽到炸彈貓又沒有拆解就出局，最後活下來的人贏 |
| 🕺 [[犯人在跳舞]] | `/game criminal` | 3～8 | 每人 4 張牌輪流出，犯人想撐到最後一張逃走，偵探要把他抓出來 |
| 💰 [[猜猜看]] | `/game wager` | 3～10 | 每題寫一個數字答案，再押注誰最接近正解，不會答也能靠押注贏 |
| 💎 [[印加寶藏]] | `/game incan` | 3～8 | 一張張翻探險卡，大家同時決定繼續挖寶還是回營地，同種危險出現兩次就空手而回 |
| 🎨 [[妙語說書人]] | `/game dixit` | 3～8 | 說書人看梗圖給一句提示，大家出牌混淆，再猜哪張是說書人的 |
| 🏛️ [[富饒之城]] | `/game citadels` | 4～7 | 每輪祕密選角色、拿金幣蓋建築，刺客盜賊互相陷害，蓋滿 8 棟後計分 |
| 🔗 [[Emoji 傳話]] | `/game emoji` | 4～10 | 文字翻成 emoji、emoji 再猜回文字，接力傳下去，最後投票選最佳 emoji 和最神猜測 |
| 🚀 [[星際探險隊]] | `/game crew` | 3～5 | 合作吃墩：不能討論手牌，靠出牌和一次通訊完成任務，頻道一關一關往下打 |
| ⛏️ [[矮人礦坑]] | `/game saboteur` | 3～10 | 輪流出通道牌往金礦挖，藏在隊友裡的破壞者暗中鋪死路、弄壞工具 |
| 🏠 [[地產大亨]] | `/game forsale` | 3～6 | 先輪流喊價買房產，放棄的人拿最小的那間；再同時出房產換支票，錢最多的人贏 |
| 🏘️ [[骰子街]] | `/game machikoro` | 2～5 | 擲骰子讓建築收錢，買建築、蓋地標，先蓋好 6 個地標的人贏 |
| 💍 [[璀璨寶石]] | `/game splendor` | 2～4 | 拿寶石買發展卡，卡片變成永久折扣，吸引貴族來訪，先衝到 15 分 |
| 🔎 [[詭影神探]] | `/game deception` | 4～12 | 鑑識官只能用提示板給暗示，大家從每人面前的手段和線索找出兇手用了哪一組 |

## 開始玩

1. 把 bot 邀請進頻道：`/invite @gamebuddy`
2. 輸入 `/game` 打開遊戲大廳，上面的按鈕可以切換分類 (🔍 推理、⚔️ 團隊對抗、🤝 合作、🎲 心理戰)，點想玩的遊戲旁邊的「開房」
3. 房間公告會附上該遊戲的規則連結，大家按「加入」、房主按「開始遊戲」
4. 人不夠時，支援 bot 的遊戲房主可以按「🤖 +」「🤖 -」加減 bot

## 戰績與排行榜

- `/game stats`：查看自己在這個頻道所有遊戲的戰績 (`/game stats @某人` 查別人)
- `/game rank`：這個頻道的排行榜，依勝場數排前 10 名；`/game rank <遊戲代號>` 看單一遊戲 (例如 `/game rank skull`)
- 合作遊戲 (一字千金、花火、心電感應 (合作)、星際探險隊) 只記場數和最高分，不算勝負；星際探險隊的分數是通過的關卡編號
- 有 bot 參加的局、房主取消的局不記錄

## 語言 / Language

- 每個頻道可以用 `/game lang en` 切換成英文，`/game lang zh-TW` 切回繁體中文，`/game lang` 查看目前的語言；從下一次開房開始套用
- 目前大廳、房間公告、共用訊息和戰績已經有英文，各遊戲陸續翻譯中；還沒翻譯的遊戲在英文頻道會標示「(中文)」，照樣可以玩
- Each channel can switch to English with `/game lang en`. The lobby, room messages and stats are in English; games are being translated one by one, and untranslated ones are marked "(中文)" but still playable.

## English

Every game is also available in English. Switch a channel with `/game lang en`, then open the lobby with `/game`.

| Game | Command | Players | Description |
|---|---|---|---|
| 🐺 [[Werewolf]] | `/game werewolf` | 6-12 | Hidden roles: act secretly by DM at night, discuss and vote by day |
| 🕵️ [[Undercover]] | `/game undercover` | 4-12 | Everyone gets a word; take turns describing it and vote out the one with a different word |
| 📍 [[Spyfall]] | `/game spyfall` | 4-10 | Everyone but the spy knows the location; ask questions and vote to catch the spy |
| 🏰 [[Avalon]] | `/game avalon` | 5-10 | Good vs. evil: leaders pick teams for quests, and nobody is eliminated |
| 🟥 [[Codenames]] | `/game codenames` | 4-12 | Red vs. blue: spymasters give one-word clues to find their agents |
| 🎲 [[Liar's Dice]] | `/game liarsdice` | 2-8 | Roll in secret, then raise the bid or call liar. The loser loses a die |
| 💡 [[Just One]] | `/game justone` | 3-7 | Co-op word guessing: everyone gives one clue, duplicates get removed |
| 👑 [[Coup]] | `/game coup` | 3-6 | Bluff your way to power: claim any role, challenge or block |
| 🎆 [[Hanabi]] | `/game hanabi` | 2-5 | Co-op: see everyone's cards except your own |
| 📡 [[Wavelength]] | `/game wavelength` | 4-12 | Two teams compete: the psychic gives one clue so teammates can find a spot on the spectrum |
| 🔐 [[Decrypto]] | `/game decrypto` | 4-12 | Team vs. team: pass a 3-digit code to your team with clues, and try to intercept theirs |
| 🧠 [[Wavelength co-op]] | `/game wavecoop` | 2-12 | Everyone on one team: take turns giving clues and guess spots on the spectrum together for a high score |
| 🕴️ [[Insider]] | `/game insider` | 4-8 | Find the word with yes/no questions, then catch the Insider who knew it all along |
| 💀 [[Skull]] | `/game skull` | 3-6 | Place discs face down and bid. Flip only Roses to succeed; hit a Skull and lose a disc |
| 🐮 [[6 nimmt!]] | `/game nimmt` | 2-10 | Everyone plays a card at once. The 6th card in a row, or a card too low, takes the whole row of bullheads |
| 💌 [[Love Letter]] | `/game loveletter` | 2-6 | Hold one card, draw one and play one. Deduce the others' cards and deliver your letter |
| 🪳 [[Cockroach Poker]] | `/game cockroach` | 2-6 | Pass a critter card face down and claim "This is a Cockroach". Guess wrong and you keep it; 4 of a kind and you lose |
| 🦎 [[The Chameleon]] | `/game chameleon` | 3-8 | Everyone says a word related to the secret word; find the chameleon who doesn't know it |
| 🙅 [[No Thanks!]] | `/game nothanks` | 3-7 | Pay a chip to say no, or take the card and its chips. Runs only count their lowest card; lowest score wins |
| 🤐 [[Taboo]] | `/game taboo` | 4-12 | Team vs. team: describe the word in chat for your team without saying the taboo words |
| 🍣 [[Sushi Go!]] | `/game sushigo` | 2-5 | Pick a sushi card at the same time and pass your hand on; score the best combos over 3 rounds |
| 😂 [[Meme Battle]] | `/game meme` | 3-8 | Each round shows a meme: play a card or write the funniest caption, then vote anonymously for points |
| 🐑 [[Herd Mentality]] | `/game herd` | 4-12 | Guess what most people will answer and score by matching the herd; the one odd answer gets the Pink Cow |
| 💣 [[Exploding Kittens]] | `/game kittens` | 2-5 | Take turns playing and drawing cards; draw an Exploding Kitten without a Defuse and you are out |
| 🕺 [[Criminal Dance]] | `/game criminal` | 3-8 | Play 4 cards in turn: the Culprit tries to hold out to the last card, the Detectives try to catch them |
| 💰 [[Wits & Wagers]] | `/game wager` | 3-10 | Everyone writes a number for each question, then bets on whose answer is closest; you can win by betting even if you have no idea |
| 💎 [[Incan Gold]] | `/game incan` | 3-8 | Flip expedition cards and decide together whether to push deeper or head back to camp with your gems. A second matching hazard ruins the run; most gems after 5 temples wins |
| 🎨 [[Dixit]] | `/game dixit` | 3-8 | The storyteller gives a one-line clue for one of their memes, everyone slips in a decoy, then guesses which card is the storyteller's |
| 🏛️ [[Citadels]] | `/game citadels` | 4-7 | Secretly pick a character each round, then assassinate, steal and destroy in a race to build a city of 8 districts |
| 🔗 [[Emoji Telephone]] | `/game emoji` | 4-10 | Act out text in emoji, guess emoji in words, pass it around to see how the prompt drifts, then vote for the best entries |
| 🚀 [[The Crew]] | `/game crew` | 3-5 | Co-op trick-taking: no talking about your hand. Use your plays and one communication to get each task won by the right player, mission by mission, on the way to Planet Nine |
| ⛏️ [[Saboteur]] | `/game saboteur` | 3-10 | Dig toward the gold with path cards while hidden Saboteurs lay dead ends and break tools. Most gold after 3 rounds wins |
| 🏠 [[For Sale]] | `/game forsale` | 3-6 | Bid for properties (passing takes the cheapest one at half price), then secretly sell them for checks; most checks plus coins wins |
| 🏘️ [[Machi Koro]] | `/game machikoro` | 2-5 | Roll the dice, collect from your establishments, expand your town and be the first to build all 6 landmarks |
| 💍 [[Splendor]] | `/game splendor` | 2-4 | Collect gems, buy development cards for bonuses, attract nobles and race to 15 points |
| 🔎 [[Deception]] | `/game deception` | 4-12 | The Forensic Scientist knows the answer but can only hint with bullets; find which Means and Clue the Murderer used while the Murderer and Accomplice mislead you |

## 社群

- 💬 [GitHub Discussions](https://github.com/eric0324/slack-gamebuddy/discussions)：許願新遊戲、規則問答、投票、對局分享，也可以在這裡問「這是不是 bug」
- 🐛 確定是 bug 或想提改進，直接 [開 issue](https://github.com/eric0324/slack-gamebuddy/issues/new/choose)，照表單填就好
- 遊戲大廳 (`/game`) 最下方也有「💬 社群討論」連結

安裝和部署方式請看 repo 的 [README](https://github.com/eric0324/slack-gamebuddy#readme)。
