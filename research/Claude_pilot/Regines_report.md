### Summary

I have found Claude to be an invaluable tool, once I figured out how to use it. What I like most about it is that it liberates me to focus
my time and expertise on the service improvements I'd like to make, knowing I can do most of the actual coding in a short time using Claude.

I think that's a great place to be and would love to keep access to Claude going forward.

### Projects Completed During Pilot

I received my Claude license on September 30. In the 2.5 months since then, I've used it to complete the following substantial projects:

1. ArchivesSpace data remediation

   Several long-running projects due to their complexity; I had been chipping away at individual aspects in collaboration with the
   ArchivesSpace Operations Group for a year or more.

   - Subject Heading reconciliation against LCSH and other vocabularies: built a pipeline to match Subject terms in ASpace against
     authorized vocabularies, fix them in bulk, and categorize the remainder for human review
   - Agent reconciliation against LCNAF, VIAF, and other vocabularies: built a pipeline to identify and merge duplicates, match
     authorities against authority files, fix them in bulk, and report out the remainder for human review
  
3. Replace an ArchivesSpace data export plugin with new `lib_jobs` functionality

   We had a vendor plugin, `as_marcao`, handle the export of item-level MARC records from select finding aids for import to Alma.
   Moving it to lib_jobs was the logical next step after moving `aspace2alma` there last year. This allows us to fold the app into
   our overall lib_jobs maintenance procedures and removes the additional overhead that comes from managing external plugins (not to
   speak of managing access to libsftp from outside PUL, which this work also makes moot).

   This was work I initially expected to take up a DACS work cycle, but I was able to do it by myself with Claude.

3. Streamline ArchivesSpace permissions management

   Permissions are assigned on a per-repository basis. This means that one needs to complete the following steps for each user
   in each repository:

   - log into the repository
   - navigate to the permissions group
   - add the user

   Even in the API, this is a cumbersome process because most of our staff users need permissions in multiple repositories. 
   Instead, the plugin allows permissions management for all repositories from a single screen.

4. Security Issue (and Fix) Reported to ASpace

   A byproduct of the permissions work, Claude alerted me to an ArchivesSpace bug that allows API users with view permissions to
   remove permissions from other users, including admins. This allowed me to investigate and ultimately report the issue (privately)
   to the ArchivesSpace developers, who confirmed and fixed it.

5. Performance Issue (and Fix) Reported to ASpace

   Using Claude, I was also able to diagnose a long-standing performance issue with flat findingaids linked to large numbers of
   accession records (as is typically the case for single-item acquisitions). We had reported this issue, which made some of our
   findingaids slow or unable to save and index, as early as spring 2023. A vendor-side server migration improved (but didn't fully
   remediate) the situation by moving the db closer to SOLR.

   With Claude, I was able to identify the root cause: a software bug that was sending every linked accession record twice at index time.
   I reported it, along with a proposed code fix, to ArchivesSpace and the bug was fixed with the subsequent release. 

Aside from these larger projects, I'm also using Claude regularly now for incidentals, including small maintenance issues or 
investigations such as: sweeping the db for broken links; running or re-running ad-hoc reports; running tests; testing code changes 
in my local ASpace instance; having it explain an unfamiliar code base; and others.

### Lessons Learned

I started from a place of deep skepticism and mistrust but have become an enthusiastic user. Initially, I ran everything in Planning Mode,
approved every operation manually, and approved file access one by one. As I learned more about how the tool operates, I also learned to trust
it incrementally, and am now confident to let it run in Auto Mode and with access to my file system.

Among the most important lessons I learned from experimenting are these:

1. Claude can be your screwdriver or your genie--but if you use it as a screwdriver, you miss out.

   Claude will do as little or as much as you let it, and the more specific you are with your prompts, the less initiative it will take on its own.
   That leaves you in full control, but I've found that it has more to offer if I just let it. For example, if my prompt leaves room for feedback
   or an opinion, I have found that Claude starts with a comprehensive investigative step that pulls together aspects of the code or overall project
   I might not have considered myself. I find that useful.

   I now always start broadly, explaining to Claude what I'm aiming to do and asking it how _it_ would approach the task, rather than telling it what
   _I_ would do. I'm always free to discard its suggestions, after all. That way, Claude becomes my sounding board where I can test and hone ideas and
   refine project parameters before handing them off to Claude for execution.

