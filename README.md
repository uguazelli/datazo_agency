# Datazo · Client Content Workflow

The [numbered workflow prompts](prompts/README.md) cover intake, brand design, research, planning, production, review, and performance. Run the prompts that match each campaign's deliverables.

The [client template](clients/_template/brief.md) includes a brief, brand guidelines, and a campaign brief. Use a local copy for each client and record the Canva folders and editable design links in their briefs.

| Local folder | Contents |
| --- | --- |
| `clients/<client>/brand/` | Brand guidelines and approved assets |
| `clients/<client>/campaigns/YYYY-MM-topic/` | Campaign plan, copy, design links, media, editable files, and exports |
| `clients/<client>/research/YYYY-MM-DD/` | Trend reports and references when needed |

Use `$datazo-create-client-content` to set up or reuse local client and Canva folders and record their links once the destinations are confirmed. It can find an existing Brand Kit. If a kit needs to be created, the current Canva connector leaves that step to the Canva interface. Use `$datazo-creative-trend-research` when you need fresh references.

Write internal documentation in English and client-facing copy in the client's agreed language. This public repository holds reusable prompts and blank templates. Keep client files in the authorized workspace.
