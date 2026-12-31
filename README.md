# Research SOP

Use this skill to draft, critique, or revise a graduate statement of purpose for a research program. It helps you show what you did, frame a feasible next study, and connect your research to specific program resources.

The [skill file](research-sop/SKILL.md) contains the full workflow in the [Agent Skills format](https://agentskills.io/specification). It consists of Markdown instructions and requires no scripts or API key of its own.

## Install in an agent

Clone the repository or download and extract its source ZIP. Copy the inner `research-sop/` folder that contains `SKILL.md` into the skills directory for your project.

| Tool | Skills directory relative to your project root | Documentation |
| --- | --- | --- |
| OpenAI Codex | `.agents/skills/` | [Codex skills](https://developers.openai.com/codex/skills) |
| Claude Code | `.claude/skills/` | [Claude Code skills](https://code.claude.com/docs/en/skills) |
| Gemini CLI | `.agents/skills/` | [Gemini CLI skills](https://geminicli.com/docs/cli/skills/) |
| GitHub Copilot CLI | `.agents/skills/` | [Copilot CLI skills](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills) |

Open a session in that project and ask the agent to use the `research-sop` skill. In Codex, you can invoke it with `$research-sop`. In Claude Code, use `/research-sop`.

## Upload as a skill

Create a ZIP containing the inner `research-sop/` folder, so the file inside the archive is `research-sop/SKILL.md`. If you cloned the repo, run this from its root:

~~~sh
git archive --format=zip --output=research-sop.zip HEAD research-sop/
~~~

- In Claude, upload the ZIP using the custom skill upload option available to your account. [Claude skill upload](https://support.claude.com/en/articles/12512180-use-skills-in-claude)
- In ChatGPT, if your workspace supports skill uploads, open Plugins, select Skills, and choose Add → Upload from your computer. [ChatGPT skills](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)

## Use with any chat or API that accepts text instructions

Open [`SKILL.md`](research-sop/SKILL.md) and copy everything starting at `# Research SOP`. Paste the text into a new conversation or your assistant's project instructions. If you use an API, put the text in the instruction field your provider supports, such as a system or developer message. Then send your request and the materials you want the assistant to use.

## Try it

> Use the research-sop workflow to critique my draft against the application prompt. Identify the biggest gap in my research argument and suggest a focused revision. Flag any program or faculty claims that need verification.

Include the application prompt, word limit, and draft. Share notes or writing samples if they help explain your research choices. If your assistant cannot browse, supply official program sources for any claims you want checked.
