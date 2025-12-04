FROM mcr.microsoft.com/dotnet/runtime:10.0 AS runtime
WORKDIR /app
COPY artifacts/webhookclient.publish ./
ENTRYPOINT ["dotnet", "WebhookClient.dll"]
