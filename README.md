# sumit-payment-lovable

SUMIT credit-card billing and subscriptions on Lovable projects via Redirect Mode: schema, RLS, payment flow, IPN finalization and admin plan manager.

An agent skill for [Claude Code](https://claude.com/claude-code) and Codex. `SKILL.md` sits at the repository root, so installing is a single `git clone`.

## Install

### Claude Code

```bash
# For all your projects
git clone https://github.com/malachi-user/sumit-payment-lovable.git ~/.claude/skills/sumit-payment-lovable

# Or for a single project
git clone https://github.com/malachi-user/sumit-payment-lovable.git <project>/.claude/skills/sumit-payment-lovable
```

### Codex

```bash
git clone https://github.com/malachi-user/sumit-payment-lovable.git ~/.codex/skills/sumit-payment-lovable
```

Restart the agent session after installing so it discovers the skill.

## What's inside

```text
sumit-payment-lovable/
├── SKILL.md
├── references/
├── README.md
└── LICENSE
```

## License

MIT. No private business material is included.
