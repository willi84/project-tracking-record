# Changelog

```
⭐ - Feature
📄 - Documentation
⚙️ - Setup
```

## [1.0.3] - 2026-06-23
* fix small issues

## 🐛 fix
* Fix schema error and changelog order

## [1.0.2] - 2026-06-22
Add ADR support to the schema and fix schema reference in `PROJECT.json` file to local schema.

## ⭐ Properties
* add new optional property `📜 architecture` to reference architecture decision records (ADRs) of the project
* adding an ADR for this project

## 🐛 fix
* fix schema reference in `PROJECT.json` file to local schema because the changes to the master are not remote available yet.

## [1.0.1] - 2026-06-22

## 📄 Documentation
* add option to reference remote schema in `PROJECT.json` file
* add changelog file

## ⚙️ Setup
* publish schema to GitHub Pages to make it available as remote schema: `https://willi84.github.io/project-tracking-record/project.schema.json` 

## [1.0.0] - 2026-06-22
* Initial release of the project tracking record.

## ⭐ Properties
* required: `$schema`, `🗂️ name`, `⚖️ license`, `👩 author`, `🚦 status`.
* optional: `🎯 goal`, `🔖 version`, `📄 id`.
