# GPT Image Scene Tasks for SillyTavern

![GPT Image](icons/openai.png)

Retrieve an existing GPT Image task in the Extensions drawer. Choose a result from a completed task and select **Show in this chat** to preview it as the backdrop.

## Install

Use **Extensions → Install extension** in SillyTavern with the URL of the Git repository containing these files at its root. The repository name used for catalog submissions is `SillyTavernGPTImageTasks`. Reload if prompted.

## Load an existing task

Open a chat and expand **Extensions → GPT Image Scene Tasks**. Enter the task ID and an [application token](https://platform.acedata.cloud/console/applications) that can access GPT Image. Press **Load media**. Pending tasks can be checked again after they finish.

The form starts blank. The browser sends the token only to the GPT Image task lookup endpoint. It clears the form and removes the current scene media on chat changes. The extension requires HTTPS media links and uses the existing task ID to retrieve results. It has no server plugin requirements.

[Support and issues](https://github.com/AceDataCloud/SillyTavernAceMusic/issues)
