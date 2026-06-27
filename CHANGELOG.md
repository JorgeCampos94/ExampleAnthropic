# Changelog

All notable changes to this project will be documented in this file.

---

## [Unreleased]

Initial documentation and Skills organization for the project. This release introduces the `pr-descriptions` Claude Code Skill, consolidates all Skills under a dedicated `skills/` directory, and adds bilingual project documentation (Spanish and English). The focus is on establishing a clear project structure and onboarding experience for developers.

### ✨ Added

- `pr-descriptions` Skill for drafting standardized Pull Request descriptions (What / Why / Changes) based on the branch diff.

### 🚀 Improved

- Consolidated Skills under a dedicated `skills/` directory by moving `pr-descriptions/SKILL.md` to `skills/pr-descriptions/SKILL.md`.

### 📚 Documentation

- Added `README.md` (Spanish) with project overview, structure, Skills table, installation, requirements and roadmap.
- Added `README_EN.md` (English) with equivalent content plus repository metrics.

### ⚙ Configuration

- Base Android project configured with Gradle Kotlin DSL (`build.gradle.kts`, `settings.gradle.kts`, Gradle wrapper).

---

## 💡 Developer Notes

- Skills are now centralized in the `skills/` directory; future Skills should follow the same layout (`skills/<skill-name>/SKILL.md`).
- Documentation is maintained in two languages — keep `README.md` (Spanish) and `README_EN.md` (English) synchronized in content, not as literal translations.
- The project license is still pending definition.

---

## 📊 Release Metrics

- Files modified: 0
- Files added: 3 (`skills/pr-descriptions/SKILL.md`, `README.md`, `README_EN.md`)
- Files removed: 0 (1 file relocated)
- Estimated impacted modules: 1 (Skills / documentation)
- Unit tests added: 0
- Documentation updated: Yes (READMEs added)
