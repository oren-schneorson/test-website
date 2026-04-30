# TODO.md: Local Image Bridge & Masonry Gallery

> **Agent Context:** This project requires a Node.js backend to bridge local files to a 
web frontend. The frontend is a vanilla JS/CSS gallery. Tasks are ordered by dependency. 
Each task includes a **Definition of Done (DoD)** for verification.
>
> **Stack:** Node.js, Express, Vanilla JavaScript, CSS3.
> **Target:** Junior Developer Agent.

## 📂 Phase 0: Project Initialization
*Setup the repository structure and dependencies.*

- [ ] **0.1 Initialize Project Structure**
    - Create root folder `image-bridge-app`.
    - Create subfolders: `server`, `client`, `client/css`, `client/js`.
    - Create `client/index.html`.
    - *DoD:* Directory structure exists; `package.json` is ready.

- [ ] **0.2 Configure Node Environment**
    - Run `npm init -y`.
    - Install dependencies: `npm install express cors dotenv`.
    - Create `.env` file with placeholder: `IMAGE_FOLDER_PATH=./local_photos`.
    - *DoD:* `node_modules` exists; `.env` file contains `IMAGE_FOLDER_PATH`.

- [ ] **0.3 Setup Static File Serving**
    - In `server/index.js`, initialize Express app.
    - Configure `express.static('client')` to serve HTML/JS/CSS.
    - *DoD:* Running `node server/index.js` serves `index.html` at `localhost:3000`.

---

## 🔌 Phase 1: The Local Bridge (Backend)
*Implement the scanner, API, and image serving.*

- [ ] **1.1 Implement Folder Scanner Function**
    - Create `server/utils/scanner.js`.
    - Export function `scanImages(dirPath)` that:
        - Reads the directory specified by `dirPath`.
        - Filters files for extensions: `.jpg`, `.png`, `.webp` (case-insensitive).
        - Returns an array of filenames.
        - Handles errors (e.g., directory not found) by returning empty array and 
logging warning.
    - *DoD:* Function returns `['img1.jpg', 'photo.png']` for a test folder; returns 
`[]` for missing folder.

- [ ] **1.2 Create Image List Cache & Refresh Logic**
    - Create `server/state.js` to store `currentImageList` and `lastScanTime`.
    - Implement function `forceRescan()` that updates cache and timestamp.
    - *DoD:* State object updates correctly; `forceRescan()` can be called 
synchronously.

- [ ] **1.3 GET /api/images Endpoint**
    - Add route in `server/index.js`.
    - If `lastScanTime` is null or older than 1 second, trigger scan and update cache.
    - Return JSON: `{ success: true, images: [...] }`.
    - *DoD:* `curl localhost:3000/api/images` returns valid JSON array of filenames.

- [ ] **1.4 POST /api/refresh Endpoint**
    - Add route to trigger manual rescan.
    - Call `forceRescan()`.
    - Return `{ success: true, message: "Cache refreshed" }`.
    - *DoD:* `curl -X POST localhost:3000/api/refresh` returns success message; 
subsequent GET request reflects new files.

- [ ] **1.5 Serve Local Images Dynamically**
    - Add route `/images/:filename` or use `express.static` mapped to the dynamic 
folder.
    - Ensure requests like `localhost:3000/images/test.jpg` serve the file from 
the `IMAGE_FOLDER_PATH`.
    - *DoD:* Browser can load an image directly via `/images/<filename>`.

---

## 🎨 Phase 2: The Display (Frontend)
*Build the HTML structure and CSS masonry layout.*

- [ ] **2.1 HTML Skeleton & Loading State**
    - Update `client/index.html`.
    - Add container `div#gallery`.
    - Add `button#refresh-btn` with text "Refresh".
    - Add loading indicator (hidden by default).
    - *DoD:* UI renders basic structure; refresh button is visible.

- [ ] **2.2 CSS Masonry Layout**
    - Create `client/css/style.css`.
    - Style `#gallery` using CSS Columns or Grid for masonry effect.
        - *Recommendation:* `column-count: 3; column-gap: 10px;` for responsive masonry 
without JS libraries.
    - Style images: `width: 100%; display: block; margin-bottom: 10px; border-radius: 
8px;`.
    - *DoD:* Images stack vertically in columns; no horizontal overflow; responsive 
columns on resize.

- [ ] **2.3 CSS Lightbox Modal**
    - Add `.lightbox` overlay class (fixed, full screen, hidden, background: 
rgba(0,0,0,0.9)).
    - Add `.lightbox-img` styling for centered full-size display.
    - Add close button styling.
    - *DoD:* Modal HTML/CSS exists but is `display: none`.

---

## ⚡ Phase 3: Interaction & Logic
*Wire up the frontend to the backend.*

- [ ] **3.1 Fetch Image List on Load**
    - Create `client/js/main.js`.
    - Implement `async function loadImages()`.
    - Fetch `/api/images`.
    - Update UI: Show loading state, handle errors, clear `#gallery`.
    - *DoD:* Console logs fetched list; loading state toggles; network errors are 
caught.

- [ ] **3.2 Render Gallery Grid**
    - Inside `loadImages`, loop through response `images` array.
    - Create `<img>` tags with `src="/images/${filename}"`.
    - Append to `#gallery`.
    - *DoD:* Images from API appear in the grid; images load visually.

- [ ] **3.3 Implement Refresh Interaction**
    - Add click listener to `#refresh-btn`.
    - On click:
        1. Show loading state.
        2. Send `POST /api/refresh`.
        3. Call `loadImages()`.
    - *DoD:* Clicking refresh updates the server cache and re-renders the frontend grid.

- [ ] **3.4 Implement Lightbox Click-Through**
    - Add event listener to `#gallery` (event delegation) for `img` clicks.
    - On click:
        1. Get clicked image `src`.
        2. Set `.lightbox-img src` to clicked image.
        3. Show `.lightbox` (remove hidden class).
    - *DoD:* Clicking an image opens modal with full-size version.

- [ ] **3.5 Implement Lightbox Close**
    - Add click listener to close button and background overlay.
    - Hide `.lightbox`.
    - *DoD:* Modal closes on button click or background click.

---

## ✅ Phase 4: QA & Edge Cases
*Verify stability and user experience.*

- [ ] **4.1 Test Empty/Missing Folder**
    - Set `IMAGE_FOLDER_PATH` to non-existent dir.
    - *DoD:* App loads without crashing; grid shows "No images found" or empty; error 
logged in console.

- [ ] **4.2 Test Large Folder Performance**
    - Point to folder with 100+ images.
    - *DoD:* Page renders within 2 seconds; browser doesn't freeze.

- [ ] **4.3 Test Responsive Behavior**
    - Resize browser window.
    - *DoD:* Columns adjust (e.g., 3 cols → 2 cols → 1 col); images don't overflow.

- [ ] **4.4 Final Polish**
    - Add favicon.
    - Ensure all console warnings are resolved.
    - *DoD:* Project runs `node server/index.js` and works end-to-end.

