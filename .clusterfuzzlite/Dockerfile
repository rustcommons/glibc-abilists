# Includes Rust nightly-2025-09-05 and cargo-fuzz, pinned as one build environment.
FROM gcr.io/oss-fuzz-base/base-builder-rust@sha256:556a4635245ff76819ef848bb2247bc8e79d4c0310bf78627f8fe4af6d39da37
ENV RUSTUP_TOOLCHAIN=nightly-2025-09-05
ENV CARGO_BUILD_JOBS=2
COPY . $SRC/glibc-abilists
WORKDIR $SRC/glibc-abilists
COPY .clusterfuzzlite/build.sh $SRC/build.sh
