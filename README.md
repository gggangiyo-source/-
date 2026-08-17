# Chat Persona Lore

Chat Persona Lore is a SillyTavern extension for chat-specific persona and world notes.

It does not edit your base persona. Instead, it saves extra notes per chat and injects them into the generation prompt through SillyTavern's extension prompt API. It opens from the magic-wand Extensions menu beside the message input area.

## What It Is For

- Add a world setting that must apply to the current chat.
- Add temporary or alternate character settings.
- Add user persona additions for one room.
- Keep relationship dynamics, tone rules, and continuity notes separate from the base persona.
- Save your own reusable presets.
- Copy Quick Edit + Detail Overrides settings from one chat into another.
- Generate a first greeting, or generate a continuation from the most recent messages in the current chat.
- Preview exactly what will be injected.

## Install

1. Create a GitHub repository.
2. Upload the contents of this folder to the repository root.
   - `manifest.json` must be at the top level of the repository.
   - Do not upload it as `outputs/chat-persona-lore/manifest.json`.
2. In SillyTavern, open Extensions.
3. Use Install Extension and paste the GitHub repository URL.
4. Refresh SillyTavern.
5. Click the magic-wand Extensions menu beside the message input and open Chat Persona Lore.

## Usage

1. Open a chat.
2. Click the magic-wand Extensions menu.
3. Select Chat Persona Lore.
4. Fill in any fields you want: World Setting, Character Notes, User Notes, Relationship, Scene Rules, or Continuity Notes.
5. Keep Enabled checked.
6. The notes are injected only for the current chat.

## Copy Between Chats

The sidebar includes a "다른 채팅에서 복사" (Copy From Another Chat) card. It lists every other chat that already has Chat Persona Lore data saved, labeled by that chat's Title field (or its internal chat key if no title was set).

Clicking an entry copies that chat's Quick Edit fields (World Setting, Character Notes, User Notes, Relationship, Scene Rules, Continuity Notes) and its Detail Overrides into the current chat. It asks for confirmation if the current chat already has data, and the action can be undone with the undo button. Generated/saved greetings are never copied this way, since they're specific to each chat's own generation history.

## Presets

The popup includes built-in draft buttons for:

- Omegaverse
- Sentinelverse
- Sex Pistols-style furry / therian setting
- Dom/sub verse

You can also enter your own settings, type a preset name, and save the current form as a reusable preset. Saved presets can be applied or deleted from the popup.

## Greeting Generator Modes

The Greetings tab has a "생성 모드" (Generation Mode) selector with two options:

- **새 오프닝 인사말 (New Opening Greeting)**: the original behavior. Generates fresh first-message candidates for starting the roleplay from scratch, using the character card, persona, and Chat Persona Lore notes as source material.
- **직전 메시지 이어쓰기 (Continue From Recent Messages)**: pulls the most recent messages from the current chat (the count is configurable, default 10) and asks the model to generate distinct next-message candidates that continue the scene from exactly where it left off, instead of writing a new opening. This is useful for generating alternate branches partway through a conversation.

Both modes share the same tone/style field, additional-instructions field, avoid-repeat option, and API connection settings. Results from either mode land in the same generated list and can be copied, saved, or deleted the same way.

## Prompt Priority

The injected prompt tells the model to treat Chat Persona Lore entries as mandatory chat-specific canon.

If the base persona, character sheet, scenario, or character card conflicts with Chat Persona Lore, the Chat Persona Lore value wins for the current chat. For example, if a base sheet says a character is a smoker but this extension says non-smoker, the model is instructed to use non-smoker.

The base personality, voice, and background should still be preserved where Chat Persona Lore is silent.

## Injection Defaults

- Position: Before Main
- Depth: 0
- Role: System

These are the recommended defaults for stronger priority. Existing installs that still have the old default of In Chat / Depth 4 / System are automatically migrated to Before Main / Depth 0 / System.

## Notes

This extension was designed as a lighter companion to world/persona workflows such as AU World Builder. It focuses on manual per-chat control instead of automatic world generation.
