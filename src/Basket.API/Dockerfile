FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS runtime
WORKDIR /app
COPY artifacts/basket.publish ./
ENTRYPOINT ["dotnet", "Basket.API.dll"]