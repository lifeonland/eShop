FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS runtime
WORKDIR /app
COPY artifacts/webhooks.publish ./
ENTRYPOINT ["dotnet", "Webhooks.API.dll"]