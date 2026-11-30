HOW TO PUT THIS PAGE ON GITHUB PAGES (no coding needed)

What is in this folder:
  index.html   the page
  images       a folder with the 10 pictures the page uses
  .nojekyll    a tiny empty file that tells GitHub to publish everything as is
All three must go up together. If the images folder is missing, the pictures will not show.

NOTE: .nojekyll starts with a dot, so Windows or Mac may hide it. If you cannot see it,
  Windows: in File Explorer click View, then Show, then Hidden items.
  Mac: in Finder press Command + Shift + . (period).
If you really cannot drag it, the page still works without it. It is only a safety net.

STEP 1. Make the repository
  1. Go to github.com and sign in.
  2. Click the + at the top right, then New repository.
  3. Repository name: type a short name with no spaces, for example  ironridge-listicle
  4. Choose Public. (Free GitHub Pages needs a public repository.)
  5. Tick "Add a README file" (this lets you upload from the browser easily).
  6. Click Create repository.

STEP 2. Upload the files
  1. Open the folder  github-pages-folder  on your computer.
  2. On your repository page click  Add file, then  Upload files.
  3. Select EVERYTHING INSIDE the folder (index.html, the images folder, and .nojekyll).
     Do not drag the github-pages-folder folder itself, drag what is inside it.
     Drag them into the box on the GitHub page. Folders can be dragged in too.
  4. Wait until every file finishes uploading. You should see index.html, .nojekyll and
     the 10 files under images/ listed.
  5. Scroll down and click the green  Commit changes  button.
  6. Check your repository page: you must see  index.html  and a folder called  images  at the top level.
     Click into images and confirm 10 pictures are listed.

STEP 3. Turn on GitHub Pages
  1. In the repository click  Settings  (top row of tabs).
  2. In the left menu click  Pages.
  3. Under "Build and deployment", Source: choose  Deploy from a branch.
  4. Branch: choose  main  and Folder:  / (root).  Click  Save.
  5. Wait about one minute. Refresh the Pages settings screen until a message appears at the top:
     "Your site is live at ..."

STEP 4. Open the right link
  Open this link (replace USERNAME with your GitHub username and REPO with the repository name):

      https://USERNAME.github.io/REPO/

  Example:  https://janedoe.github.io/ironridge-listicle/

  DO NOT use the github.com link, and do not use a raw.githubusercontent.com link.
  Those show the code or plain text, not the finished page, and pictures will not appear there.

IF YOU STILL SEE NO PICTURES
  1. Hard refresh so your browser forgets the old version:
       Windows (Chrome, Edge, Firefox): hold Ctrl and press F5   (or Ctrl + Shift + R)
       Mac (Chrome, Firefox): Command + Shift + R
       Mac (Safari): hold Shift and click the reload button
     Or open the link in a private or incognito window.
  2. Check that the address starts with  https://  and has  .github.io  in it.
  3. Check that the images folder is in the repository root, next to index.html, with 10 pictures inside.
  4. In Settings, Pages, make sure it says the site is live and the branch is main with folder / (root).
  5. Changes can take 1 to 2 minutes to appear after each upload.
