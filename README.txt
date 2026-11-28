Preview locally: the files expect the sub-path /suronex-home-preview/, so serve the PARENT folder: cd ~/Code && python3 -m http.server 8000 --bind 127.0.0.1
Then open http://localhost:8000/suronex-home-preview/ (opening index.html by double-click will not load assets, because every URL starts with /suronex-home-preview/).
Publish: create a GitHub repo named exactly suronex-home-preview and push the contents of this folder (including the hidden .nojekyll) to the root of the main branch.
In the repo go to Settings > Pages > Build and deployment > Deploy from a branch > main / (root) > Save; after a minute the page is at https://<user>.github.io/suronex-home-preview/
Preview only: noindex, analytics/consent/forms disabled, links to other pages are "#"; any other repo name breaks the asset paths (rebuild needed).
