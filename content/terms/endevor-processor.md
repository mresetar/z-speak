---
title: "Endevor Processor"
params:
  expansion: ""
  short: "A JCL-style procedure stored in Endevor itself that defines what generating, moving or deleting an element of a type actually does."
  ref: { title: "Broadcom TechDocs: Endevor — Processors", url: "https://techdocs.broadcom.com/us/en/ca-mainframe-software/devops/ca-endevor-software-change-manager/19-0/administrating/processors.html" }
  aka: ["processor", "generate processor", "move processor", "delete processor", "GPPROCSS", "type PROCESS"]
  related: ["Endevor", "Endevor Processor Group", "JCL", "Cataloged Procedure", "JCL Symbol", "Load Module", "Binder", "Condition Code", "Dependency Based Build"]
  links:
    - title: "Broadcom TechDocs: Writing Processors"
      url: "https://techdocs.broadcom.com/us/en/ca-mainframe-software/devops/ca-endevor-software-change-manager/19-0/administrating/processors/writing-processors.html"
    - title: "Broadcom TechDocs: Processor Keywords"
      url: "https://techdocs.broadcom.com/us/en/ca-mainframe-software/devops/ca-endevor-software-change-manager/19-0/administrating/processors/writing-processors/processor-keywords.html"
    - title: "Broadcom TechDocs: Sample generate processors"
      url: "https://techdocs.broadcom.com/us/en/ca-mainframe-software/devops/ca-endevor-software-change-manager/19-0/administrating/processors/sample-processors/generate-processors.html"
categories: ["Development"]
tags: ["development", "governance", "build"]
---

Endevor itself does not know how to compile COBOL. It knows that an element of a given **type** has to be processed when someone adds, generates, moves or deletes it. The processor says how. It is written in ordinary JCL syntax, nearly always as a `PROC` with symbolic parameters. Endevor does not submit it as a separate job: it runs it within the TSO session or batch job that is performing the action, and allocates each step's data sets as that step starts.

There are three kinds, and an action decides which ones run:

- **Generate** builds the outputs: precompile, compile, link-edit, Db2 bind, listing. ADD, UPDATE, GENERATE and RESTORE run it, and so does TRANSFER by default.
- **Move** handles the outputs when an element is promoted to the next stage. Usually it copies the load module, listing and component list. If the element should be rebuilt at the target instead, its processor group can say to run the generate processor on a move.
- **Delete** cleans up the outputs when an element is deleted or archived, and at the source location when it is moved away.

On top of JCL, processors get keywords of their own. `MAXRC` sets the highest acceptable return code for a step. `FOOTPRNT=CREATE` stamps the output member with the element's footprint, and `FOOTPRNT=VERIFY` checks it before a move. `MONITOR=COMPONENTS` has ACM record every input and output the step touches, which becomes the element's component list. `EXECIF` and IF/THEN/ELSE skip steps. Endevor also fills in symbols such as `&C1ELEMENT`, `&C1SY` and `&C1ST` for the element, system and stage being processed, which lets one processor serve the whole map.

Processors are elements too. They live under type **PROCESS**, usually in a single administration system, and a built-in processor called GPPROCSS checks their syntax and writes an executable form to the processor load library. The version that actually runs is the one in that load library, not the source you are reading, so an edited processor changes nothing until it has been generated. One point catches newcomers out: going over `MAXRC` does not stop the processor. The remaining steps still run unless `COND` or `EXECIF` prevents them. The action ends with return code 12, and a *processor failed* flag is set that blocks MOVE and TRANSFER of the element until a clean generate.

Names are up to eight characters, and the Broadcom samples follow a positional convention. For example, `GCIINBL` means **G**enerate, COBOL **II**, **N**o database, **B**atch, **L**oad module. For a migration to Git, the processors are where a site's real build logic lives: compiler options, link-edit rules and bind steps. Rebuilding that logic as Dependency Based Build scripts begins with reading them.
