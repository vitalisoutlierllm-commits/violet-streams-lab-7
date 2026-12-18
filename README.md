# Violet Streams · Lab 7
Build a Java web app from source on a GitHub-hosted Ubuntu runner. Then deploy a fresh WAR to your training server.

[Open the workflow](https://github.com/vitalisoutlierllm-commits/violet-streams-lab-7/actions/workflows/delivery.yml) · [Read the YAML](.github/workflows/delivery.yml) · [View the page source](MyWebApp/src/main/webapp/index.jsp)

## 1. Run the build first

1. Sign in with write access. Open **Actions → Build MyWebApp**.
2. Click **Run workflow**, select **main**, then click the green **Run workflow** button.
3. Open the new run, select **build-and-deploy**, and expand **Build the WAR**. Look for `BUILD SUCCESS`.

**Deploy to Tomcat** is skipped on `main`. No server or secrets are needed for this first run. Pushing a change does not start a run.

## 2. Prepare the training server

Use a disposable server you control. Its Tomcat Manager text deployment URL must be reachable over HTTPS from the GitHub-hosted runner. The local address and laptop tunnel from Lab 3 only work on their own machines. Confirm that the deployment endpoint accepts authenticated WAR uploads and that the deployment account has the `manager-script` role.

Open [Settings → Secrets and variables → Actions](https://github.com/vitalisoutlierllm-commits/violet-streams-lab-7/settings/secrets/actions). Click **New repository secret** for each row.

| Name | Value |
| --- | --- |
| `TOMCAT_URL` | HTTPS base URL without a trailing slash or `/manager`. Example only — `https://tomcat.example.org` |
| `TOMCAT_USER` | Deployment username for your training server |
| `TOMCAT_PASSWORD` | Unique password for the deployment account |

Keep passwords and keys out of this public repository. Use a trusted branch and an endpoint with a valid TLS certificate.

## 3. Deploy the weekly branch

This run replaces any existing app at `/MyWebApp` on the selected server.

1. Open **Actions → Build MyWebApp → Run workflow**. Select **week-02**, then click the green **Run workflow** button.
2. Open **build-and-deploy**. Check **Build the WAR** for `BUILD SUCCESS` and **Deploy to Tomcat** for `OK -`.
3. Open your server’s app URL ending in `/MyWebApp/`. Look for **Release A from Actions**.

## How the job works

| Step | What to look for |
| --- | --- |
| [Checkout](https://github.com/actions/checkout/blob/v7/README.md) | Copies the selected branch onto the runner. |
| [Setup Java](https://github.com/actions/setup-java/blob/v6/README.md) | `@v6` selects the action version. The inputs under `with` select Temurin JDK 21. Ubuntu already includes Maven. |
| Build the WAR | Maven reads `MyWebApp/pom.xml` and creates `MyWebApp/target/MyWebApp.war` on the runner. Only source and configuration belong in Git. |
| Deploy to Tomcat | On `week-02`, `curl` uploads the new WAR to [Tomcat Manager](https://tomcat.apache.org/tomcat-10.1-doc/manager-howto.html). `path=/MyWebApp` sets the app address. `update=true` removes the previous version first. `grep '^OK -'` checks the reply for success. |
