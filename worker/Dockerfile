# Build stage: compile the .NET worker
FROM mcr.microsoft.com/dotnet/sdk:7.0 AS build
WORKDIR /source
COPY *.csproj ./
RUN dotnet restore
COPY . .
RUN dotnet publish -c release -o /app --no-restore

# Runtime stage
FROM mcr.microsoft.com/dotnet/runtime:7.0
WORKDIR /app
COPY --from=build /app .

# Run as an unprivileged user
RUN useradd --system --uid 10001 appuser && chown -R appuser /app
USER appuser

ENTRYPOINT ["dotnet", "Worker.dll"]
