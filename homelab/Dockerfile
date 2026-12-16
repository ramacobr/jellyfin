# Jellyfin 12.4 recompilado com o runtime .NET mais recente, sobre a imagem oficial
FROM mcr.microsoft.com/dotnet/sdk:10.0.405 AS build
ARG TARGETARCH
WORKDIR /src
COPY . .
RUN arch="$TARGETARCH"; [ "$arch" = amd64 ] && arch=x64; \
    dotnet publish Jellyfin.Server --configuration Release --os linux --arch "$arch" \
      --output /out --self-contained -p:DebugSymbols=false -p:DebugType=none

FROM jellyfin/jellyfin:12.4
# passwd e login.defs >= 4.17.5 corrigem a CVE-2026-150246; o build falha se não vierem.
RUN apt-get update \
 && DEBIAN_FRONTEND=noninteractive apt-get upgrade -y \
 && for p in passwd login.defs; do \
      dpkg --compare-versions "$(dpkg-query -W -f='${Version}' "$p")" ge '1:4.17.5-0+deb13u1' || exit 1; \
    done \
 && rm -rf /var/lib/apt/lists/*
# Substitui só o servidor; o cliente web da imagem oficial permanece
COPY --from=build /out/ /jellyfin/
