# GitHub Pages Blog Package

This folder is a self-contained static blog bundle for a separate GitHub Pages repository.

## What is included

- `index.html` - the public blog post
- `styles.css` - styling for the page
- `assets/` - screenshots referenced by the article
- `.nojekyll` - disables Jekyll processing on GitHub Pages

## How to publish

1. Create a new GitHub repository for the blog.
2. Copy the contents of this folder into the repository root.
3. Commit and push to the default branch.
4. In GitHub, open `Settings` -> `Pages`.
5. Set the source to `Deploy from a branch`.
6. Choose branch `main` and folder `/ (root)`.
7. Wait for the Pages build to finish, then open the published URL.

## URL shape

- Project repo: `https://USERNAME.github.io/REPO_NAME/`
- Root site repo: `https://USERNAME.github.io/` if the repository is named `USERNAME.github.io`

## Notes

- Keep the screenshot file names unchanged unless you also update `index.html`.
- If you want a cleaner social preview later, add `og:image` meta tags after the final image set is chosen.
