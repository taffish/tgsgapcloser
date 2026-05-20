ARG TGSGAPCLOSER_VERSION=1.2.1
ARG TGSGAPCLOSER_RUNTIME_DATE=2022-12-30
ARG TGSGAPCLOSER_TAG=v1.2.1
ARG TGSGAPCLOSER_TAG_COMMIT=52818b3e464209477baec506ade3240be43b4fa8
ARG TGSGAPCLOSER_SOURCE_SHA256=bc2cde9397d6dc7776a204cb86e730a5d714d62c2ba60ae38a097cc9799286fe
ARG MINIMAP2_BUNDLED_VERSION=2.17-r943-dirty
ARG MINIMAP2_SUBMODULE_COMMIT=58c2251b18e70cdaa2e8e2088899001cfe7d69ae
ARG PILON_VERSION=1.23
ARG PILON_JAR_SHA256=bde1d3c8da5537abbc80627f0b2a4165c2b68551690e5733a6adf62413b87185
ARG DEBIAN_MIRROR=http://deb.debian.org/debian
ARG DEBIAN_SECURITY_MIRROR=http://deb.debian.org/debian-security

FROM debian:12-slim AS builder

ARG TGSGAPCLOSER_VERSION
ARG TGSGAPCLOSER_RUNTIME_DATE
ARG TGSGAPCLOSER_TAG
ARG TGSGAPCLOSER_TAG_COMMIT
ARG TGSGAPCLOSER_SOURCE_SHA256
ARG MINIMAP2_BUNDLED_VERSION
ARG MINIMAP2_SUBMODULE_COMMIT
ARG PILON_VERSION
ARG PILON_JAR_SHA256
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            ca-certificates \
            curl \
            g++ \
            gcc \
            make \
            unzip \
            zlib1g-dev; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build

RUN set -eux; \
    curl -fsSL \
      -o /tmp/tgsgapcloser.zip \
      "https://github.com/BGI-Qingdao/TGS-GapCloser/releases/download/${TGSGAPCLOSER_TAG}/TGS-GapCloser-${TGSGAPCLOSER_VERSION}_ml.zip"; \
    echo "${TGSGAPCLOSER_SOURCE_SHA256}  /tmp/tgsgapcloser.zip" | sha256sum -c -; \
    mkdir -p tgsgapcloser; \
    unzip -q /tmp/tgsgapcloser.zip -d tgsgapcloser; \
    cd tgsgapcloser; \
    grep -F "VERSION=\"${TGSGAPCLOSER_VERSION}\"" tgsgapcloser >/dev/null; \
    grep -F "RELEASE_TIME=\"${TGSGAPCLOSER_RUNTIME_DATE}\"" tgsgapcloser >/dev/null; \
    grep -F "#define MM_VERSION \"${MINIMAP2_BUNDLED_VERSION}\"" minimap2/main.c >/dev/null; \
    grep -F "#include <ctime>" common/time/timetools.h >/dev/null \
      || sed -i '/#include <sys\/time.h>/a #include <ctime>' common/time/timetools.h; \
    grep -F "g_check,help" tgsgapcloser >/dev/null \
      || sed -i 's/g_check  --/g_check,help  --/' tgsgapcloser; \
    if [ "$(dpkg --print-architecture)" = "arm64" ]; then \
      make -C minimap2 arm_neon=1 aarch64=1; \
    else \
      make -C minimap2; \
    fi; \
    make -C main_src_ont; \
    mkdir -p \
      /opt/tgsgapcloser/bin \
      /opt/tgsgapcloser/share/doc/tgsgapcloser \
      /opt/tgsgapcloser/share/examples/tgsgapcloser \
      /opt/tgsgapcloser/share/java \
      /opt/tgsgapcloser/share/licenses/tgsgapcloser \
      /opt/tgsgapcloser/share/licenses/minimap2; \
    install -m 0755 tgsgapcloser /opt/tgsgapcloser/bin/tgsgapcloser; \
    cp -a tgsgapcloserbin /opt/tgsgapcloser/bin/tgsgapcloserbin; \
    install -m 0755 minimap2/minimap2 /opt/tgsgapcloser/bin/minimap2; \
    install -m 0644 README.md /opt/tgsgapcloser/share/doc/tgsgapcloser/README.md; \
    install -m 0644 LICENSE /opt/tgsgapcloser/share/licenses/tgsgapcloser/LICENSE; \
    install -m 0644 minimap2/LICENSE.txt /opt/tgsgapcloser/share/licenses/minimap2/LICENSE.txt; \
    cp -a example/. /opt/tgsgapcloser/share/examples/tgsgapcloser/; \
    curl -fsSL \
      -o "/opt/tgsgapcloser/share/java/pilon-${PILON_VERSION}.jar" \
      "https://github.com/broadinstitute/pilon/releases/download/v${PILON_VERSION}/pilon-${PILON_VERSION}.jar"; \
    echo "${PILON_JAR_SHA256}  /opt/tgsgapcloser/share/java/pilon-${PILON_VERSION}.jar" | sha256sum -c -; \
    ln -sf "pilon-${PILON_VERSION}.jar" /opt/tgsgapcloser/share/java/pilon.jar; \
    { \
      echo "TGS-GapCloser ${TGSGAPCLOSER_VERSION} (${TGSGAPCLOSER_TAG}, ${TGSGAPCLOSER_TAG_COMMIT})"; \
      echo "Source asset: https://github.com/BGI-Qingdao/TGS-GapCloser/releases/download/${TGSGAPCLOSER_TAG}/TGS-GapCloser-${TGSGAPCLOSER_VERSION}_ml.zip"; \
      echo "Source SHA256: ${TGSGAPCLOSER_SOURCE_SHA256}"; \
      echo "Bundled minimap2 runtime: ${MINIMAP2_BUNDLED_VERSION}"; \
      echo "Upstream submodule commit: ${MINIMAP2_SUBMODULE_COMMIT}"; \
      echo "Pilon jar: ${PILON_VERSION}, SHA256 ${PILON_JAR_SHA256}"; \
    } > /opt/tgsgapcloser/share/doc/tgsgapcloser/source.txt; \
    /opt/tgsgapcloser/bin/tgsgapcloser --help 2>&1 | grep -F "Version : ${TGSGAPCLOSER_VERSION}" >/dev/null; \
    /opt/tgsgapcloser/bin/minimap2 --version | grep -Fx "${MINIMAP2_BUNDLED_VERSION}" >/dev/null; \
    /opt/tgsgapcloser/bin/tgsgapcloserbin/tgsseqsplit --help 2>&1 | grep -F "input_scaff" >/dev/null

