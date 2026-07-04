# In the mode you can use all library functions

# Example:

```python
from MeanderAPI import client, quests, genres

user = client.new_google_auth() # it open browser for auth by google

print(quests.get_my_vote(user, quests.get_quest_by_id(user, "7915972f-92bb-4464-b14d-c1a279cd8a26"))) # Get your vote from quest
print(quests.like(user, quests.get_quest_by_id(user, "7915972f-92bb-4464-b14d-c1a279cd8a26"))) # Like quest
print(quests.get_my_vote(user, quests.get_quest_by_id(user, "7915972f-92bb-4464-b14d-c1a279cd8a26"))) # Get your vote from quest
```