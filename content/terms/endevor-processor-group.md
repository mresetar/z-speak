---
title: "Endevor Processor Group"
params:
  expansion: ""
  short: "A named bundle of an element type's generate, move and delete processors plus their symbol overrides — one per build variant."
  ref: { title: "Broadcom TechDocs: Endevor — Using Processor Groups", url: "https://techdocs.broadcom.com/us/en/ca-mainframe-software/devops/ca-endevor-software-change-manager/19-0/administrating/processors/using-processor-groups.html" }
  aka: ["processor group", "proc group", "PROC GRP", "DFLT PROC GRP", "*NOPROC*"]
  related: ["Endevor", "Endevor Processor", "JCL Symbol", "COBOL", "Plan and Package", "Load Module", "Dependency Based Build"]
  links:
    - title: "Broadcom TechDocs: Processor Group Definition panel"
      url: "https://techdocs.broadcom.com/us/en/ca-mainframe-software/devops/ca-endevor-software-change-manager/19-0/administrating/processors/using-processor-groups/processor-group-definition-panel.html"
    - title: "Broadcom TechDocs: Suggested naming conventions for processor groups"
      url: "https://techdocs.broadcom.com/us/en/ca-mainframe-software/devops/ca-endevor-software-change-manager/19-0/administrating/processors/using-processor-groups/suggested-naming-conventions-for-processor-groups.html"
    - title: "Broadcom TechDocs: Symbol parameters"
      url: "https://techdocs.broadcom.com/us/en/ca-mainframe-software/devops/ca-endevor-software-change-manager/19-0/administrating/processors/writing-processors/symbol-parameters.html"
categories: ["Development"]
tags: ["development", "governance", "build"]
---

One element type rarely means one way of building. COBOL comes as plain batch, CICS, with Db2, or with both. Writing a separate processor for each combination, and again for each stage, would multiply processors without end. Endevor avoids that by splitting *how* from *with which values*. The processor is written once, with symbolic parameters. A processor group names the generate, move and delete processor to use and stores the symbol overrides for them: compiler options, the load library, whether to bind, where listings go. Any of the three processors may be left out, so a type for documentation may need only a move processor, but a group cannot contain two processors of the same kind.

A type can have many groups, and one of them is its default (the **DFLT PROC GRP** field on the type definition). Every element belongs to exactly one group. ADD assigns the default unless you name another, and later actions can switch the element to a different group. Groups are defined per environment, stage, system and type, so a group of the same name can point Stage 1 and Stage 2 at different libraries. Each group also names the group it maps to at the next location. Its definition answers two more questions: whether a MOVE runs the move processor or regenerates with the generate processor, and whether the processors may run in the foreground. The reserved group `*NOPROC*` runs no processors at all, and type PROCESS has a single, fixed group of its own.

The things that catch people out:

- **The group is the build definition.** "How is this program compiled?" can only be answered from its type, its processor group and the stage, by reading the group's overrides together with the processor itself.
- **Switching an element's group on a GENERATE runs the old group's delete processor first**, to remove outputs the new group will not produce.
- **Overrides are not checked until execution.** A mistyped symbol override stays hidden until someone generates an element that uses that group.
- If Stage 1 is the entry stage, the group has to exist in **both** stages.

Names are up to eight characters. Broadcom suggests a positional convention: `COBNBL` is COBOL, no database, batch, load module, and `COBNBL01` is a variant of it. Many sites follow something similar. When code moves to Git, the list of groups actually in use is the list of build variants the new pipeline must reproduce. In Dependency Based Build, each group usually becomes a language script plus property overrides, set per file or per group of files.
