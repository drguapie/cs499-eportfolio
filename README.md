# CS 499 ePortfolio — Joe Garcia

This static portfolio presents the original Travlr application, three cumulative capstone enhancements, professional self-assessment, code review video, and milestone narratives. Open `index.html` to browse the portfolio. The source archives and Word documents are included in `artifacts/` and `documents/`.

## Publish on GitHub Pages

Upload the contents of this folder (not the enclosing folder or ZIP) to the repository root. In Settings → Pages, select Deploy from a branch, `main`, and `/ (root)`. Verify the published page, document downloads, and video playback in a signed-out browser. The video link is already configured; Google Drive sharing must allow anyone with the link to view it.

## Run the enhanced Travlr application locally

GitHub Pages hosts the portfolio only, not the Node.js application or database. Extract `artifacts/CS499_Final_Enhanced.zip` and open a terminal in the extracted `enhanced` directory. The project was tested with Node.js 24.24.0, npm 11.21.3, and MongoDB 8.0.40.

1. Start a local MongoDB instance on port 27017. Use a disposable development database, not production data.
2. Run `npm ci` to install the locked backend dependencies.
3. Create a private `.env` file in `enhanced` with `MONGODB_URI=mongodb://127.0.0.1:27017/travlr` and `JWT_SECRET=` followed by a unique secret. Generate a secret locally with `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`. Never commit the `.env` file or share its contents.
4. Run `node app_api/models/seed.js` to load sample trips. **Warning:** this script drops the trips collection in the configured database before inserting sample records. Use only a disposable database.
5. Run `npm start` to launch Express at `http://localhost:3000`. The trip API is available at `http://localhost:3000/api/trips`.
6. In a second terminal, enter `enhanced/app_admin`, run `npm ci`, then `npm start`. Open `http://localhost:4200`. Register a local test account using the application's registration API (`POST /api/register`) if needed before signing in.

## Verification and limitations

From the `enhanced` directory, run `node --test tests/*.test.js` to execute the automated tests. With MongoDB running and sample trips and the trip-code index present, run `node scripts/check-database.js` for the read-only index comparison.

Final capstone verification recorded 24 passing automated tests and live checks of listing, filtering, sorting, authentication, creation, and editing. The index comparison examined three documents with a collection scan versus one with the index; both measured 0 ms. This small dataset does not establish a latency improvement.

The milestone narratives preserve the testing status at their original submission dates; the homepage records later verification. Dependency vulnerabilities remain unresolved. This is an educational artifact, not a production-ready deployment. Keep it local and do not expose it to the public internet. Review dependencies and security configuration before any deployment.
