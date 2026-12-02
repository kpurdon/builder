# PR descriptions

- Write for a reviewer who knows the product but missed the design discussion. When an example helps, tell it in the order someone experiences it. What are they trying to do? What happens, and why does it matter? Then explain the cause and what changes.
- Give each action a specific subject. For a change within a larger migration, say which component already does what and which component this PR changes.
- Name the thing you mean. Phrases like “the new table” assume the reader already knows which one. Give its actual name, say what it does, and link to its definition when helpful. For a behavior worth verifying, link the claim to code or a test that demonstrates it. Pin links to the relevant lines at a specific commit and verify them. The explanation should make sense before the reader clicks.
- Always link the associated Linear issue so Linear and GitHub can track the work together. Link a prerequisite PR when the dependency matters.
- Omit routine test inventories, pass counts, and review status. Include evidence when it helps the reviewer understand the behavior or evaluate a decision. Keep follow-up handoffs with the issue that owns the work.
