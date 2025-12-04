FROM mcr.microsoft.com/dotnet/runtime:10.0 AS runtime
WORKDIR /app
COPY artifacts/orderprocessor.publish ./
ENTRYPOINT ["dotnet", "OrderProcessor.dll"]