# Advanced Flow for Agentforce Superbadge - Flow Workaround

This repository contains a metadata workaround for a [known issue](https://help.salesforce.com/s/issue?id=a02Ka00000mnChMIAU) in a Salesforce Superbadge: Advanced Flow for Agentforce, specifically related to the `Send_Esso_Messaging_Session_Transcript` flow.

## The Problem 🐛

Users attempting the "Advanced Flow for Agentforce" Superbadge may encounter a blocking issue where the `Send_Esso_Messaging_Session_Transcript` flow is bugged. This prevents the flow from being configured correctly through the UI, making it impossible to validate the corresponding challenge step.

## The Solution ✨

This workaround involves directly deploying the correct and functional version of the flow's metadata to your Salesforce org. By bypassing the UI and pushing the metadata, you can successfully pass the challenge validation.

The file provided is `Send_Esso_Messaging_Session_Transcript.flow-meta.xml`.

## Prerequisites 📋

**Option A: Using Local Development Tools**
*   A Salesforce DX project connected to your Trailhead Playground.
*   [Visual Studio Code](https://code.visualstudio.com/) with the [Salesforce Extension Pack](https://marketplace.visualstudio.com/items?itemName=salesforce.salesforcedx-vscode) installed.
*   [Salesforce CLI](https://developer.salesforce.com/tools/sfdxcli) installed and authenticated to your org.

**Option B: Using Web-Based Tools**
*   Access to [Salesforce Workbench](https://workbench.developerforce.com/login.php) with your Trailhead Playground credentials.

## Deployment Instructions 🚀

Follow the instructions for your chosen method.

### Method 1: Using SFDX and VS Code

1.  **Download the File**:
    Clone this repository or simply download the `Send_Esso_Messaging_Session_Transcript.flow-meta.xml` file.

2.  **Place the File in Your Project**:
    Move the downloaded file into the correct directory within your local SFDX project structure. The standard path is:
    ```
    force-app/main/default/flows/
    ```

3.  **Deploy to Your Org**:
    Open a terminal in the root directory of your SFDX project and run one of the following commands to deploy the flow metadata to your org:

    *   **Using the `sf` (recommended) command:**
        ```sh
        sf project deploy start --metadata-path force-app/main/default/flows/Send_Esso_Messaging_Session_Transcript.flow-meta.xml
        ```

    *   **Using the older `sfdx` command:**
        ```sh
        sfdx force:source:deploy -p force-app/main/default/flows/Send_Esso_Messaging_Session_Transcript.flow-meta.xml
        ```

### Method 2: Using Salesforce Workbench

This method involves creating a `.zip` file and deploying it via the web interface. For a detailed guide on using Workbench for deployments, you can refer to [this Apex Hours article](https://www.apexhours.com/salesforce-deployment-using-workbench/).

1.  **Create a `package.xml` File**:
    Create a new file named `package.xml` on your computer and paste the following content into it:
    ```xml
    <?xml version="1.0" encoding="UTF-8"?>
    <Package xmlns="http://soap.sforce.com/2006/04/metadata">
        <types>
            <members>Send_Esso_Messaging_Session_Transcript</members>
            <name>Flow</name>
        </types>
        <version>66.0</version>
    </Package>
    ```

2.  **Download the Flow File**:
    Download the `Send_Esso_Messaging_Session_Transcript.flow-meta.xml` file from this repository.

3.  **Create the Deployment ZIP File**:
    Create a new folder on your computer (e.g., `deploy_package`). Inside this folder:
    *   Place the `package.xml` file.
    *   Create a subfolder named `flows`.
    *   Place the `Send_Esso_Messaging_Session_Transcript.flow-meta.xml` file inside the `flows` folder.

    Your folder structure should look like this:
    ```
    deploy_package/
    ├── flows/
    │   └── Send_Esso_Messaging_Session_Transcript.flow-meta.xml
    └── package.xml
    ```
    Now, compress the `deploy_package` folder into a `.zip` file (e.g., `deploy_package.zip`).

4.  **Deploy via Workbench**:
    *   Log in to [Salesforce Workbench](https://workbench.developerforce.com/login.php) using your org credentials.
    *   Navigate to the **Migration** tab and select **Deploy**.
    *   Click **"Choose File"** and select the `.zip` file you just created.
    *   Ensure the **"Single Package"** checkbox is ticked.
    *   Click **"Next"**, and then **"Deploy"**. You can monitor the deployment status on the resulting page.

---

### Final Step (For Both Methods)

**Verify the Challenge**: Once the deployment completes successfully, go back to your Superbadge page on Trailhead and click the **"Verify"** button for the challenge. It should now pass.

## ⚠️ Important Note

This is a **workaround**, not a permanent fix from Salesforce. After deploying this metadata:

*   The flow **may still appear broken or be inaccessible** from the Flow Builder UI in Salesforce.
*   The sole purpose of this deployment is to satisfy the challenge's validation criteria.

This workaround will no longer be necessary once Salesforce officially fixes the underlying platform issue.