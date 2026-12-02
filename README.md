# Vinicius Aguiar's skills

A [Claude Code plugin marketplace](https://code.claude.com/docs/en/plugins) with my Agent Skills. Each skill lives in its own repository, was tested on a real app, and publishes the result.

## Install

Inside Claude Code:

```
/plugin marketplace add ViniAguiar1/skills
/plugin install agent-evals@viniaguiar-skills
```

Add the marketplace once; new skills show up in `/plugin`. From the shell: `claude plugin marketplace add ViniAguiar1/skills` and `claude plugin install agent-evals@viniaguiar-skills`. Update with `/plugin marketplace update viniaguiar-skills`, or turn on auto-update for this marketplace in `/plugin`.

On claude.ai or Claude Desktop, add `ViniAguiar1/skills` under Customize › Plugins, or upload a skill's zip from its repository's releases.

## Skills

| Skill | What it does | Proof |
| --- | --- | --- |
| [agent-evals](https://github.com/ViniAguiar1/agent-evals) | Builds evals for any LLM feature — chat, tool-using agents, RAG, classifiers, extraction — wired to the real code path, with pass rate, latency and cost per response. | WhatsApp triage example: 100% with the production prompt, 69% on the negative control without the reply rules. |

More on [viniciusaguiardev.com.br/skills](https://viniciusaguiardev.com.br/en/skills).

## License

Each skill carries its own license (all MIT so far).
