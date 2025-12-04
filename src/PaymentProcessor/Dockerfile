FROM mcr.microsoft.com/dotnet/runtime:10.0 AS runtime
WORKDIR /app
COPY artifacts/paymentprocessor.publish ./
ENTRYPOINT ["dotnet", "PaymentProcessor.dll"]
