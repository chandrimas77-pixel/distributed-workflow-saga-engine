# Workflow Canvas (Week 1, Task 2)

A drag-and-drop editor where users build a workflow as a graph.

## Run
```bash
npm install
npm run dev      # open the address shown in the terminal
npm test         # tests for the checking rules (no browser needed)
```

## What you can do
- Add steps: Start, Task, Condition (if / else), End.
- Drag from the dot at the bottom of a step to the dot at the top of another step.
- A Condition has two outputs: TRUE (green) and FALSE (red).
- Click a step to edit its name, action or rule in the right panel.
- The top button shows "Valid" or the number of problems. Click it to see the list.
- Export JSON works only when the workflow is valid. The file includes the run order.
- Your work is saved automatically in the browser.

## The three required features
1. **Node validation** - `validateGraph()` in `src/graph/validate.js`. Bad steps turn red and show the message.
2. **Conditional branching** - the Condition step must have exactly one TRUE and one FALSE arrow.
3. **Loop detection** - two layers:
   - while dragging, `wouldCreateCycle()` blocks any arrow that would make a loop;
   - `findCycle()` checks the whole graph again (for example after importing a file).

## Files
- `src/graph/validate.js` - all rules, plain JavaScript, reusable on the backend
- `src/nodes.jsx` - the four step types
- `src/App.jsx` - canvas, toolbar, side panel, import/export
- `test/validate.test.js` - 7 tests
