# Project Changes & Debugging Log

## 1. MVP Identification
The core functionalities that must work for the Community Tool Library are:
1. **Add Tool**: Users should be able to create new tools and list them.
2. **View Tools**: Users should be able to view a list of all existing tools in the system.
3. **Borrow / Return**: Users should be able to toggle the availability status of tools between borrowed and returned.

## 2. Bug Fixes
### Bug 1: Tool Creation Does Not Persist
- **Symptom**: Newly added tools do not persist across page reloads and act like a mock object.
- **Cause**: In `server/routes/tools.js`, the `POST /tools` route simply returned a mocked object instead of making a call to `prisma.tool.create()`.
- **Fix**: Replaced the mock object creation with `await prisma.tool.create({ data: toolData });` to save the new tool in the database.

### Bug 2: Infinite Fetch Loop in Frontend
- **Symptom**: The application constantly refetches tools in an infinite loop, causing high latency and console log flooding.
- **Cause**: In `client/src/App.jsx`, the `useEffect` hook handling `fetchTools()` was missing an empty dependency array `[]`.
- **Fix**: Added the empty dependency array `[]` to the `useEffect` so it only triggers once upon component mount.

### Bug 3: Direct State Mutation
- **Symptom**: Updating tool state sometimes doesn't cause the UI to re-render.
- **Cause**: In `client/src/App.jsx`, the `handleToolUpdate` mutated the state array in place `tools[index] = updatedTool;` without creating a new array reference.
- **Fix**: Cloned the state array first using `[...tools]` and updated the copy before calling `setTools()`.

### Bug 4: Incorrect API Endpoint & State Payload during Borrowing
- **Symptom**: The borrow/return action fails to communicate with the server and doesn't flip the toggle in the frontend accurately.
- **Cause**: In `client/src/components/ToolCard.jsx`, the `fetch` API call pointed to `/api/tool/` instead of `/api/tools/`. Additionally, the frontend mistakenly passed a poorly constructed toggled object rather than relying on the source of truth (`updatedFromDB`).
- **Fix**: Changed the endpoint URL to `/api/tools/${tool.id}` and updated the method to pass `updatedFromDB` directly into the `onUpdate` prop.

### Bug 5: Missing React Keys
- **Symptom**: React warns about missing keys for items in the tool list.
- **Cause**: In `client/src/components/ToolList.jsx`, `tool.index` was mistakenly used as the key.
- **Fix**: Updated the `key` attribute to use `tool.id`.

## 3. Improvements
- Brought back focus to the original MVP goals by strictly implementing database persistence with Prisma for tools.
- Removed invalid mock data updates, ensuring data flows uni-directionally from the database to the UI.
- Stabilized the React DOM by adding strict dependency mapping.

## Deployment Links
- **Frontend Deployment Link**: [To be added prior to submission]
- **Backend Deployment Link**: [To be added prior to submission]
