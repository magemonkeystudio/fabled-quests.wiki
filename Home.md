# 📘 FabledQuests Wiki

**FabledQuests** is an addon module for the [Fabled](https://github.com/MageMonkeyStudio/fabled) plugin. It integrates with the [Quests](https://www.spigotmc.org/resources/quests.3711/) plugin by PikaMug to add custom requirements and rewards based on player class, attributes, skills, experience, and progression.

This module does **not** add any commands or permissions. It registers automatically with Quests and can be used in any quest stage or reward section via the GUI or `quests.yml`.

---

## 🧩 Requirements

- ✅ [Fabled](https://github.com/MageMonkeyStudio/fabled) (any supported version)
- ✅ [Quests](https://www.spigotmc.org/resources/quests.3711/) `5.x+`
- ✅ Drop the `FabledQuestsModule.jar` into your `/plugins/Quests/modules/` folder
- 🔁 Restart the server or run `/quests reload`

---

## 📜 Custom Requirements

These are selectable under **Custom Requirements** in the Quests editor.

| Name                     | Prompts                      | Description                                                                 |
|--------------------------|------------------------------|-----------------------------------------------------------------------------|
| `Class Requirement`      | `Class`                      | Requires the player to be one of the listed classes. Comma-separated.      |
| `Class Level Requirement`| `Level`                      | Requires the player's **main class level** to meet or exceed a value.      |
| `Class Attribute Requirement` | `Attribute`, `Amount`   | Requires a minimum number of points in a given attribute.                  |
| `Class Skill Requirement`| `Skill`, `Level`             | Requires a specific skill to be at a certain level.                         |
| `Class Group Requirement`| `Group`, `Level`             | Requires the player to meet a level within a class group.                  |

➡️ [View Full Requirements Page](./Requirements.md)

---

## 🎁 Custom Rewards

These are selectable under **Custom Rewards** in the Quests editor.

| Name                           | Prompts             | Description                                                            |
|--------------------------------|---------------------|------------------------------------------------------------------------|
| `Class Reward`                 | `Class`             | Promotes the player to a specified class if they haven't already.      |
| `Class Experience Reward`      | `Experience`        | Grants class XP, using `QUEST` as the XP source internally.            |
| `Class Attribute Points Reward`| `Points`            | Grants raw attribute points.                                           |
| `Class Skill Points Reward`    | `Points`            | Grants skill points to be spent on abilities.                          |

➡️ [View Full Rewards Page](./Rewards.md)

---

## ✅ Example Usage in `quests.yml`

You can also use FabledQuests via configuration:

```yaml
custom-requirements:
  - name: Class Attribute Requirement
    data:
      Attribute: Strength
      Amount: 20

custom-rewards:
  - name: Class Experience Reward
    data:
      Experience: 300
```

Make sure the `name` matches exactly, and that each `data` key matches the prompt fields shown above (case-sensitive).

---

## ❓ Troubleshooting

- If the options don’t appear in your Quests GUI, check the console for errors and verify:
  - You are running Quests 5.x
  - You placed the jar in `/plugins/Quests/modules/`
  - You restarted the server or ran `/quests reload`

---

## 📁 Repository

- 🔗 [FabledQuests GitHub](https://github.com/magemonkeystudio/fabled-quests)
- 🧠 Uses the public Fabled API — no configuration outside Quests required.