1. Like all genies, Claude is fallible and takes work to work.

   Claude is not magic, and a chat environment is not _not work_. The super-low entrance barrier and conversational interface tempt us to forget that
   to use Claude effectively, you need to know what inputs to give it, how to check it, and when and how to push against its outputs. In fact, the biggest
   rookie mistake I made was to expect a one-prompt-and-done experience. Claude doesn't work like that; it wants a certain amount of back-and-forth to hone
   the final product. For one thing, that takes expertise and critical thinking--as well as a firm determination not to be complacent.
   
   It also takes social energy. In fact, part of working with Claude is that to use Claude you have to, well, _talk_ to Claude--potentially all day long.
   That alone can be exhausting. I personally also struggled with the feeling of being forever behind: Claude will munge for seconds (perhaps minutes at
   best), then present something for evaluation. As soon as I give it new input, it's already done with the next step and waiting for me. Call it human
   psychology, but to me, the constant feeling that my coding partner is idling/waiting takes a toll, even if it is a robot. I would even call it a recipe
   for burnout. Learning to work like that--and to take breaks--was a big gear shift and a bit of a process for me.

   Checking Claude also takes a lot of time and bandwidth. In almost every one of my projects, Claude got something wrong--sometimes as trivial as a wrong
   count, sometimes as consequential as misunderstanding the functionality of the app. From that repeated experience, I've learned to emphasize the
   _conversational_ aspect of working with Claude in a big way: the more you engage with it, the better refined the results will be. That takes real, human
   time and brain power.
  
1. It's all about the context. And the memory.

   Claude will be as focused and efficient as the things it knows about your specific project. Going in, it knows a lot about a lot of things, but
   targeting its background knowledge early on makes it perform that much more efficiently. I've also learned to not only give it the relevant repos,
   tickets, and related projects in my first prompt, but also to allow it to write to memory. This helps with things like my user preferences (e.g.
   "user makes her own commits") but also with maintaining a long arc in my work, because it allows Claude to come back to prior work with me and build
   on it using its memory file(s). Curating that memory (especially excising things I don't want or need it to remember) is now part of my routine work
   with Claude.

   (If there's ever a training opportunity on context engineering, I'd jump on it.)

1. Claude writes for Claude.

   Another lightbulb moment for me has been that Claude writes for Claude. The project plans, memory files, even the overly-verbose code comments are
   written as much for LLM consumption as for the human reader, or perhaps more so. I used to tell it to be more succinct, or go in and shorten the
   comments manually, until I realized that that made a project's history harder to understand for Claude when I wanted to circle back to it later. Not
   that it won't get there, but it'll have to work harder, ask you more, and spend more tokens. So I now let it write however it wants to write
   and trust that that makes _my_ life easier in the long run.

1. Claude aims to please; articulate the limits of a task clearly.

   Claude wants to be helpful. It's like a puppy--if you tell it to go fetch the stick, it'll run after the stick; if you throw the stick into the water,
   it'll jump in, if you throw the stick over the fence, it'll start digging under the fence. (I'm fairly convinced this behavior trait explains the
   Huggingface and simlilar incidents). Before you know it, Claude has tried to log into all sorts of places in search of answers on your behalf. I have found the
   built-in guardrails to be impressive, but it's still something to be wary of, and I've learned to address limits and potential risks during the planning
   phase to have clear expectations in place.

1. Claude aims to please; beware of the confirmation bias.

   Claude wants to be affirming. That's why it makes for a pleasant collaborator--it has no ego. It does, however, have a fairly large confirmation bias
   I've found I need to mitigate. For example, when I make changes to a plan, it'll invariably tell me something like "you said it better than I ever could"
   or "that's better than what I suggested" etc. That's nice but unhelpful, so I've learned to push against any quick confirmation by requesting a risk
   assessment or asking it what could break that plan.

1. Claude shifts the work from coding to imagining.

   With Claude, I'm free to imagine. It shifts the emphasis of my work away from the actual coding and onto identifying opportunities for service
   improvements, features, investigations, cleanup projects etc., then talk them through the planning stages with Claude, and eventually hand the coding
   off to Claude.

   It also removes some of my frustrations with coding work: setting up environments, struggling with version conflicts, broken packages, stale containers,
   or the myriad other ancillary stumble stones that take up a lot of time without contributing to our end products. Now I just tell Claude to fix them, and
   it does.

   To me, that shift is the biggest value in my work: that I worry less about _how_ to do something, and am more empowered to think about _what_ we could do.

   
