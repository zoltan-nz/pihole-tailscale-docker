# Pi-hole, Tailscale & Docker

Run Pi-hole in Docker and connect it to your Tailscale network.

Use a `.env` file to set up the two environment variables used in `compose.yml`.

Add the Pi-hole server's IP as DNS server in Tailscale and turn on `Override DNS servers`.