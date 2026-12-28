## Workflow

1. Find an open issue and make sure nobody else is already working on it.
2. Fork the repository and clone your fork.
3. Create a descriptive branch, for example:

   ```bash
   git switch -c fix/hero-heading-size
   ```

4. Make only the changes needed for your issue.
5. Check your changes in a browser. Run the site using `python -m http.server 8000` from the project folder.
6. Commit with a meaningful message:

   ```bash
   git add .
   git commit -m "Adjust hero heading size"
   git push origin fix/hero-heading-size
   ```

7. Open a pull request against the original repository's `main` branch.
8. In the PR description, explain what you changed and include `Closes #<issue-number>`.

## Contribution guidelines

- Keep each PR focused on one issue.
- Do not commit directly to `main`.
- Use clear branch names and commit messages.
