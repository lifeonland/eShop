FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS runtime
WORKDIR /app
COPY artifacts/eshopapphost.publish ./
ENTRYPOINT ["dotnet", "eShop.AppHost.dll"]