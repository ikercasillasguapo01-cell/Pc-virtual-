{
  "name": "PC Virtual Tailscale",
  "image": "https://microsoft.com",
  "features": {
    "ghcr.io/devcontainers/features/desktop-lite:1": {},
    "ghcr.io/tailscale/codespace/tailscale:latest": {}
  },
  "forwardPorts":,
  "postStartCommand": "sudo tailscale up --authkey=${TAILSCALE_AUTHKEY} --hostname=github-pc-virtual"
}
