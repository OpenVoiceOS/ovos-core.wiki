# Fallback Skills

How it works

- When no intent matches the fallback skills are triggered
- Each fallback skill has a priority between 0 and 100. 
- The utterance is sent to each fallback skill sequentially ordered by increasing priority
- Priority is the order skills are checked, not the "importance" of the skill
- Priority is defined by the skill developer
- If any fallback skill returns True stop (higher priority skills are not triggered)
- Fallback skills can do anything they want, developers should at bare minimum  ensure they do not speak if they return False
- Fallback skills can also provide regular intents


Advanced Config

- you can override the skill priority for any skill, in case you disagree with the developer
- mode of operation
	- "accept all" mode of operation is the default mycroft-core behavior
	- "whitelist" mode of operation allows to have a deterministic fallback cycle, regardless of new skills installed by end users
	- "blacklist" mode allows users to partially disable skills, in case the intents are useful but the fallback handler is innapropriate


mycroft.conf

```
{
  "skills": {
     // fallback skill configuration
    "fallbacks": {
        // you can add skill_id: priority to override the developer defined
        // priority of those skills, this allows customization
        // of unknown intent handling for default_skills + user preferences
        "fallback_priorities": {
           // "skill_id": 10
        },
        // fallback skill handling has 3 modes of operations:
        // - "accept_all"  # default mycroft-core behavior
        // - "whitelist"  # only call fallback for skills in "fallback_whitelist"
        // - "blacklist"  # only call fallback for skills NOT in "fallback_blacklist"
        "fallback_mode": "accept_all",
        "fallback_whitelist": [],
        "fallback_blacklist": []
    }
  }
}
```