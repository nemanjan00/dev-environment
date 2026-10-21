FROM nemanjan00/dev:base

USER 0

# Install reversing tools from official repos and sudo for AUR builds
RUN pacman -Syu --noconfirm \
    sudo \
    bind \
    whois \
    nmap \
    openbsd-netcat \
    sslscan \
    traceroute \
    proxychains-ng \
    gdb \
    android-tools \
    radare2 \
    r2ghidra \
    jadx \
    binwalk \
    p7zip \
    cabextract \
    upx \
    perl-image-exiftool \
    yara \
    sleuthkit \
    squashfs-tools \
    unrar \
    unshield \
    capstone \
    dotnet-sdk \
    mono \
    msitools \
    wine \
    minicom \
    foremost \
    wireshark-cli \
    volatility3 \
    flashrom \
    openocd \
    sigrok-cli \
    dtc \
    aarch64-linux-gnu-gcc \
    aarch64-linux-gnu-binutils \
    aarch64-linux-gnu-gdb \
    aarch64-linux-gnu-glibc \
    aarch64-linux-gnu-linux-api-headers \
    mingw-w64-gcc \
    mingw-w64-binutils && \
    echo "user ALL=(ALL) NOPASSWD: ALL" > /etc/sudoers.d/user

# Install AUR packages. apktool uses the -bin package (upstream release jar):
# the source package pins an exact java-environment version and breaks every
# time Arch bumps jdk-openjdk.
USER 1000
RUN for pkg in android-apktool-bin android-sdk-build-tools tio magika sasquatch; do \
    git clone https://aur.archlinux.org/$pkg.git /tmp/$pkg && \
    cd /tmp/$pkg && \
    makepkg -si --noconfirm && \
    cd /tmp && rm -rf /tmp/$pkg || exit 1; \
    done

# Install Python packages via pip (asdf Python)
RUN pip install r2pipe pefile capstone keystone-engine unicorn \
    pyserial pycryptodome jsbeautifier lief angr \
    hermes-dec hbctool

# Install .NET decompiler (ilspycmd)
RUN dotnet tool install -g ilspycmd

# Install smalizator (Frida hook generator + smali search helper)
RUN npm install -g smalizator && \
    ln -sf "$(asdf which smalizator)" /work/.local/bin/smalizator

# Install radare2 MCP plugin
RUN r2pm -U && r2pm -ci r2mcp
ENV PATH="/work/.local/share/radare2/prefix/bin:${PATH}"

# Multiplex r2mcp via muxmcp so multiple binaries can be analyzed concurrently
# in one Claude session (r2mcp itself is single-session — see base AGENTS.md).
COPY mcp.d/ /work/.config/claude/mcp.d/

# Append profile context to base AGENTS.md
COPY AGENTS.md /tmp/profile-agents.md
RUN cat /tmp/profile-agents.md >> /work/AGENTS.md

# Remove passwordless sudo after build
USER 0
RUN rm /etc/sudoers.d/user
USER 1000
