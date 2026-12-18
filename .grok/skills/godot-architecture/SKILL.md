---
name: godot-architecture
description: Establish maintainable Godot 4.7.2 project architecture and scene conventions.
---
# Godot Architecture
- Target Godot 4.7.2 and GDScript; prefer composition, clear scene ownership, typed scripts, signals, and focused nodes.
- Define autoload responsibilities carefully; avoid global state sprawl.
- Separate presentation, domain logic, persistence, and networking.
- Use Resources/data assets for tunable content where appropriate.
- Verify engine API compatibility and document scene contracts and dependencies.