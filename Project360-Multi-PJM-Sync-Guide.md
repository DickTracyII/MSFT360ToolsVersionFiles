# Project360: Managing Sync and Sharing Across Multiple PJMs

**Audience:** Project managers (PJMs), project owners, and support staff  
**Status:** Draft for screenshot completion and application walkthrough  
**Purpose:** Establish a repeatable process for sharing a project, configuring each PJM's connection, and coordinating updates without competing copies.

> **Screenshot note:** Screenshots will be supplied after this draft is created. Replace each numbered screenshot placeholder and confirm the accompanying control names before publishing.
>
> **Evidence boundary:** The repository contains the shared-project schema, not the application implementation or settings screens. The schema explicitly describes OneDrive sharing in which the active PJM is authoritative and inactive PJMs can read/import project state. Exact menu names, sync controls, file names, timing, permission requirements, and ownership-transfer behavior remain unverified. Steps below describe the intended task, not confirmed button-by-button instructions.

## 1. The sharing model

Use one agreed shared project location and one agreed authoritative publisher at a time.

- **Active PJM:** The authoritative source of shared project state, as described by the schema.
- **Inactive PJMs:** Other PJMs who can read/import the shared state. This does not establish whether the application prevents local edits.
- **Share owner:** A person identified by optional ownership metadata. Do not assume that the share owner and active PJM are always the same person.
- **OneDrive shared location:** The transport described by the schema. Each PJM may have a different local path to the same shared folder.

**Recommended operating rule:** Treat this as controlled publishing and importing, not simultaneous coauthoring. The schema does not establish automatic merging, conflict resolution, locking, or enforcement of a single active PJM.

```mermaid
flowchart TB
    A["Active PJM<br/>Authoritative project state"]
    S["Agreed OneDrive shared location<br/>Project360 shared-project payload"]
    B["PJM B<br/>Read or import shared state"]
    C["PJM C<br/>Read or import shared state"]
    A -->|"Publish - verify application control"| S
    S -->|"OneDrive delivery and application import"| B
    S -->|"OneDrive delivery and application import"| C
```

*Figure 1. Logical sharing model. OneDrive delivery and application import are separate stages; automatic execution is not established by the schema.*

## 2. Decide what is shared and what each PJM configures

The goal is to connect multiple PJMs to the same logical project, not to copy one person's entire settings or local database to everyone else.

| Area | Team agreement | Per-PJM setup or verification |
|---|---|---|
| Project identity | Agree on the project and its `project_key`. | Confirm the connected/imported project is the intended one; its display name alone may not be sufficient. |
| Shared location | Identify one canonical OneDrive shared folder. | Confirm access to that folder and its actual location on the PJM's device. |
| Publisher | Agree who is the active PJM. | Confirm the application's displayed role or active status, if available. |
| Participants | Agree which PJMs should receive the project. | Confirm each intended PJM has access and is represented correctly where the application exposes the participant list. |
| Ownership | Record the share owner separately from the publisher. | Verify any displayed owner information; do not infer permission from metadata alone. |
| Sync controls | Agree how publishing and importing will be coordinated. | Record the actual settings, triggers, and status indicators after the UI walkthrough. |
| Permissions | Limit access to approved participants. | Verify the permission level required for the workflow; do not assume inactive PJMs necessarily need write access. |

**Do not distribute credentials, authentication tokens, local databases, or machine-specific configuration files as a shortcut for shared setup.** This guide covers the single-project sharing payload, not database replication.

### Settings worksheet

Complete this worksheet during the application walkthrough. Items marked **verify** are not established by the schema.

| Setting or fact | Value to record | Scope |
|---|---|---|
| Project name and project key | `<name>` / `<project_key>` | Shared project identity |
| Canonical OneDrive folder | `<shared folder reference>` | Team agreement |
| Local shared-folder path | `<path on this PJM's device>` | Per PJM; **verify how selected** |
| Share owner | `<name and alias>` | Optional shared metadata |
| Active PJM | `<name and alias>` | Team agreement; **verify UI and enforcement** |
| Other participating PJMs | `<names and aliases>` | Shared roster |
| Sync enable/disable control | `<exact label or not available>` | **Verify** |
| Publish/export action or trigger | `<exact label and trigger>` | **Verify** |
| Import/refresh action or trigger | `<exact label and trigger>` | **Verify** |
| Automatic schedule | `<interval or not available>` | **Verify; do not assume polling** |
| Last successful publish/import indicator | `<exact label or not available>` | **Verify** |
| Error/status location | `<screen, notification, or log>` | **Verify** |

> **Screenshot 1 - Sync/sharing settings overview**  
> Insert the complete settings screen. Annotate the exact navigation path, folder selector, role information, sync controls, and status indicators that actually exist. Mark unavailable controls as "not available" in the worksheet rather than inventing equivalents.

## 3. Initial setup by the owner and active PJM

The share owner and active PJM should coordinate these steps if they are different people.

