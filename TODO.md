# TODO

## Replace "Like" with automations the platform APIs support

Like cannot be executed through any platform API (Google has no review likes; Instagram and Facebook
expose no endpoint to like a comment). Today `safe_like` in `agent/rules.py` is the only action the agent
may take alone, so removing Like leaves nothing automated. Research:
[Platform API access doc](https://claude.ai/artifact/T4g7Ky8i4DbpBxuRrj8SRx).

- [ ] **Auto-hide spam** (strongest replacement). Instagram and Facebook let an app hide/unhide a comment.
  Today spam is labelled and dropped (nothing happens on the platform); instead the agent hides it alone.
  Reversible, posts no text as the business, so it fits "the owner approves public text".
  Work: new `hide` action, a rule that allows it on spam, an Unhide button in the Spam tab.
- [ ] **Earned autonomy** (the selling point). After the owner sends N drafts of one kind unchanged
  (e.g. 10 thank-yous to 5-star reviews), offer "Let the agent send these alone?". Measurable from
  `suggestions` (`draft` vs `body`). The rule stays plain code; the owner opts in.
  Pitch line: "autonomy is a dial the owner turns up as trust builds."
- [ ] **Factual answers to DMs** (hours, prices, location) straight from `shop_info.md`, sent without
  asking. Meta allows automated replies within the 24 h window when a human can take over; our inbox is
  that path. Anything off-script still goes to the owner.
- [ ] Team decision: options 2 and 3 relax owner approval of public text where the owner opts in.
- [ ] After deciding, update the Implications section of the API access doc.

Pitch plan: present auto-hide as built, earned autonomy as the roadmap story.
