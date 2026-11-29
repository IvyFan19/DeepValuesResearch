# Why AI can't simply predict stock prices

**The short answer:** markets are not like language or pictures. The patterns are faint, they change over time, the useful history is short, and it is very easy to fool yourself with hindsight. AI is genuinely useful in investing, but for understanding what is known, not for telling you tomorrow's price.

## 1. Mostly noise, and the rules keep changing

When an AI model learns a language, the rules it learns stay put. Grammar this year is grammar next year. A photo of a cat taken in 2010 still looks like a cat.

Markets are different in two ways.

First, day-to-day price moves are mostly noise. News, flows of money, a large fund rebalancing, a rumour: thousands of small pushes add up to a line that wobbles far more than the business behind it changes. Any real signal is faint and buried.

Second, the system changes. Researchers call this "non-stationary": the statistics of yesterday are not the statistics of tomorrow. A simple example: from early 2020 to early 2022 the US policy rate sat near zero; by mid-2023 its upper bound was 5.5%. Relationships that held in one world, such as how investors value fast-growing companies, did not hold in the other. A model that learned the first world is now answering questions about a different one.

On top of that, markets react to the people studying them. When a pattern is found and widely traded, the trading itself tends to wear it away. A cat does not change shape because a model learned to recognise it. A price pattern can.

## 2. Less history than it looks

"Big data" sounds like it should help. But count what you actually have.

Twenty years of daily prices for one stock is about 5,000 data points (roughly 252 trading days a year). Language models learn from trillions of words. And daily points are not independent lessons: the same few market moods repeat across thousands of stocks on the same day.

The events that matter most are rarer still. The United States has had only about a dozen recessions since the Second World War. If you want to learn how a business behaves in a downturn, you have a handful of examples, each in a different world of rates, technology and policy.

Statisticians call this a small "effective sample size". The spreadsheet may have millions of rows, but the number of truly different lessons is small. With so few lessons, a model can easily memorise accidents and call them patterns.

## 3. Hindsight: the quiet trap

The third problem is the hardest to see. A model trained on today's internet has already read how the past turned out. Ask it about a company in 2019 and it knows about 2020. It cannot fully "forget" the ending.

The same trap catches people who test strategies on old data. If a test uses a company's annual numbers on the last day of its fiscal year, it is cheating: in the US, those numbers usually reach the public 60 to 90 days later, in the annual report. Small leaks like this make a backtest look brilliant and then disappoint in real time.

A related lesson from professional traders: being profitable is not the same as being right. In a noisy market, a bad idea can make money for a while and a good one can lose. Only many results over a long time separate skill from luck.

## So what is AI good for?

Quite a lot, as long as the job is understanding rather than fortune-telling:

- **Reading.** A company's filings can run to hundreds of pages. AI can find what changed since last year and point to the exact line.
- **Organising.** Turning scattered numbers into a clear picture: revenue, margins, debt, what the company says about its risks.
- **Explaining with dates.** Saying not just what a number is, but when it was published, so you never judge the past with facts nobody had at the time.

That is the approach we take at DeepValues: AI that helps you read a business through its own filings and see it clearly. The decision, and the patience, stay with you.

*This article is for education only. It is not investment advice and makes no forecasts.*
