# Repository guidelines: easuys-connection-tools-web

Public GitHub Pages repository of `https://connection.easuys.com/`. Everything in it can be read by anyone.

## Fixed rules

1. **No calculation code here.** The page collects inputs, sends them to the private API and shows the results it
   gets back, or it only informs. Do not add formulas, design checks, engine code or anything that reproduces them,
   also not for a quick preview in the browser.
2. **No internal material.** No verification files, project data, client documents, internal paths or names of
   persons. Public text names no third-party program used for internal checks.
3. **Publishing is the owner's.** A merge into `main` publishes the site. Work on a branch and open a pull request.
   Merging, pushing to `main` and changes to the domain settings are done by the owner.
4. **Keep the languages in step.** A text shown to visitors is changed in every language the page offers.

## Build and test

A static page without a build step. Its only script is the cookie-free Cloudflare Web Analytics beacon, which counts visits. Add no other scripts. Open `index.html` in a browser to check a change.
