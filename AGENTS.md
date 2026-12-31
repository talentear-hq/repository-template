# Working in this repository

## Scope and reviews

- Read `GOALS.md` before proposing or making changes. Consult `DEVELOPMENT.md` for the repository's workflow and validation steps when relevant.
- Add complexity for an edge case only when its practical impact justifies it. In reviews, report findings only when you can describe a realistic scenario, who or what is affected, and why it matters.

## Repository materials

- Use English by default across the repository and in development workflows. Use other languages when the task or content calls for them.
- Write documentation and comments in plain language. Keep explanations as short as clarity allows. Use comments for intent or constraints that are hard to infer from the code.
- Preserve each document's purpose, scope, structure, and level of detail. Update existing documentation when a change makes it inaccurate, misleading, or insufficient for the task it teaches.
- A change in functionality or contract does not by itself justify adding documentation. Before adding content, identify what readers would be unable to understand or accomplish without it. Avoid additional examples of concepts already explained.
- Keep feature-specific details in the appropriate reference material. Document contract changes, migration steps, or development history only when explicitly requested or required by the document's purpose.

## Private development policy

- During private development, make breaking changes to internal contracts directly. Add compatibility layers, migrations, or breaking-change notes for earlier development versions only when explicitly requested or required by a documented contract.
- Honor documented compatibility requirements and external integration contracts. When changing a contract, update known consumers within scope and flag changes needed in other repositories. Revisit this policy before production use or external adoption.
