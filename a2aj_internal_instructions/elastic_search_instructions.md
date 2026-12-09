# Elasticsearch via Docker Compose

A single-node Elasticsearch instance. Security disabled and no `ports` mapping; container shares the host's network so ES is reachable on whatever interfaces the host has — typically loopback and Tailscale. Public exposure is blocked at the cloud security group; cross-VM access happens over Tailscale (e.g. `http://<tailnet-hostname>:9200`).

Do not adopt this pattern if the host has a public-facing interface or is on an untrusted network.

Up to date as of December 8, 2026.

## 1. Install Docker

```bash
curl -fsSL https://get.docker.com | sh
```

## 2. Set kernel parameter required by Elasticsearch

```bash
sudo sysctl -w vm.max_map_count=262144
echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.d/99-elasticsearch.conf
```

The first command applies it now; the second persists across reboots.

## 3. Disable swap

ES performance degrades catastrophically if any heap page is swapped. Disable swap if any is present:

```bash
free -h | grep Swap
# If non-zero:
sudo swapoff -a
sudo sed -i.bak '/ swap / s/^/#/' /etc/fstab
```

## 4. Project directory

```bash
mkdir -p /home/ubuntu/elasticsearch && cd /home/ubuntu/elasticsearch
```

## 5. `docker-compose.yml`

```yaml
services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:9.5.7
    container_name: elasticsearch
    restart: unless-stopped
    network_mode: host
    environment:
      - node.name=elasticsearch
      - cluster.name=local-cluster
      - discovery.type=single-node
      - bootstrap.memory_lock=true
      - "ES_JAVA_OPTS=-Xms8g -Xmx8g"
      - xpack.security.enabled=false
    ulimits:
      memlock:
        soft: -1
        hard: -1
    volumes:
      - es_data:/usr/share/elasticsearch/data
    mem_limit: 20g
    healthcheck:
      test: ["CMD-SHELL", "curl -sf http://localhost:9200/_cluster/health || exit 1"]
      interval: 30s
      timeout: 10s
      retries: 5
      start_period: 60s
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

volumes:
  es_data:
```

Memory tuning rules:

- Heap (`-Xms`/`-Xmx`): 8 GB is ample for the current ~6 GB index. Never more than 50% of host RAM, and capped at ~30 GB.
- Heap min and max must be identical; ES requires a fixed heap.
- `mem_limit` must cover the heap, JVM overhead, AND the file cache for the index, because file cache from ES's own reads counts against the container limit. Set it to host RAM minus ~3 GB for the OS. Do not set it to "heap + 25%": that starves the file cache and makes searches read from disk.

Values above suit the current 23 GB host where ES is the only workload (8 GB heap, 20 GB container limit, ~12 GB of that available for file cache). The index is ~6 GB, and the weekly rebuild briefly holds two copies.

## 6. Launch

```bash
docker compose up -d
docker compose ps
```

The container takes 30–60 seconds to become healthy on first boot.

## 7. Verify

```bash
# Cluster reachable
curl http://localhost:9200

# memlock active (should be true)
docker exec elasticsearch curl -s http://localhost:9200/_nodes/process?pretty | grep mlockall

# Heap size in bytes (8589934592 = 8 GB)
curl -s 'localhost:9200/_nodes/jvm?filter_path=nodes.*.jvm.mem.heap_max_in_bytes'

# Cluster health (yellow is normal for single-node; green never reachable without replicas)
curl http://localhost:9200/_cluster/health?pretty
```

From another host on the tailnet (using MagicDNS):

```bash
curl http://<tailnet-hostname>:9200
```

## 8. Warm the file cache (cron)

Searches are fast only when the index files are in the OS file cache. After a reboot the cache is empty, and on slow disks cold searches (especially long exact phrases) can take 10+ seconds or time out. A root cron job reads every index file into the cache shortly after boot and again every six hours.

Confirm the data path. The volume name is `<project directory>_es_data`, so it is `elasticsearch_es_data` when the project lives in `/home/ubuntu/elasticsearch`:

```bash
docker inspect -f '{{range .Mounts}}{{.Source}}{{end}}' elasticsearch
# expected: /var/lib/docker/volumes/elasticsearch_es_data/_data
```

Install the cron lines as root (this appends to any existing root crontab):

```bash
sudo bash -c '(crontab -l 2>/dev/null; cat <<EOF
@reboot sleep 180 && find /var/lib/docker/volumes/elasticsearch_es_data/_data -type f -exec cat {} + > /dev/null 2>&1
0 */6 * * * find /var/lib/docker/volumes/elasticsearch_es_data/_data -type f -exec cat {} + > /dev/null 2>&1
EOF
) | crontab -'
sudo crontab -l
```

Verify after a reboot: about five minutes after startup, `free -h` should show `buff/cache` at least as large as the index (`curl -s localhost:9200/_cat/indices?v`).

To warm the cache by hand at any time:

```bash
sudo find /var/lib/docker/volumes/elasticsearch_es_data/_data -type f -exec cat {} + > /dev/null
```

This only works while the index fits in spare RAM. If the index outgrows that, move the data to faster storage or add RAM.
## 9. Upgrading Elasticsearch

Elastic publishes only exact version tags (no `9.5` or `latest`), so upgrades are manual. Check the release notes for the newest patch of a maintained 9.x minor, then:

```bash
cd /home/ubuntu/elasticsearch
# edit docker-compose.yml: change the image tag to the new version
docker compose pull
docker compose up -d
curl -s localhost:9200 | grep number
sudo find /var/lib/docker/volumes/elasticsearch_es_data/_data -type f -exec cat {} + > /dev/null
```

Search is down for a minute or two. Upgrades cannot be rolled back in place; the fallback is the old tag on a fresh volume plus a weekly rebuild. Update the version in step 5 afterwards.

## Gotchas

- `network_mode: host` exposes ES on every interface the host has. This pattern depends on the host having no public-facing interface — confirm with `ip -4 addr` that there is no globally-routable IP attached.
- `vm.max_map_count` must be at least 262144 or ES fails to start with mmap errors.
- Swap must be disabled. `bootstrap.memory_lock=true` is a backstop, not a substitute.
- Heap must be set to identical `-Xms` and `-Xmx`.
- `bootstrap.memory_lock=true` plus `ulimits.memlock` prevents heap from swapping. Keep both.
- `mem_limit` caps the file cache as well as the heap. Setting it too close to the heap size makes searches slow.
- After a reboot the file cache is empty and searches are slow until the index is read back into memory. The cron job in step 8 handles this; without it, expect slow or timed-out searches for hours.
- `logging` block is required to prevent unbounded log file growth.
- Single-node clusters report `yellow` health, not `green` — replicas can't be assigned without a second node. This is expected.