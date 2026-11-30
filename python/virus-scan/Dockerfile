# Builds the ClamAV Lambda layer (layer/clamav-layer.zip).
#
# Installs Cisco Talos's official ClamAV release, pinned by version and checksum.
# Amazon Linux 2023's own clamav package is stuck on 0.103.x, which is end of life,
# so rebuilding with `dnf install clamav` never picked up a newer version (MINT-4010).
#
# The official package only needs glibc from the system, which the Lambda runtime
# provides. The layer is extracted to /opt, giving:
#   /opt/bin/clamscan, /opt/bin/freshclam   (paths in common.py)
#   /opt/lib/libclamav.so.* etc.            (on Lambda's default LD_LIBRARY_PATH)
#   /opt/etc/freshclam.conf                 (passed to freshclam by clamav.py)
#
# To upgrade: change CLAMAV_VERSION and CLAMAV_RPM_SHA256 to a newer release from
# https://github.com/Cisco-Talos/clamav/releases (the checksum is on the release's
# clamav-<version>.linux.x86_64.rpm asset).

FROM public.ecr.aws/lambda/python:3.14

# 1.4 is ClamAV's current long-term support release.
ARG CLAMAV_VERSION=1.4.7
ARG CLAMAV_RPM_SHA256=22c59e4ee04a8d5632234f695245f2963c4dccaf6cd7b45c9ae06b175f810512

RUN dnf install -y zip && dnf clean all

RUN curl -fsSL -o /tmp/clamav.rpm \
      "https://github.com/Cisco-Talos/clamav/releases/download/clamav-${CLAMAV_VERSION}/clamav-${CLAMAV_VERSION}.linux.x86_64.rpm" && \
    echo "${CLAMAV_RPM_SHA256}  /tmp/clamav.rpm" | sha256sum -c - && \
    rpm -i /tmp/clamav.rpm && \
    rm /tmp/clamav.rpm

WORKDIR /output
# Only the sonames the binaries load (no unversioned .so dev links), copied as real
# files so the layer has no symlinks.
RUN mkdir -p bin lib etc && \
    cp /usr/local/bin/clamscan /usr/local/bin/freshclam bin/ && \
    for l in libclamav.so.12 libclammspack.so.0 libclamunrar.so.12 libclamunrar_iface.so.12 libfreshclam.so.3; do \
      cp -L "/usr/local/lib64/$l" lib/; \
    done
COPY freshclam.conf etc/freshclam.conf

# Fail the build if the layer's binaries aren't the pinned version, can't find their
# libraries from the layer alone, or can't parse freshclam.conf.
RUN LD_LIBRARY_PATH=/output/lib /output/bin/clamscan --version | grep -q "^ClamAV ${CLAMAV_VERSION}$" && \
    LD_LIBRARY_PATH=/output/lib /output/bin/freshclam --config-file=/output/etc/freshclam.conf --version | grep -q "^ClamAV ${CLAMAV_VERSION}$" && \
    du -sh /output

WORKDIR /
RUN mkdir -p /layer && \
    cd /output && \
    zip -qr /layer/clamav-layer.zip .

CMD ["echo", "ClamAV layer built successfully"]
