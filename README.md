# Baala Shiksha – Socratic Telugu Tutor

Learn Telugu (తెలుగు) with a short conversation. Meet ఉడత, a squirrel that hides a seed and forgets where it went. Predict the ending in English or Telugu, read it together, then see if you can recognise the same vowel in another word.

Install the plugin in Claude and allow the included Baala Shiksha connector when prompted. No separate account or API key is needed. Ask in plain language or use a command below.

| Skill | Try asking |
| --- | --- |
| `/baala-shiksha-tutor:learn-telugu` | I speak Telugu at home but can't read it. Give me a first lesson. |
| `/baala-shiksha-tutor:telugu-alphabet` | Help me tell ఉ and ఊ apart. |
| `/baala-shiksha-tutor:story-practice` | Tell me the squirrel story. Let me guess the ending. |
| `/baala-shiksha-tutor:socratic-tutor` | Help me work out how దేవ and ఆలయం become one word. |
| `/baala-shiksha-tutor:vocabulary-quiz` | Quiz me on five animal names. Revisit the ones I missed. |
| `/baala-shiksha-tutor:guided-reading` | Help me read ఉడత వచ్చింది one word at a time. |

The tutor waits for your attempt, gives a smaller clue if you get stuck, and invites you to apply what you found. Ask for a direct explanation whenever you like. Interactive cards appear in supported clients. Text practice works without the cards.

## Install in Claude Code

`/plugin install baala-shiksha-tutor --marketplace cyvnrs/baala-shiksha-tutor`


## Access and privacy

The six skills use two read-only tools at https://baalashiksha.smol.guru/mcp. The tutorial tool fetches lessons and stories. The quiz tool returns questions, checks selected answers and suggests practice. Cards can load illustrations from the same host. Requests can include a topic, character, item number, learning mode, practice duration, picture count, selected answer or reveal request. With permission, up to 64 recent item numbers and outcomes per topic can guide review.

The server processes requests without keeping a learner database. Claude may retain chat history and card progress may remain in the current view or host state. No names, birth dates, files or contact details are needed. The plugin runs no local scripts, sends no messages, publishes or deletes nothing, makes no payments and changes no permissions.

[Privacy](https://baalashiksha.smol.guru/privacy) · [Terms](https://baalashiksha.smol.guru/terms) · [Support](https://baalashiksha.smol.guru/support)
