# scratchpad

## TODO

- [ ] fix nomlib vcpkg port -- re-add to project vcpkg.json afterwards!

### src/Game.cpp

```cpp
  // Prefer the first existing candidate; the working directory (Resources)
  // is the runtime default.
  //filesystem::path cfg_dir = ok_paths.front();
  /* ok_paths.front() should contain either 
   * a) TTCARDS_DIR env value; 
     b) XDG_CONFIG_HOME + ttcards; 
     c) HOME + ".config/ttcards"; 
     d) use the existing repo or installed Resources dir as the last resort
  */
  filesystem::path cfg_dir = filesystem::path("/home/jeff/.config/ttcards");
```

