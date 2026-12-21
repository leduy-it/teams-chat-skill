# teams-chat

A Claude / Codex skill that drafts short work chat messages (Microsoft Teams, Slack, Zalo) in Vietnamese, in one consistent personal voice. It covers daily status updates (Done / In progress / Next), blockers, handovers and one-line thread replies. Messages are written to be read on a phone in five seconds: what is done, what is stuck, who needs to do what.

Skill soạn tin nhắn công việc (Teams, Slack, Zalo) bằng tiếng Việt, theo một giọng cá nhân nhất quán: update status Done / In progress / Next, báo blocker, bàn giao, trả lời nhanh trong thread. Xưng hô theo người nhận, ngắn, giữ nguyên thuật ngữ tiếng Anh, không bao giờ chép thông tin đăng nhập từ lịch sử chat.

## Install

Claude Code:

```sh
claude plugin install teams-chat --marketplace leduy-it/teams-chat-skill
```

Or copy the skill folder (Claude Code and Codex):

```sh
git clone https://github.com/leduy-it/teams-chat-skill
for dest in "$HOME/.claude/skills" "${CODEX_HOME:-$HOME/.codex}/skills"; do
  mkdir -p "$dest"; [ -e "$dest/teams-chat" ] || cp -R teams-chat-skill/skills/teams-chat "$dest/"
done
```

## Use

> Soạn tin Teams update status hôm nay cho group, xưng t, cc lead.

> Dán lịch sử chat này, học giọng của mình rồi soạn tin bàn giao cho team.

Paste some of your own past messages and the skill follows your form of address and length; your own messages override its defaults.

## Contents

- [`skills/teams-chat/SKILL.md`](skills/teams-chat/SKILL.md): voice, structure and what never goes in a message.
- [`skills/teams-chat/references/vi-du.md`](skills/teams-chat/references/vi-du.md): example messages (names, hosts and credentials removed).
- `skills/teams-chat/agents/openai.yaml`: display metadata for Codex.

MIT License.
