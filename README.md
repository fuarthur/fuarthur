![Arthur Fu, Computer Science + Education at UIUC. Course Discussion Search, Canvas Planning Calendar and OtherWise.](github.png)

I study **Computer Science + Education** at the University of Illinois Urbana-Champaign. I build tools for the moments when a student knows what they need but can't quite phrase a search or fit everything into a week.

[LinkedIn](https://www.linkedin.com/in/arthur-fu/) &nbsp; · &nbsp; [Email](mailto:artcgb01@gmail.com) &nbsp; · &nbsp; [ORCID](https://orcid.org/0009-0003-9117-6465)

## Three problems I've worked on

### What if you don't know the right search terms?

Try `autograder abruptly stops processing` in [Course Discussion Search](https://github.com/fuarthur/cs410-course-discussion-search). The semantic model finds a thread titled *check50 returns unexpected end of input*. On 40 questions that forum users marked as duplicates, hybrid search ranked the linked thread in the top five 28 times.

[Try the offline build](https://github.com/fuarthur/cs410-course-discussion-search/releases/tag/v2.0.0) &nbsp; · &nbsp; [Replay all five ranking methods](https://github.com/fuarthur/cs410-course-discussion-search#replay-the-duplicate-title-study)

### Can I finish everything before Friday?

[Canvas Planning Calendar](https://github.com/fuarthur/canvas-extension) schedules study blocks around classes and breaks. Finishing a task frees up unused time, but the minutes you spent still count. Across 2,160 simulated schedule changes, the editor went from offering 228 slots over the daily limit to offering none. It kept all 822 valid options.

[Walk through a study day](https://github.com/fuarthur/canvas-extension/blob/main/docs/demo-guide.md) &nbsp; · &nbsp; [Run the scheduling check](https://github.com/fuarthur/canvas-extension#build-and-verify)

### How are two interests connected?

For [OtherWise](https://github.com/fuarthur/otherwise-clients), I built a route planner across 31,637 topics. It finds the fewest steps between two ideas and uses semantic distance to break ties. You can explore the map in the browser. The live recommendation service is separate and private.

[Read the route algorithm](https://github.com/fuarthur/otherwise-clients/blob/main/extension/ui/galaxy-tour-route.js) &nbsp; · &nbsp; [Build the extension](https://github.com/fuarthur/otherwise-clients#build-and-install)

## Beyond the browser

- **Android** · I added offline topic search and synchronized chat previews to [LinkMe](https://github.com/fuarthur/linkme). Try typing `sao paulo` to find São Paulo. [See how the index handles accents](https://github.com/fuarthur/linkme/blob/main/docs/wiki-topic-library.md#check-search-without-accents). I also rebuilt [TimeSync EduAlert](https://github.com/fuarthur/TimeSync_EduAlert_V2) in Kotlin.
- **iFLYTEK** · During my product management internship, I built a PyTorch prototype to study responses to green spaces and wrote Java APIs for a teacher education platform.
- **Research** · I published a [review of AI in mathematics education](https://doi.org/10.54254/2755-2721/37/20230476) as Ao Fu in *Applied and Computational Engineering*.

## AI-assisted local prototypes

- [SeatRelay](https://github.com/fuarthur/seatrelay) runs an office-hours queue in Go and SQLite. In a test with 32 simultaneous requests for the last seat, the queue issued one reservation and 31 waitlist tickets.
- [PairMargin](https://github.com/fuarthur/pairmargin) lets two readers edit the same note offline. When they reconnect, they can compare and merge both versions without losing the original text.
- [Weektrace](https://github.com/fuarthur/weektrace) forecasts daily course clicks a week ahead. Ridge regression was more accurate than reusing last week's counts on 16 of 22 course runs. In the final week, the simpler method won overall.
