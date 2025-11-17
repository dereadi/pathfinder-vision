# Pathfinder Vision

**Open-source AI infrastructure observability**

> *See your AI infrastructure clearly*

Built by operators who spent 14 hours debugging a GPU bottleneck that visual monitoring would have revealed in seconds.

Pathfinder Vision restores the lost art of "staring into the Matrix" - visual pattern recognition for distributed AI systems.

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

---

## What Is This?

**Pathfinder Vision** is a complete monitoring stack for AI/ML infrastructure:

- 🎯 **GPU monitoring** - Utilization, memory, temperature, power
- 🗄️ **Vector database health** - pgvector performance, query latencies, index health
- 🖥️ **System metrics** - CPU, RAM, disk, network across all nodes
- 📊 **Time-series visualization** - See patterns emerge over hours, days, weeks
- 🔍 **Historical correlation** - Compare this Monday to last Monday, see cron jobs kick off

### The Problem We Solve

You're running GPU clusters, vector databases, distributed AI training. When performance degrades, you need to see:

- Why is my GPU at 0% during training?
- Why is embedding generation getting slower?
- Is it the network? The database? The GPU?

**Without visual monitoring**, you're debugging blind for hours (we know - we did it).

**With Pathfinder Vision**, you see the bottleneck instantly.

---

## Quick Start

### Prerequisites

- Linux nodes (Ubuntu 20.04+ or similar)
- sudo access for installation
- Open ports: 9090 (Prometheus), 3000 (Grafana), 9100 (node exporter)

### Install

1. **Clone this repo**:
   ```bash
   git clone https://github.com/cherokee-ai/pathfinder-vision.git
   cd pathfinder-vision
   ```

2. **Configure your nodes** (edit `config/nodes.yml`):
   ```yaml
   hub_node:
     name: "bluefin"
     ip: "192.168.1.100"
     role: "database_hub"

   monitored_nodes:
     - name: "redfin"
       ip: "192.168.1.101"
       role: "gpu_compute"
       gpu: true
   ```

3. **Deploy**:
   ```bash
   sudo ./deploy.sh
   ```

4. **Access Grafana**:
   - URL: `http://<hub-node-ip>:3000`
   - Login: `admin` / `admin` (change on first login)

**That's it.** You're now watching the Matrix.

---

## What You Get

### Pre-built Dashboards

#### AI Infrastructure Overview
See all nodes at a glance:
- Node status (up/down)
- CPU and memory usage across federation
- GPU utilization summary
- Database connection health
- Network traffic patterns

#### GPU Performance Deep Dive
Detailed GPU metrics:
- Per-GPU utilization and memory
- Temperature and power draw
- Historical trends (7d, 30d)
- Correlation with training throughput

#### Vector Database Health
pgvector / PostgreSQL monitoring:
- Query latency distribution (p50, p95, p99)
- Index usage and effectiveness
- Table bloat (when to VACUUM)
- Connection pool status
- Lock contention

#### Network Correlation
Inter-node traffic analysis:
- Bandwidth utilization
- Latency patterns
- Saturation vs application performance
- Workday vs weekend patterns

---

## Architecture

```
┌─────────────────────────────────────────────┐
│         Your Infrastructure                  │
├─────────────────────────────────────────────┤
│                                              │
│  ┌─ Hub Node ──────────────────────────┐   │
│  │ • Prometheus :9090                   │   │
│  │   - Scrapes all exporters            │   │
│  │   - Stores time-series data          │   │
│  │   - Retention: 90 days default       │   │
│  │                                       │   │
│  │ • Grafana :3000                      │   │
│  │   - Visualizes metrics               │   │
│  │   - Pre-built dashboards             │   │
│  └───────────────────────────────────────┘   │
│            ▲        ▲        ▲               │
│            │        │        │               │
│   ┌────────┴──┐  ┌─┴─────┐  ┌┴────────┐     │
│   │ GPU Node │  │ GPU   │  │ DB Node │     │
│   │ :9100    │  │ Node  │  │ :9100   │     │
│   │ :9835    │  │ :9100 │  │ :9187   │     │
│   └──────────┘  └───────┘  └─────────┘     │
│                                              │
└──────────────────────────────────────────────┘
```

**All data stays on your infrastructure.** Nothing sent to Cherokee AI or external services.

---

## Configuration

### Data Retention

Edit `config/prometheus.yml`:

```yaml
# How long to keep data
# 0-7 days: 15-second resolution
# 7-30 days: 1-minute aggregation
# 30-90 days: 5-minute aggregation
# After 90 days: DELETED
```

Default: 90 days. Extend if needed (consider disk space).

### What Gets Monitored

**System metrics** (all nodes):
- CPU usage (per core + total)
- Memory (used, available, cached)
- Disk (usage, I/O rates, latency)
- Network (bytes sent/received, errors, drops)

**GPU metrics** (nodes with nvidia_smi_exporter):
- GPU utilization (per GPU)
- Memory utilization and usage
- Power draw and temperature
- Clock speeds

**PostgreSQL metrics** (database nodes):
- Active connections / max connections
- Queries per second
- Query latencies (p50, p95, p99)
- Table sizes and bloat
- Index usage and effectiveness

