# Official Frigate 0.18.4 image with only the web UI replaced by this branch's build.
# Everything else (Python, ffmpeg, go2rtc, nginx, models) stays byte-for-byte the official image.
#
# Build: see README.md next to this file.
FROM ghcr.io/blakeblackshear/frigate:0.18.4@sha256:8fb6d291e58e6ace8bf597a88090b54a4227f01f52573f3c7aec421e3de9821b

RUN rm -rf /opt/frigate/web
COPY web/dist/ /opt/frigate/web/
