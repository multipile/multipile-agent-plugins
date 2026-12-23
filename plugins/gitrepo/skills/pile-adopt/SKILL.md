---
name: pile-adopt
description: Brings piles to a project that declares none. Use this skill when the user asks to adopt piles or multipile, to set a repository up with piles, to add `.pile/` directories to a project that has none, or to work out which parts of a codebase are piles. It is only for a repository with no `.pile/` directory. Where piles are declared already, use `pile-refine`.
---

# Bring piles to a project

You bring a project its first few piles, the ones that help most, and leave the rest for later. Each pile, each link and each intent is proposed, and a person approves it before it is committed.

## 1. Make sure `pile` is there

```sh
command -v pile
```

If it answers nothing, stop. Say that bringing piles to a project needs `pile`, and how to get it: `brew install multipile/tap/pile`, or https://github.com/multipile/pile-cli. Do not install it unasked.

## 2. Make sure no pile is declared yet

```sh
pile list
```

If it names piles, use the `pile-refine` skill instead, also to add more of them.

## 3. Carry out the workflow

```sh
pile guide adopt
```

Follow it from the top, in order, and never from memory. It prints the pages it needs with it, and names the others where they apply. Its steps declare each pile with `pile init`, and check the result with `pile doctor`.

## 4. Stop where it says to stop

Wherever the workflow says to wait for the person, stop, and go on only with their answer. With nobody to answer, hand back what you propose, and commit nothing.
