# Konstantin Kuznichenko

I’m a product designer who builds web applications. After six years in digital banking, I now design tools for researchers to publish and review scientific papers.

[Portfolio](https://kk-about.me/en) · [LinkedIn](https://www.linkedin.com/in/koskuz/)

## Building PeerScience

A scientist asked me to design a publishing platform where researchers could submit papers directly to their peers. He brought the concept and the rules for matching papers with reviewers. I built a prototype to see how those rules would work in practice, then took the product through to launch.

[PeerScience](https://peerscience.io/) keeps authors and reviewers anonymous to each other during review. Once a paper is published, readers can see each draft, the reviews it received and the authors’ replies.

### Which draft did the reviewer mean?

A comment like “Please revise the sampling method” is easy to follow until the author uploads a new draft. I tied each review to the version the reviewer read and grouped the conversation by round. Authors can reply to the latest feedback and still look back at what changed.

![An author comparing two rounds of feedback, with separate recommendations and replies for each reviewer](assets/review-rounds.png)

### Two tools I built along the way

| Manuscript editor | Design Studio |
| --- | --- |
| [![Manuscript editor with the abstract open and a submission checklist alongside it](assets/manuscript-editor.png)](assets/manuscript-editor.png) | [![Design Studio showing button parameters beside live previews of interaction states](assets/design-studio.png)](assets/design-studio.png) |
| Authors can correct the sections extracted from their file and see what’s missing before they submit. | I can adjust a shared component and check its hover, focus and disabled states side by side. |

*Screenshots use sample data. The source code is private.*

### How I work

I designed the workflows and component library in **Figma** and built the frontend with **React, Next.js and TypeScript**.

I use **Codex and Claude Code** to implement features across the frontend and backend and to write tests. I define the tasks, make architectural decisions and review the changes. I also deploy and maintain the application.
