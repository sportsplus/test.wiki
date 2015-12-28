**Normal Workflow (WIP)**

1. Create an issue-specific branch

    ```
    git checkout -b issue234-fix-login-issue
    ```
2. Develop and commit

    ```
    git add .
    git commit -m "#234: update login library"
    ```
3. Fetch changes by other contributors as needed

    ```
    git fetch upstream
    ```
4. Push branch to GitHub

    ```
    git push origin issue234-fix-login-issue
    ```
