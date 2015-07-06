Suspicious URLs in the source code get flagged. The first round was a semi-automatic process where we looked at `*.google.com` addresses and some; subsequent updates to newer versions would involve looking at `http:` matches in the diff.

If we then see a flagged URL in practice using the notification bar, we can inspect the particular code and deal with it (disable feature, edit somehow, etc.). It is possible that not all of the URLs flagged with trk: prefixed trigger for us. Some code parts also run on particular platforms under some conditions, for example.

If you, as a user, see a bar, that means you are among the first ones to ever see it¹, and we really want to know that an information leak happened, and so should you: "look, your browser is contacting services you probably did not intend to involve". Automatically reporting trk: infractions could be considered, but the goal is actually to reduce silent/background transmissions, not increase them.

At least, that is the idealized view. ¹It is possible that the bug has been reported previously and remains unfixed to date.