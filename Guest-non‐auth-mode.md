### In the mode you can:

- Get all quests list
- Get quest
- Use quest search

### Example:

```python
from MeanderAPI import client, quests, genres

user = client.new_guest()

print(quests.get_quest_by_id(user, "(quest id from url)"))
print(quests.get_quests(user))
print(quests.get_quests_by_search(user, "test", genres.Adventure, "user_id_from_share_link"))
```