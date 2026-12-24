# PokéQuest — World 1.5

Full-screen responsive Pokémon-inspired study RPG prototype.

## Play
Open `index.html` in a modern browser. An internet connection is used for community Pokémon and trainer sprites.

## Controls
- Move: WASD / arrow keys
- Interact: E / Space
- Menu: M or MENU button
- Mobile: on-screen D-pad and interact button
- Close menu: Escape / Return to Game

## Current systems
- Expanded trainer roster with filters (protagonists, anime characters, rivals and professors)
- Starter selection across generations
- Outdoor town map and enterable Pokémon Center
- Nurse Joy study terminal, telephone booth records and Pokémon PC
- Full-screen in-game tabs: Home, Study, Trainer, Party, Pokédex, Records, Credits and Settings
- Study timer persists while the menu is closed and across page refreshes
- XP, session history, trainer rank and partner XP saved locally
- Partner follower movement and animated Pokémon sprite attempt with static fallback
- Starter evolution milestone prototype
- Credits/attributions screen and exportable local save

## Important limitations
This is still a prototype. Trainer artwork is loaded from a public sprite directory using a curated-but-incomplete filename map; unavailable filenames fall back to a drawn pixel trainer. Community asset permissions and individual artist credits must be verified before public distribution. The town/interior art is original canvas-drawn placeholder art, not a finished commercial-grade tileset. Evolution logic is only a first-stage milestone prototype and needs species-specific validation. No live-browser QA has been performed yet.