1. **Identify the project.** Confirm the correct project name, customer, and project key using the information available in the application or an authorized export.
2. **Agree on responsibility.** Record the initial active PJM and share owner. Make sure the other PJMs know who publishes authoritative changes.
3. **Establish the shared location.** Use the application's supported sharing flow once confirmed. If it requires a pre-existing OneDrive folder, select the agreed folder rather than creating parallel locations.
4. **Grant access.** Share only with approved participants using the organization's permitted OneDrive sharing method. Confirm actual access; a PJM roster entry is not proof of a OneDrive permission grant.
5. **Configure the publisher's connection.** Record the exact folder setting and any supported publishing controls. Do not assume there is an automatic sync toggle.
6. **Publish an initial state.** Use the confirmed application action or trigger. Wait for OneDrive to finish delivering it before asking others to import.
7. **Record a baseline.** Record the project identity, publisher, time, and a few recognizable project values that recipients can compare.

> **Screenshot 2 - Project identity and PJM roles**  
> Show the selected project and the participant/active-PJM information, if the UI exposes it.

> **Screenshot 3 - Shared folder and access**  
> Show how the canonical shared folder is selected and how participant access is checked. Use separate application and OneDrive captures if needed. Redact unnecessary personal information.

> **Screenshot 4 - Initial publish and status**  
> Show the actual publish/export action or trigger and the resulting status. If there is no success timestamp or status indicator, document the supported verification method instead.

## 4. Connect each additional PJM

Repeat this process separately for every receiving PJM.

1. **Accept access to the agreed folder.** Verify that the PJM can reach the same logical OneDrive location used by the publisher.
2. **Verify local availability if required.** If the application reads a local folder, confirm that the required files are available locally. Browser access alone does not prove the desktop application can read them.
3. **Configure the receiving connection.** Use the application's supported join/import/configuration flow once confirmed. Select this PJM's path to the agreed folder, not the publisher's machine-specific path.
4. **Check participant identity and role.** Confirm that the PJM is represented correctly and is not unintentionally acting as another publisher. Do not assume this is enforced by the UI.
5. **Read/import the initial shared state.** Confirm whether the operation is manual or automatic. Before importing into a project containing local work, verify the application's replacement/merge behavior and supported backup options.
6. **Compare the baseline.** Check project identity and the recognizable values recorded by the publisher. A connected folder alone is not proof that the application has imported current data.
7. **Record completion.** Note the successful verification time and any issues for this PJM.

> **Screenshot 5 - Receiving PJM configuration and import**  
> Show the receiving PJM's actual connection settings, role information, and import/refresh action. Include any warning about replacing local project data.

```mermaid
flowchart TD
    A["Owner and active PJM agree on project and shared location"]
    B["Grant approved PJMs access"]
    C["Active PJM publishes initial state"]
    D["Confirm OneDrive delivery"]
    E["Each receiving PJM configures their connection"]
    F["Read or import through the supported workflow"]
    G{"Project identity and baseline values match?"}
    H["Record successful setup"]
    I["Stop and check access, location, role, and import status"]
    A --> B --> C --> D --> E --> F --> G
    G -->|"Yes"| H
    G -->|"No"| I
    I --> E
```

*Figure 2. Recommended onboarding sequence. Resolve the cause before retrying; do not create a second authoritative copy to bypass an error.*

## 5. Day-to-day operation

### Active PJM

1. Make authoritative project changes in the agreed working copy.
2. Publish using the confirmed application workflow.
3. Check the application result and OneDrive delivery separately.
4. Tell recipients when a material update is ready, especially if imports are manual.

### Other PJMs

1. Confirm that the shared location is reachable and current.
2. Read/import through the confirmed application workflow.
3. Verify recognizable updated values before relying on the project state.
4. Route proposed changes to the active PJM unless a supported handoff has been completed.

### What the payload can contain

The schema requires `data.project` and `data.pjms`. It also defines optional collections for staff, role allocation, project modifications, deliverables, labor forecasts, and travel forecasts.

An optional collection's presence in the schema does **not** prove that every export includes it, that every field is synchronized, or that importing merges rather than replaces local data. Verify these behaviors in the application before documenting them as guarantees.

## 6. Change the active PJM safely

**Recommended coordination procedure, not a verified in-app transfer feature:** Use this sequence for a planned handoff. Do not manually edit payload metadata to transfer authority.

1. Agree on the outgoing and incoming active PJMs and a handoff window.
2. Pause project edits and publishing by everyone involved.
3. Have the outgoing active PJM publish the final agreed state and verify OneDrive delivery.
4. Have the incoming PJM read/import and confirm that final state.
5. Use the application's supported role/ownership workflow, if one exists, to change the active PJM. Verify separately whether share ownership or folder permissions must also change.
6. Confirm the outgoing PJM is no longer publishing and the incoming PJM is the sole agreed publisher.
7. Publish from the incoming PJM and have another PJM verify the received state.
8. Record the handoff and resume normal work.

**If no supported role-change workflow is available, stop before step 5 and obtain product-owner guidance.** If the outgoing PJM is unavailable, treat this as recovery rather than a routine handoff; do not create a competing publisher.

