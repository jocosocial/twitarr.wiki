There are two main issues:
1. How to moderate posts
1. How to validate accounts/users

### How to Moderate Posts

The overall goal is to be able to deescalate/hide reasonable conversations that get out of hand (political discussions?), allow people to hide others who they do not want to interact with, and give moderators the ability to remove problem content and users from the platform altogether. 

* Allow tweets and forum posts to be reported. Reported messages are added to a moderation queue. From there, moderators can take appropriate action.
  * Potentially, after some defined number of reports, the reported tweet/forum post is automatically hidden from the timeline/forum.
  * Additionally, if multiple tweets or forum posts in the same thread are reported, hide the entire thread.
  * For example: 3 reports hides the tweet, 3 reports on 2 separate tweets hides the thread, 3 reports on 2 tweets by the same person hides the person. Numbers will be configurable in an admin console in case tweaks are needed throughout the cruise.
  * Then, from the moderation queue, moderators can decide if the post(s) in question are actually a violation (permanently removing the tweet or post, or potentially the entire thread), or if they are fine and can be reinstated. (QUESTION: Once an individual tweet/forum post is reinstated, should future reports on that individual tweet/forum post be ignored?)
  * If necessary, the users who made reported post(s) can be warned by the moderator, or banned.
* Grant users the ability to block/ignore other users. The blocked user's posts in the tweet stream, forums, and seamail will no longer be visible to the blocking user.
* Madagascar Protocol (SHUT DOWN EVERYTHING): If for some reason there is a sudden flood of reports on multiple posts in the tweet stream from many users, automatically disable and hide the tweet stream until a moderator cleans it up and re-enables it. Similarly, if there is a sudden flood of reports on multiple forum threads from many users, automatically disable and hide the forums until a moderator cleans it up and re-enables it.
  * Report/time threshold will be configurable in the admin screens.
* When content has been flagged for review/is in the moderation queue, clicking into it will present a view of the content's context, along with a moderator discussion area. Volunteer moderators can discuss what actions (if any) should be taken regarding the content and the users.
  * The screen will indicate if the content has been reported enough to trigger an auto-hide threshold.
  * There could be vote buttons, to either permanently remove or reinstate the content. Volunteer moderators could require some configurable number to agree before either action is taken.
  * THO/Admin moderators will be able to act unilaterally.
  * If the consensus is that a user should be permanently banned, moderators can escalate it. An Admin/THO-level moderator will make the final decision.

#### Who Are The Moderators?

* Volunteers (maybe Helper Monkeys)
  * Volunteer moderators may require multiple "votes" to unhide a post or thread
* THO
  * Anybody specified by The Home Office
* Admins
  * People who built the system and work closely with The Home Office in its operation

### How to Validate Accounts/Users