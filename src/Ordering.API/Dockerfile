FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS runtime
WORKDIR /app
COPY artifacts/ordering.publish ./
ENTRYPOINT ["dotnet", "Ordering.API.dll"]