FROM debian:12-slim

LABEL maintainer="taffish@163.com"

ARG TGSGAPCLOSER_VERSION
ARG TGSGAPCLOSER_RUNTIME_DATE
ARG MINIMAP2_BUNDLED_VERSION
ARG PILON_VERSION
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            bash \
            ca-certificates \
            coreutils \
            gawk \
            gzip \
            libc6 \
            libstdc++6 \
            openjdk-17-jre-headless \
            racon \
            samtools \
            util-linux \
            zlib1g; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/tgsgapcloser /opt/tgsgapcloser

ENV PATH=/opt/tgsgapcloser/bin:/opt/tgsgapcloser/bin/tgsgapcloserbin:${PATH}

RUN set -eux; \
    command -v tgsgapcloser >/dev/null; \
    command -v minimap2 >/dev/null; \
    command -v tgsgapcandidate >/dev/null; \
    command -v tgsseqsplit >/dev/null; \
    command -v tgsseqgen >/dev/null; \
    command -v racon >/dev/null; \
    command -v samtools >/dev/null; \
    command -v java >/dev/null; \
    command -v bash >/dev/null; \
    command -v awk >/dev/null; \
    command -v gzip >/dev/null; \
    command -v getopt >/dev/null; \
    command -v ldd >/dev/null; \
    tgsgapcloser --help 2>&1 | grep -F "Version : ${TGSGAPCLOSER_VERSION}" >/dev/null; \
    tgsgapcloser --help 2>&1 | grep -F "Usage:" >/dev/null; \
    minimap2 --version | grep -Fx "${MINIMAP2_BUNDLED_VERSION}" >/dev/null; \
    racon --version 2>&1 | grep -F "1.5.0" >/dev/null; \
    samtools --version | grep -F "samtools 1.16.1" >/dev/null; \
    test -s /opt/tgsgapcloser/share/java/pilon.jar; \
    java -jar /opt/tgsgapcloser/share/java/pilon.jar --version 2>&1 | grep -F "Pilon version ${PILON_VERSION}" >/dev/null; \
    ldd /opt/tgsgapcloser/bin/tgsgapcloserbin/tgsgapcloser | grep -F "libz.so" >/dev/null; \
    ! ldd /opt/tgsgapcloser/bin/tgsgapcloserbin/tgsgapcloser | grep -F "not found" >/dev/null; \
    mkdir -p /tmp/tgsgapcloser-check-split; \
    cd /tmp/tgsgapcloser-check-split; \
    printf '>s1\nACGTACGTNNNNACGTACGT\n' > scaff.fa; \
    tgsseqsplit --input_scaff scaff.fa --prefix split 2> split.err; \
    test -s split.contig; \
    test -s split.orignial_scaff_infos; \
    grep -F ">1 length 8" split.contig >/dev/null; \
    grep -F ">2 length 8" split.contig >/dev/null; \
    rm -rf /tmp/tgsgapcloser-check-split

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=tgsgapcloser
