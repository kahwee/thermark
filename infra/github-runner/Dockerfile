FROM ghcr.io/actions/actions-runner:2.339.0@sha256:10b27a808cadac719f97ba54e0aad3f97de2809fae33a9d7c0e7173147952359
USER root
RUN apt-get update && apt-get install -y --no-install-recommends build-essential libdbus-1-dev pkg-config libssl-dev curl ca-certificates xz-utils libatomic1 time \
    && rm -rf /var/lib/apt/lists/*
COPY job-started.sh /opt/runner-job-started.sh
RUN chmod 755 /opt/runner-job-started.sh
USER runner
ENV PATH="/home/runner/.cargo/bin:/home/runner/externals/node24/bin:${PATH}"
ENV CARGO_BUILD_JOBS=2
# Release-specific installer bytes, verified before execution. Do not replace
# these digests with checksums downloaded in the same build as the installer.
# Source: https://static.rust-lang.org/rustup/archive/1.29.3/<target>/rustup-init.sha256
RUN set -eu; \
    case "$(uname -m)" in \
      x86_64) target=x86_64-unknown-linux-gnu; sha256=b1c8cb14e30889e7e2999e6b69e62d9e9b9ffc0f4df8180564d306d9680e6c55 ;; \
      aarch64) target=aarch64-unknown-linux-gnu; sha256=9f608c142e0e38a78957d0661ba1dfaf0b6fb37184cfaa4b9a0aa57af6184282 ;; \
      *) echo "unsupported Rust installer architecture" >&2; exit 1 ;; \
    esac; \
    curl --proto '=https' --tlsv1.2 -fLsS "https://static.rust-lang.org/rustup/archive/1.29.3/$target/rustup-init" -o /tmp/rustup-init; \
    printf '%s  /tmp/rustup-init\n' "$sha256" | sha256sum -c -; \
    chmod 700 /tmp/rustup-init; \
    /tmp/rustup-init -y --profile minimal --default-toolchain 1.100.1 --component rustfmt,clippy; \
    rm /tmp/rustup-init
WORKDIR /home/runner
USER root
RUN apt-get update && apt-get install -y --no-install-recommends fonts-dejavu-core fonts-liberation \
    && rm -rf /var/lib/apt/lists/*
USER runner
