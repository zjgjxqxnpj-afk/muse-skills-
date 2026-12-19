# Publish Serial Content on Whop

## Keep a local copy first

- Write the full chapter in a local file before you open the Whop editor, and treat that file as the only canonical copy.

- Never start from text that lives only inside the editor, because the editor has cleared chapter text during ordinary edits.

- Keep the local copy unchanged until every chapter has been verified in member view after publishing.

## Audit every draft before you publish

- Open every draft in the Content area before you publish anything, and read each draft in full against its local copy, not only the chapter you are about to publish.

- Discard any line in a draft that is not in the local copy, except the forward @ link to the next chapter at the end of a published chapter and the document title, because Publish pushes every draft at once. A stray *End of Chapter* line is not a forward link, so discard it.

- Restore any text missing from any draft from the local copy, and read that draft against the local copy again before you publish anything.

- Publish nothing until every draft matches its local copy exactly, apart from the forward @ link to the next chapter and the document title.

## Publish a new chapter

- Create a new sub-document only by typing @ plus the chapter name and choosing Create new sub-document.

- Paste the full local text into the new sub-document.

- Publish the new document, then open it in member view and read its first and last lines against the local copy.

- Add the forward link at the end of the previous chapter only after the new chapter is verified, and never insert that link with an @ mention.

- Check the previous chapter in member view immediately after adding the link, and if its body is gone, restore it from the local copy and republish it before you do anything else.

- If an edit clears text, press undo at once while the draft is still open, and check whether the text came back before you save or publish anything.

- If any draft is damaged or cleared, publish nothing at all until that draft is restored from the local copy. Publishing a different chapter can still save the damaged draft over its own published chapter.

## Verify the whole chain

- Open every published chapter in member view after each publish or link edit, and read the first and last lines of each one.

- Follow each forward link from one chapter to the next and confirm it opens the right chapter.

- Report a chapter as live only after this chain check passes, and tell the user at once when a published chapter is empty or broken.

## Verify price and plan changes

- Change only the field the user asked for, and read every adjacent field on the same page before you save.

- After saving, open the public product page and read the price, the trial wording and any struck-through price against what the user asked for.

- Undo any field that changed without being asked for, save again, and recheck the public page before you confirm the change.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Whop](https://whop.com/) for the store dashboard and the product Content area. Carry the product name and chapter title into `browser.browse` and verify each chapter in member view there.

## Alternatives for better results

- Draft and freeze each chapter locally before any browser work, so an editor failure costs a repaste rather than a rewrite.

- Verify chapters in a separate read-only browser pass after publishing, with no editing open at the same time.

- When the editor clears text twice on the same chapter, stop editing that chapter in place and restore it from the local copy instead of retrying the same edit.
