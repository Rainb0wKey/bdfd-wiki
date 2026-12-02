# $onboarding
Returns a specific property of the server's onboarding settings.

```admonish warning
This function only works on [Community Servers](https://support.discord.com/hc/en-us/articles/360047132851-Enabling-Your-Community-Server).
```

```admonish warning title="Permissions"
Required permissions that the bot must have for this function to work properly: "Manage Server"
```

## Syntax
```
$onboarding[Property;(Prompt index;Separator)]
```

### Parameters
- `Property` `(Type: Enum || Flag: Required)`: The specific onboarding property to retrieve.

```admonish info title="Available Properties"
**General Settings**
- `enabled` — Checks if onboarding is turned on (`true` or `false`).
- `mode` — The onboarding mode (`default` or `advanced`).
- `defaultChannelIDs` — A list of default channel IDs assigned to new members.
- `promptCount` — The total number of onboarding questions (prompts).
- `promptIDs` — A list of IDs for all onboarding prompts.
- `promptTitles` — A list of titles for all onboarding prompts.

**Prompt Properties** *(requires `Prompt index`)*
- `promptType` — The prompt type (`multipleChoice` or `dropdown`).
- `promptRequired` — Checks if answering the prompt is required (`true` or `false`).
- `promptSingleSelect` — Checks if members can select only one option (`true` or `false`).
- `promptInOnboarding` — Checks if the prompt is shown during the onboarding flow (`true` or `false`).

**Option Properties** *(requires `Prompt index`)*
- `optionIDs` — A list of option IDs for the selected prompt.
- `optionTitles` — A list of option titles for the selected prompt.
- `optionDescriptions` — A list of descriptions for each option in the prompt.
- `optionEmojis` — A list of emojis used for each option in the prompt.
- `optionRoleIDs` — All role IDs assigned across all options in the prompt (joined together).
- `optionChannelIDs` — All channel IDs assigned across all options in the prompt (joined together).
```

- `Prompt index` `(Type: Integer || Flag: Optional)`: The position number of the prompt (starting at `1`). Required when retrieving prompt-specific or option-specific properties.
- `Separator` `(Type: String || Flag: Optional)`: The separator used to divide multiple values when the selected property returns a list (defaults to `, `).

## Example
```
$nomention
Onboarding enabled?: $onboarding[enabled]
Total prompts: $onboarding[promptCount]
First prompt options: $onboarding[optionTitles;1]
```

```discord yaml
- user_id: 803569638084313098
  username: RainbowKey
  color: "#E67E22"
  content: |
    !example
- user_id: 1009018156494368798
  username: BDFD Support
  color: "#378afa"
  bot: true
  verified: true
  content: |
    Onboarding enabled?: true
    Total prompts: 2
    First prompt options: Announcements, Events, Gaming
```
