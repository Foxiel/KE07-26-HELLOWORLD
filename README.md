# HelloWorldCSharp

Minimal ASP.NET Core **MVC app with Razor pages** plus one JSON API endpoint.
Used as the template app for the Azure hosting lesson: deploy this app to Azure
with the hosting option of your choice and make it reachable from the internet.

## Endpoints

| URL          | What you get                                  |
|--------------|-----------------------------------------------|
| `/`          | HTML page (Razor view)                        |
| `/api/hello` | JSON, e.g. `{"message":"Hello from Azure!", ...}` |

## Run locally

Requires the .NET 10 SDK (newer SDKs can also build it):

```bash
dotnet run
```

Then open the URL shown in the console (see `Properties/launchSettings.json`),
or force a port:

```bash
ASPNETCORE_URLS=http://localhost:5080 dotnet run
curl http://localhost:5080/api/hello
```

## Publish

```bash
dotnet publish -c Release -o publish
```

## Docker (optional path)

```bash
docker build -t helloworldcsharp .
docker run -p 8080:8080 helloworldcsharp
curl http://localhost:8080/api/hello
```

The container listens on port **8080**.

## Deploy to Azure

Pick a hosting option and deploy **from this repository**:

- **App Service (Web App)** - portal, VS Code Azure extension, `az webapp up`,
  or Deployment Center connected to GitHub (Azure then generates a GitHub
  Actions workflow for you).
- **Azure VM** - create a VM, install the .NET runtime, publish and run the app yourself.
- **Azure Container Apps / Container Instances** - use the included `Dockerfile`.
- **Azure Functions** - not supported in this repo.

Rules for the lesson: work only in **your own resource group**, watch your
**budget** in Cost Management, and **delete your resources** when done.

## Project layout

```
Controllers/HelloController.cs   -> /api/hello (JSON API)
Controllers/HomeController.cs    -> MVC pages
Views/                           -> Razor views
wwwroot/                         -> static files
Dockerfile                       -> container image (optional path)
```
