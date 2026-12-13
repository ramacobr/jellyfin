# Jellyfin 12.4 recompilado com o runtime .NET mais recente, sobre a imagem oficial
FROM mcr.microsoft.com/dotnet/sdk:10.0.405 AS build
ARG TARGETARCH
WORKDIR /src
COPY . .
RUN arch="$TARGETARCH"; [ "$arch" = amd64 ] && arch=x64; \
    dotnet publish Jellyfin.Server --configuration Release --os linux --arch "$arch" \
      --output /out --self-contained -p:DebugSymbols=false -p:DebugType=none

FROM jellyfin/jellyfin:12.4
RUN apt-get update \
 && DEBIAN_FRONTEND=noninteractive apt-get upgrade -y \
 && rm -rf /var/lib/apt/lists/*
# Substitui só o servidor; o cliente web da imagem oficial permanece
COPY --from=build /out/ /jellyfin/
