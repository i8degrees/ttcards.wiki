# Segfault Debug Session Findings

## Symptom
`ttcards-d-0.11.0` crashes during `Game::on_init()` startup, shortly after the
log line:

```
INFO: INIT: creating window
```

The crash happens inside `nom::InputStateMapper` when the class touches its
`std::map<std::string, InputActionState>` member (`states_`).

## Backtrace

Standard debug build:

```
#0  std::_Rb_tree<...>::_S_right(_Rb_tree_node*)
#1  std::_Rb_tree<...>::_M_erase(_Rb_tree_node*)
#2  std::_Rb_tree<...>::clear()
#3  std::map<...>::clear()
#4  nom::InputStateMapper::clear()         InputStateMapper.cpp:189
#5  tt::Game::on_init()                    Game.cpp:1010
#6  main()                                 main.cpp:37
```

After removing `this->game->input_mapper.clear();`, the failure moved to the
later `insert` call:

```
#0  std::_Rb_tree<...>::_S_right(_Rb_tree_node*)
#1  std::_Rb_tree<...>::_M_get_insert_unique_pos
#2  std::_Rb_tree<...>::_M_emplace_unique
#3  std::map<...>::insert(...)
#4  nom::InputStateMapper::insert(...)     InputStateMapper.cpp:75
#5  tt::Game::on_init()                    Game.cpp:1156
```

## Observed Corruption

- The bogus tree pointers are ASCII text: `0x656372756f736552` is `Resources`,
  and `0x2f7469672e736472` looks like path text.
- Memory at `&input_mapper.states_` already looked wrong *before* any call
  used it, even though the pretty printer reported an empty map.
- The corruption causes `clear()` on an "empty" map to follow a bad pointer.

## Tests Performed

| Change | Result |
|--------|--------|
| Remove `input_mapper.clear()` | Crash moved to `InputStateMapper::insert("Game", ...)` |
| Add `-DNOM_DEBUG -DNOM_DEBUG_ASSERT -fPIC` to CXXFLAGS | Still crashed |
| Link against release `libnomlib-*.a` instead of debug `-d.a` | Still crashed |
| Rebuild with AddressSanitizer | Same `_Rb_tree::clear` / `insert` SEGV |
| Run older `build/debug-clang/bin/ttcards-d-0.11.0` | Starts and reaches MainMenuState |

## Conclusion So Far

The crash is not caused by the `clear()` line itself. It is an ABI / object-
layout mismatch on `nom::InputStateMapper` or one of its dependent types
(`InputActionMapper`, `InputAction`, `InputActionState`) between the `ttcards`
translation units and the linked `libnomlib-system` archive.

The working older binary links the release nomlib static archives and uses the
system SDL2 headers under `/usr/include/SDL2`. The current failing build uses
the installed `/usr/local/include/nomlib` headers, the debug `libnomlib-*-d.a`
archives, and vcpkg's static SDL2 / dependency headers, so there are several
places where the compiled layouts can diverge.

The next recommendation is to eliminate the installed nomlib mismatch by
rebuilding the nomlib debug install from source and ensuring ttcards links
against the freshly-installed archives and matching headers.
