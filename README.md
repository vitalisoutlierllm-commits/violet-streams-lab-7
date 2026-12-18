# Violet Streams · Lab 7
Build a Java web app from source on a GitHub-hosted Ubuntu runner. Then deploy a fresh WAR to your training server.

[Open the workflow](https://github.com/vitalisoutlierllm-commits/violet-streams-lab-7/actions/workflows/delivery.yml) · [Read the YAML](.github/workflows/delivery.yml) · [View the page source](MyWebApp/src/main/webapp/index.jsp)

## 1. Check the training server

Use the Tomcat server assigned to you. Confirm that its Manager text API accepts WAR uploads from the runner. The application page alone cannot confirm that. The deployment account needs the `manager-script` role.

Use HTTPS for an internet connection. Plain HTTP sends your login and WAR without encryption. Reserve it for an isolated lab network. A laptop tunnel or `127.0.0.1` points to the wrong computer when the workflow runs on GitHub.

## 2. Add the three secrets first

Open [Settings → Secrets and variables → Actions](https://github.com/vitalisoutlierllm-commits/violet-streams-lab-7/settings/secrets/actions). Stay on **Secrets**. Click **New repository secret** for each row, enter its name and value, then click **Add secret**.

| Name | Value |
| --- | --- |
| `TOMCAT_URL` | Base address including the protocol and port. Stop at the port. Omit `/MyWebApp/`, `/manager` and any trailing slash. |
| `TOMCAT_USER` | Your case-sensitive Tomcat Manager username. Use the exact capitalization configured on your server. |
| `TOMCAT_PASSWORD` | Your deployment password. Enter it privately in GitHub. |

## 3. Build and deploy in a single run

This run replaces the app at `/MyWebApp` on the assigned server.

1. Sign in with write access. Click **Actions**. If prompted, enable Actions for your trusted lab repository.
2. Click **Build MyWebApp → Run workflow**. Select **week-02**. Click the green **Run workflow** button.
3. Open the new run and select **build-and-deploy**. Under **Build the WAR**, find `BUILD SUCCESS`. Under **Deploy to Tomcat**, find `OK -`.
4. Open your app at `/MyWebApp/` and check for **Release A from Actions**.

**Optional build check** · Running `main` skips the deployment step. A push by itself starts nothing.

## How the job works

| Step | What to look for |
| --- | --- |
| [Checkout](https://github.com/actions/checkout/blob/v7/README.md) | Copies the selected branch onto the runner. |
| [Setup Java](https://github.com/actions/setup-java/blob/v6/README.md) | `@v6` selects the action version. The inputs under `with` select Temurin JDK 21. Ubuntu already includes Maven. |
| Build the WAR | Maven reads `MyWebApp/pom.xml` and creates `MyWebApp/target/MyWebApp.war` on the runner. Only source and configuration belong in Git. |
| Deploy to Tomcat | On `week-02`, `curl` uploads the new WAR to [Tomcat Manager](https://tomcat.apache.org/tomcat-10.1-doc/manager-howto.html). `path=/MyWebApp` sets the app address. `update=true` removes the previous version first. `grep '^OK -'` checks the reply for success. |