```mermaid
sequenceDiagram
    participant O as Outgoing active PJM
    participant S as OneDrive shared location
    participant N as Incoming active PJM
    participant R as Other PJMs
    Note over O,R: Agree on handoff and pause edits and publishing
    O->>S: Publish final agreed state
    Note over O,S: Verify OneDrive delivery
    S->>N: Read or import final state
    Note over O,N: Confirm matching state and perform supported role change
    Note over O,N: Stop if role change is unsupported or authority is unclear
    N->>S: Publish as new agreed active PJM
    S->>R: Read or import and verify
    Note over O,R: Record handoff and resume
```

*Figure 3. Coordinated handoff. This diagram does not imply an implemented transfer API, lock, or automatic ownership change.*

> **Screenshot 6 - Role change or ownership handoff**  
> Show the supported workflow and any warnings. If none exists, replace this placeholder with the approved support/recovery procedure.

## 7. Troubleshooting

| Symptom | Checks | Safe next action |
|---|---|---|
| Another PJM cannot see the shared project | Correct account, OneDrive access, correct folder, local file availability if needed | Resolve access/delivery first, then retry the supported connection/import workflow. |
| Folder is current but project values are stale | Application import/refresh result, correct project identity, latest publisher baseline | Verify that the application consumed the delivered state; do not equate OneDrive sync with application import. |
| PJMs see different versions | Agreed shared location, project key, competing publishers, pending OneDrive delivery | Pause publishing, identify the authoritative state, and reconcile through the supported workflow. |
| Duplicate or conflicted files appear | Multiple publishers, edits while offline, OneDrive conflict notifications | Preserve the affected copies and stop publishing. Have the owner/support identify the correct state before cleanup. |
| Import fails | Actual application error, supported payload version, incomplete delivery, file corruption | Capture the exact error and preserve the payload for authorized support. Do not hand-edit or bypass integrity checks. |
| A handoff leaves authority unclear | Active-PJM information, owner metadata, publisher behavior, folder permissions | Keep publishing paused until responsibility and the supported configuration are confirmed. |
| Local changes may be overwritten | Import warning, supported backup options, documented merge/replacement behavior | Preserve local work through supported means before proceeding. |
| A PJM should no longer have access | OneDrive permissions, application participant list, locally retained copies | Remove access through the approved process and update the roster separately. Revocation does not erase already downloaded copies. |

> **Screenshot 7 - Sync status and error handling**  
> Show a real status/error location and the approved recovery action. Avoid credentials and unrelated project information in captures.

## 8. Acceptance checklist

Complete this for each shared project before calling setup complete.

- [ ] The team has identified one canonical shared location.
- [ ] The project identity is confirmed, including the project key through an authorized view or export.
- [ ] The share owner and active PJM are recorded separately.
- [ ] There is one agreed publisher, and the team understands any limits of application enforcement.
- [ ] Every intended PJM has the required OneDrive access.
- [ ] Each receiving PJM has completed a successful read/import and baseline comparison.
- [ ] A low-risk, approved test change has been published, delivered, imported, and observed by all receiving PJMs.
- [ ] Manual versus automatic behavior and any actual sync interval have been confirmed.
- [ ] Import replacement/merge behavior and handling of local changes are documented.
- [ ] A supported handoff process, or an explicit escalation path if unavailable, is recorded.
- [ ] Screenshot placeholders and exact UI labels have been completed before publication.

## Appendix A. Source and technical boundaries

Source: [Project360 shared-project v1 schema](schemas/project360-project.v1.schema.json).

| Schema element | What is established | What is not established |
|---|---|---|
| Envelope | Required `schemaVersion` of `1`, `kind` of `project360-project.v1`, `generatedBy` of `Project360`, `generatedAt`, `payload_hash`, and `data` | Export file name, folder layout, sync schedule, or UI labels |
| Project | `project_key` and `name` are required | How the application discovers, matches, or merges an existing project |
| PJM roster | Each entry requires `name`, `normalized_name`, and `is_active`; active flag values are `0` or `1`; at most 50 entries | Exactly one active entry, a nonempty roster, role enforcement, or permission grants |
| Share metadata | Optional `share_id`, `share_generation`, owner name/alias, folder name, and ownership status | Required presence, allowed status transitions, generation-increment rules, or handoff semantics |
| Payload hash | Required 64-character lowercase hexadecimal string | Hash computation rules, runtime verification, sender authentication, or authorization |
| Collections | Several optional project-data arrays are defined | Complete field coverage, deletion semantics, or conflict resolution |

The schema validates payload structure; it is not a complete specification of runtime sync behavior. In particular, owner/role fields are metadata, not evidence that access control or locking is enforced.

## Appendix B. Preparing the Word document

1. Complete the screenshots and UI walkthrough, then resolve the verification notes.
2. Keep headings, numbered procedures, and figure captions when converting to Word.
3. Render each Mermaid block locally to an image and insert it with its caption. Word does not natively render Mermaid code fences, and ordinary Markdown-to-DOCX conversion may leave them as code.
4. Keep this Markdown as the editable source for the diagrams and procedures.
5. Inspect the resulting Word document for readable table widths, diagram labels, screenshot redaction, and page breaks before sharing.
