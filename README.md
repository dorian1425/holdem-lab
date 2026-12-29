# Hold'em Lab

A starting-hand chart settles the first decision of a poker hand. However, it says nothing about the turn, when the pot has grown and an opponent has just bet for the second time.

Hold'em Lab is a practice table built around that gap: a single web page on which you play no-limit Texas Hold'em against five computer opponents, while a coach explains every decision in terms of probability. It is written for beginners who already know (or are willing to learn) the rules, and it uses play chips only.

## Getting started

Download `index.html` and open it in a browser. There is nothing to install, and no account is needed. Your progress is saved in that browser alone; clearing its site data therefore erases it.

## What is inside

- **Play.** A six-handed table with blinds of 10/20 and stacks of 2,000. The coach shows your chance of winning, the price of a call, the cards that would improve your hand and the range of hands your main opponent is likely to hold. It then suggests a move and grades yours. Quiz mode withholds the suggestion until you ask for it.
- **Drills.** Short exercises on reading hands, counting outs, pot odds, preflop decisions and the arithmetic of bluffing. Mistakes made at the table are collected in a notebook, which brings them back after 1, 3, 7 and 21 days.
- **Rules.** The full rules of the game, together with a searchable glossary.
- **Strategy.** Opening charts for each position, followed by the topics that usually come next: board texture, ranges, check-raises and how often to bluff.

## The opponents

| Style | Hands played | Character |
| --- | --- | --- |
| Rock | about 13% | Waits for premium hands and rarely bluffs |
| Tight-aggressive | about 21% | Plays few hands, but bets them hard |
| Loose-aggressive | about 33% | Raises often with a wide range |
| Calling station | about 48% | Calls too much and seldom raises |
| Maniac | about 55% | Bets and raises constantly |

### Optional: opponents played by Gemini

By default the opponents follow fixed rules and need no internet connection. Alternatively, Google's Gemini can play them. Open **Stats & settings**, find **Gemini opponents**, paste your own Gemini API key and press **Save**.

- The key is kept in your browser and sent only to Google. Hence, avoid entering it on a shared computer, and bear in mind that Google may charge for its use.
- Each request describes the table and the cards of the player who is about to act, never yours.
- When Gemini is slow, the rule-based opponent acts instead, so that you wait no more than about eight seconds.
- Gemini chooses the bet sizes and explains each move in the hand log, whereas how often it folds, calls or raises follows the player's style. This restriction can be switched off; however, the coach then reads the opponents less accurately.

## How the coach works

The coach first estimates which hands an opponent could hold, given their position, their style and what they have done so far. Every bet, call and check narrows this range. It then deals well over a thousand random run-outs against the range to estimate your chance of winning, and compares the result with the price of a call. For a bluff, it weighs the size of the bet against how often that opponent is likely to fold, adjusting the estimate as it observes more of their play.

## How accurate is it?

A model of this kind is only an approximation, so its estimates were compared with the cards the opponents actually held (the coach never sees them). A simulated player took the human seat.

| Average over all decisions after the flop | Rule-based: predicted | Rule-based: actual | Gemini: predicted | Gemini: actual |
| --- | --- | --- | --- | --- |
| Share of the opponent's hands you are beating | 39% | 38% | 42% | 42% |
| Opponent holds neither a pair nor a strong draw | 40% | 40% | 43% | 42% |
| Opponent folds when you bet | 41% | 43% | 38% | 34% |

The rule-based figures come from 5,000 hands. The Gemini figures come from only 300 hands (and 88 bets), and should therefore be read as an indication rather than a precise measurement.

## Limitations

- **The coach is not a solver.** Its advice is deliberately simple. A move that works against these opponents will not necessarily work against a strong human player.
- **It is too optimistic when an opponent keeps betting.** After two or more bets, it estimated that you were beating 31% of their hands, when the actual figure was 27%.
- **Preflop advice comes from fixed charts.** These assume stacks of roughly 100 big blinds and do not adapt when yours is much shorter or deeper.
- **The shuffle is fair, but not cryptographically secure.** This makes no difference to practice; nevertheless, the code should not be used for games with real money.
