FROM node:24-bookworm-slim

ENV DEBIAN_FRONTEND=noninteractive LANG=C.UTF-8

RUN apt-get update && apt-get install -y --no-install-recommends \
  bash bzip2 ca-certificates curl git less openssh-client python3 python3-venv ripgrep \
  && rm -rf /var/lib/apt/lists/*

# image's "node" user is UID/GID 1000, which matches the bind mounts on the host
RUN mkdir -p /home/openchamber && chown node:node /home/openchamber

USER node
ENV HOME=/home/openchamber
ENV NPM_CONFIG_PREFIX=/home/openchamber/.npm-global
ENV PATH=/home/openchamber/.local/bin:/home/openchamber/.venv/bin:/home/openchamber/.npm-global/bin:$PATH

RUN npm install -g @openchamber/web@2.7.1 @opencode/cli@2.3.0

# Code-Graph- und Infrastruktur-Tools. uv, weil hass-mcp und unifi-network-mcp
# Python >= 3.13 verlangen und Debian bookworm nur 3.11 hat.
# Zwei venvs: proxmox-mcp/hass-mcp hängen an mcp<2, die übrigen an mcp>=2.
RUN curl -LsSf https://astral.sh/uv/install.sh | sh \
  && uv venv --python 3.13 /home/openchamber/.venv \
  && uv pip install --python /home/openchamber/.venv/bin/python --no-cache \
       graphifyy code-review-graph \
       unifi-network-mcp immich-photo-manager paperless-mcp \
  && uv venv --python 3.13 /home/openchamber/.venv-mcp1 \
  && uv pip install --python /home/openchamber/.venv-mcp1/bin/python --no-cache \
       proxmox-mcp hass-mcp \
  && uv tool install --python 3.13 ha-mcp

WORKDIR /home/openchamber
EXPOSE 3000

ENTRYPOINT ["openchamber", "serve", "--foreground", "--host", "0.0.0.0", "--port", "3000"]
