# Workshop Preparation: Developing with GitHub Copilot

## About the workshop

We will take on the role of a developer who has just joined a team and been assigned an existing application, **OrderManager**. The project is not perfect: it lacks documentation and tests, and some parts remain unfinished.

With the help of GitHub Copilot, we will familiarize ourselves with the code, suggest improvements, and gradually add new functionality.

**No knowledge of C# or .NET is required.** The workshop is also intended for colleagues who normally work with languages such as Java or Python.

## What to prepare

- Visual Studio Code
- .NET 10 SDK
- The **C#** and **C# Dev Kit** extensions from Microsoft
- The **REST Client** extension
- Access to GitHub Copilot
- The **AIDemoLibrary** and **OrderManager** projects, provided by the organizer

## 1. Install Visual Studio Code

1. Open the [Visual Studio Code](https://code.visualstudio.com/) website.
2. Download and install the version for your operating system.
3. Open VS Code when the installation is complete.

> You do not need to install the full Visual Studio IDE.

## 2. Install the .NET SDK

The .NET SDK contains the tools needed to build and run .NET projects. You need to install the **SDK**, not just the runtime.

1. Open the [.NET 10 download page](https://dotnet.microsoft.com/download/dotnet/10.0).
2. In the **SDK** section, select the installer for your system.
3. Complete the installation.
4. Open a new terminal and verify the installation:

```text
dotnet --list-sdks
```

The output should include a version starting with `10.0`.

OrderManager uses .NET 10. AIDemoLibrary targets .NET 8; the .NET 10 SDK can build it and may download the necessary components during the first build.

## 3. Install extensions

In VS Code, open the **Extensions** panel using the icon on the left or the shortcut `Ctrl+Shift+X` on Windows/Linux, or `Cmd+Shift+X` on macOS.

Install:

1. [**C# Dev Kit**](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csdevkit) by Microsoft.
2. [**C#**](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csharp) by Microsoft. C# Dev Kit usually installs it automatically; check that it is available.
3. [**REST Client**](https://marketplace.visualstudio.com/items?itemName=humao.rest-client) by **Huachao Mao**. This lets us send HTTP requests directly from VS Code.

C# Dev Kit may prompt you to sign in with a Microsoft or work account. Also check that your use complies with your company's licensing terms.

## 4. Set up GitHub Copilot

1. In VS Code, click the **Copilot** icon or open the **Chat** panel.
2. Select **Sign In** and sign in with an account that has access to GitHub Copilot.
3. Complete the authorization in your browser.
4. When you return to VS Code, check that Copilot is active.
5. Try asking a question in the chat:

   > What is .NET, and what is the difference between C# and .NET?

If you use a company account and access is not working, contact IT support or the organizer. When using Copilot, follow your company's rules for sharing source code and data.

## 5. Open and verify the projects

1. Save both projects according to the organizer's instructions.
2. In VS Code, select **File → Open Folder** and open the folder containing `AIDemoLibrary` and `OrderManager`.
3. If prompted about **Workspace Trust**, confirm trust only if you trust the projects and their source.
4. Open a terminal using **Terminal → New Terminal**.
5. On Windows, run the following from the common parent folder:

```powershell
dotnet build .\AIDemoLibrary\AIDemoLibrary.sln
dotnet build .\OrderManager\OrderManager.sln
```

The required packages may be downloaded from the internet during the first build. A successful build ends with the message **Build succeeded**.

## 6. Run the application

In the terminal, run the following from the common parent folder:

```powershell
dotnet run --project .\OrderManager\OrderManager.API --launch-profile https
```

The development profile makes the API description available at:

```text
https://localhost:7198/openapi/v1.json
```

Stop the application by pressing `Ctrl+C` in the terminal.

> **Database:** OrderManager uses SQLite. The project contains sample data definitions, but it does not automatically create database tables at startup. We will go through database initialization during the workshop.

## 7. Test the API using REST Client

1. Start the application as described in the previous step.
2. In VS Code, open [OrderManagerAPI.http](./OrderManager/OrderManager.API/OrderManagerAPI.http).
3. Click **Send Request** above the request you want to try.
4. The response, including its HTTP status and body, will appear in VS Code.

The file contains example API calls.

If an HTTPS certificate error occurs, contact the workshop organizer.

## What we will do during the workshop

### 1. Familiarize ourselves with the project

With Copilot's help, we will explore what the application does, which APIs it contains, how handlers, services, and the database work together, and which architectural issues are worth addressing.

Example question:

> Explain the structure of the OrderManager project. Which APIs are implemented, and where is their logic located?

### 2. Introduce the Repository Pattern

We will explore how to remove direct database context calls from handlers. Step by step, we will create repositories, register them with dependency injection, and update the handlers.

You do not need to know Entity Framework or `DbContext` beforehand — Copilot can explain their role.

### 3. Add an API for retrieving products

With Copilot's help, we will prepare a plan and then implement an API to retrieve all products in small steps. We will use the existing order handlers as an example.

### 4. Add an API for creating a product

| Field | Rules |
|---|---|
| `Name` | Required, maximum 100 characters |
| `Description` | Optional, maximum 300 characters |
| `Price` | Required decimal number, greater than 0 |

The API will return the created product as a `ProductDTO`. The product name must be unique; if the name already exists, the API will return **HTTP 409 Conflict**.

**Bonus:** We will prepare unit tests for the new handler using **xUnit** and **Moq**.

## How to work with Copilot

- Ask for explanations of unfamiliar concepts.
- Before implementing, ask for a plan and break the work into smaller steps.
- Always review suggested code and commands before accepting or running them.
- Build the project and verify application behavior regularly.
- Copilot is an assistant: the developer is responsible for the final solution.

The detailed assignment is available in the [workshop presentation](./Working%20with%20GitHubCopilot%20-%20Time%20To%20Practice.pdf).
