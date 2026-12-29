# Boating at Karamchat Dam

A static landing page for houseboat and boating enquiries near Sasaram, Bihar. Open `index.html` for a local preview. The page uses the photos in `assets/` and needs no install or build step.

## Publish on GitHub Pages

1. Create an empty GitHub repository, for example `karamchat-dam`. For GitHub Free, choose **Public**. Leave the initial README, license and gitignore options unchecked so the first push uses the project's existing history.
2. From this project folder, connect the repository and push. Replace `YOUR-USERNAME` and the example repository name with your own.

   ```sh
   git remote add origin https://github.com/YOUR-USERNAME/karamchat-dam.git
   git push -u origin main
   ```

3. In the GitHub repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select **main** and **/ (root)**, then click **Save**.
4. After deployment finishes, open **Visit site** in **Settings → Pages**. For the example repository, the address is `https://YOUR-USERNAME.github.io/karamchat-dam/`.

Future pushes to `main` publish automatically. Keep `index.html`, `.nojekyll` and `assets/` at the repository root. Image paths such as `assets/durgavati-reservoir.jpg` are relative so they work under the repository's URL.

[GitHub Pages publishing guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
