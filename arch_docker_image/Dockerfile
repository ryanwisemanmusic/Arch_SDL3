FROM archlinux:latest

RUN pacman -Syyu --noconfirm && \
    pacman -S --noconfirm git vim && \
    pacman -Sc --noconfirm

WORKDIR /app

ENTRYPOINT [ "/bin/bash" ]