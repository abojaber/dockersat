# .NET Development Container

## Description

This folder contains a .NET console application and Docker configuration for building and running it in an isolated development environment. The `dotnet/code` directory includes the solution and project files, while `Dockerfile` defines the container build.

## Usage

```bash
docker build -t dockersat-dotnet dotnet
docker run --rm -it dockersat-dotnet
```

## Links

- [.NET documentation](https://learn.microsoft.com/dotnet/)
- [.NET Docker images](https://hub.docker.com/_/microsoft-dotnet)
- [Dockerfile](Dockerfile)
- [Repository root](../README.md)
