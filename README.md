# Redis setups (master-slave, cluster, sentinel)

This folder contains three small Docker-based Redis setups you can use to experiment with replication, Sentinel-based high-availability, and a Redis Cluster layout.

Overview of folders (exacts taken from the compose/config files present here)

- `master-slave/`
	- Main services (from `master-slave/docker-compose.yaml`):
		- `redis-master` (container_name: `redis-master`) — image `redis:6-alpine`, exposed on host port 6379.
		- `redis-slave1` (container_name: `redis-slave1`) — image `redis:6-alpine`, exposes host port 6380 and runs as a slave of `redis-master` (command: `redis-server --slaveof redis-master 6379`).
		- `redis-slave2` (container_name: `redis-slave2`) — image `redis:6-alpine`, exposes host port 6381 and runs as a slave of `redis-master`.

	- How to run (PowerShell):

		```powershell
		cd .\master-slave
		docker-compose up -d
		docker-compose logs -f
		# stop
		docker-compose down
		```

	- Quick verification:

		```powershell
		# write to master
		docker exec -it redis-master redis-cli SET mykey "hello"
		# read from a slave
		docker exec -it redis-slave1 redis-cli GET mykey
		```

	- Notes: the compose file configures the slaves using `--slaveof redis-master 6379` so they automatically replicate from the master. Ports mapped on the host are 6379, 6380 and 6381.

- `redis-cluster/`
	- Main services (from `redis-cluster/redis-cluster/docker-compose.yml`): six standalone Redis nodes named `redis-1` .. `redis-6` (container_name set exactly). They use image `redis:6.0-alpine` and run on ports 7000..7005 (plus auxiliary ports 17000..17005 mapped as shown).
	- Important bits from `redis/redis.conf` (used by these containers):

		```properties
		cluster-enabled yes
		cluster-config-file nodes.conf
		cluster-node-timeout 5000
		appendonly yes
		```

	- Networking: the compose file sets `network_mode: "host"` for each Redis instance and maps host ports 7000..7005 (and 17000..17005). Because of host networking, cluster creation commands can address the nodes via `127.0.0.1:7000`..`7005` on the host.

	- How to run (PowerShell):

		```powershell
		cd .\redis-cluster\redis-cluster
		docker-compose up -d
		docker-compose ps
		docker-compose logs -f
		```

	- Create the cluster (example) — run from the host. This assumes the containers are using host networking and the ports below are available:

		```powershell
		docker run --rm -it --network host redis:6.0-alpine \
			redis-cli --cluster create \
			127.0.0.1:7000 127.0.0.1:7001 127.0.0.1:7002 \
			127.0.0.1:7003 127.0.0.1:7004 127.0.0.1:7005 \
			--cluster-replicas 1
		```

		- After creation, check nodes from any node/container:

		```powershell
		docker exec -it redis-1 redis-cli CLUSTER NODES
		```

	- Notes:
		- `redis.conf` already enables cluster mode. Because `network_mode: host` is used, ensure the host firewall and local port availability allow the cluster ports.
		- The compose maps both 700X and 1700X ports on the host; inspect `docker-compose.yml` for exact mappings if you change the folder layout.

- `redis-sentinel/`
	- Main services (from `redis-sentinel/docker-compose.yml`):
		- `redis-master` (container_name: `redis-master`) — host port 6379
		- `redis-slave1` (container_name: `redis-slave1`) — host port 6380 (slaveof master)
		- `redis-slave2` (container_name: `redis-slave2`) — host port 6381 (slaveof master)
		- `redis-sentinel1`, `redis-sentinel2`, `redis-sentinel3` — sentinel instances using `./sentinel/sentinel.conf` mounted into `/etc/sentinel.conf` and started with `redis-server /etc/sentinel.conf --sentinel`.

	- Key lines from `sentinel/sentinel.conf`:

		```properties
		port 5000
		sentinel monitor mymaster redis-master 6379 2
		sentinel down-after-milliseconds mymaster 5000
		sentinel failover-timeout mymaster 60000
		sentinel parallel-syncs mymaster 1
		```

	- How to run (PowerShell):

		```powershell
		cd .\redis-sentinel
		docker-compose up -d
		docker-compose ps
		docker-compose logs -f
		```

	- Sentinel checks and discovery:

		```powershell
		# Ask a sentinel which master it currently sees
		docker exec -it redis-sentinel1 redis-cli -p 5000 SENTINEL get-master-addr-by-name mymaster

		# See sentinel state
		docker exec -it redis-sentinel1 redis-cli -p 5000 SENTINEL masters
		```

	- Notes: The compose maps sentinel ports to host ports 5000, 5001, 5002 so you can connect to each sentinel on those host ports. The sentinel configuration requires a quorum of 2 for failover (`sentinel monitor ... 2`).

General tips & troubleshooting

- Inspect the relevant compose/config files before starting. Exact container names and host ports are defined in the compose files shown above.
- Use `docker ps` and `docker-compose logs -f` to observe runtime behavior.
- When using the cluster setup with host networking, prefer running the `redis-cli --cluster create` from the host (example above) or from a container started with `--network host` so that the advertised addresses match reachable endpoints.
- If cluster nodes fail to form, check `cluster-node-timeout` and ensure containers can reach each other on the advertised ports.
- For sentinel setups: if failover doesn't occur, verify the sentinel logs and that sentinels can reach all Redis nodes; check the `down-after-milliseconds` and quorum value in `sentinel.conf`.

