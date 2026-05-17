# syntax=docker/dockerfile:1.4

FROM ubuntu:latest as builder
# suppress clear apt cache
RUN rm -f /etc/apt/apt.conf.d/docker-clean \
    && echo 'Binary::apt::APT::Keep-Downloaded-Packages "true";' \
    > /etc/apt/apt.conf.d/keep-cache

ENV LANG=ja_JP.UTF-8
ENV LC_ALL=ja_JP.UTF-8
ENV LC_CTYPE=ja_JP.UTF-8
ENV TZ=Asia/Tokyo

# install packages
ENV DEBIAN_FRONTEND=noninteractive

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update \
    && apt-get install --no-install-recommends -y \
    # Basic tools
    # ssh is required to handle GitHub in the container
    git ssh ca-certificates \
    # for building OpenSimH
    build-essential \
    pkg-config \
    # libpcre3-dev not exist
    libpng-dev libedit-dev \
    libegl1-mesa-dev libgles2-mesa-dev \
    libsdl2-dev libfreetype6-dev libsdl2-ttf-dev \
    libpcap-dev libvdeplug-dev \
    libpcre2-dev libpcre2-8-0 \
    cmake cmake-data ninja-build \
    # System tools
    locales tzdata \
    # Configure locale
    && locale-gen ja_JP.UTF-8 \
    && update-locale LANG=ja_JP.UTF-8 \
    # Configure timezone
    && ln -fs /usr/share/zoneinfo/Asia/Tokyo /etc/localtime \
    && dpkg-reconfigure -f noninteractive tzdata

RUN git clone https://github.com/open-simh/simh.git

RUN cd simh \
    # --flavor is mandatory
    && cmake/cmake-builder.sh --flavor ninja --parallel \
    && cmake/cmake-builder.sh --flavor ninja --install

FROM ubuntu:latest as runtime
# suppress clear apt cache
RUN rm -f /etc/apt/apt.conf.d/docker-clean \
    && echo 'Binary::apt::APT::Keep-Downloaded-Packages "true";' \
    > /etc/apt/apt.conf.d/keep-cache

ENV LANG=ja_JP.UTF-8
ENV LC_ALL=ja_JP.UTF-8
ENV LC_CTYPE=ja_JP.UTF-8
ENV TZ=Asia/Tokyo

# install packages
ENV DEBIAN_FRONTEND=noninteractive

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update \
    && apt-get install --no-install-recommends -y \
    # Basic tools
    # ssh is required to handle GitHub in the container
    git ssh ca-certificates \
    # OpenSimH runtime
    libpng16-16 \
    libedit2 \
    libegl1 \
    libgles2 \
    libsdl2-2.0-0 \
    libfreetype6 \
    libsdl2-ttf-2.0-0 \
    libpcap0.8 \
    libvdeplug2 \
    libpcre2-8-0 \
    # System tools
    locales tzdata \
    # Configure locale
    && locale-gen ja_JP.UTF-8 \
    && update-locale LANG=ja_JP.UTF-8 \
    # Configure timezone
    && ln -fs /usr/share/zoneinfo/Asia/Tokyo /etc/localtime \
    && dpkg-reconfigure -f noninteractive tzdata

COPY --from=builder /simh/SIMH-install/bin/ /usr/local/bin/
