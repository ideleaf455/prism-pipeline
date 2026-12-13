<h1 align="center">Prism Pipeline - Production Tracking and Task Handoff Software on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-2ea44f?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Prism Pipeline - production tracking, asset status, task handoffs, VFX pipeline</i></p>

<p align="center"><img src="./assets/cover.png" alt="Prism Pipeline on Windows, reference page banner" width="100%"></p>

<h2 align="center">🛠️ Install on Windows 10/11</h2>

<p align="center">
  <a href="https://ideleaf455.github.io/prism-pipeline/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Prism Pipeline

Prism Pipeline is production tracking software from Richard Frangenberg that connects asset status and task handoffs across animation and VFX teams in one shared system, with DCC integrations for Maya, Houdini, Blender, and Nuke.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Quad-core 2.5 GHz | 8-core 3.5 GHz or higher |
| RAM | 8 GB | 16 GB or more |
| GPU | OpenGL 3.3 capable | Dedicated GPU with 4 GB VRAM |
| Storage | 5 GB free on system drive | SSD with 20 GB free for project cache |
| Project share | Local folder | Network share on low-latency LAN |

## Recipes

### Recipe 1: Create a project and first asset

Set up a new production with its folder structure and first asset record.

1. Open the Prism Project Manager and click **Create Project**.
2. Name the project, pick a project path on your share, and confirm the folder template.
3. In the project window, switch to the **Assets** tab and click **Create Asset**.
4. Choose the asset type, enter the asset name, and save.

**Gotcha:** Changing the project path after creation breaks saved file references, so set the share location correctly the first time.

### Recipe 2: Assign a task to an artist

Hand a modeling or comp task to a team member with a due state.

1. Select the asset in the Assets tab and open the **Tasks** panel.
2. Click **Add Task**, pick the task type, and set the department.
3. Enter the artist name in the **Assigned To** field and set the task state to **WIP**.
4. Save the task and confirm it appears in the artist's task list.

**Gotcha:** A task with no assigned user stays invisible to department filters until you set the assignment.

### Recipe 3: Publish a scene from Maya through Prism

Save a versioned publish from Maya using the Prism integration.

1. Load the asset in Prism, then open Maya from the **DCC Apps** menu.
2. Inside Maya, open the Prism shelf and click **Save Scene**.
3. Choose a version number, add a comment, and confirm the publish.
4. Verify the new version appears under the asset's **Products** tab.

**Gotcha:** The Maya plugin version must match the Prism core version, or the shelf buttons fail silently.

### Recipe 4: Import asset versions into a Nuke comp

Load the latest published asset versions into a Nuke script.

1. Open Nuke from the Prism **DCC Apps** menu with the shot loaded.
2. In the Prism panel, switch to **Products** and select the asset version.
3. Click **Import** to add the read node at the current frame range.
4. Use **Version Up** in the Prism panel when a newer publish lands.

**Gotcha:** Importing an unpublishable preview file instead of the published product leaves you with a path that breaks on version up.

### Recipe 5: Track task states through to approval

Move a shot task from WIP to review and then to approved.

1. Open the shot's task list and set the state to **Review** when the artist submits.
2. Open the task's **Versions** tab and preview the submitted product.
3. Click **Approve** or **Reject**, leaving a note for the artist.
4. Confirm the department overview updates the state for supervisors.

**Gotcha:** Rejecting without a note leaves the artist without the feedback context, and the state change alone does not notify them.

### Recipe 6: Generate a department overview report

Pull a status overview for a department to review in a meeting.

1. Open the project and switch to the **Department Overview** tab.
2. Filter by department and task state, for example Modeling and Review.
3. Click **Export** to write the overview to a spreadsheet file.
4. Save the file to the project's report folder for the meeting.

**Gotcha:** Exported reports reflect the state at export time, so re-export after late approvals instead of reusing an old file.
​
## FAQ
​
### How does Prism Pipeline connect artists in different DCC applications?

Prism runs a shared core that each DCC integration talks to, so Maya, Houdini, Blender, and Nuke all read and write the same asset and task records from one project database.

### Where does Prism store project data and published files?

Project data lives in the project folder you choose at creation, usually on a network share, with the database and published products in subfolders of that path.
​
### Can I run Prism without a network share for a small team?

Yes. A local or synced folder works for small teams, but every artist must point at the same path, and concurrent writes to a non-shared folder can cause conflicts.

### How do I update the Prism core and DCC plugins together?

Use the Prism updater to install the new core version, then reinstall or update each DCC plugin to the matching version before artists resume work.

## Notes

Prism Pipeline is developed by Richard Frangenberg. Maya, Houdini, Blender, Nuke, and Windows are trademarks of their respective owners. Feature names and menu labels can differ between Prism versions, so check the documentation shipped with your installed release.

<!-- m:3d1a81bdb3 -->
