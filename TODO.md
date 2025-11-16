# TODO

## Investigate Alternative Dotfile Management Tools

**Task**: Research and compare alternative dotfile management tools to stows, evaluate potential feature additions, and explore interoperability opportunities.

### Tools to Investigate

#### Stow Wrappers (Most Similar)
- **stoww** (https://github.com/jpasquier/stoww)
  - Shell script wrapper with pre/post-installation hooks
  - .stowed flag file management
  - File exclusion capabilities
  - Full GNU Stow compatibility

- **kaumanns/dotfiles** (https://github.com/kaumanns/dotfiles)
  - GNU Stow wrapper with git submodule support

#### Multi-Repository Solutions
- **vcsh**
  - Multiple git repos in $HOME without symlinks
  - Uses bare git repositories
  - Branch support for different systems

- **multigit**
  - Overlays multiple git repositories onto same directory

#### Full-Featured Alternatives
- **chezmoi** (~16.6k stars)
  - Copies files instead of symlinks
  - Templating and secrets management
  - Cross-platform support

- **yadm** (~6k stars)
  - Git wrapper using bare repos
  - System-specific alternate files
  - Templating and encryption

- **Tuckr**
  - Stow-inspired, written in Rust
  - Claims interchangeability with Stow

- **rcm** (~3.2k stars)
  - Shell scripts for dotfile management
  - Popular on macOS

### Research Goals

1. **Feature Comparison**
   - What features do these tools have that stows lacks?
   - Which features align with stows' philosophy of simplicity?
   - Are there low-hanging fruit features worth adding?

2. **Potential Features to Consider**
   - Pre/post-installation hooks (like stoww)
   - Better error handling/validation
   - Dependency ordering between stow directories
   - Template/variable support for .stowrc files
   - Dry-run/preview mode
   - Conflict detection before stowing
   - Git submodule awareness

3. **Interoperability**
   - Can stows work alongside vcsh/yadm?
   - Should stows detect and respect other tools' metadata?
   - Could stows provide a migration path from other tools?
   - Should stows follow any dotfile tool conventions?

4. **Design Philosophy**
   - Maintain stows' focus on simplicity
   - Stay as a lightweight wrapper, not a replacement for Stow
   - Avoid feature creep from full-featured alternatives

### Next Steps
- [ ] Install and test each tool
- [ ] Document feature comparison matrix
- [ ] Prototype 1-2 high-value features
- [ ] Determine interoperability requirements
- [ ] Update README if needed to position stows relative to alternatives
