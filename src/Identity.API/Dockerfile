FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS runtime
WORKDIR /app
COPY artifacts/identity.publish ./
ENTRYPOINT ["dotnet","Identity.API.dll"]