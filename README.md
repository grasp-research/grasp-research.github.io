# GRASP website — starter

This repository contains the first Hugo + GitHub Pages + Pages CMS scaffold for the GRASP project.

## Included
- Hugo site with a responsive academic visual identity (navy, burgundy, warm neutral).
- Main sections: GRAMS (UPF), GRADS (UB), Output, Joint Activities, News and Contact.
- GitHub Actions workflow for automatic deployment.
- `.pages.yml` collections for news, publications, presentations and workshops.
- Editable content remains in Markdown in this repository.

## Important
This is a starter, not the finished project website. Replace placeholder text with approved project descriptions, team members, institutional logos and official funding acknowledgements before public launch. Do not upload personal or confidential data.

## Add to the existing GitHub repository
1. Download and extract this ZIP.
2. In the GitHub repository `grasp-research/grasp-research.github.io`, choose **Add file → Upload files**.
3. Upload the *contents* of the extracted folder (including hidden `.pages.yml` and `.github`).
4. Commit to `main`.
5. In **Settings → Pages → Build and deployment → Source**, select **GitHub Actions**.
6. Open **Actions** and check that “Build and deploy GRASP website” finishes successfully.

The existing README can be replaced by this one.

## Pages CMS
After the files are committed:
1. Open https://app.pagescms.org/ and sign in with GitHub.
2. Select `grasp-research/grasp-research.github.io`.
3. Check that News, Publications, Talks and conference presentations, and Joint workshops appear as editable collections.
4. Test with a draft entry before inviting other editors.

Pages CMS saves content as Git commits. A save to `main` triggers the GitHub Actions build and deployment.

## Local preview (optional)
Install Hugo Extended, then run:
```sh
hugo server -D
```
Open the local address printed by Hugo.
