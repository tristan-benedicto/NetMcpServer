# AI Coding Agent Instructions for MyMCP

## Project Overview
MyMCP is a .NET-based project configured to run using the `dotnet` CLI. The project structure includes a main entry point in `Program.cs` and a project file `MyMCP.csproj` that defines dependencies and build configurations. The application targets .NET 10.0.

### Key Components
- **`Program.cs`**: Contains the main entry point for the application.
- **`MyMCP.csproj`**: Defines the project structure, dependencies, and build settings.
- **`bin/` and `obj/` directories**: Contain build artifacts and intermediate files.

### Build and Run
To build and run the project, use the following command:
```bash
    dotnet run --project c:\Users\TristanBenedicto\source\repos\MyMCP\MyMCP.csproj
```
This command is also configured in `.vscode/mcp.json` for integration with the VS Code environment.

### Debugging
- Use the `dotnet` CLI to debug the application.
- Ensure that the `.vscode/mcp.json` file is correctly configured to point to the project file.

## Development Conventions
- **File Organization**: Keep all source files in the root directory unless additional folders are required for modularity.
- **Build Artifacts**: Generated files are stored in `bin/` and `obj/` directories. Avoid manually editing these files.
- **.NET Version**: The project targets .NET 10.0. Ensure compatibility when adding dependencies.

## External Dependencies
- The project relies on the .NET runtime. Ensure that the correct version is installed on your system.

## Integration Points
- **VS Code Integration**: The `.vscode/mcp.json` file defines how the project is run within the editor.
- **Command-Line Interface**: The project is designed to be executed and debugged using the `dotnet` CLI.

## Examples
### Adding a New File
To add a new source file, create it in the root directory and include it in the `.csproj` file if necessary.

### Running the Application
Run the following command from the terminal:
```bash
dotnet run --project c:\Users\TristanBenedicto\source\repos\MyMCP\MyMCP.csproj
```

### Debugging in VS Code
Ensure that the `.vscode/mcp.json` file is correctly configured and use the built-in debugger to step through the code.

---

This document is a starting point for AI coding agents. Update it as the project evolves to ensure accuracy and relevance.