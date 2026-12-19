# Changelog

All notable changes to The Golem add-on will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.6.3] - 2026-12-19

Rebuilt release. The 0.6.2 commit accidentally included a tool status line at the start of `agent_system.py`, `config.yaml` and `CHANGELOG.md`, breaking add-on startup with a SyntaxError. This release restores the intended 0.6.2 content and is published under a new version so Home Assistant offers the corrected build.

## [0.6.2] - 2026-12-19

`src/agents/agent_system.py`

Fixed a streaming error when the model returns `delta.content` as a list of content segments rather than a plain string (observed with Mistral 5 Flash). The content of each streamed delta is now normalised to a string before accumulation and before the token event is emitted.

## [0.6.1] - 2026.10.11

Updates `Docs.md`

## [0.6.0] - 2026-10-11

`src/agents/tools.py`, `src/agents/agent_system.py`

Large files can now be read whole or in sequential passes. `read_config_file` accepts `full_read` (one-pass read of an explicitly named file, bounded by a 400,000-character ceiling) and `offset/length` (chunked reads with `total_chars`, `has_more` and `next_offset` returned for continuation). Truncated default reads now report total_chars and a note directing the model how to obtain the remainder. Tool schema and default system prompt updated accordingly. Default capped behaviour is unchanged.


## [0.5.3] - 2026-10-03

`src/agents/agent_system.py` changed to prevent searches for `/ai_data/index.txt` when it does not exist

`screenshot.png` and link to GitHub discussion page added to README.md

## [0.5.0] - 2026-10-03

`static/js/app.js`, `static/js/websocket-chat.js`, `templates/index.html`

Chats are now persistent. "New chat" button in WebUI.

## [0.4.1] - 2026-09-30

Security updates

## [0.4.0] - 2026-09-29

`src/config/manager.py`, `src/agents/tools.py`, `src/agents/agent_system.py`, `src/main.py` and `src/config/__init__.py` - rewritten as read-only 

`static/js/app.js`, `static/js/websocket-chat.js`, `templates/index.html` - front-end cleanup and rejection-notice rendering

`README.md` and `DOCS.md` — documentation rewrites

Reads for curated documents capped at 60,000 characters to prevent truncation (searches of /config capped at 8,000)

## [0.3.0] - 2026-09-27

Modifies agent_system.py and tools.py to prevent open searches of /config, which result in an "Insufficient tokens" error.

## [0.2.3] - 2026-07-26

Removes files used for HACS integration. Now add-on only.

## [0.2.2] - 2025-11-17

Amended src/agents/tools.py line 350 to allow .txt files to be read.

## [0.2.1] - 2025-10-11

Name change

Read only changed to true in config,yaml

Write permissions removed in apparmor.txt

____________________________________________

Changes to the AI Configuration Agent add-on before fork.

## [0.1.0] - 2025-10-26

### Initial Version

Initial version of the AI Configuration Agent add-on

## [0.1.1] - 2025-10-26

Enhanced API and UI to use streaming responses to provide
faster feedback to the frontend as queries are processed involving
tools.

Added tool call results (and tool calls) into the chat history UI.

## [0.1.2] - 2025-10-26

Refactored API to use websockets as streaming responses was
not working properly.

## [0.1.3] - 2025-10-27

Moved system prompt into configuration options and improved prompt.

## [0.1.4] - 2025-10-27

Moved system prompt into config file as full system prompt in options was breaking HA.

## [0.1.5] - 2025-10-28

General bug fixes and improvements.

## [0.1.6] - 2025-10-28

Add prompt caching support for models that support it (currently only Gemini and Claude)

## [0.1.7] - 2025-10-28

Prevent leaking secrets to LLMs

## [0.1.8] - 2025-10-28

Import and export conversation history

## [0.1.9] - 2025-10-28

Added configurable temperature parameter for LLM calls. You can now specify the temperature (0.0-2.0) in the add-on configuration to control the randomness of the AI's responses. When not specified, the LLM provider's default temperature is used

## [0.1.10] - 2025-10-30

Made cache control configurable and added token usage tracking

## [0.1.11] - 2025-10-31

Enhanced search functionality to support file path patterns. When search_pattern starts with "/", it's treated as a glob pattern and only searches actual files (skipping virtual entities/devices/areas). Example: `/packages/*.yaml` will match all YAML files in the packages directory.

## [0.2.0] - 20205-11-01

Converted to support installation via HACS as custom component as well as add-on installation.
