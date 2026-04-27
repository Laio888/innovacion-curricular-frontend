FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS base
USER $APP_UID
WORKDIR /app
EXPOSE 8080
EXPOSE 8081

FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
ARG BUILD_CONFIGURATION=Release
WORKDIR /src
COPY ["Innovacion Curricular Frontend/Innovacion Curricular Frontend.csproj", "Innovacion Curricular Frontend/"]
RUN dotnet restore "Innovacion Curricular Frontend/Innovacion Curricular Frontend.csproj"
COPY . .
WORKDIR "/src/Innovacion Curricular Frontend"
RUN dotnet build "./Innovacion Curricular Frontend.csproj" -c $BUILD_CONFIGURATION -o /app/build

FROM build AS publish
ARG BUILD_CONFIGURATION=Release
RUN dotnet publish "./Innovacion Curricular Frontend.csproj" -c $BUILD_CONFIGURATION -o /app/publish /p:UseAppHost=false

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "Innovacion Curricular Frontend.dll"]
