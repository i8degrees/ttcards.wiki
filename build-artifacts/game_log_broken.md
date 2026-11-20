- `build/debug/bin/ttcards-d` bad

```
INFO: INIT: creating window
DEBUG: tt::MainMenuState::MainMenuState(nom::SDLApp *)
DEBUG: virtual void tt::MainMenuState::on_init(nom::void_ptr)
DEBUG: Game loaded from: /home/jeff/.config/ttcards/SavedGames/Decks/player.json
DEBUG: Game loaded from: /home/jeff/.config/ttcards/SavedGames/Decks/opponent.json
DEBUG: tt::CardsMenuState::CardsMenuState(nom::SDLApp *)
DEBUG: virtual void tt::MainMenuState::on_exit(nom::void_ptr)
DEBUG: virtual tt::MainMenuState::~MainMenuState()
DEBUG: virtual void tt::CardsMenuState::on_init(nom::void_ptr)
DEBUG: Initializing game rules from existing configuration file...
DEBUG: Setting up game rule OPEN_RULESET
DEBUG: Setting up game rule ELEMENTAL_RULESET
DEBUG: Setting up game rule SAME_RULESET
DEBUG: tt::ConfirmationDialogState::ConfirmationDialogState(nom::SDLApp *)
DEBUG: virtual void tt::CardsMenuState::on_exit(nom::void_ptr)
**DEBUG: virtual void tt::CardsMenuState::on_pause(nom::void_ptr)**
DEBUG: virtual tt::CardsMenuState::~CardsMenuState()
DEBUG: virtual void tt::ConfirmationDialogState::on_init(nom::void_ptr)
ERROR: [ StateMachine.cpp : 181 ] Could not pop state: we are the only state in existence.
DEBUG: virtual tt::ConfirmationDialogState::~ConfirmationDialogState()
```
