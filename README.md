# Joblet Admin

Web-based admin interface for [Joblet](https://github.com/ehsaniara/joblet) job orchestration system.

## Quick Start

```bash
# Install
npm install

# Start server (opens at http://localhost:5175)
npm run dev
```

## Compatibility

Match the bundled **proto major** to your Joblet server — proto v1.x and v2.x do
**not** interoperate.

| joblet-admin | joblet-proto | Joblet server (= RNX) |
|---|---|---|
| **v1.0.6+** (current) | **v2.x** | v5.0.2 – v5.6.11 |
| v1.0.3 – v1.0.5 | v1.x | v4.5.0 – v5.0.1 |

Latest stack: admin **v1.0.6** (proto v2.x) ↔ Joblet/RNX **v5.6.11**. See
[COMPATIBILITY.md](COMPATIBILITY.md) for the full matrix and how `proto/.proto-version`
is managed.

## 📚 Documentation

Comprehensive guides to help you get started:

- **[Quick Start Guide](docs/QUICK_START.md)** - Get running in under 5 minutes
- **[Setup Guide](docs/SETUP_GUIDE.md)** - Detailed installation and configuration
- **[Configuration Guide](docs/CONFIGURATION.md)** - Complete config reference and examples

## Features

- 📊 **Dashboard** - Real-time system metrics and job overview
- 🔧 **Job Management** - Create, monitor, stop, and delete jobs
- 🔄 **Workflows** - Visual workflow orchestration with YAML support
- 💾 **Resources** - Manage volumes, networks, and runtimes
- 📈 **Monitoring** - Live system metrics with CPU, memory, disk, and network stats
- 📝 **Real-time Logs** - Stream job logs via WebSocket

## Installation

### From Release

Download from [releases](https://github.com/ehsaniara/joblet-admin/releases):

```bash
tar -xzf joblet-admin-v1.0.0.tar.gz
cd dist-package
npm install --production
npm start
```

### From Source

```bash
git clone https://github.com/ehsaniara/joblet-admin.git
cd joblet-admin
npm install
npm run dev
```

📖 For detailed installation steps and troubleshooting, see the **[Setup Guide](docs/SETUP_GUIDE.md)**.

## Configuration

The admin UI reads configuration from `~/.rnx/rnx-config.yml`:

```yaml
version: "3.0"
nodes:
  default:
    address: "localhost:50051"
    cert: ""
    key: ""
    ca: ""
```

Optional environment variables:

```bash
JOBLET_ADMIN_PORT=5175        # Admin UI port (default: 5175)
JOBLET_ADMIN_HOST=localhost   # Admin UI host (default: localhost)
JOBLET_NODE=default           # Node to connect to (default: default)
```

📖 For detailed configuration including mTLS setup and multi-node configurations, see the **[Configuration Guide](docs/CONFIGURATION.md)**.

### Remote Access via SSH Tunnel

You can use joblet-admin remotely to connect to AWS EC2 instances (or any remote server) using an SSH tunnel:

1. **Create an SSH tunnel** to forward the remote Joblet gRPC port to your local machine:

```bash
ssh -i "your-key.pem" -N -L 50051:172.31.x.x:50051 ubuntu@ec2-x-x-x-x.compute-1.amazonaws.com
```

> Replace `172.31.x.x` with the private IP of your Joblet server, and `ec2-x-x-x-x.compute-1.amazonaws.com` with your EC2 public DNS.

2. **Update your rnx config** (`~/.rnx/rnx-config.yml`) to point to the tunneled address:

```yaml
version: "3.0"
nodes:
  default:
    address: "localhost:50051"
    ...
```

3. **Start joblet-admin** and it will connect through the SSH tunnel to your remote Joblet server.

## Usage

### Start Server

```bash
npm run dev          # Development mode with hot reload
npm start            # Production mode
./bin/joblet-admin   # Using CLI
```

Then open http://localhost:5175 in your browser.

### Create a Job

1. Go to **Jobs** page → **Create Job**
2. Fill in job details (command, runtime, resources)
3. Click **Execute Job**

### Run a Workflow

1. Go to **Workflows** page → **Execute New Workflow**
2. Browse and select a workflow YAML file
3. View real-time execution with visual graph

Example workflows are in [`examples/workflows/`](examples/workflows/).

## Architecture

```mermaid
flowchart LR
    A["Browser"] <-->|"HTTP/WebSocket"| B["joblet-admin"]
    B <-->|"gRPC"| C["Joblet Server"]
```

- **Frontend**: React + TypeScript + Vite
- **Backend**: Express.js + gRPC client
- **Real-time**: WebSocket for logs and metrics

## Development

### Running Tests

The test suite includes comprehensive coverage of all gRPC service implementations. When the proto file changes, the tests automatically catch any breaking changes or missing methods.

```bash
# Run all tests
npm test

# Run tests in watch mode (great for development)
npm test -- --watch

# Run a specific test file
npm test -- src/grpc/client.test.ts

# Generate coverage report
npm test -- --coverage
```

**What's tested:**
- All 5 gRPC services (Job, Network, Volume, Monitoring, Runtime)
- 32 RPC methods across all services
- Proto file compatibility and method signatures

### Using the Makefile

A Makefile is included for convenient task automation:

```bash
# Install dependencies
make install

# Start development server
make dev

# Build for production
make build

# Run tests
make test

# Clean build artifacts
make clean

# Full build cycle (clean, install, test, and build)
make all
```

Run `make help` to see all available commands.

### Project Structure

```
├── src/
│   ├── grpc/           # gRPC client and proto handling
│   ├── server/         # Express.js API server
│   └── ui/             # React frontend
├── proto/              # Protocol buffer definitions
├── docs/               # Documentation
├── examples/           # Example workflows
├── .github/workflows/  # CI/CD pipelines
├── Makefile           # Build automation
└── vitest.config.ts   # Test configuration
```

## Troubleshooting

Having issues? Check these resources:

- **[Setup Guide - Troubleshooting](docs/SETUP_GUIDE.md#troubleshooting)** - Common problems and solutions
- **[Configuration Guide - Troubleshooting](docs/CONFIGURATION.md#troubleshooting-configuration-issues)** - Config-specific issues
- **[GitHub Issues](https://github.com/ehsaniara/joblet-admin/issues)** - Report bugs or request features

## Contributing

We welcome contributions! Please check the [Setup Guide](docs/SETUP_GUIDE.md#development-workflow) for development workflow and coding standards.

## License

MIT
