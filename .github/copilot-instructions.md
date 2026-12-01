# GitHub Copilot Instructions for Research Tree (Continued)

## Mod Overview and Purpose

Research Tree (Continued) is a RimWorld mod that provides a better research tree, including automatically generated research projects, search functionality, and the ability to queue research projects. The mod also includes compatibility with various other mods and translations in multiple languages.

## Key Features and Systems

- Automatically generated research tree to maximize readability.
- Shows research projects, buildings, plants, and recipes unlocked by each research project.
- Projects can be queued, and colonists will automatically start the next project when the current research project completes.
- Search functionality to quickly find research projects.
- Research can be added/moved to the front of the queue with Ctrl+Leftclick.
- Current progress values on not finished projects.
- Locked camera when opening the research window.
- Mod options for when the tree should be generated and whether the game should pause when the tree is open.
- Caching of research nodes to avoid stuttering with large research trees.
- Scroll-wheel scrolling when holding Ctrl.
- Scroll-bar for the research queue to be able to see all queued projects.
- Option to hide the "Missing Meme" warning when selecting research.
- Option to hide research that is blocked by tech-limiting mods instead of just disabling them.

## Coding Patterns and Conventions

- The mod is written in C# and uses XML for definitions.
- The mod uses the brrainz.harmony library for patching.
- The mod follows the RimWorld coding conventions and best practices.
- The mod includes unit tests for some of the functionality.

## XML Integration

The mod uses XML for defining various aspects of the mod, such as main tab definitions and patches. The XML files are located in the `Defs` and `Patches` directories.

## Harmony Patching

The mod uses Harmony patching to modify the behavior of the original RimWorld game. The patches are located in the `Patches` directory.

## Suggestions for Copilot

- Use the code snippets provided in this instruction file as examples for coding patterns and conventions.
- Use the XML definitions and patches as examples for XML integration and Harmony patching.
- Use the mod options and features as examples for implementing new features and functionality.
- Use the unit tests as examples for writing unit tests for the mod.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Temporary files

- Do not create temporary files, build output, test artifacts, or Copilot session
  folders inside the mod root.
- Store temporary artifacts under `%USERPROFILE%\CopilotTemp\[modname]`.
- Direct build and test output there as well, without changing project settings.
- Clean up task-specific temporary artifacts when finished.

## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- When mentioning SonarQube issues, automatically use the SonarQube MCP service to fetch and address issues instead of making inferred fixes without querying SonarQube first.
- When mentioning the rimworld log, automatically use the Rimworld MCP service to fetch the log.

