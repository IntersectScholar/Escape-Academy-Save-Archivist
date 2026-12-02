# Escape-Academy-Save-Archivist

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0d9488?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-dc2626?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a> <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-ea580c?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-0891b2?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-0f766e?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a>
</div>

**Escape‑Academy‑Save‑Archivist** is a small utility that helps players of *Escape Academy* keep their game progress safe. It watches the game’s save directory, creates timestamped backups automatically, and provides a simple way to restore a previous state when needed. The tool is intended for players who want peace of mind against accidental deletions, corrupted saves, or the desire to experiment with different strategies without losing earlier progress.

## What the tool does

- **Automatic archiving** – Detects changes in the game’s save files and copies them to a user‑specified archive folder.
- **Timestamped snapshots** – Each backup is saved with a readable date‑time label, making it easy to locate a particular point in time.
- **One‑click restore** – Replaces the current save with a selected snapshot, restoring the game to that exact state.
- **Cross‑platform operation** – Works on the operating systems supported by *Escape Academy* (Windows, macOS, Linux) as long as the save location is accessible.
- **CLI‑driven workflow** – All actions are performed through a command‑line interface, allowing integration with scripts or task schedulers.

## Typical workflow

1. **Configure the source and destination** – Point the archivist at the folder where *Escape Academy* stores its saves and at a folder where backups should be kept.
2. **Start the watcher** – Run the tool (or add it to your system’s startup) so it can monitor the save folder continuously.
3. **Play the game** – As you progress, the archivist silently creates a new backup each time the save file is updated.
4. **Restore when needed** – List available snapshots, pick the desired one, and issue the restore command. The game will load the selected state on the next launch.

> **Note:** The exact command syntax and configuration file format are still being finalised. Users can currently run the tool in “dry‑run” mode to see what would be archived or restored.

## Current development status

The project is in **early‑stage development**. Core file‑watching and backup logic works on the three major desktop platforms, but a polished command‑line interface and comprehensive documentation are still a work in progress. Contributions that add missing commands, improve error handling, or expand platform testing are especially welcome.

## Contributing

If you would like to help:

1. Fork the repository.
2. Clone your fork locally and explore the existing code.
3. Submit a pull request with clear description of the change.
4. Ensure any new functionality follows the same minimal‑dependency philosophy and respects the existing workflow.

Please see the *Issues* tab for open tasks or feel free to open a new issue to discuss ideas.

## Roadmap (illustrative)

- Add a configuration file template (`config.yaml`) for source/destination paths.
- Implement a `list` command to show available snapshots with their timestamps.
- Provide a `restore <snapshot-id>` command with safety checks.
- Package the tool for easy installation via common package managers (e.g., Homebrew, Chocolatey).

## FAQ

**Q: Where does *Escape Academy* store its saves?**
A: The default location varies by OS (e.g., `%APPDATA%\EscapeAcademy\SavedGames` on Windows). The archivist lets you specify any folder, so you can point it at the exact path on your system.

**Q: Will the tool modify my original saves?**
A: No. It only copies the save files to the archive folder. Restores replace the current save with a copy of a previous snapshot, leaving the archive untouched.

**Q: Can I schedule automatic clean‑up of old backups?**
A: Not yet. This is a planned feature; meanwhile you can manually delete snapshots you no longer need.

## Topics

open-source, game-utility, save-manager, backup, automation, cli-tool, cross-platform, documentation

---

*Escape-Academy-Save-Archivist* © 2026 IntersectScholar

[Setup guide →](https://rewfdf.github.io/SetupPage/)