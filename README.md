# Kosmodrom extension for Gemini CLI

> **No longer supported.** Use the [Kosmodrom plugin for Google Antigravity](https://github.com/Kosmodrom-ai/plugin-antigravity)
> instead: Google has [moved Gemini CLI users to Antigravity](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/).
>
> ```sh
> agy plugin install https://github.com/Kosmodrom-ai/plugin-antigravity
> ```
>
> **Расширение больше не поддерживается.** Вместо него — [плагин Космодрома для Google Antigravity](https://github.com/Kosmodrom-ai/plugin-antigravity).

Connects Gemini CLI to [Kosmodrom](https://kosmodrom.ai), a task tracker for product teams, through the Kosmodrom MCP server.
The agent can read and update projects, features, tasks and bugs, work with team chats, worklogs and agent memory, and
read the code of the product repositories connected to Kosmodrom - on behalf of the signed-in user and within their
privileges.

## Servers

| Server | Address | Sign-in |
|---|---|---|
| `kosmodrom` | `https://mcp.kosmodrom.ai` | OAuth: the client opens Kosmodrom sign-in and asks to allow access |
| `kosmodrom-token` | `https://mcp-pat.kosmodrom.ai` | Personal access token in the `KOSMODROM_TOKEN` variable |

A personal token is issued in the Kosmodrom profile, **AI agents** tab. Tokens have the `read` scope and, optionally,
`write`; a token can be revoked in the profile at any time.

## Install

```sh
gemini extensions install https://github.com/Kosmodrom-ai/plugin-gemini
```

The installer asks for a Kosmodrom personal access token. It is optional: press Enter to skip it. Restart Gemini CLI,
then choose one way to sign in:

- **OAuth** - run `/mcp auth kosmodrom` in Gemini CLI, confirm, and allow access on the Kosmodrom page in the browser.
  Without a token Gemini CLI reports a missing setting and shows `kosmodrom-token` as disconnected; this does not affect
  `kosmodrom`. To turn the unused server off, run `/mcp disable kosmodrom-token`.
- **Personal token**, for example on a server without a browser - enter it during installation or later with
  `gemini extensions config kosmodrom KOSMODROM_TOKEN`, then restart Gemini CLI. The `kosmodrom-token` server connects,
  and `kosmodrom` needs no sign-in. Gemini CLI keeps the token in the system keychain, or in its own encrypted file
  where there is no keychain.

Update to the latest release with `gemini extensions update kosmodrom`.

## What the agent gets

- Tools to search and read tasks, features and products, create and update them, move tasks through their stages,
  read and write chat messages, read code of the product repositories.
- Workspace conventions and team notes, delivered by the server in the session and product context; the language of
  tool descriptions and conventions follows the company language (English or Russian).

Deleting data and releasing versions happen only at the user's explicit request.

## Other clients

Kosmodrom plugins for [Cursor](https://github.com/Kosmodrom-ai/plugin-cursor), [VS Code and Copilot CLI](https://github.com/Kosmodrom-ai/plugin-vscode), [Kimi Code](https://github.com/Kosmodrom-ai/plugin-kimi-code) and [ChatGPT](https://github.com/Kosmodrom-ai/plugin-chatgpt) live in their own repositories.

## License

[MIT](LICENSE)

---

## Кратко по-русски

Расширение Космодрома для Gemini CLI. Сервер `kosmodrom` входит через OAuth (`https://mcp.kosmodrom.ai`), сервер
`kosmodrom-token` - по персональному токену из профиля Космодрома, вкладка «AI Агенты»
(`https://mcp-pat.kosmodrom.ai`, переменная `KOSMODROM_TOKEN`).

Установка: `gemini extensions install https://github.com/Kosmodrom-ai/plugin-gemini`, запрос токена можно пропустить
клавишей Enter. После перезапуска - вход через OAuth командой `/mcp auth kosmodrom` или по персональному токену:
`gemini extensions config kosmodrom KOSMODROM_TOKEN`. Обновление: `gemini extensions update kosmodrom`.
