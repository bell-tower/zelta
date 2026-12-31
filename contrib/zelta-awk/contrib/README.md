# Zelta Contrib

This directory contains optional project-adjacent tools and integrations. They are useful with Zelta, but are not required by the core runtime.

Current areas:

- `belta/`: Experimental or legacy related material.

Keep core Zelta behavior in `bin/`, `share/zelta/`, and `doc/`. Use `contrib/` for discoverable extras that should travel with the repository but should not be installed or loaded by default.

The wiki, agent skill, and `zrecurseback` moved to `doc/wiki/`, `skills/`, and `contrib/zrecurseback/` at the top of the Zelta repository.
