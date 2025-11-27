## Setup before coding
### Configuration
  - **Cursor**:
    - [.cursor/rules/{*.mdc files}](https://cursor.com/docs/context/rules#project-rules): [AGENTS.md](https://cursor.com/docs/context/rules#agentsmd) pattern not suggested as its a single rule file with no control for apply behavior e.g. _always_ vs _specific globs or files_ or _manual_; also nested AGENTS file mean more noise in codebase
    - [.cursorignore](https://cursor.com/docs/context/ignore-files): extends `.gitignore`; specify other files not meant for AI context; can reverse / override `.gitignore` by adding the file or dir ending with `!` e.g. `dist/!` to mark available for agents
  - **Jetbrains**:
    - [.aiassistant/rules/{*.md files}](https://www.jetbrains.com/help/ai-assistant/configure-project-rules.html) 
    - [.aiignore](https://www.jetbrains.com/help/ai-assistant/disable-ai-assistant.html#restrict-ai-assistant-usage-in-specific-files-or-folders): Uses `.cursorignore` if present
    - [.junie/guidelines.md](https://www.jetbrains.com/help/junie/customize-guidelines.html): Single file like `AGENTS.md`
  - **Winsurf**:
    - [.windsuf/rules/{*.md files}](https://docs.windsurf.com/windsurf/cascade/memories#rules): Can migrate existing rules from cursor; also supports singular `global_rules.md`
    - [.codeiumignore](https://docs.windsurf.com/context-awareness/windsurf-ignore)
  - **IDE Agnostic**:
    - **Claude Code**:
      - CLAUDE.md (global rules files)
      - [.claude/settings.json](https://code.claude.com/docs/en/settings#excluding-sensitive-files) (ignore patterns)
    - **Github CoPilot**: 
      - `.github/copilot-instructions.md` (global rules files)

### Prompt Storage
  - **IDE agnostic**: Store prompts as `.md` in VCS
    - **.ai/**  _(Maintain a directory agnostic of IDE for prompt and context management and store the markdown files here)_
      - **/chat-prompts**
        - **/common-templates** _(of prompts for context)_
        - **/user-prompts** _(actual prompts you would normally input in the chat window, instead prepare them first in md files; pass extra contexts as attachments)_
      - **/generated-plans**  _(Always generate a plan from the prompt for larger changes or features and keep stored here; a common prompt template or rule should have an instruction to store the generate plan files here)_
  - **IDE specific**:
    - [.cursor/commands/{*.md files}](https://cursor.com/docs/agent/chat/commands) (See the [examples](https://cursor.com/docs/agent/chat/commands#examples))
    - `.idea/project.prompts.xml` (Need to remove .idea from vcs and only track specific files for this support)
    - [.windsurf/workflows/{*.md files}](https://docs.windsurf.com/windsurf/cascade/workflows)
    - [.claude/commands/{.md files}](https://code.claude.com/docs/en/slash-commands#custom-slash-commands)
    - `GitHub CoPilot`: _did not find any good support yet for custom prompts_

### Connectivity by MCP servers (optional)
  - [Cursor](https://cursor.com/docs/context/mcp/directory): Follow the doc or for manual entry, go to `Settings` -> `Tools & MCP` -> `+ New MCP Server`; edit `mcp.json` to input manually.
  - **Jetbrains**: Settings are separate for official [AI Assistant](https://www.jetbrains.com/help/ai-assistant/mcp.html#connect-to-an-mcp-server) vs [Junie](https://www.jetbrains.com/help/junie/model-context-protocol-mcp.html) or `GitHub CoPilot` plugins etc; have to add separately for each.
  - [Windsurf](https://docs.windsurf.com/windsurf/cascade/mcp)
  - [Claude Code](https://code.claude.com/docs/en/mcp#installing-mcp-servers)
  - **Some useful servers**:
    - [Confluence (Atlassian-Jira)](https://support.atlassian.com/atlassian-rovo-mcp-server/docs/setting-up-ides/)
    - [GitHub](https://github.com/mcp/github/github-mcp-server)
    - [Figma](https://help.figma.com/hc/en-us/articles/32132100833559-Guide-to-the-Figma-MCP-server):
      - Prefer local server
      - [Cursor setup](https://developers.figma.com/docs/figma-mcp-server/local-server-installation/#cursor)
      - [Jetbrains](https://developers.figma.com/docs/figma-mcp-server/local-server-installation/#other-editors)
      - [Claude Code](https://developers.figma.com/docs/figma-mcp-server/local-server-installation/#claude-code): `claude mcp add --transport http figma-desktop http://127.0.0.1:3845/mcp`

  - **N.B.**: _Prefer official artifacts and local setup by docker etc._

## Resources
Community contributions and example of Rules and MCP servers:
  - [Cursor Directory](https://cursor.directory/): Search for [Rules](https://cursor.directory/rules) of your preference e.g. **Javascript, Typescript, NodeJS, Python, Java, PHP, GoLang, DevOps, Azure, AWS** etc.
  - [Windsurf Directory](https://windsurf.com/editor/directory)
  - MCP Servers info:
    - https://cursor.directory/mcp
    - https://github.com/mcp

## About this repo
- [Release v1](https://github.com/Hasan-Cefalo/ai-starter-nextjs/releases/tag/v1-ai-setup-ready): can use this tag by forking to have only the initial AI setup layout. Modify the rules as per the project needs.
- [Release v2](https://github.com/Hasan-Cefalo/ai-starter-nextjs/releases/tag/v2-initial-nextjs-app): has the initial NextJS app generated from the v1 rules and is working. No other features. Can checkout this tag to experiment further.
- From main branch, updated setup can be obtained.
- Some example branches are present which contains codes generated by using Figma MCP and codes generated by variation of Agents.

## Some feedback
- The same model can generate different output using different AI agents. Agents are also updated often, so output can vary after updates.
- Focus on having a proper rules and context setup first and have Agentic output working, matching the project needs. Token optimization can be focused on later.
- As the project grows by AI codes, or Agentic dev is applied on existing projects, agents become more trained on codebase context and will not generate random codes. Project convention and needs can be trained by rules and templates.

