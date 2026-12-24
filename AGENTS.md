<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.

## What Lovable manages

Rules outside this block are the project's own. Change the pieces below in
Lovable, not by hand. With the [Lovable MCP](https://mcp.lovable.dev)
connected, `send_message` asks Lovable to do it; otherwise ask the user to
use the editor.

- **Database.** Do not add or edit `supabase/migrations/` or `drizzle/`.
  Ask Lovable to change the schema.
- **Generated files.** Do not edit a file whose header says it is automatically
  generated.
- **AI gateway.** Keep model calls on Lovable's gateway, and keep
  `LOVABLE_API_KEY` out of browser code.
- **Connectors.** Lovable provides native connectors. `list_connectors` shows
  which are enabled; `get_connector_setup_url` only returns the dashboard link. When a
  connector is enabled, calls go through the connector gateway and need
  `LOVABLE_API_KEY`. When Lovable does not provide one, users can bring their
  own key and store it in Secrets.
- **Secrets.** Lovable manages them. Do not put secret values in the repo.
<!-- LOVABLE:END -->


## Project rules

- The game is built on three.js with the `3d-game` skill. Before any change to the game, its rendering or its performance, small fixes included, read that skill when it is in your skill list. Why: flicker, freezes and lag in a three.js scene have causes that the obvious fix misses.
- The game client is a prebuilt bundle in `public/game/` (no source maps); `src/routes/index.tsx` only loads it and draws the loading screen. Change the game by editing those bundle files in place. Why: the original source was never in the repository.
- Game media (models, sounds, images) are Lovable assets with pointers in `src/assets/game/`; the bundle references their `/__l5e/assets-v1/...` URLs as literals, so replacing a file means updating the URL in `public/game/` too. Why: the bundle cannot import pointer files.
- A car's facing is its `yaw` in the car table of `public/game/models3d-v6.js`: `0` lets the loader guess front and rear from lamp material names, `Math.PI*2` keeps the model as authored, `Math.PI` turns it around. Check a new car in the garage beside an existing one. Why: the guess misreads models without recognisable lamp names.
