# Contrast Security, Inc licenses this file to you under the Apache 2.0 License.
# See the LICENSE file in the project root for more information.

FROM --platform=$BUILDPLATFORM ubuntu:noble@sha256:c4a8d5503dfb2a3eb8ab5f807da5bc69a85730fb49b5cfca2330194ebcc41c7b AS builder

RUN set -xe \
  && apt-get update \
  && apt-get install -y curl

ARG VERSION
RUN test -n "$VERSION" || (echo "VERSION arg not set, pass --build-arg 'VERSION=<version>' to docker build" && false)

# Download the flex-agent package, untar
RUN set -xe \
  && curl --retry 5 --retry-all-errors --retry-delay 120 --fail --location https://pkg.contrastsecurity.com/artifactory/flex-agent-release/${VERSION}/contrast-flex-agent.tar.gz --output /tmp/contrast-flex-agent.tar.gz \
  && mkdir /contrast \
  && tar -xpzf /tmp/contrast-flex-agent.tar.gz -C /contrast \
  && echo "{ \"version\": \"${VERSION}\" }" > /contrast/image-manifest.json

# Generate comms files, enable auto-attach
# No Flex service runs in the pod, so the injector only sees config the image writes here. 'config flex sync'
# writes a marker for every config flag that is true (dotnet_core.enable_chaining among them). Without it the
# injector reads those flags as false. The backend poll is skipped since there are no credentials at build time.
# The CLI creates a Flex ID in flex-comms as a side effect. Baked into the image it would be shared by every pod
# that uses it, so it is removed and the injector leaves CONTRAST_FLEX_ID unset.
RUN set -xe \
  && /contrast/service/x86_64/contrast-flex --comms-parent-dir "/contrast" --agents-parent-dir "/contrast" agents \
  && /contrast/service/x86_64/contrast-flex --comms-parent-dir "/contrast" --agents-parent-dir "/contrast" auto-attach set true \
  && /contrast/service/x86_64/contrast-flex --comms-parent-dir "/contrast" --agents-parent-dir "/contrast" config flex sync --include-backend false \
  && rm -f /contrast/flex-comms/contrast_flex_id

# Fix the path for the php agent, '-exec echo "{}" \;' + 'grep .' gives a non-zero exit code if no files were found
RUN set -xe \
  && find /contrast/flex-agents/php/ -name contrast.ini -type f -exec echo "{}" \; -exec sed -i 's|/usr/bin/contrast-flex-agent/|${CONTRAST_MOUNT_PATH}/|g' {} \; | grep .

FROM --platform=linux/amd64 busybox:1.37.0@sha256:9db7b59979c38555a39def84a31fb98b5296952f9e3afd4f6f11f05b07adfab0 AS final-amd64
RUN set -xe \
  && addgroup -g 1001 custom-group \
  && adduser -u 1001 -G custom-group -D -H custom-user
COPY ./src/shared/entrypoint.sh /entrypoint.sh
COPY --from=builder /contrast /contrast
RUN set -xe \
  && mkdir -p /contrast/injector \
  && cp /contrast/service/x86_64/agent_injector.so /contrast/injector
ARG VERSION
ENV CONTRAST_MOUNT_PATH=/contrast-init \
  CONTRAST_VERSION=${VERSION} \
  CONTRAST_AGENT_TYPE=flex
USER 1001
ENTRYPOINT [ "/bin/sh", "/entrypoint.sh" ]

FROM --platform=linux/arm64 busybox:1.37.0@sha256:9db7b59979c38555a39def84a31fb98b5296952f9e3afd4f6f11f05b07adfab0 AS final-arm64
RUN set -xe \
  && addgroup -g 1001 custom-group \
  && adduser -u 1001 -G custom-group -D -H custom-user
COPY ./src/shared/entrypoint.sh /entrypoint.sh
COPY --from=builder /contrast /contrast
RUN set -xe \
  && mkdir -p /contrast/injector \
  && cp /contrast/service/aarch64/agent_injector.so /contrast/injector
ARG VERSION
ENV CONTRAST_MOUNT_PATH=/contrast-init \
  CONTRAST_VERSION=${VERSION} \
  CONTRAST_AGENT_TYPE=flex
USER 1001
ENTRYPOINT [ "/bin/sh", "/entrypoint.sh" ]

# Use the correct final image based on TARGETPLATFORM
FROM final-$TARGETARCH
