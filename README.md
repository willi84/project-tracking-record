# project-tracking-record
A project to track all my projects

## 🚦 Status
Currrently is just JSON supported. In the future maybe also .yml or .md

## 👩 Author
Robert Willemelis

## ⚖️ License
Apache License 2.0

## 🚀 Getting Started

1. Create a `PROJECT.json` file in the root of your project.
2. Add the following minimal properties to the `PROJECT.json` file:

```json
{
  "$schema": "./project.schema.json",
  "🗂️ name": "<NAME>",
  "📄 id": "ROB-001",
  "⚖️ license": "Apache License 2.0",
  "👩 author": "Robert Willemelis",
  "🚦 status": "active"
}
```
3. Optionally, you can add more properties to the `PROJECT.json` file as needed. For this check the [project.schema.json](./project.schema.json) file for all available properties and their descriptions.