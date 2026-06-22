---
id: ADR-0001
version: 1.0.0
title: schema support for project tracking records (PTR)
status: accepted
date: 2026-06-22
authors:
  - Robert Willemelis
tags: [json, schema]
---
## Context
The project tracking record (PTR) is a simple way to provide meta-data for your project and to track all your projects in a standardized way, which allows machine readability and automation without the need for AI.

## Decision

### 1. JSON Schema
The PTR is defined by a JSON schema, which is currently available as local file and remote URL. 

#### 📋Reasoning: 
* **widely used standard:** JSON Schema is a widely used standard for defining the structure of JSON data. It allows us to define the required and optional properties of the PTR, as well as their types and descriptions.
* **easy to read and write:** JSON Schema is easy to read and write (esp. for Javascript) without extra dependencies. Its also fast readable for humans and machines (e.g. to automize the validation of the PTR files or read all projects).
* **editor support:** Many editors (e.g. VS Code) have built-in support for JSON Schema, which allows for easy validation and auto-completion when working with PTR files.
* **no AI needed:** A well defined structure of the PTR can be easily validated and processed without the need for AI, which can be more efficient and reliable in many cases.
* **mandatory and optional properties:** JSON Schema allows us to define mandatory and optional properties, which can help to ensure that the PTR files are complete and consistent. Name, ID, Author, Status and License should be mandatory. $schema needs to be mandatory to ensure that the PTR file is validated against the correct schema. 
* **extensible:** JSON Schema allows for easy extension in the future if we want to add more properties or support for other formats (e.g. YAML or Markdown).
* **Emoji-Supported:** JSON Schema allows us to use emojis in the property names, which can make the PTR files more visually appealing and easier to understand at a glance. For example, using "👩 author" instead of just "author" can help to quickly identify the purpose of the property.
* **remote schema availability:** By referencing a remote schema, we can ensure that all PTR files are validated against the most up-to-date version of the schema without the need to update each PTR file individually. This can help to ensure consistency and reduce maintenance overhead in the long run.

#### ⚠️ Risks
* **limited to JSON:** Currently, the PTR is only supported in JSON format. This may limit its adoption for projects that prefer other formats (e.g. YAML or Markdown). However, in the future we may also support other formats.
* **syntax issues:** A small disadvantage is the issue of syntax errors in JSON files, especially with commas and quotes. 
* **no linking:** JSON Schema does not support linking to other files out of the box.
* **Emoji-Supported:** While using emojis in property names can make the PTR files more visually appealing, it may also cause issues with certain tools or libraries that do not support emojis in JSON keys. However, most modern tools and libraries should be able to handle this without any issues.
* **remote schema availability:** If the PTR files reference a remote schema, there is a risk that the schema may become unavailable or change without notice, which could lead to validation issues. However, this can be mitigated by also providing a local copy of the schema as a fallback option. But linking to a remote schema can cause security issues if the remote schema is compromised. However, this can be mitigated by ensuring that the remote schema is hosted on a secure and trusted platform (e.g. GitHub Pages) and by regularly monitoring the schema for any changes or updates.

#### 📎 similar approaches
* **publiccode.yml:** [Publiccode](https://yml.publiccode.tools/index.html) is a similar approach to the PTR, but using YAML and the purpose is for public administration open source software.

### 2. License
The PTR is licensed under the Apache License 2.0, which is a permissive open source license that allows for wide usage and modification of the PTR.
#### 📋Reasoning: 
* **Open Source:** The Apache License 2.0 is a widely used open source license that allows for free use, modification, and distribution of the PTR. This encourages collaboration and contributions from the community.
* **Permissive:** The Apache License 2.0 is a permissive license, which means that it allows for the PTR to be used in both open source and proprietary projects.
* **License copyright notice:** The Apache License 2.0 requires that a copyright notice and a copy of the license be included in any distribution of the PTR, which helps to ensure that the original authors are credited for their work ❤️.
* **legal protection:** The Apache License 2.0 provides legal protection for both the authors and users of the PTR, which can help to mitigate potential legal issues that may arise from the use of the PTR.

#### ⚠️ Risks
* **License compatibility:** The Apache License 2.0 may not be compatible with all other licenses, which could limit the use of the PTR in certain projects. However, it is a widely used license and is generally compatible with many other licenses.

## 🔮 Future Considerations

* [ ] **support for other formats:** In the future, we may want to support other formats for the PTR, such as YAML or Markdown, to accommodate different preferences and use cases.
* [ ] **versioning:** Adding automatism to track changes and versions of the PTR files.
