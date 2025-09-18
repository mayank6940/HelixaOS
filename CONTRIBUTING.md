# Contributing to HelixaOS

Thanks for your interest in contributing! This is a learning‑focused hobby OS. Clarity and approachability matter more than raw performance.

## Ground Rules

- Keep PRs focused and small when possible.
- Prefer clarity and comments over cleverness.
- Describe rationale and testing steps in the PR.
- Avoid large refactors without discussion (open an Issue first).
- Be respectful and constructive.

## How to Contribute

1. Fork the repo, create a feature branch: `feature/<short-topic>`
2. Build locally and run in QEMU to test changes
3. Add brief comments for tricky hardware or bit‑twiddly code
4. Update README or docs if behavior/UX changes
5. Open a PR referencing any related Issues

## Development Setup

Prereqs (Linux recommended):

- i386-elf-gcc cross compiler
- nasm
- grub-mkrescue
- xorriso
- qemu-system-i386

Build & run:

```
make         # debug build
make run     # launch with GRUB menu
make clean
```

## Code Style (Lightweight)

- C99/gnu99, -Wall -Wextra
- Tabs/spaces: follow existing file conventions
- Keep functions short when possible; split helpers if a function grows large
- Name things explicitly; avoid abbreviations outside of well‑known terms (IDT, ISR, PIT)
- Keep public prototypes in the corresponding `*.h` when applicable

## Areas You Can Help

- Improve mouse IRQ robustness (PS/2, packet decode, emu quirks)
- Add a tiny heap allocator (bump → free‑list)
- Memory management primitives (page tables/macros)
- GUI polish (cursor, icon layout, simple compositor)
- Font improvements, text rendering utilities
- Clarify docs and troubleshooting

## Testing Changes

- Boot both Text and Framebuffer modes from the GRUB menu
- Use `make run-serial` to see serial logs (DEBUG build)
- Exercise the shell: `help`, `echo`, `div0`, `pf`, etc.
- Try different framebuffer resolutions (640x480x32 → 1024x768x32)

## Commit Messages

- Use imperative mood: "Add X", "Fix Y"
- Include context: what + why
- Reference issues: `Fixes #123` or `Refs #456`

## Reporting Issues

Open GitHub issues with:

- Clear reproduction steps (QEMU command or `make run`)
- Expected vs actual behavior
- Serial/log output if relevant
- Screenshots for framebuffer issues

## License

Please ensure contributions are compatible with the project license (to be added; MIT recommended). By submitting a PR, you agree your contribution will be licensed under the project’s chosen license.