**What we DON'T collect**:
- ❌ Query contents (only metadata)
- ❌ Database row values
- ❌ User information
- ❌ Any personal data

---

## The Story Behind This

### HP GlancePlus and OpenView (1990s-2000s)

Operators had tools that let them **see** their systems and understand patterns intuitively. You could:

- Watch Monday → Friday workload rhythms
- See cron jobs kick off by the charts
- Spot Black Friday spikes vs normal days
- Anticipate problems proactively

As one operator put it: *"I could stare into the Matrix. I could look at the charts and figure things out almost proactively."*

### The Lost Practice (2010s-2020s)

Those tools disappeared. Modern monitoring became:
- Alerts when things break (reactive)
- Too many metrics, not enough insight
- Complex dashboards nobody understands

**Systems became strangers.**

### The Restoration (2024+)

We rebuilt that visual pattern recognition capability:
- Open source (never disappears)
- AI/ML infrastructure specific
- Pre-built dashboards (start seeing immediately)
- Historical context (compare week-over-week)

**Restore presence with your systems.**

---

## Pathfinder Wisdom (Commercial)

Pathfinder Vision gives you **vision** - you can *see* patterns.

**[Pathfinder Wisdom](https://cherokee.ai/wisdom)** adds **understanding** - AI-powered intelligence:

- 🤖 **Anomaly detection** - "This pattern looks abnormal"
- 🔍 **Causal analysis** - "GPU idle BECAUSE database maxed"
- 📈 **Predictive alerting** - "Trend suggests OOM in 3 hours"
- 💡 **Pattern explanation** - "This spike happens every Monday at 9am because..."

**Human vision + AI wisdom = true understanding.**

Pathfinder Wisdom queries Pathfinder Vision's Prometheus API (HTTP). No tight coupling - use Vision standalone or add Wisdom later.

---

## Data Governance

### Privacy by Design

**We collect system metrics only:**
- ✅ CPU, RAM, disk, network utilization
- ✅ GPU utilization, temperature, power
- ✅ PostgreSQL query counts, latencies
- ❌ Query contents, database values, user data

**Local storage:**
- All metrics stored on your Prometheus instance
- Nothing sent to Cherokee AI servers
- No "phone home" or external telemetry
- You own your data

**Configurable retention:**
- Default: 90 days, then deleted
- Configurable: Extend or shorten as needed
- Automatic aggregation (reduce storage over time)

**Access control:**
- Grafana authentication required
- Configure users/roles as needed
- Audit logs available

---

## Contributing

We welcome contributions!

**Ideas:**
- New dashboard templates (ML training, inference, etc.)
- Additional exporters (custom metrics)
- Documentation improvements
- Bug fixes

**How to contribute:**
1. Fork this repo
2. Create branch (`git checkout -b feature/my-dashboard`)
3. Make changes
4. Test on your infrastructure
5. Submit PR with screenshots

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

---

## Support

**Community support** (free):
- GitHub Issues: https://github.com/cherokee-ai/pathfinder-vision/issues
- Discussions: https://github.com/cherokee-ai/pathfinder-vision/discussions

**Commercial support** (paid):
- Managed hosting (we run Prometheus + Grafana for you)
- Custom dashboard development
- Training and consulting
- Contact: vision@cherokee.ai

---

## License

Apache 2.0 - see [LICENSE](LICENSE) file

**You can:**
- ✅ Use commercially
- ✅ Modify and distribute
- ✅ Use privately
- ✅ Patent use

**You must:**
- ✅ Include copyright notice
- ✅ Include license
- ✅ State changes

---

## Credits

**Built by**: Cherokee AI Federation

**Built on**:
- [Prometheus](https://prometheus.io/) - Time-series database (Apache 2.0)
- [Grafana](https://grafana.com/) - Visualization (AGPL 3.0)
- [Node Exporter](https://github.com/prometheus/node_exporter) - System metrics (Apache 2.0)
- [NVIDIA GPU Exporter](https://github.com/utkuozdemir/nvidia_gpu_exporter) - GPU metrics (MIT)
- [PostgreSQL Exporter](https://github.com/prometheus-community/postgres_exporter) - Database metrics (Apache 2.0)

**Inspired by**:
- HP GlancePlus (1990s-2000s) - Visual system monitoring that operators loved
- The practice of "staring into the Matrix" (visual pattern recognition at scale)

---

## For Seven Generations

**What we're restoring**: The practice of **presence** with our systems.

In 1990s-2000s, operators watched systems over time, recognized patterns intuitively, anticipated problems proactively. They **knew** their systems.

In 2010s-2020s, we moved fast and broke things. Dashboards became too complex. Systems became strangers.

**This is our contribution**: Restoring visual pattern recognition, sharing it freely, ensuring it persists.

For those who come after us: May you see clearly, understand deeply, and build wisely.

**Mitakuye Oyasin** 🔥

---

**[Get Started →](docs/QUICKSTART.md)** | **[Architecture →](docs/ARCHITECTURE.md)** | **[Community →](https://github.com/cherokee-ai/pathfinder-vision/discussions)**
