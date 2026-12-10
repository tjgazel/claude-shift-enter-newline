# shift-enter-newline

A [Claude Code](https://claude.com/claude-code) mod that makes **Shift+Enter insert a newline** in the prompt. Enter still sends the message.

Claude Code has no Shift+Enter binding of its own: the default newline key is Ctrl+J. This mod adds one binding to your `keybindings.json`, so Shift+Enter inserts a newline wherever the terminal reports it:

```json
{ "context": "Chat", "bindings": { "shift+enter": "chat:newline" } }
```

Claude Code reloads that file on its own, so the change shows up without a restart.

## Install

At the prompt of a Claude Code terminal session:

```
/plugin install shift-enter-newline --marketplace tjgazel/claude-shift-enter-newline
```

Answer `y` to `Add marketplace?` and pick a scope. From a shell:

```
claude plugin install shift-enter-newline --marketplace tjgazel/claude-shift-enter-newline
```

The mod acts when a session starts. The first time it runs, a toast tells you what it changed.

## What it does to your files

- It **merges** the binding into `keybindings.json` and keeps everything else in the file. If the file does not exist it creates it.
- Before it changes an existing file it saves a copy next to it, once: `keybindings.json.shift-enter-newline.bak`.
- It **never overrides you**: if `Shift+Enter` already points to another action, or is set to `null`, it leaves the file alone and says so.
- If the file is not valid JSON it leaves it alone.
- The file is `CLAUDE_CONFIG_DIR/keybindings.json` when that variable is set, otherwise `~/.claude/keybindings.json` (`%USERPROFILE%\.claude` on Windows). Tested on Windows and Linux; macOS takes the same code path (`~/.claude`) but is untested.

## The `/shift-enter` command

| Command | Does |
| --- | --- |
| `/shift-enter` or `/shift-enter status` | Shows whether the binding is on and which file it is in |
| `/shift-enter off` | Removes the `shift+enter` binding **if it points to `chat:newline`** (whoever added it), and stops the mod from touching the file again |
| `/shift-enter on` | Turns it back on |

`/shift-enter off` never removes a `shift+enter` binding that points to another action. Uninstalling the plugin does not run any code, so run `/shift-enter off` first if you want the binding removed, or delete the `shift+enter` line from `keybindings.json` by hand.

## Your terminal has to cooperate

A terminal sees Shift+Enter as a different key from Enter only if it reports extended keys: Ghostty, Kitty, iTerm2, WezTerm, Warp and Windows Terminal 1.25 or later do; VS Code, Cursor and Zed need `/terminal-setup` once; gnome-terminal, older Windows Terminal and JetBrains IDEs do not. Terminals that do not report them deliver Shift+Enter as a plain Enter, so Claude Code cannot tell them apart, and no mod or setting can change that.

To check, type a few words and press Shift+Enter. If you get a new line, you are set. If your message is sent, use **Ctrl+J**, which inserts a newline in every terminal, or switch to a terminal that reports extended keys.

## Language

Messages are in English, and in Portuguese when the `language` setting of Claude Code is Portuguese.

## Develop

```
claude --plugin-dir <path to this folder>
claude plugin validate .
claude plugin test .
```

The merge and removal logic is covered by `hooks/register.test.ts`.

## License

MIT, see [LICENSE](LICENSE).

---

## Português

Mod do Claude Code que faz o **Shift+Enter quebrar a linha** no prompt. O Enter continua enviando a mensagem.

### Instalação

```
/plugin install shift-enter-newline --marketplace tjgazel/claude-shift-enter-newline
```

Responda `y` em `Add marketplace?` e escolha o escopo. O mod adiciona uma linha ao seu `keybindings.json` (`"shift+enter": "chat:newline"`), mesclando com o que já existe, guardando uma cópia do arquivo original e sem sobrescrever uma escolha sua. Use `/shift-enter status` para ver o estado e `/shift-enter off` para remover o atalho (só se ele apontar para `chat:newline`).

O terminal precisa informar o Shift+Enter como uma tecla diferente do Enter (Ghostty, Kitty, iTerm2, WezTerm, Warp, Windows Terminal 1.25 ou mais novo; no VS Code, rode `/terminal-setup` uma vez). Se o Shift+Enter enviar a mensagem, use o **Ctrl+J**, que quebra a linha em qualquer terminal.
