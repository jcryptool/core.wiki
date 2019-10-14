This is a draft for clean-up work on the tracker. I started it in English, so now it is in English...


The list of issues I advocate to create and go through in the wiki is soon here; am still going through everything for a one-time pass.

# Preface

(Hi, this is @simlei) I am totally guilty of causing all of the problems identified in the last section myself in the tracker, so this is not a document that is to be understood as a vent on the issue tracker. At the time I started looking through it, 95+% of the issues in the tracker are up-to-date as to whether the problem still exists, which is great. This is for fixing the tracker for release 1.0 and to make it an even more helpful instrument in fixing bugs and addressing issues in JCT in the future. To that end, I tried to make the work required to be doable in small steps. Keep in mind, we may archive issues in the end, but then, a little extra information provided really makes it an archive, as opposed to a veiled trash can :)

Have a look at the current tracker in all its beauty (sorry for the mess, it will get better when we have time for looks): https://github.com/jcryptool/crypto/issues and Labels are: https://github.com/jcryptool/crypto/labels . I would like to do this also in /core, but lets start in /crypto.

The main problem I have, is that we have that many long-standing issues. Everything else is just "Opportunity for doing things really nice" in the wake of a cleanup. I put the clean-up approach first, in the next section, rather than first going into the "issues I had with the issue tracker". They are in the last section of this page, but please take a look for an explanation of the two main issue phases etc.

In a nutshell, what I'd like to see:

- Use labels for 2 main phases for issues which: Investigate -> Resolve ( -> "Closed" == Phase:Resolved || Phase:Archived (archive page for not outright accepted proposals ) ); 
- Do some bookkeeping/sleight of hand/move stuff to the wiki when we are too short on time until 1.0; but get it done! A tidy issue tracker is very attractive. Of course, I imagine there may be objections from the project heads.
- Incremental work on issues: Links, Links, Links; Instructions, Estimation of time/difficulty, ask for help with @user.
- Make issues something that is precise and closeable (not broad and forever looming) and at that, in as little time as possible!

One reason for my emphasis on links is by the way, that it would be very easy to enable drag and drop "import" of an issue into eclipse. To be able to jump straight to where one could start working would, from my experience, greatly lower the threshold for "just do it and try to solve an issue real quick".

# How to Clean Up for 1.0

I put every single issue in "Phase:Backlog" (see the labels). From there, it may go into all the other phases, see below. Phase "Investigate" and "Resolve" are the phases that are intended to remain in use after we're done. The best phase is still "Phase:Closed", for anyone with much time ;) But contributing with this also helps a lot!

Every one may freely go and try to move an issue to a more advanced phase. This is a wiki, so https://en.wikipedia.org/wiki/Wikipedia:Be_bold applies :) Even more so when we all have little time to spare and want to get forward.

Put short important comments and if you want your github user as signature after the issue number. more extensive comments go into the issue itself. **Keep in mind, self-assignment means you want to be responsible to move an issue at least one phase forward**.

## Backlog-Phase:

Everything is here initially. Push it to the phase you feel is adequate (very little investigative need may be just moved to "Resolve").

## Problem-1-Phase: Non-issue parts: Clear up into non-issue and issue (e.g. does this belong into the wiki?)

If it does not look like this is too "categorical", I would like to get rid of the "For the record" issue label. Broad issues should at least link to a wiki page where we can incrementally work on a list of plug-ins that are affected -> have a list of 2do after which the issue can be closed.

TODO before upload: make an impromptu wiki page which is a "Dev Wishlist" of sorts where we can gather broad topics which won't make it into 1.0 for now.

After this is done, push to one of the other categories.

## Investigate-Phase: Analyze problem, ask for infos, etc

Probable 2dos:

 - **provide at least link plug-in path as github link to the plug-in directory** (see **[1]**)
 - Reproduce
 - Analyze
 - Give estimation

and finally, move it to the next phase :)

## Resolve-Phase: No analysis needed anymore but not solved either.

Let's solve it or make it easier to solve!

Probable 2dos:

 - Best: just solve it ;) but when that's too much:
 - **provide at least link plug-in path as github link to directory**
 - provide even more links if possible: files, files with lines (see **[1]**)
 - Give estimation of how much work
 - Provide brief steps of what's to be done (matching level of expertise required)


# Notes

**[1]** Referencing code meaningfully:

- For files without lines, just go to the file path on github and copy the url. There is a button "Find file" at the top of every repository. 
- For specific places in a file, do it like this: ![copy location](https://i.ibb.co/H20PTQ1/image.png) -> "Copy permalink". (in an issue, github hides the huge string. This includes the exact version which is useful, and looks nice as an added bonus in an issue)

# Appendix: Closer look at identified "problems" vs ideal state, Issue "Phases"

## Problem #1 Non-closeable or too broad issues

- These are mostly the ones tagges "ForTheRecord".
- General Wishlist / Guidelines : We could keep such things in the wiki
- Sometimes: Is this really an issue / is it desirable as initially proposed? Maybe we could have an "Archive" tag of which we can keep track even if closed.

## Problem #2: Little collaborative value more than a work log

No one should be expected to outright solve an issue just for creating it. However, is not very useful if it does not try to save as much time as is feasible of the next contributor.

There is seldom an initial analysis (even briefly) of the problem that makes you want to participate. Often it is not clear how much work it is / how hard --> It would be encouraging to give an initial guess and level of expertise needed. Of course, this is no must have for opening an issue -- but could be added by people who know (and just dont have time to go through with a complete fix). Additional to being uncertain about time needed, one does often take a while long to actually locate & open the *probable* source location of where to start in the source code. This is because of our huge package names (org.jcryptool......) and because we only list an informal name of a plugin. This can be remedied though, and it would start with linking the exact location of the plug-in in question at least (see **[1]**).

Two phases of an issue are common (often though phase 1 is not necessary). I would like to see the following in moving forward:

- *1) Investigation phase:* Give an initial analysis if possible. If not, ask for help / investigation.
    - Link to the plugin directory and/or individual files, if appropriate with line numbers -- see **[1]** -- this is the best way to get someone else to follow up on it.
    - Reproduction confirmation, stracktrace (ideally in a pastebin)
    - Link to forum threads *that offer up solution approaches if possible*
    - Link to files/line numbers/other anecdotal sources that work and constitute positive examples
    - Personal estimation of time/effort needed if you can say. There is no pressure to nail the time perfectly!
- *2) Resolution phase:* Solve it now, or make it easier for the next one (In doubt and with time at hand, solve it :P)
    - Give an estimation (< 1 hour, < 3 hours, < 12 hours, or how you think it's most realistic) if you list steps to solve it. Best with above mentioned links to the position in the sources!
    - Resources to jump to or consult (file link, class names, screenshots etc) -- see **[1]**. I find PDFs less than ideal because of them having page breaks.

## Problem #3: User is assigned to issue but not paying attention to it
    
- Bookmark in browser and comment (this is enough to subscribe to it) if generally interested.
- Assign yourself only if really planning to spend time in the foreseeable future; be open for questions about it
- Don't assign anyone if you're not their boss or spouse, this should be fully voluntary and is imho better for motivation. Opening an issue is not an automatic self-assignment.
